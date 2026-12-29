# TB-EN-001 — Revisão cruzada de contratos, modelo e consistência

Data: 29/12/2026. Revisão das nove jornadas, das 23 tabelas e do runtime integrado. Propõe o encerramento técnico do TB-EN-001 após revisão e integração dos PRs deste pacote. A situação continua Em revisão e os oito pontos propostos não são entregues antes dos merges.

## Escopo e referências

A base de partida é backend develop d51e915148100c9e4b45efa38a49d370d9969045, frontend develop aa0207c774a5becdef87960090b0c4c74bbb81ec, E2E develop fe94f72012e7d457d9c740cd355594371abc7555 e discovery main 67cfa3a082187d96dbafea6a8abd19d050ff449c. As cópias revisadas foram comparadas aos blobs desses commits.

O [gate OpenAPI já incorporado](tb-en-005-conformidade-openapi.md) estabelece as 31 operações e 47 schemas exercitados. Esta rodada complementa a revisão semântica dos [modelos de acesso](../modelo-dados-acesso.md) e [domínio](../modelo-dados-dominio.md), dos dois DDL, dos repositórios SQL, das validações e dos consumidores do frontend. Não modifica regras de produto, endpoints ou migrações já aplicadas.

## Divergências encontradas e tratadas

### Visibilidade após autorização e bloqueio do bolão

O SELECT inicial que descobre a conta de uma sessão podia estabelecer um snapshot REPEATABLE READ. Um envio público confirmava seus dados antes de a requisição privada bloquear o bolão. O bloqueio privado via a revisão nova, mas SELECTs comuns continuavam vendo os comprovantes/histórico antigos.

Os três controles de regressão foram executados no [CI 52633112516](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52633112516), head 180c117552c42d70003eab34d26864fd67aabcfb, contra a implementação anterior: 337 testes anteriores passaram e os três novos falharam. A lista retornou vazia, o histórico omitiu o envio confirmado e a finalização respondeu 201 quando deveria bloquear um comprovante pendente com 409. O check verify falhou e a imagem não foi publicada.

A correção do [backend #14](https://github.com/AuronForge/turma-bolao-backend/pull/14) define READ COMMITTED somente para a próxima transação, mantendo os locks de conta/sessão/bolão e as constraints. Cada leitura comum após adquirir o bolão passa a enxergar os commits anteriores àquela leitura; o mesmo lock impede outro escritor da aplicação de alterar seus filhos até o término da operação.

Isso não transforma READ COMMITTED em garantia independente: todo escritor do agregado deve respeitar o protocolo documentado. Alterações SQL externas que ignorem o bloqueio não pertencem ao fluxo suportado. Listagens de vários bolões não são snapshots globais entre páginas.

### Validade temporal depois de esperar

Ativação, redefinição e sessão usavam o instante recebido antes da espera por locks. O repositório passa a consultar o relógio após adquirir os recursos que determinam validade e limites. Login e emissão de links também usam o instante da decisão após suas esperas. O domínio compartilha esse relógio e conserva a rechecagem após bloquear o bolão.

Os novos casos mantêm a conta bloqueada por uma segunda conexão, sinalizam o envio da leitura bloqueante real e avançam o relógio antes de liberar a conta. Cobrem ativação 24 horas, redefinição 30 minutos, inatividade 30 minutos e limite absoluto de uma hora. A instrumentação ordena as chamadas, sem substituir resultados SQL ou autorização. Uma tentativa preliminar de sincronização por metadados do servidor foi descartada porque não identificou a espera; essas falhas de infraestrutura de teste não são tratadas como prova do defeito temporal.

## Matriz das nove jornadas

| Jornada / história | Contrato e dados revisados | Proteção, falha e consumo |
| --- | --- | --- |
| J01 / TB-US-001 | Cadastro, solicitação e consumo de ativação; organizer_accounts, subjects/events, links, tentativas de entrega e auditoria | Normalização, conta única, gerações por finalidade, limites e rollback. Frontend AccessApp usa resposta genérica e reenvio. Testes mysql.integration e app.test |
| J02 / TB-US-002 | Login, sessão, atividade, saída, solicitação e consumo de recuperação; sessões, versão de credencial, links e auditoria | Conta/sessão relidas sob lock, revogação e prazos estritos, Origin/CSRF. AccessApp/api tratam metadados e erros. Testes access.integration e consistency.integration |
| J03 / TB-US-003 | Criar/listar/ler/alterar bolão e histórico; pools, pool_history e pool_notices | Isolamento por proprietário, ETag forte, campos fixos e gravação atômica de avisos. PoolsManager preserva conflitos e revisão. Testes pools.integration |
| J04 / TB-US-004 | Abertura, fechamento de envios e consulta pública; estados, revisão e avisos | Sequência de instantes, fechamento definitivo, whitelist pública e fechamento por prazo como ação de sistema. PublicPoolPage/PoolsManager. Testes pools.integration e participations.integration |
| J05 / TB-US-005 | Envio, recuperação e PNG; grupos por e-mail/bolão, participações, jogos, reservas e chaves idempotentes | Cálculo no servidor, corpo canônico, segredo do comprovante, dados originais imutáveis e reserva única. ParticipationForm/api recuperam o mesmo envio. Testes participations.integration e receipt-image |
| J06 / TB-US-006 | Lista/detalhe privados, conferência de contato e confirmação de pagamento; participações, contact_reviews e histórico | Divergência exige observação, recebimento integral e decisão de atraso; revisão e sessão antes da alteração. PaymentsManager. Testes payments.integration e consistency.integration |
| J07 / TB-US-007 | Cancelamento; estado/motivo/ator, reservas e histórico | Remove só reservas do comprovante, preserva jogos/dados e outros envios; disputa com confirmação exige revisão. PaymentsManager. Testes payments.integration e conference.integration |
| J08 / TB-US-008 | Finalização/reabertura, lista/detalhe de composições; versões, membros, comprovantes e jogos copiados | Somente CLOSED e sem pendentes, snapshot sob lock, contador/ponteiros/histórico juntos; reabrir invalida apuração sem reabrir envios. ConferenceManager. Testes conference.integration e consistency.integration |
| J09 / TB-US-009 | Criar/listar/ler apuração; resultado, versão de composição, parcelas e classificações | Apenas composição vigente, cálculo inteiro, resíduo exato, ausência de elegíveis/premiação e versões anteriores preservadas. ApportionmentsManager. Testes apportionments.integration |

Os dois OpenAPI continuam congelados pelos mesmos hashes do gate incorporado. O frontend transporta revisões/ETag e códigos de erro pelo api.ts, sem substituir validação no backend. Valores monetários são strings de centavos no contrato e BigInt no cálculo/apresentação; não há conversão monetária para ponto flutuante.

## Integridade e transações

| Invariante | Implementação revisada | Verificação |
| --- | --- | --- |
| Mesmo bolão e proprietário | Consultas privadas filtram organizer_id; FKs compostas unem bolão, participante, comprovante, jogo, composição e apuração | TEC-001; testes privados de pools/payments/conference/apportionments; 18 cenários SQL |
| Identidade e dados originais | E-mail trim/lowercase somente para comparação; sem remover pontos/plus/acento. WhatsApp compara dígitos. Comprovante guarda texto original | mysql/access/participations/payments e casos de divergência/máscara |
| Precisão e modalidades | BIGINT UNSIGNED com teto de 18 dígitos; BigInt para produtos, pesos, divisão inteira e resíduo; modalidades e dezenas validadas no servidor | TEC-002; participations/apportionments, inclusive 999999999999999999 centavos |
| Idempotência e duplicidade | Bloqueio do bolão, chave única por bolão, digest do segredo/corpo e reserva ativa por grupo/combinação; cancelamento libera apenas a reserva | TEC-003; participations com disputas de chave, corpo, segredo e combinação |
| Composição e apuração | Sob o bolão: revisão, estados, pré-condições, cópias, validade CURRENT única, ponteiros, revisão e histórico | TEC-004; conference/apportionments, falhas por trigger e novas regressões de visibilidade |
| Datas e limites | DATETIME(6) UTC; transporte normalizado em ISO e precisão de milissegundos do relógio JS. Envios fecham em agora >= prazo; pagamento no limite não é atraso | TEC-008; limites antes/no/depois e novas regressões durante bloqueio |
| Contratos e erros | 31 operações, 47 schemas, códigos estáveis, fields quando aplicável, requestId e cabeçalho correlacionados | TEC-009; gate OpenAPI de trocas reais e controles negativos |

A ordem é subject quando necessário, conta, link/sessão e bolão; filhos são escritos sob o bolão. Envios públicos começam pelo bolão e não passam depois à conta do organizador. O READ COMMITTED explícito corrige a visibilidade depois desses locks, sem remover nenhum deles. O isolamento por linha também não dispensa unicidades/FKs.

Falhas desfazem dados, reservas, snapshots, revisão e histórico juntos. O único conflito retornado em vez de lançado é a materialização explícita de encerramento: pode confirmar o evento de sistema e recusar a ação original para nova revisão. SMTP e PNG ocorrem fora da transação; sua falha não duplica o negócio. Uma falha de banco/deadlock causa rollback e erro sanitizado; não há repetição automática de efeitos externos.

## Migrações e limites

As duas migrações continuam intactas: sete tabelas de acesso e 16 de domínio. O schema testa integridade, reversão e ciclo aplicar/repetir/reverter/reaplicar com dbmate 2.37.0 e MariaDB 11.4.14. Constraints e aplicação têm responsabilidades distintas; a imutabilidade dos snapshots é garantida pelas operações expostas e seus testes, não por revogar todo UPDATE da conta de aplicação.

DDL com commit implícito, backup pré-migração, serialização de publicação, compatibilidade de retorno e restauração medida continuam no TB-EN-006. Não há evolução de schema nesta correção. Se o ambiente ativar binlog, deverá usar ROW/MIXED, compatíveis com READ COMMITTED, e validar essa configuração antes da liberação.

## Evidência do backend

| Verificação | Resultado |
| --- | --- |
| PR / destino | [Backend #14](https://github.com/AuronForge/turma-bolao-backend/pull/14), feature/TB-EN-001-revisao-modelo-consistencia para develop |
| Head revisado | aea0e040e58b7c951fa34dbf2209055c27993f20 |
| [CI API 52634555480](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52634555480) | verify, schema / schema e image aprovados |
| Combinação sintética do PR | ce1274cdfb7dade5508a5fbc2f3f859867129ecf, pais d51e915148100c9e4b45efa38a49d370d9969045 e o head revisado |
| Testes | 344 aprovados em 11 arquivos, incluindo sete regressões novas; sem skipped |
| Cobertura V8 | Statements 98,69%. Branches 96,61%. Functions 97,89%. Lines 99,83%. Mínimo de 85% por métrica preservado |
| OpenAPI | 2.130 trocas conformes. 31 operações com sucesso e erro, 47 schemas, zero falhas de contrato |
| Schema | 18 cenários SQL e ciclo dbmate aplicar/repetir/reverter/reaplicar aprovados |
| Artefatos conferidos | backend-coverage 18190884908 e backend-image 18192631745 |
| Imagem | ghcr.io/auronforge/turma-bolao-backend@sha256:2924d0917f9872c6d5373e264692c9b0bce66f2c02ca8d5745625f6956f7f0d1 |

Os artefatos foram baixados. O relatório confere run ID, combinação sintética/pais, sucesso e erro por operação, hashes dos contratos e ausência de falhas. Todos os blobs publicados do backend coincidem com os arquivos revisados. Lint, tipos, build e os 69 testes locais que não precisam do banco também passaram.

## Qualificação integrada

O [E2E #14](https://github.com/AuronForge/turma-bolao-e2e/pull/14) fixa essa imagem, preservando frontend sha256:5e07180b644aca793dc6ad00e6a57b5e8ceb0849e642fbe83897c5f8747a6bee e infraestrutura sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835. O índice de evidências acrescenta o teste de consistência pelo head acima e blob 1ca4daf182abcd12be4128c4baa3c38a9a3b4019, com destinos em E2E-002/004/005 e TEC-004/008. O mapeamento dos 78 itens continua com apenas TEC-010 parcial.

A qualificação de navegador precisa estar aprovada no mesmo head/combinação antes de liberar o pacote para revisão. Nenhum resultado de homologação real ou produção é atribuído a esse CI isolado.

## Situação e contabilização

Este pacote encaminha a conclusão técnica do TB-EN-001 para revisão e integração. TB-EN-003/004/005 permanecem em andamento, TB-EN-006 a fazer. A qualificação isolada não certifica homologação remota, SMTP real, proteções de branches, promoção, backups ou recuperação.

A planilha mantém 73/112 SP (65,2%). Os oito pontos do TB-EN-001 só serão creditados depois de confirmar o merge commit dos PRs necessários e o registro de fechamento. Estimativas Fibonacci e agrupamentos de épicos seguem propostos.

Referências: [protocolo do backend](https://github.com/AuronForge/turma-bolao-backend/blob/aea0e040e58b7c951fa34dbf2209055c27993f20/docs/consistency.md), [critérios do habilitador](../backlog-mvp.md#tb-en-001--definir-contratos-modelo-de-dados-e-consistência), [cenários técnicos](../cenarios-e2e-mvp.md#verificações-técnicas-propostas) e [MariaDB — SET TRANSACTION](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/set-commands/set-transaction).
