# Bolões, participações, conferência e rateio — contrato proposto

Data: 28/12/2026. Escopo: TB-EN-001 e TB-US-003 a TB-US-009 (J03 a J09).

Este documento referencia as [regras aprovadas nas jornadas](../jornadas-mvp.md) e os contratos incorporados no discovery. A [TB-US-003](../entregas/tb-us-003.md), integrada em develop, implementa cinco operações privadas de configuração/histórico. A [TB-US-004](../entregas/tb-us-004.md), integrada em develop, acrescenta abertura, encerramento e página pública. A [TB-US-005](../entregas/tb-us-005.md), integrada em develop, acrescenta participação/recuperação e PNG. A [TB-US-006](../entregas/tb-us-006.md) integrada em develop, acrescenta cinco operações de conferência privada; cancelamento é antecipado como pré-requisito da recusa de atraso. A [TB-US-007](../entregas/tb-us-007.md), integrada em develop, implementa a interface geral de cancelamento. A [TB-US-008](../entregas/tb-us-008.md) acrescenta quatro operações de conferência/composição nos PRs para revisão. São 19 das 22 operações de domínio implementadas, sem mudar o contrato existente. As demais operações seguem nas histórias correspondentes; o catálogo completo não representa implementação de todo o domínio.

Arquivos relacionados: [OpenAPI do domínio](openapi-dominio.json), [contrato de acesso](acesso-organizador.md), [modelo de dados](../modelo-dados-dominio.md) e [backlog](../backlog-mvp.md). O domínio contém 22 operações em 19 caminhos; com as nove operações de acesso, os dois recortes totalizam 31 operações propostas.

## Catálogo

Prefixo de todos os caminhos: `/api/v1`, mesma origem do frontend através do gateway.

| Método | Caminho | Entrega | Acesso |
| --- | --- | --- | --- |
| GET | /pools | Listar somente bolões do organizador | Organizador autenticado |
| POST | /pools | Criar rascunho de bolão | Organizador autenticado |
| GET | /pools/{poolId} | Consultar configuração e revisão do bolão | Organizador autenticado |
| PATCH | /pools/{poolId} | Alterar somente configurações permitidas | Organizador autenticado |
| POST | /pools/{poolId}/opening | Abrir bolão e fixar condições | Organizador autenticado |
| POST | /pools/{poolId}/submission-closure | Encerrar definitivamente os envios | Organizador autenticado |
| GET | /public/pools/{publicCode} | Consultar apenas condições públicas | Pública |
| POST | /public/pools/{publicCode}/participations | Registrar envio ou recuperar o mesmo comprovante | Pública |
| POST | /public/pools/{publicCode}/receipts/{receiptId}/image | Gerar/regenerar PNG do comprovante gravado | Pública |
| GET | /pools/{poolId}/participations | Listar comprovantes do próprio bolão | Organizador autenticado |
| GET | /pools/{poolId}/participations/{receiptId} | Consultar situação privada do comprovante | Organizador autenticado |
| POST | /pools/{poolId}/participations/{receiptId}/contact-review | Registrar conferência manual da divergência | Organizador autenticado |
| POST | /pools/{poolId}/participations/{receiptId}/payment-confirmation | Confirmar recebimento integral manual | Organizador autenticado |
| POST | /pools/{poolId}/participations/{receiptId}/cancellation | Cancelar comprovante com motivo | Organizador autenticado |
| POST | /pools/{poolId}/conference/finalizations | Finalizar composição consistente e versionada | Organizador autenticado |
| POST | /pools/{poolId}/conference/reopening | Reabrir conferência e invalidar apuração | Organizador autenticado |
| GET | /pools/{poolId}/compositions | Listar versões finalizadas | Organizador autenticado |
| GET | /pools/{poolId}/compositions/{version} | Consultar snapshot da composição | Organizador autenticado |
| POST | /pools/{poolId}/apportionments | Apurar resultado manual e novo rateio | Organizador autenticado |
| GET | /pools/{poolId}/apportionments | Listar apurações históricas | Organizador autenticado |
| GET | /pools/{poolId}/apportionments/{apportionmentId} | Consultar cálculo e referências originais | Organizador autenticado |
| GET | /pools/{poolId}/history | Consultar histórico privado | Organizador autenticado |

O participante não recebe listagem de comprovantes, busca por e-mail, situação financeira atual ou portal. A recuperação pública limita-se ao envio original que ele acabou de realizar, mediante segredo específico.

## Configuração e abertura

Criar bolão inicia rascunho, que pode conter configuração incompleta. O proprietário é obtido da sessão; o cliente não fornece proprietário nem estado. A abertura exige a configuração obrigatória de J03 e a sequência `envios <= pagamento < sorteio`.

O código público identifica somente a página publicada. Rascunho desconhecido e rascunho não publicado retornam 404 publicamente. Após abertura, a página apresenta modalidades/concurso, valores, regra de rateio, prazos, Pix/favorecido, contato e informações complementares.

Campos fixos após abrir: modalidade, concurso, apelido, preço, regra de rateio, limite por envio, chave Pix, favorecido e prazo de pagamento. A proposta de PATCH recusa a tentativa de alterar qualquer um deles, em vez de ignorá-la.

Descrição e instruções admitem alteração com histórico. Sorteio, WhatsApp e prorrogação de envios têm histórico e aviso público. A prorrogação exige recebimento aberto e prazo vigente ainda não atingido, e mantém o pagamento fixo. Correção de sorteio preserva os demais prazos e não reabre envios.

Todos os prazos são instantes RFC 3339 com offset no transporte, convertidos para UTC. Na criação de participação, aceitar somente `agora < prazo de envios`. No instante exato do prazo, os envios já estão encerrados. Conferência de pagamento considera pontual `paidAt <= prazo de pagamento`; depois disso requer decisão explícita de aceitação.

A API nunca contorna um prazo vencido pela ausência de um job. Mesmo que o estado persistido ainda indique aberto, a verificação do relógio impede novo envio/prorrogação. A materialização do encerramento automático registra um evento de sistema uma única vez, com horário efetivo do prazo e horário da gravação.

Abrir uma configuração cujo prazo já foi atingido não concede novo período de recebimento: seu estado efetivo é encerrado. Esta proposta não acrescenta um prazo mínimo de antecedência à regra aprovada.

## Versão e autorização

A revisão do agregado é um inteiro crescente e não se confunde com a versão da composição. Uma nova participação, alteração de configuração, conferência, cancelamento, finalização ou apuração incrementa a revisão e registra histórico na mesma transação.

- GET/PATCH do bolão retorna ETag forte da representação do próprio recurso e a revisão.
- PATCH do mesmo bolão exige o If-Match exato dessa ETag: ausência retorna 428; divergência, 412 STALE_VERSION.
- As ações sobre comprovantes, abertura, encerramento, conferência e apuração usam X-Pool-Revision com a revisão observada. Ausência/formato inválido retorna 422; divergência retorna 409 STALE_VERSION.
- As respostas de gestão informam X-Pool-Revision quando se referem a um único agregado. Listagem de todos os bolões não possui uma revisão global.
- A interface deve recarregar e pedir revisão da pessoa após conflito. Não repetir automaticamente a ação com a nova revisão.
- Recurso inexistente e recurso de outro proprietário retornam o mesmo 404. Todos os IDs subordinados são verificados dentro do bolão autorizado.

Nas operações autenticadas de alteração, exigir Origin e X-CSRF-Token segundo o contrato de acesso. O backend revalida sessão e propriedade na transação antes de efetivar a alteração.

A materialização de um encerramento por relógio pode ocorrer antes da avaliação de uma ação; nesse caso, retornar a revisão atual para a gestão recarregar. Seu histórico de sistema é independente do sucesso da ação recusada.

### Recorte implementado na TB-US-003

Listagem/criação, detalhe/PATCH e histórico privado estão implementados. Configuração aceita 64 KiB de JSON e o domínio tem limite técnico adicional de 60 requisições/minuto/IP/rota em memória; acesso continua em 16 KiB e com seus limites próprios. Paginação padrão de 20 e máximo de 100, com cursor vinculado ao proprietário/recurso.

PATCH vazio é recusado. Alteração sem diferença após normalização preserva revisão/histórico. A interface envia somente campos alterados, preserva edições em conflito e requer recarregamento/revisão; condições que ficaram bloqueadas após abertura são recarregadas do servidor.

As validações de datas também são aplicadas quando pares de prazos estão presentes em rascunho incompleto. Não é adicionada antecedência mínima. O recorte original validou restrições OPEN/CLOSED por fixtures MariaDB. A TB-US-004 passa a percorrer abertura, fechamento e consulta pública na aplicação real.

### Recorte implementado na TB-US-004

O link de compartilhamento é `/bolao/{publicCode}` na origem do frontend. O código UUID é estável e não concede acesso privado. A gestão oferece cópia com seleção manual de fallback e abertura da página em outra aba.

Abertura exige a configuração completa e revisão positiva/segura no X-Pool-Revision. DRAFT é o único estado de origem; nova abertura em OPEN/CLOSED retorna 409 POOL_NOT_DRAFT. A revisão divergente retorna 409 STALE_VERSION. A interface exige confirmação, desabilita ação com edição não salva e pede recarga/revisão/nova confirmação em conflito.

O relógio e a sessão são revalidados depois da espera pelo lock. Abertura vencida registra POOL_OPENED e SUBMISSIONS_EXPIRED na mesma transação, com resultado CLOSED. O fechamento automático registra apenas uma vez actorType SYSTEM, occurredAt/effectiveAt no prazo e recordedAt na gravação. É materializado por consulta pública, detalhe/lista/histórico privado e antes de alteração/ação. Uma recusa por materialização informa X-Pool-Revision atualizado, preserva somente o fechamento de sistema e não aplica a ação solicitada (PATCH 412, ações 409).

Encerramento manual usa SUBMISSIONS_CLOSED e exige OPEN. Repetição/rascunho retorna 409 POOL_NOT_OPEN. Esse pré-requisito da TB-US-008 é antecipado; não inclui finalização/reabertura de conferência. CLOSED é permanente.

A consulta pública retorna somente PublicPool e usa no-store. UUID inválido retorna 422; código inexistente/rascunho, o mesmo 404. Limite técnico 60/minuto/IP/rota, sem consulta/atividade de sessão. Condições incluem preço exato, rateio, prazos no fuso do navegador, Pix/favorecido e contato atual. Avisos públicos não incluem histórico/observações privados. O frontend também deixa de apresentar envios abertos no prazo local; a API permanece autoritativa. Atualizar condições consulta o estado e o WhatsApp atuais. Participação e PNG são implementados na TB-US-005 conforme o recorte abaixo.

## Participação, idempotência e comprovante

A pessoa informa nome, WhatsApp com DDD, e-mail e jogos. O backend carrega as condições fixadas no bolão, valida a modalidade, quantidade/faixa de dezenas, combinações distintas e limite por envio de 1 a 10. Não recebe nem confia em preço, total ou situação vindos do cliente.

Antes da primeira tentativa, o navegador gera:

1. Idempotency-Key UUID v4 para o envio lógico.
2. X-Receipt-Secret com 32 bytes aleatórios codificados em 43 caracteres base64url, por API criptográfica estabelecida.

Manter chave, segredo e corpo do envio apenas no armazenamento da sessão da aba enquanto houver necessidade de recuperação; não usar URL, PNG ou armazenamento compartilhado entre pessoas. O segredo é credencial somente daquele comprovante; o servidor guarda seu digest. Reabrir a página sem esses dados não autoriza pesquisar comprovantes por nome/e-mail.

### Ordem da operação

1. Localizar a chave no escopo do bolão e verificar o segredo antes de revelar qualquer dado.
2. Se o envio já existe e o corpo é o mesmo, devolver o resumo original com 200, sem criar participação, inclusive após vencimento, cancelamento ou finalização.
3. Se a chave pertence ao mesmo segredo e o corpo mudou, devolver 409 IDEMPOTENCY_CONFLICT.
4. Segredo incorreto, chave de terceiro ou tentativa de imagem sem autorização retornam resposta genérica sem dados. Não revelar a existência por erro de corpo.
5. Para chave nova, bloquear o agregado e repetir a busca da chave; depois validar estado, prazo, dados, combinações e valor.
6. Gravar chave/segredo em digest, participação, jogos, reservas das combinações e histórico juntos; devolver 201 com resumo original. Nenhum registro parcial de envio é confirmado.

O servidor usa uma representação canônica versionada do corpo para comparar repetições: chaves JSON ordenadas; conteúdo dos campos e ordem dos arrays preservados. Assim, a comparação da requisição não substitui a normalização de e-mail nem a forma canônica das combinações.

Envios diferentes usam chaves diferentes. Mesmo com chave nova, a regra de combinação repetida permanece: mesmo e-mail normalizado e bolão não podem manter combinação em comprovante pendente/confirmado, independentemente da ordem das dezenas. Cancelamento libera a reserva; e-mails distintos e bolões distintos continuam independentes.

### Resumo e PNG

A criação retorna primeiro um resumo persistido, com identificador e situação original Aguardando confirmação de pagamento. A chamada separada de imagem gera o PNG do mesmo resumo; falha de renderização não desfaz nem repete o envio.

A nova tentativa de imagem exige somente código do bolão, ID do comprovante e o segredo daquele envio. Não registra novos jogos, não recalcula seu preço com dados atuais e não atualiza a situação de pagamento. A imagem e a recuperação mantêm os dados originais do comprovante.

O snapshot do comprovante registra as condições na emissão, enquanto o botão público de contato consulta o WhatsApp atual da página. Não usar a imagem antiga como fonte do contato público atualizado. A geração é implementada no servidor na TB-US-005, preservando esse contrato.

Resposta da imagem: PNG, Cache-Control no-store; falha retorna 503 IMAGE_GENERATION_FAILED com requestId, mantendo o resumo e o ID já conhecidos. Testar geração/legibilidade com um e dez jogos nas três modalidades.

### Recorte implementado na TB-US-005

As duas operações públicas de registro/recuperação e PNG estão implementadas, sem nova migração. POSTs exigem Origin exata, JSON até 64 KiB e limite técnico de 30/minuto/IP/rota; os GETs/rotas privadas de configuração permanecem com seus limites anteriores.

A criação bloqueia o agregado, resolve replay autenticado antes de validar corpo/tempo/duplicidade e usa o relógio depois da espera. A normalização preserva pontos/sufixos + e os contatos originais. Jogos, reservas, participante, recibo, digests, revisão e histórico PARTICIPATION_SUBMITTED são atômicos. Total é calculado em BigInt e recusado quando excede o teto técnico de 18 dígitos, sem ajuste automático do preço.

A imagem usa sharp 0.35.6, fontes DejaVu/fontconfig no contêiner e texto Pango escapado. Largura 1080 px, quebra de texto sem inserção de hífens em e-mails/identificadores, fonte base 30 e horários explicitamente America/Sao_Paulo. Geração com um/dez jogos por modalidade e instruções longas foi validada; falha preserva o recibo e retorna IMAGE_GENERATION_FAILED. Não revela situação financeira atual.

A interface seleciona/revisa os jogos, gera UUID v4 e segredo de 32 bytes com Web Crypto e salva chave/segredo/corpo em sessionStorage antes do POST. Sem armazenamento disponível, não envia. Resposta perdida ou inesperada mantém os mesmos dados para recuperação explícita, inclusive após recarregar ou fechar envios. Respostas definitivas de validação/duplicidade permitem correção explícita; não há retry com nova chave em falha incerta.

PNG e resumo usam o snapshot original; após gerar a imagem, a página atualiza as condições para o link do WhatsApp usar o contato público atual. O encaminhamento é manual. Outra aba sem as credenciais não tem portal por e-mail. Fazer outro envio remove a recuperação anterior após orientar a guardar imagem/ID. Trace de rede é desativado nos testes de recibo, preservando capturas/PNGs sintéticos e relatório por 30 dias.

Divergências são aceitas e persistidas como sinalização. Conferência e API de cancelamento são implementadas na TB-US-006 abaixo; interface geral de cancelamentos é implementada na TB-US-007. Composição é implementada na TB-US-008; apuração/rateio estão implementados na TB-US-009. O registro da TB-US-005 preserva as evidências de compatibilidade por fixtures desse recorte anterior.

### Recorte implementado na TB-US-006

As duas consultas privadas, revisão de contato, confirmação integral e cancelamento estão implementados sem nova migração. A API de cancelamento prevista na TB-US-007 é antecipada para permitir a recusa de atraso e a disputa real entre confirmar/cancelar; a interface geral de cancelamentos continua nessa história. Mantêm-se JSON de 64 KiB, limite técnico de 60/minuto/IP/rota, sessão, Origin e CSRF nas escritas.

A listagem pagina por issued_at/id (20 padrão, 100 máximo) com cursor vinculado ao proprietário/bolão. Consulta, versão e dados são lidos na mesma transação; X-Pool-Revision acompanha lista, detalhe e ações, com poolRevision no corpo paginado. A interface exige a mesma revisão ao combinar comprovante/lista e configuração, antes de habilitar uma ação. 404 não revela comprovantes de outro bolão/organizador.

Escritas revalidam sessão, propriedade e revisão sob lock do agregado, persistindo dados, revisão e histórico juntos. Fechamento automático por prazo é materializado e pode devolver STALE_POOL_REVISION, preservando somente o encerramento do sistema e exigindo revisão. Envios CLOSED permitem conferência; conferência FINALIZED bloqueia as três alterações. A primeira confirmação/cancelamento concorrente prevalece, sem sobrescrita da segunda. Falha em dados/histórico/revisão reverte tudo, inclusive reservas.

Revisão de divergência exige comprovante pendente/divergente e observação de até 2.000 caracteres; grava responsável/horário e CONTACT_REVIEWED. Revisões sucessivas são ordenadas pela revisão do histórico, inclusive com timestamps iguais. Não altera contato original nem confirma automaticamente. Confirmação exige fullAmountReceived=true, paidAt explícito e revisão de contato quando necessária; paidAt igual ao prazo é pontual, posterior exige acceptLatePayment=true. PAYMENT_CONFIRMED mantém valor exato e decisão no histórico; o resumo/PNG público permanece original.

Cancelamento exige motivo de até 2.000 caracteres e comprovante pendente/confirmado; registra PARTICIPATION_CANCELLED e libera somente suas reservas. Recusa explícita de atraso usa latePaymentRejected=true. Não executa estorno/devolução nem altera prazos. A interface desta entrega oferece recusa apenas no comprovante pendente; cancelamento geral fica na TB-US-007.

Na interface privada, observação e declarações são manuais, confirmação/recusa têm revisão antes do POST e capturam a revisão observada. Conflito ou resultado incerto bloqueia nova escrita até recarregar; a recarga preserva textos e limpa declarações para nova conferência, sem repetição automática. Não há conciliação bancária, polling ou armazenamento desses dados privados no navegador. A sessão existente continua limitada a uma hora.

### Recorte implementado na TB-US-007

O detalhe privado agora permite cancelamento geral de PENDING e CONFIRMED em conferência CHECKING, inclusive após CLOSED. Motivo de até 2.000 caracteres e declaração manual são obrigatórios na interface, seguidos de revisão de identificador, participante, situação e motivo. Voltar à revisão não grava. O POST captura a revisão observada e envia somente reason; a recusa específica de atraso mantém latePaymentRejected=true em seu próprio fluxo.

Conflito ou resposta incerta conserva o motivo e bloqueia nova escrita até recarregar, desmarcar a declaração e revisar novamente. Nenhuma ação é repetida automaticamente. Comprovantes cancelados e conferência FINALIZED não oferecem cancelamento; a API mantém os bloqueios autoritativos existentes. A troca de comprovante descarta o formulário anterior.

Reutiliza a API integrada na TB-US-006, sem nova operação, schema, migração ou imagem de backend/infraestrutura. O servidor preserva resumo/PNG original e demais comprovantes, grava histórico e libera somente as reservas canceladas. A interface orienta novo envio para correção apenas enquanto aberto e devolução manual. A composição e os cálculos efetivos de elegibilidade/rateio estão implementados e validados nas TB-US-008/TB-US-009, desconsiderando CANCELLED.

## Conferência e cancelamento

A gestão consulta comprovantes próprios e sua situação atual. A conferência de divergência exige observação, responsável e horário; não reescreve o envio nem confirma pagamento automaticamente.

Proposta de detecção: o primeiro envio do e-mail normalizado no bolão fixa a referência de contato. Um novo envio com nome após trim ou dígitos de WhatsApp diferentes é sinalizado; dados originais e referência são preservados mesmo após cancelamento. Essa estratégia é proposta técnica, sem equivalência aproximada de nomes nem alteração do agrupamento aprovado.

Confirmar requer estado pendente, conferência registrada quando divergente e declaração `fullAmountReceived=true` após checagem no banco. O endpoint não registra pagamentos parciais. paidAt é informado manualmente pelo organizador; se ultrapassa o prazo, exigir `acceptLatePayment=true` e registrar a aceitação, sem alterar prazos.

Recusar pagamento atrasado segue cancelamento com motivo e marcação da decisão. A devolução permanece manual. Cancelar pendente/confirmado libera suas combinações, preserva jogos e histórico e não muda os demais comprovantes.

Confirmar/cancelar durante conferência finalizada é recusado até reabertura explícita. Duas ações concorrentes na mesma revisão aceitam somente a primeira válida; a segunda pede recarregar/revisar, sem sobrescrever a anterior.

## Encerramento, composição e reabertura

O estado de envios (DRAFT/OPEN/CLOSED) e o estado da conferência (CHECKING/FINALIZED) são separados.

- Fechar envios é definitivo e permite continuar conferindo/cancelando.
- Finalizar exige envios encerrados, estado de conferência em aberto e todos os comprovantes confirmados/cancelados.
- Se o recebimento ainda está aberto, retornar 409 ENTRIES_NOT_CLOSED. Se há pendências, retornar 409 PENDING_PARTICIPATIONS; a gestão utiliza a listagem privada para apresentar os comprovantes a resolver.
- Sob lock do agregado, revalidar o estado e gerar a próxima versão da composição em uma transação com histórico.
- Congelar participantes elegíveis, comprovantes/jogos e situação usada para incluir/excluir cada registro; cancelados explicam exclusão e não entram nos pesos.
- Finalização sem confirmados é permitida; o cálculo financeiro posterior fica bloqueado.
- Reabertura exige estado finalizado, registra histórico, limpa referências vigentes e invalida a apuração atual sem apagar versões.
- Nova finalização gera nova versão. Nenhuma dessas ações reabre envios.

Os endpoints de composições são privados e permitem explicar os dados usados nas apurações, não apenas apontar para situações mutáveis de comprovantes atuais.

### Recorte implementado na TB-US-008

Finalização/reabertura e duas consultas privadas de composição seguem os contratos existentes, sem nova migração, schema ou dependência. As ações aceitam corpo ausente/objeto vazio, exigem sessão, propriedade, Origin, CSRF e X-Pool-Revision. Mantêm JSON até 64 KiB e limite técnico de 60/minuto/IP/rota. Todas as respostas trazem revisão do mesmo snapshot transacional dos dados.

Finalizar exige CLOSED/CHECKING e ausência de PENDING. ENTRIES_NOT_CLOSED orienta encerrar os envios; PENDING_PARTICIPATIONS orienta resolver os comprovantes na lista privada. Sob lock, copia membros elegíveis, todos os comprovantes confirmados/cancelados e seus jogos originais nas tabelas de composição, grava CONFERENCE_FINALIZED e atualiza estado, contador, ponteiro e revisão juntos. Cancelados explicam exclusões, sem gerar membros/pesos. weightInGames soma jogos confirmados do e-mail, e a regra de rateio é congelada separadamente. Composição vazia/sem confirmados é permitida, sem produzir apuração.

As consultas leem exclusivamente as tabelas de snapshot. Lista por versão decrescente, padrão 20/máximo 100, com cursor vinculado ao proprietário/bolão. Consulta de versão inexistente retorna 404. Reabrir grava CONFERENCE_REOPENED, invalida somente a apuração CURRENT preservando seus valores/parcelas, limpa ponteiros vigentes e mantém CLOSED e contador. Na validação original da TB-US-008, a invalidação usou fixture MariaDB representativa. A TB-US-009 acrescenta criação/cálculo e valida a invalidação com apuração real.

Transações e revisão compartilham o lock de pagamentos/cancelamentos. O primeiro commit prevalece; a outra ação exige recarga/revisão. Prazo é reavaliado após espera: se a ação materializa encerramento automático, confirma somente o evento SYSTEM e devolve STALE_VERSION para revisão antes da ação. Falhas nas tabelas de snapshot, histórico, invalidação ou ponteiros desfazem toda a operação pedida.

Na interface, a lista de pendências liga os IDs ao detalhe privado. Havendo outras páginas de comprovantes (100 por consulta), o organizador precisa verificá-las antes de revisar a finalização. Leituras/paginação combinam somente revisões iguais. Finalização/reabertura exigem declaração e segunda confirmação; conflito ou resultado incerto limpa declarações e bloqueia escrita até recarga, sem repetir ações. Versões históricas são distinguidas da vigente e exibem participantes, comprovantes e jogos congelados, com exclusões. A sessão existente é preservada, sem polling ou armazenamento privado no navegador.

## Apuração e precisão financeira

Resultado e valor são informados pelo organizador. A API exige conferência finalizada e compositionVersion igual à composição vigente. Os números do resultado seguem quantidade, unicidade e faixa da modalidade; a modalidade informada deve coincidir com a do bolão.

Classificar somente jogos confirmados da composição:

| Modalidade | Quantidades de acertos premiadas |
| --- | --- |
| Mega-Sena | 4, 5, 6 |
| Lotofácil | 11, 12, 13, 14, 15 |
| Quina | 2, 3, 4, 5 |

Primeiro bloquear ausência de participantes elegíveis. Havendo elegíveis e nenhum jogo premiado, aceitar valor omitido ou zero, registrar NO_PRIZE e parcelas/resíduo zero. Valor positivo incompatível com Sem premiação é erro de validação, sem apuração parcial.

Havendo premiados, exigir valor positivo. Entradas monetárias são strings inteiras de centavos, sem separador nem zeros à esquerda, com até 18 dígitos na proposta de transporte. Verificar também o total calculado dos jogos contra esse teto antes de gravar; valores inválidos/negativos ou fora do transporte são recusados, sem truncamento. O teto é técnico e está em revisão.

Calcular com inteiros exatos:

- Igual por pessoa: cada e-mail confirmado possui peso 1.
- Proporcional: o peso é a quantidade de jogos confirmados daquele e-mail na composição.
- Parcela = divisão inteira para baixo de `totalCentavos × peso` pela soma dos pesos.
- Resíduo = total menos a soma das parcelas, apresentado separadamente para o organizador.
- Participação regular do organizador, se existir, entra uma vez pelo e-mail; o resíduo não gera participante/peso adicional.
- Todos os elegíveis compartilham conforme a regra do bolão, não apenas quem enviou jogos premiados.

Cada POST válido gera apuração com composição, resultado, valor, pesos, parcelas, classificações e resíduo originais. Outra correção de resultado/valor cria novo registro e marca o anterior como substituído. Reabertura invalida o vigente; os registros anteriores continuam consultáveis com suas referências originais. Pagamentos aos participantes e comunicação pelo WhatsApp permanecem manuais.

## Erros e limites técnicos propostos

O formato code/message/fields quando aplicável/requestId é o mesmo do acesso. Os dois arquivos mantêm o mesmo schema de erro e o catálogo foi estendido com códigos do domínio.

Conflitos de estado usam 409; erro de dados, quantidade/dezenas, valor ou prazo configurado usa 422; If-Match divergente no PATCH usa 412. A recusa deve desfazer alteração e histórico da ação, sem efeito parcial.

Proposta de limites: nome/apelido/favorecido até 120 caracteres; descrição e observação/motivo até 2000; instruções até 4000; Pix/e-mail até 254; WhatsApp de 8 a 32 no transporte, validado com DDD no backend; JSON de domínio até 64 KiB. Os limites de um a dez jogos são os já aprovados. Paginação privada: padrão 20, máximo 100 itens; cursores opacos e vinculados ao bolão/filtro/ordem.

Recursos de um agregado devem ser consultados no mesmo snapshot lógico de leitura; não misturar revisão de uma transação com itens de outra. Para paginação durante alterações, a ordem é estável por createdAt e ID e não representa uma composição finalizada.

## Rastreabilidade

| História | Cenários candidatos já existentes |
| --- | --- |
| TB-US-003 | E2E-006, E2E-008, E2E-020, E2E-064, E2E-066. |
| TB-US-004 | E2E-006, E2E-007, E2E-008, E2E-046, E2E-047, E2E-048, E2E-049, E2E-050, E2E-051, E2E-064, E2E-066. |
| TB-US-005 | E2E-009, E2E-010, E2E-011, E2E-012, E2E-013, E2E-014, E2E-015, E2E-016, E2E-017, E2E-018, E2E-019, E2E-020, E2E-021, E2E-022, E2E-023, E2E-024, E2E-025, E2E-031, E2E-043, E2E-049, E2E-063, E2E-067. |
| TB-US-006 | E2E-014, E2E-026, E2E-027, E2E-028, E2E-043, E2E-044, E2E-045, E2E-052, E2E-053, E2E-065, E2E-066. |
| TB-US-007 | E2E-017, E2E-024, E2E-029, E2E-030, E2E-033, E2E-045, E2E-065, E2E-066. |
| TB-US-008 | E2E-031, E2E-032, E2E-033, E2E-034, E2E-035, E2E-036, E2E-037, E2E-046, E2E-047, E2E-051, E2E-054, E2E-066. |
| TB-US-009 | E2E-030, E2E-036, E2E-037, E2E-038, E2E-039, E2E-040, E2E-041, E2E-042, E2E-043, E2E-054, E2E-055, E2E-056, E2E-057. |

Verificações relacionadas: TEC-001 a TEC-006, TEC-008 e TEC-009. Os 68 cenários e dez verificações existentes não são declarados executados por esta documentação.

## Recorte implementado na TB-US-009

As três operações privadas de apuração completam 22 operações de domínio e 31 incluindo acesso. Sem nova migração/tabela/dependência. POST exige sessão, propriedade, Origin exata, CSRF e revisão; mantém JSON até 64 KiB e 60/minuto/IP/rota. Conferência FINALIZED, composição vigente e modalidade coincidente são revalidadas sob o lock compartilhado do agregado. Sem elegíveis, bloquear. Classificações leem somente jogos incluídos do snapshot; membros/pesos e regra também são congelados.

Mega-Sena aceita seis dezenas distintas de 1–60, Lotofácil quinze de 1–25 e Quina cinco de 1–80. As faixas aprovadas produzem prizeTier; jogos confirmados abaixo da faixa têm null. Havendo premiados, exigir valor positivo. Sem premiados, zero/omissão produz NO_PRIZE e todas as parcelas/resíduo zero; valor positivo incompatível retorna 422 NO_PRIZE_VALUE_CONFLICT, incluído no catálogo de erros.

totalPrizeCents e saídas monetárias são strings inteiras canônicas de até 18 dígitos. BigInt calcula divisão inteira para baixo e resíduo. Participante/e-mail elegível pesa um na regra igual e seus jogos confirmados na proporcional. Todos compartilham, inclusive autores sem jogo premiado. Organizador participante integra uma única cota regular, com resíduo destacado separadamente. O algoritmo persistido é integer-floor-v1.

Cada gravação válida produz outro ID. A anterior CURRENT torna-se SUPERSEDED com referência ao sucessor e horário, preservando inputs/outputs. Apuração, parcelas, classificações, histórico APPORTIONMENT_CREATED, ponteiro e revisão são atômicos. Falha reverte inclusive a validade anterior. Reabertura usa a invalidação já existente e preserva os cálculos; nova finalização exige nova compositionVersion. Concorrência usa a primeira gravação válida, com STALE_VERSION para a outra.

GETs usam snapshots persistidos sem recalcular. Lista por created_at/id decrescentes, inclusive empates de horário, cursor vinculado ao proprietário/bolão, padrão 20/máximo 100. Consulta informa a validade atual, preservando composição, resultado, valores, pesos, parcelas e classificações originais. X-Pool-Revision corresponde à mesma transação dos dados. A vigente é identificada por validade/ponteiro; a ordem com timestamp igual não indica sucessão de correções.

Na tela, dezenas e reais com vírgula decimal são informados manualmente. Conversão e formatação usam inteiros exatos. Declaração manual e revisão precedem a confirmação, mostrando composição, resultado, valor, regra e apuração a substituir. Demonstrativo distingue vigente/substituída/invalidada e mostra parcelas, classificações e resíduo, com link para a composição original. Leituras/paginação exigem revisões iguais. Conflito ou resposta incerta bloqueia escritas até recarga, preserva campos e limpa declarações; não há repetição automática, polling ou armazenamento privado. Pagamento e comunicação permanecem manuais.

## Próximo trabalho técnico

Após revisão/integração da TB-US-009, verificar os critérios remanescentes dos seis habilitadores e a rastreabilidade da matriz de cenários. A implementação de todas as operações de referência não encerra automaticamente regressão global, revisão cruzada, e-mail de produção ou preparação operacional.

## Referências

- [Jornadas aprovadas](../jornadas-mvp.md): origem das regras e das faixas de premiação.
- [OpenAPI 3.1.2](https://spec.openapis.org/oas/v3.1.2.html): formato dos contratos.
- [RFC 9110, If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match): validação condicional no PATCH do próprio recurso.
