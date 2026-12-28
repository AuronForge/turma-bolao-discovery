# Contrato de acesso do organizador — proposta técnica

Data: 27/12/2026. Escopo: TB-EN-001, TB-US-001 e TB-US-002.

As políticas das [jornadas J01/J02](../jornadas-mvp.md) estão aprovadas. Este documento propõe endpoints, schemas, status HTTP e mecanismos para implementá-las; a referência foi incorporada no discovery PR #13. A implementação de cadastro/ativação foi integrada pelos [PRs da TB-US-001](../entregas/tb-us-001.md); sessão e recuperação estão implementadas nos [PRs da TB-US-002](../entregas/tb-us-002.md). O [OpenAPI 3.1.2](openapi-acesso.json) cobre somente acesso, com nove operações em sete caminhos. Bolões e demais jornadas estão no [contrato de domínio](dominio-mvp.md).

## Operações propostas

Todas as rotas usam o prefixo `/api/v1` e a mesma origem do frontend, através do Nginx.

| Método | Caminho | Sucesso | Finalidade |
| --- | --- | --- | --- |
| POST | /auth/registrations | 202 | Criar conta pendente e solicitar ativação |
| POST | /auth/activation-requests | 202 | Solicitar/reemitir ativação |
| POST | /auth/activations | 204 | Consumir link e ativar a conta |
| POST | /auth/password-reset-requests | 202 | Solicitar recuperação |
| POST | /auth/password-resets | 204 | Alterar senha e invalidar todas as sessões |
| POST | /auth/session | 200 | Entrar e iniciar sessão |
| GET | /auth/session | 200 | Consultar conta/sessão e token anti-CSRF |
| DELETE | /auth/session | 204 | Sair da sessão atual |
| POST | /auth/session/activity | 200 | Registrar interação válida |

Os payloads e respostas estão no JSON OpenAPI. Respostas com corpo são JSON. Sucessos 204 não têm corpo. Todas as respostas desta área usam `Cache-Control: no-store` e `X-Request-Id`; o mesmo identificador aparece no corpo quando houver.

## Cadastro, ativação e recuperação

- Cadastro válido retorna 202 com a mesma mensagem para endereço novo, pendente ou já ativo. Não retorna ID nem estado de uma conta existente.
- Endereço já cadastrado preserva nome e senha originais. Cadastro repetido não redefine credenciais nem ativa a conta; conta pendente pode receber novo link, sujeito aos limites de ativação.
- A criação inicial e o reenvio compartilham o contador por endereço normalizado e finalidade. Recuperação tem contador independente.
- A recuperação só emite link para conta ativa; nos demais casos mantém a resposta genérica.
- A tela de cadastro apresenta a orientação para verificar o e-mail e a opção Reenviar ativação independentemente da resposta do provedor. Assim, a falha preserva a conta e permite nova tentativa sem expor sua existência.
- Uma resposta 202 confirma o tratamento da solicitação, não a entrega do e-mail. Falha do provedor depois do commit é registrada internamente e mantém a mesma resposta. Falha de banco antes de confirmar a operação retorna 503 e não informa sucesso de gravação.
- Ativação não cria sessão automaticamente. Recuperação bem-sucedida exige novo login.

Mensagem proposta para solicitações válidas:

> Se a solicitação puder ser atendida, enviaremos as instruções ao e-mail informado.

Manter status, mensagem e caminho de processamento equivalentes para endereços existentes/inexistentes, incluindo a aplicação dos contadores. Evitar resposta rápida especial para contas desconhecidas. Não enviar e-mail para endereço sem conta em pedidos de reenvio/recuperação.

### Emissão e consumo dos links

Links têm segredo opaco gerado por biblioteca estabelecida, validade de 24 horas para ativação ou 30 minutos para recuperação, uso único e finalidade vinculada. A base armazena somente o digest do segredo.

A emissão de um novo link incrementa a geração daquela finalidade sob bloqueio da conta; isso invalida os anteriores da mesma finalidade mesmo que o envio do novo e-mail falhe. A geração de ativação é independente da de recuperação.

O frontend recebe o segredo no fragmento da URL da tela, remove-o do endereço visível e o envia no corpo do POST somente após ação da pessoa. O GET da página não consome o link, evitando consumo por pré-visualização de e-mail. Não carregar recursos de terceiros nessas telas; aplicar `Referrer-Policy: no-referrer`.

Depois do commit e da resposta genérica, o serviço tenta enviar a mensagem em segundo plano com o segredo mantido apenas em memória. Não há reenvio automático com token persistido em claro nesta proposta. Falha ou interrupção requer reemissão explícita, respeitando limites. Registrar apenas metadados da tentativa de entrega; não registrar senha, segredo, cookie ou URL completa do link.

## Sessão proposta

Token opaco em cookie `__Host-tb_session`, com registro no servidor MariaDB. Isso permite invalidar sessões sem alterar as políticas aprovadas; o formato do token não exige JWT.

- Cookie `HttpOnly; Secure; SameSite=Lax; Path=/`, sem atributo Domain; o valor não é devolvido em JSON nem persistido pelo frontend em localStorage.
- O servidor guarda o digest do segredo, a versão das credenciais, o início, a última atividade, o limite absoluto e eventual revogação.
- Validade exige `agora < expires_at` e `agora < last_activity_at + 30 minutos`. No instante exato do limite, a sessão já expirou.
- `expires_at = created_at + 1 hora` permanece fixo. Nenhuma atividade ou consulta gera renovação além desse limite.
- GET /auth/session serve para restaurar a interface e obter o token anti-CSRF, sem atualizar a atividade.
- Atividade corresponde a uma requisição autenticada de uso efetivo do domínio ou a uma interação explícita na tela visível enviada a /auth/session/activity. Polling, monitoramento e restauração automática da sessão não contam.
- Para leitura/preenchimento prolongado de uma tela, cliques, navegação ou teclado podem disparar atividade explícita, no máximo uma vez por minuto. Não enviar batimentos periódicos sem interação.
- O horário aceito é o de recebimento no servidor; ignorar timestamps do cliente. Uma chamada após expiração não ressuscita a sessão.
- Logout revoga a sessão corrente e apaga o cookie. Logout de sessão já ausente/expirada/revogada retorna 204 e limpa o cookie.
- Redefinição concluída incrementa a versão das credenciais atomicamente com alteração da senha, consumo do link e histórico. Toda sessão de versão anterior passa a ser recusada.

A checagem de sessão ocorre no backend em cada requisição protegida. Operações de escrita devem revalidá-la na mesma transação da alteração, serializadas com a redefinição quando necessário. Requisições já concluídas antes do reset não são desfeitas.

### Origem e anti-CSRF

Toda operação de alteração exige Origin igual à origem do gateway configurada e JSON quando houver corpo; rejeitar origem ausente ou diferente. Testes automatizados enviam o mesmo Origin.

Ações autenticadas de alteração também exigem `X-CSRF-Token` vinculado à sessão, obtido no login ou na consulta da sessão. O frontend guarda esse valor em memória. Logout sem sessão válida apenas limpa o cookie, sem exigir correspondência com sessão inexistente. SameSite é proteção adicional e não substitui a validação anti-CSRF.

Homologação, produção e desenvolvimento local usam origens e cookies próprios. O contrato local prevê HTTPS para exercitar os mesmos atributos do cookie; a preparação está no [plano local](../infra/ambiente-local.md).

## Validação e limites propostos

| Item | Detalhamento técnico proposto |
| --- | --- |
| Nome | 1 a 120 caracteres após trim externo; rejeitar somente espaços |
| E-mail | Validar formato após trim externo e normalização; até 254 caracteres normalizados |
| Nova senha | 8 a 64 pontos de código Unicode; não aplicar trim nem normalização |
| Maiúscula | Pelo menos uma letra Unicode de categoria Lu |
| Número | Pelo menos um algarismo ASCII 0–9 |
| Especial | Pelo menos um sinal ASCII nas faixas U+0021–002F, U+003A–0040, U+005B–0060 ou U+007B–007E |
| Confirmação | Igualdade exata com a nova senha |
| Corpo JSON | Máximo de 16 KiB nesta área |
| Campos desconhecidos | Recusar com erro de validação |
| Instantes | API em RFC 3339 com UTC; banco e relógio de aplicação operam em UTC |

As regras semânticas de senha, igualdade da confirmação e normalização complementam os schemas. O OpenAPI não demonstra sozinho sua implementação. Normalizar apenas nome/e-mail nos pontos definidos antes de medir os limites; jamais modificar senha ou segredo.

### Janelas e concorrência dos limites

- E-mail: janela móvel de uma hora, com eventos aceitos no intervalo `(agora - 1 hora, agora]`; nova solicitação aceita somente após 60 segundos da última aceita e havendo menos de cinco na janela.
- Solicitação recusada pelo limite não emite link, não invalida o anterior e não estende o intervalo. O contador existe também para endereços desconhecidos.
- Login: contar falhas em janela móvel de 15 minutos. A quinta falha inicia a pausa de 15 minutos e retorna 429; tentativas durante a pausa não a prolongam.
- Login bem-sucedido limpa a contagem de falhas daquele endereço. Encerrada a pausa, reiniciar a janela de tentativas. Contas e finalidades têm contagens independentes.
- Usar bloqueio da linha do contador para impedir ultrapassagem por chamadas simultâneas.
- `Retry-After` informa a maior espera aplicável em segundos, arredondada para cima.
- A implementação TB-US-001 acrescenta 30 solicitações por minuto/IP/rota em memória por processo, com um hop confiável e X-Forwarded-For sobrescrito pelo gateway. É parâmetro técnico submetido à revisão dos PRs, sem alterar a regra transacional por endereço/finalidade. O backend permanece sem porta externa.

## Erros propostos

| Status | Código(s) | Apresentação |
| --- | --- | --- |
| 400 | INVALID_JSON, INVALID_OR_EXPIRED_LINK | Link inválido, vencido, consumido, substituído ou de finalidade errada usa a mesma mensagem |
| 401 | AUTHENTICATION_FAILED, AUTHENTICATION_REQUIRED | Login incorreto/inativo/inexistente sem distinguir causa; sessão ausente ou expirada exige novo login |
| 403 | ORIGIN_REJECTED, CSRF_REJECTED | Não realizar alteração |
| 413 | REQUEST_TOO_LARGE | Corpo acima do limite |
| 415 | UNSUPPORTED_MEDIA_TYPE | Requer JSON quando houver corpo |
| 422 | VALIDATION_ERROR | Lista fields com path, code e message; sem ecoar valores sensíveis |
| 429 | RATE_LIMITED | Exibir espera sem revelar existência da conta |
| 500 | INTERNAL_ERROR | Mensagem genérica e requestId |
| 503 | SERVICE_UNAVAILABLE | Dependência essencial indisponível antes da confirmação da operação |

`requestId` é gerado/validado pelo backend e correlacionado aos logs. Falha do provedor depois da gravação mantém 202 nas solicitações de e-mail. Não misturar erros de entrega com erros de campo nem retornar pilha, dados de outros organizadores ou segredos.

## Rastreabilidade e trabalho restante

Este recorte detalha TB-US-001/TB-US-002 e parte de TB-EN-001. Referências candidatas: E2E-001 a E2E-005, E2E-058 a E2E-063 e E2E-068; TEC-001, TEC-007, TEC-009 e TEC-010.

TB-US-001 utiliza Argon2id por biblioteca estabelecida (64 MiB, três passagens, paralelismo 1), contadores transacionais e os três endpoints de cadastro/ativação. Migrações iniciais foram integradas por backend #3. TB-US-002 acrescenta login, sessão, saída e recuperação, preservando os limites aprovados e a revalidação transacional contra redefinição concorrente. Continuam pendentes serviço de e-mail de produção e implementação dos [contratos de bolões/participações/conferência/rateio](dominio-mvp.md) já propostos. Os dois OpenAPI compartilham o mesmo schema de erro, com catálogo ampliado pelos códigos do domínio. TB-EN-001 não está concluído.

## Referências técnicas

- [OpenAPI 3.1.2](https://spec.openapis.org/oas/v3.1.2.html): estrutura do contrato.
- [OWASP — Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html): cookie e controle de sessão no servidor.
- [OWASP — Forgot Password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html): resposta uniforme, segredo de uso único e recuperação.
