# TB-EN-005 — Perfis, rastreabilidade e qualificação E2E

Data: 29/12/2026. Pacote de preparação da validação, proposto no [E2E #10](https://github.com/AuronForge/turma-bolao-e2e/pull/10). O discovery #23 existente recebe este registro, sem abrir outro PR documental. Backend #12 e encerramento formal do TB-EN-002 continuam em revisão. Não há implantação nem certificação de homologação/produção nesta etapa.

## Entrega

- Inventário dos 68 cenários e dez verificações com destinos por camada, referências externas fixadas por commit/blob e âncoras atuais do E2E. Cinco coberturas parciais permanecem explícitas. O CI verifica a integridade do inventário; mapeamento não equivale a teste aprovado.
- Projetos desktop Chromium, Firefox e WebKit. Jornadas de participantes possuem ainda mobile-chromium (Pixel 7) e mobile-webkit (iPhone 13), com locale pt-BR e fuso America/Sao_Paulo. São emulações, sem declarar validação em aparelhos físicos.
- Até uma repetição diagnóstica e failOnFlakyTests=true. Uma falha seguida de sucesso na repetição continua reprovando a qualificação. forbidOnly impede incorporar seleção exclusiva de testes.
- Configurações distintas para integração isolada, homologação e smoke de produção. Helpers de e-mail validam origem/caminho/token e contextos adicionais usam o mesmo destino e credencial técnica autorizada.
- Recibo da execução limpa: exige todos os resultados da matriz esperada, mesma execução/commit de testes e mesmos digests de aplicações/infraestrutura, nenhum teste falho, ignorado, instável ou resultado ausente/duplicado. Os detalhes de cada teste também comprovam projeto correto e uma única tentativa aprovada.

## Perfis e execução

| Etapa | Configuração | Seleção | Quantidade |
| --- | --- | --- | --- |
| PR para develop | smoke.yml, escopo pr, pilhas isoladas | 52 casos Chromium e 14 jornadas de participantes em cada um dos quatro perfis adicionais | 108 execuções em 18 pilhas |
| PR de release para main ou execução manual full | Escopo full, pilhas isoladas | 52 casos em cada um dos três desktops e 14 em cada perfil móvel | 184 execuções em 34 pilhas |
| Homologação real | playwright.homologation.config.ts | Os mesmos cinco perfis, com destino, TLS e Access explícitos | 184 casos coletados; execução depende do ambiente |
| Produção | playwright.production.config.ts e diretório production separado | Apenas um teste, com GET /api/v1/health e GET do frontend estático | Preparado; não executado em produção |

A matriz e as contagens por suíte ficam em .ci/suites.json e scripts/matrix.py do E2E. Cada suíte usa uma pilha temporária própria e remove somente seus recursos ao final. O workflow isolado nunca aceita endereço remoto. Executar todos os perfis em CI não comprova que um servidor de homologação foi provisionado ou aprovado.

## Controles de destino

### Integração isolada

TB_E2E_TARGET=isolated é o padrão do smoke; BASE_URL aceita somente uma origem HTTPS em loopback, por padrão https://localhost:8443. Caminhos, credenciais na URL, query, fragmento e destino remoto são recusados. TLS autoassinado é permitido somente nesse modo. As aplicações e o banco recebem dados sintéticos.

### Homologação

Antes de usar a configuração de homologação, definir TB_E2E_TARGET=homologation, HOMOLOGATION_ORIGIN e a credencial técnica CF_ACCESS_CLIENT_ID/CF_ACCESS_CLIENT_SECRET em ambiente/segredos. A origem deve ser HTTPS remota e diferente de PRODUCTION_ORIGIN, quando configurada; BASE_URL divergente é recusada. TLS é validado.

O global setup faz somente GET /healthz, sem seguir redirecionamentos. Exige resposta 200 e X-TurmaBolao-Environment: homologation antes de liberar testes que escrevem. A ausência/divergência do marcador bloqueia a suíte. O gateway de homologação e o Access precisam ser configurados no TB-EN-006; esta entrega não altera Nginx nem publica um ambiente.

A autorização da origem e o marcador são controles adicionais de configuração, sem substituir isolamento de dados, credenciais ou as políticas Access. Trace é desativado na homologação para evitar capturar a credencial técnica. Contextos extras recebem a mesma origem e headers autorizados. Os tokens de ativação/recuperação são extraídos apenas de links da origem esperada; as URLs não ficam fixas em localhost.

Com as variáveis configuradas, usar `npm run test:homologation`. Para qualificar os perfis em uma pilha isolada, usar TB_E2E_TARGET=isolated com esse mesmo comando. Não apontar as suítes de cadastro, participação, conferência ou cancelamento para produção.

### Produção

O smoke de produção exige PRODUCTION_ORIGIN HTTPS remota, distinta de homologação, e CONFIRM_PRODUCTION_SMOKE=true. O comando é `npm run test:production`. Essa configuração coleta exclusivamente production/readonly.spec.ts e não importa as suítes que alteram dados.

O teste usa somente GET de prontidão da API e GET do HTML do frontend. Não visita bolão público: esse GET pode materializar encerramento por prazo e foi excluído do smoke não destrutivo. Não faz cadastro, login, participação, conciliação, cancelamento ou consulta a Mailpit. Não envia mensagens. Não foi executado contra um servidor real nesta entrega; apenas sua coleta e seus guardas foram verificados.

## Qualificação e evidências

O workflow MVP qualification recebe escopo pr ou full. Em PRs, develop seleciona pr e main seleciona full. A execução manual pressupõe que o workflow esteja disponível na branch padrão; não realiza deploy. Os jobs de validação e testes continuam em runners hospedados, sem usar runner de publicação.

O job qualification baixa apenas artefatos da própria execução e combina os resultados esperados. Para emitir qualification.json, exige:

1. Sucesso da matriz de suítes.
2. Todos os pares projeto/suíte do escopo, sem duplicatas.
3. Mesmo GITHUB_SHA, GITHUB_RUN_ID e conjunto de digests, com identificação canônica da combinação.
4. Mesmo número de casos declarado na suíte, sem falhas globais, skipped, flaky ou unexpected.
5. Cada caso no projeto esperado, status passed na primeira tentativa e sem repetição anterior.

Qualquer ausência, erro, instabilidade ou combinação diferente bloqueia o recibo. Uma repetição diagnóstica não torna a execução elegível; investigar e executar novamente a combinação completa. O recibo registra target=isolated e productionOrHomologationCertified=false. Ele não constitui aprovação de implantação nem substitui os gates de promoção do TB-EN-006.

Relatórios, screenshots sintéticos, contexto da suíte e recibo são retidos por 30 dias. As jornadas de recibo mantêm trace desativado. O contexto contém IDs, digests, projeto, suíte e datas, sem credenciais. A retenção do manifesto/histórico operacional durante a vida do projeto continua sendo responsabilidade do TB-EN-006.

## Rastreabilidade e limites

O índice .ci/traceability.json separa mapped de partial. O relatório legível está em docs/rastreabilidade.md do E2E. Os destinos externos foram conferidos no commit/blob registrado em .ci/evidence-sources.json. O CI valida esse índice congelado e as âncoras do próprio E2E; não lê repositórios privados externos com o token local nem reexecuta seus testes automaticamente.

| Item parcial | Pendência explícita |
| --- | --- |
| E2E-023 | Falta comparação automatizada do texto rasterizado do PNG com todos os dados persistidos. Geração, limites, resumo e capturas visuais possuem cobertura |
| E2E-043 | Orientações de WhatsApp são exercitadas no fluxo de participação; na apuração, a indicação manual consta da interface, sem um cenário específico de comunicação |
| E2E-068 | Preservação da conta, resposta genérica e reenvio têm destinos separados; falta cenário integrado de falha SMTP de ativação seguida de reenvio pela tela |
| TEC-009 | Rotas e respostas específicas testadas não certificam conformidade integral de todos os schemas OpenAPI |
| TEC-010 | Captura local/CI comprovada; ambiente real de homologação e controle de acesso dependem do provisionamento |

Os demais itens têm destino mapeado, sem uma declaração automática de aprovação individual. As 108/184 execuções de navegador e os 78 itens da matriz têm granularidades diferentes; não produzir uma porcentagem de cobertura dividindo esses números.

## Validação desta etapa

Head do E2E submetido à revisão: `882e760e1dcab05a40c728bb979f61e67e89519b`.

- Local: lint e tipos aprovados; 16 testes de política, incluindo execução real do runner que reprova flaky e aprova uma execução limpa; oito testes do recibo, com casos de ausência, duplicata, projeto/tentativa incorretos, mistura de commit/execução/imagens, erro e instabilidade.
- Inventário: 78 destinos válidos, cinco parciais explícitos. Configuração completa coleta 184 testes; produção coleta somente um teste sem contatar servidor com --list.
- [CI do PR](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52526143778): aprovado, escopo pr: 108 casos em 18 pilhas, zero flaky e zero skipped; os 21 jobs e as 18 limpezas passaram.
- Combinação de imagens preservada de .ci/images.json; nenhuma aplicação foi reconstruída por este pacote.

Recibo final verificado no artefato qualification-receipt: testCommit `e3c6cffdc5393dd14ab23e2a83b400612291fc56` (ref de merge validada pelo CI), runId `52526143778`, identificação da combinação `53d9e017ebfcdcd4b6266b02cfb411ec2b8a4284101d8279e9ee008615eda063`. O head revisado do PR é o indicado acima; a ref de merge do CI é distinta do futuro merge definitivo. Os três digests permaneceram os mesmos. A captura do perfil mobile-webkit foi inspecionada e os testes de layout passaram.

A matriz full de 184 casos foi coletada/configurada e seus controles possuem testes; não foi executada integralmente nesta rodada. O recibo emitido é explicitamente de escopo pr e ambiente isolado.

## Acompanhamento

TB-EN-005 permanece em andamento: este pacote prepara perfis, rastreabilidade e gates, com lacunas ainda abertas e homologação real não executada. TB-EN-002 continua em revisão no discovery #23. O total entregue permanece 68/112 SP (60,7%); não há crédito parcial nem aprovação automática de pontos propostos.

Referências primárias: [configuração e failOnFlakyTests](https://playwright.dev/docs/api/class-testconfig), [projetos](https://playwright.dev/docs/test-projects), [emulação](https://playwright.dev/docs/emulation) e [repetições](https://playwright.dev/docs/test-retries).
