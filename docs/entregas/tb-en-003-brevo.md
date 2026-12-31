# TB-EN-003 — Brevo Free por API transacional

Atualização: 30/12/2026. O responsável confirmou que dispõe de uma **chave de API da Brevo** e pediu para cadastrá-la diretamente no GitHub. A integração de produção passa a usar a API HTTP transacional. Esta atualização substitui o mapeamento anterior de credenciais SMTP; o plano Free e o remetente informado permanecem.

## Integração e ambientes

O [backend #15](https://github.com/AuronForge/turma-bolao-backend/pull/15) acrescenta MAIL_PROVIDER=brevo-api para enviar ativação e recuperação por POST /v3/smtp/email, com autenticação api-key. O exemplo de campanhas /v3/emailCampaigns fornecido pelo responsável não corresponde a esses fluxos.

| Ambiente | Serviço | Situação |
| --- | --- | --- |
| Desenvolvimento e CI | SMTP/Mailpit, com dados sintéticos | Mantido. Configuração recusa API externa e chave Brevo |
| Homologação | Caixa de captura Mailpit com acesso restrito | Provisionamento remoto pendente no TB-EN-006 |
| Produção | Brevo Free por API transacional | Implementação proposta no backend #15; autenticação, instalação e entrega real pendentes |

O backend continua compatível com SMTP quando MAIL_PROVIDER=smtp. A escolha da API não exige login ou senha SMTP, nem altera o mecanismo dos alertas técnicos de backup, que permanece no planejamento operacional.

## Cadastrar a chave no GitHub

No repositório **AuronForge/turma-bolao-backend**, acessar **Settings → Secrets and variables → Actions → New repository secret**. Nome: **BREVO_API_KEY**. Inserir o valor diretamente no campo Secret e salvar.

Usar a chave de API, e não a chave SMTP. Não cadastrar como variável comum, nem colocá-la em chat, Git, planilha, imagem de contêiner ou relatório. Nenhuma chave real foi solicitada, recebida ou utilizada nesta implementação.

O workflow Validate Brevo API credential tem acionamento manual, execução restrita à main e consulta somente GET /v3/account. O resultado informa sucesso ou falha de autenticação, sem mostrar conteúdo da conta e sem enviar mensagens. A ação só estará disponível quando o arquivo chegar à branch padrão, seguindo feature → develop → release → main. Uma consulta aprovada não comprova entrega nem validação do remetente.

## Configuração de produção

| Campo | Valor ou origem |
| --- | --- |
| APP_ENV | production |
| MAIL_PROVIDER | brevo-api |
| BREVO_API_KEY | Segredo injetado no processo do backend |
| SMTP_FROM | AuronForge <auron.forge@gmail.com> |
| APP_ORIGIN | Origem HTTPS pública de produção, sem barra final |

SMTP_FROM é o nome do campo de remetente compartilhado pelos transportes. O [guia do backend](https://github.com/AuronForge/turma-bolao-backend/blob/feature/TB-EN-003-brevo-api/docs/brevo-api.md) contém os passos e o exemplo de ambiente de produção. Banco, proxy e ADDRESS_KEY_SECRET mantêm configurações próprias.

**O Secret do GitHub não configura automaticamente o servidor.** O provisionamento e a automação de implantação precisam entregar o segredo ao processo somente em tempo de execução. Essa injeção permanece dependente do TB-EN-006; esta entrega não cria servidor, runner, DNS ou deploy. Nenhuma chave entra no build, frontend ou artefato de CI.

O responsável confirmou que **AuronForge <auron.forge@gmail.com>** está verificado na Brevo. Essa confirmação não autentica gmail.com como domínio próprio nem demonstra o endereço efetivo recebido. Conferir remetente e eventual tratamento de endereço gratuito no teste real. Mudança para domínio próprio depende de decisão do responsável.

## Evidências e conclusão restante

O transporte tem endpoint HTTPS fixo, bloqueia redirecionamentos e limita a chamada a cinco segundos. Exige HTTP 201 com messageId não vazio para registrar ACCEPTED_BY_PROVIDER. Esse estado confirma aceitação pelo provedor, não recebimento na caixa de entrada. Rejeições, resposta inválida, falhas de rede e timeout seguem o registro FAILED existente, sem expor resposta bruta ou repetir automaticamente uma chamada ambígua. Prazos dos links e limites de reenvio permanecem.

Validação local do backend #15: lint, tipos, build e 94 testes aprovados, incluindo os novos testes de API com fetch simulado. O script do workflow também foi validado com autenticação simulada aprovada/reprovada e Secret ausente. Não houve autenticação real nem envio externo. A esteira mantém os testes completos com MariaDB, contratos e cobertura mínima de 85% em cada métrica.

TB-EN-003 permanece **Em andamento**, sem crédito parcial adicional. Para concluir: cadastrar a chave, validar autenticação, instalar a configuração no ambiente operacional, enviar ativação e recuperação para destinatário autorizado, conferir recebimento/spam, remetente efetivo, uso único dos links e comportamento de falhas/quota do plano. A homologação remota permanece com captura restrita. O acompanhamento conserva **81/112 SP (72,3%)**, após o fechamento anterior do TB-EN-001.

## Referências oficiais

- [Primeira chamada e autenticação Brevo](https://developers.brevo.com/docs/getting-started).
- [Envio transacional por API](https://developers.brevo.com/reference/send-transac-email).
- [Secrets do GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).
- [Limites do plano Free](https://help.brevo.com/hc/en-us/articles/208580669-FAQs-What-are-the-limits-of-the-Free-plan).
- [Requisitos para remetentes](https://help.brevo.com/hc/en-us/articles/14925263522578-Comply-with-Gmail-Yahoo-and-Microsoft-s-requirements-for-email-senders).
