# TB-EN-003 — Brevo Free para SMTP de produção

Data: 29/12/2026. Decisão do responsável pelo projeto: utilizar **Brevo no plano Free** para os e-mails transacionais de ativação e recuperação de senha em produção. O responsável informou que já possui a chave SMTP. Nenhuma chave foi solicitada, recebida ou armazenada nesta etapa.

## Escopo por ambiente

| Ambiente | Serviço | Situação |
| --- | --- | --- |
| Desenvolvimento e CI | Mailpit, com dados sintéticos e sem entrega externa | Integrado |
| Homologação | Caixa de captura Mailpit com acesso restrito | Provisionamento remoto pendente no TB-EN-006 |
| Produção | Brevo Free via SMTP autenticado | Provedor escolhido. Configuração e validação ainda pendentes |

A decisão refere-se aos e-mails da aplicação. Destinatário e mecanismo dos alertas técnicos de backup continuam no planejamento operacional próprio.

## Configuração prevista

A aplicação já usa Nodemailer com variáveis de ambiente. No código atual, APP_ENV=production exige credenciais e configura requireTLS=true. O mapeamento abaixo utiliza STARTTLS na porta 587; SMTP_SECURE=false corresponde à conexão sem TLS implícito, seguida da atualização obrigatória para TLS. Não desabilitar validação de certificados.

| Variável | Valor ou origem |
| --- | --- |
| APP_ENV | production, somente no ambiente real de produção |
| SMTP_HOST | smtp-relay.brevo.com |
| SMTP_PORT | 587 |
| SMTP_SECURE | false, com requireTLS=true já aplicado pelo backend em produção |
| SMTP_USER | Valor exato do campo Login na tela SMTP da Brevo |
| SMTP_PASSWORD | Chave SMTP mantida como segredo do ambiente |
| SMTP_FROM | AuronForge <auron.forge@gmail.com>. Remetente verificado na Brevo, conforme confirmação do responsável |
| APP_ORIGIN | Origem HTTPS pública de produção, quando definida. Os links são derivados dessa origem |

O login SMTP pode diferir do login da conta e do endereço remetente. Usar a chave SMTP como senha; a chave de API não atende a essa integração. O transporte recebe os campos separadamente, sem montar uma URL contendo a senha.

O mapeamento é documental. Não foram alterados aplicação, Compose local, variáveis de produção, DNS ou contas da Brevo. Não houve conexão SMTP nem envio externo nesta etapa. A compatibilidade foi verificada pela leitura de [config.ts](https://github.com/AuronForge/turma-bolao-backend/blob/ad198a863982fb8c4d1f417c0a1bdd8524db3b0a/src/config.ts) e [mail.ts](https://github.com/AuronForge/turma-bolao-backend/blob/ad198a863982fb8c4d1f417c0a1bdd8524db3b0a/src/mail.ts), sem comprovar autenticação ou entrega na conta.

## Remetente e credenciais

Remetente informado pelo responsável: **AuronForge <auron.forge@gmail.com>**. O responsável confirmou que o endereço já está verificado na Brevo; o estado foi informado por ele, sem consulta autenticada à conta nesta etapa. O login SMTP continua sendo o valor próprio do painel, sem assumir que coincide com esse Gmail.

O domínio gmail.com não pode ser autenticado por nós. A Brevo documenta que substitui endereços gratuitos por um endereço de envio dela, inclusive nos e-mails transacionais. O endereço efetivo deve ser conferido no teste autorizado; não inferir o identificador da conta ou prometer que o destinatário verá exatamente o Gmail no campo From. A configuração solicitada permanece a indicada acima. Um endereço em domínio próprio autenticado é uma evolução recomendada para preservar a identidade do remetente, sem contratação ou troca automática nesta etapa. Não criar registros DKIM/DMARC para gmail.com.

A chave será inserida no mecanismo de segredos do ambiente de produção quando seu provisionamento estiver definido no TB-EN-006. Não colocá-la em chat, Git, planilha, imagem de contêiner ou relatório. Registrar apenas o nome do segredo e seu responsável, sem o valor. O armazenamento e a injeção operacional ainda não foram implementados por este registro.

## Limites do plano

A documentação oficial consultada em 29/12/2026 informa 300 envios por dia, com saldo não acumulável. Ao atingir o limite, e-mails transacionais podem entrar na fila de repetição da Brevo, limitada a mil adicionais; excedentes não são entregues. A cota pertence à conta e precisa considerar seus demais usos.

Aceitação pelo relay não comprova entrega na caixa de entrada. O estado atual ACCEPTED_BY_PROVIDER mantém esse significado. A fila pode atrasar links de ativação (24 horas) ou recuperação (30 minutos); o vencimento e os limites de reenvio já definidos continuam válidos. Este registro não cria reenvio automático, estende tokens, implementa contador diário global ou contrata plano pago.

## Validação restante

TB-EN-003 permanece **Em andamento**. Para concluir, faltam validar o comportamento do endereço efetivo e confirmar o login SMTP, instalar os segredos no ambiente correto, validar conectividade/TLS/autenticação e os fluxos de ativação/recuperação com destinatário de teste autorizado, além do comportamento operacional de falhas e quota. O ambiente real continua dependente do TB-EN-006.

Os testes de captura e falha SMTP existentes permanecem como evidência local/CI. O [E2E #11](https://github.com/AuronForge/turma-bolao-e2e/pull/11) e o [discovery #24](https://github.com/AuronForge/turma-bolao-discovery/pull/24) foram confirmados como incorporados por merge commit. Isso não certifica a conta Brevo. O acompanhamento mantém 73/112 SP (65,2%), sem crédito parcial adicional; pontos e agrupamentos continuam propostas.

## Referências oficiais

- [Configuração e credenciais do SMTP Brevo](https://help.brevo.com/hc/en-us/articles/7924908994450-Send-transactional-emails-using-Brevo-SMTP).
- [Portas SMTP recomendadas pela Brevo](https://help.brevo.com/hc/en-us/articles/10905415650322-Which-SMTP-port-should-I-use-Port-587-465-or-2525).
- [Limites do plano Free](https://help.brevo.com/hc/en-us/articles/208580669-FAQs-What-are-the-limits-of-the-Free-plan).
- [Autenticação do domínio na Brevo](https://help.brevo.com/hc/en-us/articles/12163873383186-Authenticate-your-domain-with-Brevo-Brevo-code-DKIM-DMARC).
- [Opções SMTP/STARTTLS do Nodemailer](https://nodemailer.com/smtp).

- [Tratamento de remetentes gratuitos pela Brevo](https://help.brevo.com/hc/en-us/articles/14925263522578-Comply-with-Gmail-Yahoo-and-Microsoft-s-requirements-for-email-senders).
