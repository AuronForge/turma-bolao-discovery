# TB-US-006 — Conferência de pagamentos e divergências

Situação em 28/12/2026: integrado por merge commit em develop, com documentação em main pelo discovery #19. Não representa implantação de homologação/produção nem conclusão do MVP.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#9](https://github.com/AuronForge/turma-bolao-backend/pull/9) | Consulta privada, revisão de contato, confirmação integral e API de cancelamento, com versão/histórico atômicos |
| Frontend | [#6](https://github.com/AuronForge/turma-bolao-frontend/pull/6) | Lista/detalhe, observação e declarações manuais, revisão antes de confirmar/recusar e tratamento de conflito |
| E2E | [#6](https://github.com/AuronForge/turma-bolao-e2e/pull/6) | Sete casos novos de conferência, captura móvel e repetição dos 23 casos anteriores |

A [TB-US-005](tb-us-005.md) foi integrada por merge commit, contendo os heads revisados, nos PRs backend #8, frontend #5, E2E #5 e discovery #18. Esta entrega parte desses merges. Não há nova migração, dependência ou alteração da infraestrutura.

Merges da TB-US-006 confirmados: backend #9 (`4487ed47c7ae970950eac177600f395f5f232917`), frontend #6 (`1744ad27828b3d12c19a9e7b1964a207ddc5e08d`), E2E #6 (`4b888e3cfc786c2df2cc9caf8f062be830450e87`) e discovery #19 (`6e1d1942b7e24816a76aecbd4cf38eecfa192d99`). Todos contêm dois pais e o head revisado. Evidências e limites abaixo descrevem esse recorte histórico; a [TB-US-007](tb-us-007.md) registra a interface geral subsequente.

## Comportamentos e limites

- Organizador autenticado consulta somente comprovantes de seus bolões. Paginação por issued_at/id, padrão 20 e máximo 100, cursor vinculado ao proprietário/bolão; busca por identificador completo. Contato e valores originais aparecem separados da situação financeira atual. Não há portal público por e-mail.
- Respostas privadas expõem somente o DTO previsto, sem credenciais de recuperação, digests ou dados internos. Lista/detalhe e revisão são obtidos na mesma transação. A interface compara essa revisão à configuração antes de habilitar uma ação e rejeita leituras de revisões diferentes.
- Divergência de contato exige observação de até 2.000 caracteres e declaração manual na interface. CONTACT_REVIEWED identifica responsável/horário; dados originais e agrupamento permanecem. Revisar não confirma automaticamente. Revisões sucessivas com o mesmo horário são ordenadas pela revisão do histórico.
- Confirmar exige PENDING, revisão registrada quando divergente, fullAmountReceived=true e paidAt informado manualmente após verificar o recebimento integral no banco. Não há valor parcial nem conciliação bancária. A interface não marca a declaração antecipadamente e exige revisão antes do POST.
- Pagamento no instante exato do prazo é pontual. Conferência posterior pode confirmar um recebimento pontual. paidAt posterior exige acceptLatePayment=true e registra ACCEPT no histórico, sem alterar prazos ou reabrir envios encerrados.
- Recusa de atraso exige motivo e decisão explícita, com revisão antes de cancelar. O servidor registra CANCELLED/REJECT, responsável, horário e PARTICIPATION_CANCELLED. Devolução permanece manual, sem integração bancária.
- A API de cancelamento prevista na TB-US-007 foi antecipada como pré-requisito da recusa de atraso e da concorrência real entre confirmar/cancelar. Aceita pendentes/confirmados e libera somente as reservas do comprovante cancelado. A interface desta entrega oferece recusa de atraso somente em pendentes; **a interface geral de cancelamentos permanece na TB-US-007**.
- As três escritas revalidam sessão, proprietário, comprovante, revisão e estado sob lock do agregado; alteração, revisão e histórico são atômicos. A primeira confirmação/cancelamento válida prevalece, e a outra exige recarga. Falhas revertem inclusive liberações de reservas. Sessão/CSRF/Origin e limite de 60/minuto/IP/rota permanecem; JSON até 64 KiB.
- Encerramento automático por prazo pode gravar somente SUBMISSIONS_EXPIRED e devolver STALE_POOL_REVISION, sem executar a ação pedida. Depois da recarga, CLOSED permite conferência. FINALIZED bloqueia revisão/confirmar/cancelar; finalização e reabertura explícita são TB-US-008 e foram representadas por fixture nos testes.
- Conflito ou resposta incerta bloqueia nova escrita até recarga e revisão. Textos são preservados, mas declarações são limpas. Não há repetição automática da ação, polling ou persistência dos dados privados no navegador. O controle de atividade/sessão existente continua limitado a uma hora.
- Confirmação/cancelamento não reescrevem resumo ou PNG públicos; replay retorna o mesmo comprovante original emitido PENDING. O histórico privado apresenta observação, motivo, valor e decisão de atraso.

## Evidências

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 233 testes: 33 unitários/HTTP/imagem e 200 integrações MariaDB, incluindo 42 novos; lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52390666733) |
| Cobertura da API | Instruções 98,81%; branches 97,11%; funções 97,79%; linhas 99,79% | Gate de 85% em cada métrica |
| Schema | 18 cenários SQL; duas migrações existentes, 23 tabelas | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52390666639) |
| Interface | 122 testes, incluindo 26 novos; lint, tipos e build; instruções 99,39%, branches 96,84%, funções 99,55%, linhas 100% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52392498456) |
| Integração | 30 cenários Chromium: nove core, quatro public, dez participation e sete payments | [MVP smoke](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52393791650) |

Os testes MariaDB incluem isolamento de proprietário/bolão/comprovante, paginação e cursor inválido, validação/partial/tampering, revisão de contato, limite exato de prazo, fechamento automático persistido, disputa confirmação/cancelamento, estado finalizado e rollback de dados/histórico/revisão/reservas. Os testes da interface incluem leitura consistente, declarações/revisão, conflitos, resposta incerta, recarga sem repetição, expiração de sessão e descarte de respostas após desmontagem.

A integração usa aplicações reais, gateway, MariaDB e Mailpit. O horário de pagamento é informação sintética fornecida ao fluxo manual; não há transferência bancária real nem envio de WhatsApp. A corrida no navegador cancela pelo backend real depois de revisar a confirmação na tela e antes do POST, que deve ser recusado sem sobrescrita. A simultaneidade transacional é exercitada também em MariaDB.

A primeira execução encontrou um seletor E2E ambíguo: o valor aparece no resumo e no histórico. A asserção foi restringida ao evento Pagamento confirmado, sem alterar o produto nem a exigência. A execução final e a revisão visual são registradas abaixo.

A execução final passou sem retries: core nove casos em 11,5s, public quatro em 5,9s, participation dez em 26,8s e payments sete em 11,6s. A captura conferencia-mobile.png foi inspecionada: identificador/contatos longos, valor e revisão da ação legíveis em 390 px, sem rolagem horizontal.

Artifacts disponíveis até 27/01/2027: mvp-evidence-core `18091910553`, mvp-evidence-public `18090802507`, mvp-evidence-participation `18091921303` e mvp-evidence-payments `18091291413`. Cada job concluiu a limpeza de seus cinco contêineres, três redes e dois volumes.

Cada grupo usa sua própria stack e os limites reais da aplicação. Trace de rede é desativado nos specs de participação/conferência para não persistir credenciais sintéticas; relatórios/capturas permanecem por 30 dias. Não há endpoint de preparação/falha na aplicação.

## Rastreabilidade dos cenários candidatos

| Referências | Evidência neste recorte e limites |
| --- | --- |
| E2E-014, E2E-052, E2E-053 | Divergência aceita na emissão, bloqueio da confirmação sem revisão, observação/responsável/horário e dados originais preservados; navegador e MariaDB |
| E2E-026, E2E-027 | Confirmação integral manual com revisão antes do POST; declaração false/ausente e campos de parcial rejeitados, sem conciliação bancária |
| E2E-028, E2E-044 | Conferência posterior de pagamento pontual, igualdade exata ao prazo e aceitação explícita do atraso; CLOSED não reabre; prazo original preservado |
| E2E-045 | Recusa de atraso com motivo/histórico e liberação restrita das reservas; eventual devolução manual |
| E2E-043 | Instruções/WhatsApp preservados pela regressão da participação; nenhum envio real |
| E2E-065 | Disputa real no MariaDB com primeira alteração prevalecendo; tela desatualizada exige recarga sem sobrescrita |
| E2E-066 | Falhas de dados/histórico/revisão revertem confirmação, revisão e cancelamento, inclusive reservas; verificação em MariaDB |

As referências registram contribuição à matriz de 68 cenários candidatos; não declaram execução integral de cada candidato nem homologação de todo o MVP. A matriz permanece inalterada.

## Combinação imutável

A combinação está em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/c29ce8088293ac8bf02be25a5521631fb678e0cf/.ci/images.json). Configuração e migrações são extraídas das mesmas imagens, sem rebuild entre teste e eventual promoção após os gates operacionais.

| Componente | Referência testada | Código revisado |
| --- | --- | --- |
| Backend | ghcr.io/auronforge/turma-bolao-backend@sha256:785fce96ebd7383d7581dc7e14e23f2adbe821e49d6d4f268efd863f9b295bd6 | `c32fa368535b42421ffadef7c2fe86a6b1e4dcf5` |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:d5fdaf14bd22e801663153b890b33fb46c61fa3b01841e22a13e10eee049521d | `3d4ea65e0353a1a5fcd53eb51bc83b6a5ca1112b` |
| Infraestrutura | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 | `31596caa5f6ef5c174a7884142b358e348555127` |

## Continuidade

Após a integração, a TB-US-007 implementa a interface geral de cancelamentos de pendentes/confirmados, com motivo, revisão explícita e histórico, reutilizando a API antecipada. Finalização/reabertura da conferência, apuração/rateio, e-mail de produção, regressão completa e preparação operacional continuam no backlog. Nenhum ambiente foi implantado por esta entrega.
