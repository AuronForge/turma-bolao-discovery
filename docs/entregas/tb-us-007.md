# TB-US-007 — Cancelamento geral de comprovantes

Situação em 28/12/2026: integrado por merge commit em develop, com documentação em main pelo discovery #20. Não representa implantação de homologação/produção nem conclusão do MVP.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Frontend | [#7](https://github.com/AuronForge/turma-bolao-frontend/pull/7) | Cancelamento geral de pendentes/confirmados com motivo, declaração e revisão explícita |
| E2E | [#7](https://github.com/AuronForge/turma-bolao-e2e/pull/7) | Cinco casos novos, captura móvel e repetição dos 30 casos anteriores |

A [TB-US-006](tb-us-006.md) foi integrada por merge commit nos quatro repositórios. O backend #9 (`4487ed47c7ae970950eac177600f395f5f232917`), frontend #6 (`1744ad27828b3d12c19a9e7b1964a207ddc5e08d`), E2E #6 (`4b888e3cfc786c2df2cc9caf8f062be830450e87`) e discovery #19 (`6e1d1942b7e24816a76aecbd4cf38eecfa192d99`) contêm os heads revisados e dois pais. A planilha de acompanhamento já registrou sua conclusão.

A API de cancelamento foi antecipada na TB-US-006 e é reutilizada. Não há novo PR de backend/infraestrutura, operação OpenAPI, schema, dependência ou migração. Permanecem 15 das 22 operações de domínio implementadas, além das nove de acesso.

Merges da TB-US-007 confirmados: frontend #7 (`f913f276303d3a7e614f239cec9ffa2f9a0f8c10`), E2E #7 (`a46a2a3cbc8022be18b825378a2f9cad21e34c0b`) e discovery #20 (`e8ae7dde75a884162f23d36a637143a528cd9e29`), todos com dois pais e o head revisado. A planilha já registrou a conclusão. Evidências abaixo descrevem esse recorte histórico; a [TB-US-008](tb-us-008.md) registra o trabalho subsequente.

## Comportamentos e limites

- No detalhe privado, Cancelar comprovante está disponível para PENDING e CONFIRMED enquanto a conferência estiver CHECKING. Funciona após encerrar os envios. CANCELLED e conferência FINALIZED não oferecem a ação; o servidor mantém os bloqueios autoritativos existentes.
- Exige motivo não vazio de até 2.000 caracteres e declaração manual. Revisar cancelamento apresenta identificador, participante, situação e motivo. Apenas Confirmar cancelamento envia POST. Voltar à revisão mantém o texto e não grava; os campos ficam bloqueados durante a revisão.
- Cancelamento geral envia somente reason e não rotula uma recusa de atraso. O fluxo específico de recusa mantém latePaymentRejected=true, com formulário e texto de revisão próprios. Ao alternar os formulários, os motivos não se misturam.
- O POST usa CSRF e X-Pool-Revision observada. Confirmação/cancelamento concorrentes respeitam a primeira gravação. Conflito ou resultado incerto preserva o motivo e bloqueia escrita até recarga. A recarga desmarca a declaração e exige revisão explícita, inclusive quando outra sessão confirmou o comprovante. Não há repetição automática.
- Trocar de comprovante descarta o formulário anterior. Motivos e declarações permanecem apenas em memória. O controle existente de sessão/atividade e os limites reais da aplicação são preservados.
- A API grava motivo, responsável/horário, revisão e PARTICIPATION_CANCELLED de forma atômica e libera somente as reservas desse comprovante. Demais comprovantes, inclusive outro confirmado da mesma pessoa, permanecem independentes.
- Jogos e resumo/PNG públicos permanecem originais. Correção exige cancelar e fazer novo envio enquanto estiver aberto. Cancelamento não reabre envios. Eventual devolução é manual, sem operação bancária.
- A composição e os cálculos efetivos de elegibilidade/rateio continuam nas TB-US-008 e TB-US-009. CANCELLED é o estado que deverão excluir, e outro confirmado preserva a base da elegibilidade. Esta entrega não declara esses cálculos executados. Conferência finalizada foi verificada por estado/fixture na TB-US-006; finalizar/reabrir ainda é trabalho seguinte.

## Evidências

| Verificação | Resultado | Execução |
| --- | --- | --- |
| Frontend | 132 testes, incluindo dez novos; lint, tipos e build aprovados | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52411160193) |
| Cobertura do frontend | Instruções 99,41%; branches 96,93%; funções 99,56%; linhas 100% | Gate de 85% em cada métrica |
| Integração | 35 casos Chromium: nove core, quatro public, dez participation, sete payments e cinco cancellation | [MVP smoke](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52411497443) |
| API reutilizada | Os 233 testes da TB-US-006 incluem 42 de conferência/cancelamento, transações, concorrência e rollback. Nenhuma mudança de backend nesta entrega | [API CI da TB-US-006](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52390666733) |

Os dez testes novos da interface verificam pendente/confirmado após fechamento, motivo/declaração/revisão, retorno sem escrita, conflito/erro de rede/503, recarga com nova revisão, bloqueio após finalização, separação dos motivos, descarte de formulário ao trocar de comprovante, validação e expiração. A regressão preserva revisão de contato, confirmação integral e recusa específica de atraso.

O spec integrado usa aplicações reais, gateway, MariaDB e Mailpit. A resposta perdida é simulada no navegador depois que o POST real grava o cancelamento; a recarga revela CANCELLED e o histórico tem somente um evento. Outro caso confirma por uma segunda sessão depois da revisão de cancelamento na tela e exige recarga/nova declaração antes de cancelar. A simultaneidade transacional, rollback e estado FINALIZED mantêm as evidências MariaDB da TB-US-006.

A execução final passou sem retries: core nove casos em 11,3s, public quatro em 6,8s, participation dez em 27,0s, payments sete em 11,9s e cancellation cinco em 8,1s. Cada job removeu cinco contêineres, três redes e dois volumes. A captura cancelamento-mobile.png foi inspecionada em 390 px: identificador, motivo e revisão legíveis, sem rolagem horizontal.

Artifacts disponíveis até 27/01/2027: mvp-evidence-core `18099630494`, mvp-evidence-public `18096294998`, mvp-evidence-participation `18099410428`, mvp-evidence-payments `18098002270` e mvp-evidence-cancellation `18099181176`.

Cada grupo usa sua própria stack com os limites reais. Trace de rede permanece desativado nos specs de participação, conferência e cancelamento para não guardar as credenciais sintéticas. Relatórios e capturas são retidos por 30 dias. Não há transferência/devolução bancária ou envio de WhatsApp real, nem endpoint de preparação/falha na aplicação.

## Rastreabilidade dos cenários candidatos

| Referências | Evidência neste recorte e limites |
| --- | --- |
| E2E-017, E2E-024 | Cancelamento libera somente suas reservas e permite novo envio com outro ID; jogos/resumo/PNG anteriores preservados |
| E2E-029 | Cancelamento de pendente e confirmado com motivo obrigatório, histórico, responsável e horário |
| E2E-030 | Cancelado fica CANCELLED e outro comprovante confirmado permanece. Cálculos efetivos de elegibilidade/rateio serão exercitados nas TB-US-008/TB-US-009 |
| E2E-033 | Cancelamento após CLOSED sem reabrir envios; bloqueio FINALIZED em interface/fixture MariaDB anterior. Finalização/reabertura real pendente |
| E2E-045 | Regressão do fluxo específico de recusa de atraso, separado do cancelamento geral, sem devolução automática |
| E2E-065 | Confirmação vence cancelamento de revisão antiga; recarga, nova declaração e nova revisão antes de tentar novamente. Simultaneidade transacional coberta no MariaDB anterior |
| E2E-066 | Atomicidade de cancelamento/histórico/revisão/reservas já testada na API integrada; resposta perdida na aplicação real não duplica o evento |

As referências contribuem para a matriz de 68 cenários candidatos, sem declarar execução integral de cada candidato, dos habilitadores ou homologação do MVP. A matriz e os contratos permanecem inalterados.

## Combinação imutável

A combinação está em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/3e6e6a2be2637cfda69df33e2e15867aa3616456/.ci/images.json). Configuração/migrações são extraídas das mesmas imagens; não há rebuild entre teste e eventual promoção após os gates operacionais.

| Componente | Referência testada | Código revisado |
| --- | --- | --- |
| Backend reutilizado | ghcr.io/auronforge/turma-bolao-backend@sha256:785fce96ebd7383d7581dc7e14e23f2adbe821e49d6d4f268efd863f9b295bd6 | `c32fa368535b42421ffadef7c2fe86a6b1e4dcf5`, contido no merge `4487ed47c7ae970950eac177600f395f5f232917` |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:8536244c1b4f9388e8943746ae37522139252e8c778196a6f7a7981e01ae4544 | `c12005eac7bcbf442438a0ee7739106e2dc24d52` |
| Infraestrutura reutilizada | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 | `31596caa5f6ef5c174a7884142b358e348555127` |

## Acompanhamento e continuidade

Após os merges, a mesma planilha registra a TB-US-007 como Concluído, com seus cinco pontos propostos entregues e totais recalculados. Os pontos e o agrupamento em épicos permanecem propostas para validação.

Após a integração, a TB-US-008 implementa finalização/reabertura da conferência e composição versionada. Apuração/rateio, e-mail de produção, regressão completa e preparação operacional continuam no backlog. Nenhum ambiente foi implantado por esta entrega.
