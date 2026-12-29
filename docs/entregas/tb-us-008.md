# TB-US-008 — Conferência e composições versionadas

Situação em 28/12/2026: concluída e integrada por merge commit nos PRs para develop e na documentação para main. Não representa implantação de homologação/produção nem conclusão do MVP.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#10](https://github.com/AuronForge/turma-bolao-backend/pull/10) | Finalização/reabertura, snapshots imutáveis e consultas privadas de versões |
| Frontend | [#8](https://github.com/AuronForge/turma-bolao-frontend/pull/8) | Pendências, revisão explícita, consulta histórica e efeitos da reabertura |
| E2E | [#8](https://github.com/AuronForge/turma-bolao-e2e/pull/8) | Sete casos novos, duas capturas móveis e regressão dos 35 anteriores |

A [TB-US-007](tb-us-007.md) foi integrada por merge commit nos PRs frontend #7 (`f913f276303d3a7e614f239cec9ffa2f9a0f8c10`), E2E #7 (`a46a2a3cbc8022be18b825378a2f9cad21e34c0b`) e discovery #20 (`e8ae7dde75a884162f23d36a637143a528cd9e29`). Os merges contêm dois pais e os heads revisados. A planilha registrou essa conclusão antes desta história.

São quatro operações adicionais do contrato existente, totalizando 19 das 22 operações de domínio e 28 das 31 incluindo acesso. Não há nova migração, schema, dependência ou mudança de infraestrutura. As três operações de apuração permanecem na TB-US-009.

## Comportamentos e limites

- Estados de envios e conferência permanecem separados. Finalizar exige CLOSED, CHECKING e ausência de comprovantes PENDING. Recebimento aberto/rascunho retorna ENTRIES_NOT_CLOSED; pendências retornam PENDING_PARTICIPATIONS. O encerramento definitivo já integrado na TB-US-004 é reutilizado.
- Sob lock do agregado, cada finalização grava próxima versão, membros elegíveis por e-mail, comprovantes confirmados/cancelados e jogos originais nas tabelas de snapshot. Atualiza estado, contador, ponteiro, revisão e CONFERENCE_FINALIZED juntos. Cancelados explicam exclusão sem gerar elegibilidade/peso. weightInGames soma jogos confirmados, e a regra de rateio também é congelada.
- Composição vazia ou sem confirmados é permitida. A interface avisa que o cálculo financeiro posterior fica bloqueado. Esta história não cria apuração nem calcula parcelas/premiação.
- Consultas privadas leem exclusivamente os snapshots, sem reconstrução a partir da situação atual. Lista versões decrescentes, padrão 20/máximo 100, cursor vinculado ao proprietário/bolão. Versão inexistente retorna 404. Cabeçalhos X-Pool-Revision acompanham dados da mesma transação.
- Reabrir exige FINALIZED e revisão atual. Grava CONFERENCE_REOPENED, invalida somente a apuração CURRENT preservando dados/parcelas, limpa referências vigentes e mantém CLOSED e contador. Nova finalização incrementa a versão. Nenhuma versão anterior é apagada ou sobrescrita.
- Participação, pagamento, cancelamento e finalização usam o mesmo lock/revisão. A primeira gravação válida prevalece, e a outra exige recarga/revisão. Ao materializar fechamento automático, somente o evento SYSTEM é confirmado; a ação pedida é recusada com STALE_VERSION para revisão. O relógio/sessão é revalidado após espera por lock.
- Falha no snapshot, histórico, revisão ou invalidação desfaz toda a operação pedida. Reabertura não deixa apuração inválida com ponteiro vigente, nem evento de correção que não ocorreu.
- As quatro operações exigem autenticação/propriedade e preservam limites reais: 60/minuto/IP/rota, JSON até 64 KiB e paginação existente. Escritas exigem Origin/CSRF/revisão e aceitam corpo ausente ou objeto vazio. Nenhum dado público passa a expor a conferência privada.
- A tela privada liga pendências ao detalhe dos comprovantes. Cada página verifica até 100 comprovantes; páginas restantes precisam ser consultadas antes de revisar a finalização. O backend sempre verifica o conjunto completo atualizado na transação.
- Finalização e reabertura exigem declaração manual e segunda confirmação. Leituras combinadas/paginação exigem a mesma revisão. Conflito, resposta malformada ou falha incerta bloqueia escrita até recarga, limpa declarações e não repete ações. Respostas após sair são descartadas; não há polling nem armazenamento privado no navegador.
- O detalhe distingue versão vigente e histórica e apresenta participantes, comprovantes e jogos congelados, com exclusões. Histórico da configuração mostra versão, contagens e apuração invalidada. O resumo/PNG original de participação continua preservado.

## Evidências

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 263 testes: 33 unitários/HTTP/imagem e 230 integrações MariaDB, incluindo 30 novos; lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52414101480) |
| Cobertura da API | Instruções 98,73%; branches 96,79%; funções 98,09%; linhas 99,81% | Gate de 85% em cada métrica |
| Schema | 18 cenários SQL, duas migrações existentes e 23 tabelas | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52414101467) |
| Frontend | 153 testes, incluindo 21 novos; lint, tipos e build; instruções 99,30%, branches 96,96%, funções 99,63%, linhas 100% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52414886604) |
| Integração | 42 casos Chromium: nove core, quatro public, dez participation, sete payments, cinco cancellation, quatro conference e três versions | [MVP smoke](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52415250355) |

Os 30 testes MariaDB novos cobrem duas regras de rateio congeladas, agrupamento/pesos/exclusões, composição vazia, versões históricas, reabertura, invalidação, paginação/isolamento, autenticação, prazo exato/espera por lock, concorrência e rollback. Gatilhos sintéticos de falha nas quatro tabelas de composição, histórico, apuração e ponteiros verificam atomicidade sem expor endpoints de preparação na aplicação.

A apuração usada no teste de invalidação é uma fixture representativa com parcela preservada. Criação/consulta/cálculo de apuração real ainda não existem; deverão ser implementados e exercitados na TB-US-009. A verificação desta história comprova a transição e preservação no banco, sem declarar cálculo financeiro realizado.

A integração usa aplicações reais, gateway, MariaDB e Mailpit. Um caso confirma na própria tela o comprovante listado como pendente antes de finalizar. Outro reabre, cancela, finaliza a versão dois e compara a versão um original integralmente. Conflito é provocado por cancelamento real após revisar a finalização; perda de resposta é simulada no navegador depois do POST real 201, sem duplicação de versão.

A execução final passou sem retries: core nove casos em 13,0s, public quatro em 7,1s, participation dez em 23,2s, payments sete em 12,0s, cancellation cinco em 8,3s, conference quatro em 7,3s e versions três em 6,7s. Cada um dos sete jobs removeu seus cinco contêineres, três redes e dois volumes.

Artifacts por 30 dias, até 27/01/2027 à noite em America/Sao_Paulo: mvp-evidence-core `18098848682`, mvp-evidence-public `18101235471`, mvp-evidence-participation `18099976808`, mvp-evidence-payments `18098524178`, mvp-evidence-cancellation `18100647221`, mvp-evidence-conference `18100865437` e mvp-evidence-versions `18100501240`.

As capturas finalizacao-mobile.png e composicao-historica-mobile.png foram inspecionadas em 390 px: textos, identificadores e ações legíveis, sem rolagem horizontal. Trace de rede permanece desativado nos specs que usam credenciais sintéticas de recibo. Não há pagamento, devolução ou mensagem reais.

## Rastreabilidade dos cenários candidatos

| Referências | Evidência neste recorte e limites |
| --- | --- |
| E2E-031, E2E-032, E2E-046, E2E-047, E2E-051 | Regressão de encerramento/prorrogação, reavaliação do relógio após lock e CLOSED definitivo; finalização não reabre envios |
| E2E-034, E2E-035 | Envios abertos ou comprovantes pendentes bloqueiam a finalização; lista com links para resolver e transação revalida o estado |
| E2E-033 | Conferência/cancelamento continuam após encerramento; após finalizar, exigem reabertura real |
| E2E-036 | Estado de conferência e ponteiro vigente preparados para o pré-requisito da apuração. Bloqueio do registro de resultado/cálculo antes de finalizar será implementado e exercitado na TB-US-009 |
| E2E-037 | Reabertura e versão seguinte preservam snapshots anteriores; invalidação com parcela preservada em fixture MariaDB. Apuração real permanece na TB-US-009 |
| E2E-054 | Composição sem elegíveis permitida e aviso de bloqueio financeiro. Bloqueio do endpoint de cálculo será verificado na TB-US-009 |
| E2E-066 | Snapshot, histórico, revisão/ponteiros e invalidação atômicos, com falhas e rollback no MariaDB |

As referências contribuem para os 68 cenários candidatos, sem declarar execução integral de cada candidato ou dos habilitadores. A matriz funcional e os contratos permanecem inalterados.

## Combinação imutável

A combinação está em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/be853383d87b7661b925c721824d50adce7c2d04/.ci/images.json). Configuração e migrações são extraídas das mesmas imagens, sem rebuild entre teste e eventual promoção após gates operacionais.

| Componente | Referência testada | Código revisado |
| --- | --- | --- |
| Backend | ghcr.io/auronforge/turma-bolao-backend@sha256:5fcc57ab5c6aea405d21f5e9e242c6ace4e7d8a0da0e32428113ac002e8a8c36 | `619d1237a557cc734913192320b5be03242643f4` |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:8c065a8360eb6b918d3eef2f73d2b2d72bfbdee7fe4b0dd3508c3d10cd46e3ff | `edf37ac381be44e7dae20c1b5e714a650f43c9c9` |
| Infraestrutura reutilizada | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 | `31596caa5f6ef5c174a7884142b358e348555127` |

## Acompanhamento e continuidade

A mesma planilha registra a TB-US-008 como Em revisão, sem contabilizar seus oito pontos propostos antes dos merges. Permanecem sete histórias concluídas e 52 pontos entregues das histórias. Estimativas e agrupamento em épicos seguem como propostas para validação.

Após revisão e integração por merge commit, seguir para TB-US-009: registro de resultado, classificação da premiação e rateio sobre a composição vigente, com parcelas/resíduo e preservação das apurações anteriores. E-mail de produção, regressão completa e preparação operacional continuam no backlog. Nenhum ambiente foi implantado por esta entrega.

## Integração confirmada em 28/12/2026

Backend #10: `49c496a3d4380cd91d208b2f9d5f202794a7e4a2`; frontend #8: `a44ceae99e21e2e313d59830a1114a29e68f896a`; E2E #8: `f9a308716d3206a2dacf8fff44e3a73f30e2e108`; discovery #21: `93447209da2b9f1248f7683cd6fa740058f0422b`. Cada merge tem dois pais e contém o head revisado. A TB-US-008 foi registrada como concluída na planilha. A TB-US-009 acrescenta a apuração real e verifica sua invalidação por reabertura; as evidências anteriores com fixture permanecem históricas desta entrega.
