# Modelo de dados — acesso do organizador

Data: 27/12/2026. Proposta técnica de TB-EN-001 para TB-US-001/TB-US-002; não é migração executável nem modelo completo do MVP.

A [revisão cruzada de 29/12/2026](entregas/tb-en-001-revisao-modelo-consistencia.md) confronta este modelo com o DDL, runtime e consumidores das nove jornadas. O backend #14 propõe READ COMMITTED por transação com os mesmos locks, além de revalidar prazos e limites após adquirir seus recursos. O encerramento do habilitador depende da revisão e integração desse pacote.

Fontes: [contrato de acesso](api/acesso-organizador.md), [OpenAPI](api/openapi-acesso.json), [jornadas](jornadas-mvp.md) e [backlog](backlog-mvp.md).

## Convenções propostas

MariaDB com tabelas transacionais InnoDB, chaves estrangeiras explícitas e nomes de constraints únicos no banco. IDs públicos UUID v4 em string; armazenamento inicial CHAR(36) ASCII com comparação binária. Não usar o conhecimento de um ID como autorização.

Instantes em UTC com precisão de microssegundos (DATETIME(6)); intervalos e geração do horário são controlados pelo servidor. Strings de identidade são normalizadas na aplicação e comparadas por valor exato no banco, com collation binária, evitando equivalências adicionais de acentos/pontuação.

Senha é armazenada por biblioteca de password hashing estabelecida, em formato que registre algoritmo/parâmetros; nunca em claro. Biblioteca, custo e dimensionamento serão verificados antes do DDL final. Segredos de sessão e links são aleatórios e armazenados somente como digest gerado por biblioteca estabelecida, com tamanho proposto de 32 bytes. O token anti-CSRF não substitui a credencial de sessão.

## Relações

```mermaid
erDiagram
    ORGANIZER_ACCOUNTS ||--o{ ORGANIZER_SESSIONS : possui
    ORGANIZER_ACCOUNTS ||--o{ ACCOUNT_ACTION_LINKS : recebe
    ACCOUNT_ACTION_LINKS ||--o{ EMAIL_DELIVERY_ATTEMPTS : registra
    AUTH_RATE_SUBJECTS ||--o{ AUTH_RATE_EVENTS : contabiliza
    ORGANIZER_ACCOUNTS ||--o{ AUTH_AUDIT_EVENTS : registra
```

Os contadores por endereço existem mesmo sem conta; por isso não dependem de FK para ORGANIZER_ACCOUNTS. Eventos de auditoria de ações sem conta identificam apenas a chave técnica necessária, sem informar existência na resposta pública.

## Tabelas propostas

### organizer_accounts

| Campo | Representação / restrição |
| --- | --- |
| id | UUID, PK |
| name | VARCHAR(120), obrigatório após trim |
| email_display | VARCHAR(254), endereço após trim, preservando apresentação |
| email_normalized | VARCHAR(254), comparação binária, UNIQUE |
| password_hash | Campo dimensionado para o formato da biblioteca escolhida; não expor na API |
| status | PENDING_ACTIVATION ou ACTIVE |
| credentials_version | Inteiro positivo; incrementa a cada redefinição concluída |
| activation_generation | Inteiro não negativo; incrementa ao emitir nova ativação |
| reset_generation | Inteiro não negativo; incrementa ao emitir nova recuperação |
| activated_at | Instante nulo enquanto pendente |
| created_at, updated_at | Instantes obrigatórios |

A chave única de e-mail é a última barreira contra cadastros concorrentes duplicados. Conflito de unicidade exige reler a conta existente e aplicar a resposta genérica, preservando nome e credenciais. Não adicionar cadastro administrativo ou excluir a ativação pública.

### organizer_sessions

| Campo | Representação / restrição |
| --- | --- |
| id | UUID, PK |
| organizer_id | FK obrigatória para organizer_accounts |
| token_digest | 32 bytes, UNIQUE; credencial somente em digest |
| csrf_token | Segredo anti-CSRF de 43 caracteres, acesso restrito; retornado apenas à própria sessão válida |
| credentials_version | Versão da conta no momento do login |
| created_at | Início fixo da sessão |
| last_activity_at | Última atividade aceita pelo servidor |
| expires_at | created_at + 1 hora, imutável |
| revoked_at | Instante opcional para logout/revogação explícita |

Índices: UNIQUE(token_digest), organizer_id e expires_at. Validade exige conta ativa, versão compatível, ausência de revogação e ambos os limites de tempo ainda não atingidos. Limpeza física de sessões antigas não substitui a checagem de validade.

### account_action_links

| Campo | Representação / restrição |
| --- | --- |
| id | UUID, PK |
| organizer_id | FK obrigatória |
| purpose | ACTIVATION ou PASSWORD_RESET |
| generation | Versão emitida da finalidade |
| token_digest | 32 bytes, UNIQUE |
| issued_at, expires_at | Instantes; TTL conforme finalidade |
| consumed_at | Nulo até consumo bem-sucedido |

UNIQUE(organizer_id, purpose, generation). Um link só é válido se sua geração igualar a geração atual daquela finalidade na conta, além de não estar consumido nem vencido. Substituir uma finalidade não modifica a outra.

Não armazenar a URL nem o segredo em claro nesta tabela. Ativação exige conta pendente e recuperação exige conta ativa.

### auth_rate_subjects

| Campo | Representação / restrição |
| --- | --- |
| id | UUID, PK |
| purpose | LOGIN, ACTIVATION_REQUEST ou PASSWORD_RESET_REQUEST |
| address_key | Chave técnica do e-mail normalizado, derivada por biblioteca estabelecida e configuração estável do ambiente |
| last_accepted_at | Última solicitação de e-mail aceita, quando aplicável |
| blocked_until | Fim da pausa de login, quando aplicável |
| reset_window_at | Marco para desconsiderar falhas anteriores após sucesso/fim da pausa |
| updated_at | Instante da última alteração |

UNIQUE(purpose, address_key). A chave deve preservar exatamente as equivalências de e-mail aprovadas. A mesma configuração de derivação deve permanecer válida entre réplicas e reinicializações; rotação exige tratamento explícito dos contadores. Não depender da existência de conta para criar o subject.

### auth_rate_events

| Campo | Representação / restrição |
| --- | --- |
| id | Identificador interno, PK |
| subject_id | FK obrigatória para auth_rate_subjects |
| occurred_at | Instante da falha de login ou solicitação aceita |
| kind | LOGIN_FAILURE ou EMAIL_REQUEST_ACCEPTED |

Índice(subject_id, occurred_at). Bloquear a linha do subject ao consultar/inserir eventos e decidir o limite. Requisições bloqueadas não renovam a pausa nem geram novo link. A limpeza dos eventos respeita a janela e bloqueios vigentes; retenção adicional de auditoria operacional será definida separadamente.

### email_delivery_attempts

| Campo | Representação / restrição |
| --- | --- |
| id | UUID, PK |
| action_link_id | FK obrigatória para account_action_links |
| state | ATTEMPTING, ACCEPTED_BY_PROVIDER, FAILED ou UNKNOWN |
| attempted_at, finished_at | Instantes |
| provider_reference | Referência opcional, sem segredo ou URL |
| failure_code | Classificação interna sanitizada, sem ecoar resposta sensível do provedor |

Registrar aceitação pelo provedor não equivale a comprovar entrega ao destinatário. Em crash após envio e antes da atualização, conservar UNKNOWN; a próxima ação explícita reemite link com nova geração e contador. Não reenviar automaticamente o segredo antigo a partir deste registro.

### auth_audit_events

| Campo | Representação / restrição |
| --- | --- |
| id | UUID, PK |
| organizer_id | FK opcional para a conta afetada |
| action | Tipo de ação: criação, emissão/consumo de link, login, logout, redefinição |
| occurred_at | Instante |
| request_id | Correlação com a requisição |
| metadata | Campos permitidos explicitamente, sem senhas, tokens, cookies ou URL de recuperação |

Auditoria e mudança de estado pertencem à mesma transação. O registro da tentativa externa de entrega ocorre separadamente, depois da gravação do link. Não afirmar no histórico que houve entrega final do e-mail.

## Transações e corridas

| Operação | Unidade atômica e comportamento |
| --- | --- |
| Criar cadastro | Aplicar contador; criar conta pendente, geração/link e histórico. Se já existe, preservar dados e seguir fluxo genérico sem duplicação |
| Emitir link | Bloquear contador e conta; conferir limites; incrementar só a geração da finalidade, gravar link/evento/histórico e confirmar. A entrega externa acontece depois |
| Ativar | Localizar candidato pelo digest; bloquear conta e reler link/geração/prazo; ativar, consumir e registrar histórico juntos |
| Entrar | Conferir limite e credencial; bloquear conta e revalidar versão/estado antes de criar sessão. Falha concorrente não ultrapassa a contagem |
| Recuperar senha | Bloquear conta e reler link; atualizar hash, incrementar credentials_version, consumir link e registrar histórico em uma transação |
| Registrar atividade | Validar versão, revogação e ambos os prazos antes de atualizar; nunca alterar created_at/expires_at |
| Sair | Marcar revogação e histórico juntos; atividade concorrente não pode remover revoked_at nem recriar a sessão |

A ordem de aquisição de locks deve ser única por operação: subjects necessários em ordem estável, depois conta, link e sessão. Caminhos que não usam todos os recursos respeitam a mesma ordem relativa. Uma consulta inicial por digest para descobrir a conta não substitui a releitura bloqueada dos dados.

Login verifica a senha com biblioteca estabelecida fora do lock prolongado, mas relê a versão/hash da conta antes de confirmar a sessão; se mudou, não autentica com a senha antiga. Redefinições e escritas protegidas pela sessão devem ser serializadas com a conta para impedir que credenciais já revogadas autorizem novas alterações.

Duas ativações/recuperações simultâneas aceitam apenas um consumo. Qualquer falha antes do commit desfaz todos os efeitos de dados/histórico. Deadlocks exigem rollback; uma repetição limitada deve revalidar os pré-requisitos e não repetir efeitos externos já enviados.

## Plano de migrações

1. Criar contas e chave única de identidade.
2. Criar sessões e links com FKs, índices e restrições.
3. Criar subjects/eventos de limite, tentativas de entrega e auditoria.
4. Validar em banco vazio e executar testes de duplicidade, rollback, limites de tempo, consumo concorrente e reset concorrente com login/atividade.
5. Revisar compatibilidade, backup pré-migração e caminho de recuperação antes de aplicar em ambiente publicado, conforme o planejamento de CI/CD.

O DDL e a ferramenta de migração pertencem ao refinamento/implementação do backend. Nenhum comando SQL é aplicado por este documento. Integridade deve ser verificada no banco e na aplicação; IDs/FKs não dispensam autorização.

## Entidades do domínio

| Agregado | Conteúdo previsto pelas jornadas |
| --- | --- |
| Bolão | Proprietário, modalidade/concurso, configurações, prazos e estados |
| Participação/comprovante | Dados originais, e-mail normalizado por bolão, jogos, valor e situação |
| Histórico do bolão | Alterações, conferências, cancelamentos e observações |
| Composição | Versões congeladas de participantes, comprovantes e jogos |
| Apuração/rateio | Resultado/valor, referência à composição, parcelas e resíduo |

Esses agregados estão detalhados na proposta complementar de [modelo do domínio](modelo-dados-dominio.md) e [contrato de domínio](api/dominio-mvp.md). O conjunto permanece em revisão; DDL, implementação e verificação transacional continuam no escopo de TB-EN-001.

## Referências técnicas

- [MariaDB — Foreign Keys](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/optimization-and-indexes/foreign-keys): integridade referencial em InnoDB.
- [MariaDB — START TRANSACTION](https://mariadb.com/docs/server/reference/sql-statements/transactions/start-transaction): unidades de commit/rollback.

