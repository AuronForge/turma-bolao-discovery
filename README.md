# Turma Bolão — Discovery

Repositório dedicado ao discovery, às decisões de produto e ao planejamento da solução Turma Bolão, da AuronForge.

## Revisão das alterações

Alterações de documentação são propostas em branch própria e submetidas por pull request para revisão antes de serem incorporadas à main. As orientações estão em [CONTRIBUTING.md](CONTRIBUTING.md).

## Estado do trabalho

Consolidação v1.0 e contratos incorporados pelo PR #13. P01 a P05 estão resolvidas. A base de schema e ambiente local foi integrada em develop; cadastro/ativação foi integrado em develop e acesso/recuperação foi integrado em develop. A configuração dos bolões (TB-US-003) foi integrada em develop por merge commit. A TB-US-004 foi integrada por merge commit. A TB-US-005 foi integrada por merge commit. A TB-US-006 foi integrada por merge commit. A TB-US-007 foi integrada por merge commit. A TB-US-008 foi integrada por merge commit. A TB-US-009 foi integrada por merge commit. A revisão dos seis habilitadores encaminha o encerramento da execução local e o ajuste do gate de schema/API; a preparação operacional permanece pendente. O [registro da TB-US-001](docs/entregas/tb-us-001.md) distingue verificações concluídas, evidências de integração e trabalho seguinte. Os 68 cenários funcionais e dez verificações técnicas continuam sendo a matriz de referência; não representam, em conjunto, testes executados.

## Documentos

| Arquivo | Conteúdo |
| --- | --- |
| [Jornadas do MVP](docs/jornadas-mvp.md) | Nove jornadas e regras de produto confirmadas |
| [Cenários E2E](docs/cenarios-e2e-mvp.md) | 68 cenários funcionais candidatos e dez verificações técnicas propostas |
| [Pendências](docs/pendencias.md) | P01 a P05 resolvidas; refinamento técnico em andamento |
| [Backlog de evoluções](docs/backlog-evolucoes.md) | Expansões pós-MVP e intenção de cobrança futura |
| [Planejamento de CI/CD](docs/planejamento-ci-cd.md) | Políticas aprovadas e configurações técnicas a detalhar |
| [Backlog inicial do MVP](docs/backlog-mvp.md) | Nove histórias funcionais e seis habilitadores, com tarefas por frente, critérios, dependências e rastreabilidade |
| [Contrato de acesso](docs/api/acesso-organizador.md) | Proposta técnica de cadastro, ativação, sessão e recuperação, com [OpenAPI](docs/api/openapi-acesso.json) |
| [Modelo de dados de acesso](docs/modelo-dados-acesso.md) | Tabelas, índices, transações e plano de migrações propostos para contas e sessões |
| [Contrato de domínio](docs/api/dominio-mvp.md) | Bolões, participações, conferência e rateio, com [OpenAPI](docs/api/openapi-dominio.json) |
| [Modelo de dados do domínio](docs/modelo-dados-dominio.md) | 16 tabelas propostas, snapshots, idempotência, concorrência e precisão financeira |
| [Registro da TB-US-005](docs/entregas/tb-us-005.md) | Participação sem login, recuperação, PNG e evidências |
| [Registro da TB-US-006](docs/entregas/tb-us-006.md) | Conferência privada, pagamentos, divergências e evidências |
| [Registro da TB-US-007](docs/entregas/tb-us-007.md) | Cancelamento geral com revisão, histórico e evidências |
| [Registro da TB-US-008](docs/entregas/tb-us-008.md) | Finalização/reabertura, snapshots e versões da composição |
| [Registro da TB-US-004](docs/entregas/tb-us-004.md) | Abertura, página pública, avisos e encerramento definitivo |
| [Registro da TB-US-003](docs/entregas/tb-us-003.md) | Configuração, histórico, isolamento e concorrência dos bolões |
| [Registro da TB-US-002](docs/entregas/tb-us-002.md) | Login, sessão, recuperação e evidências da segunda jornada |
| [Registro da TB-US-001](docs/entregas/tb-us-001.md) | PRs, evidências, combinação de imagens e pendências da primeira jornada |
| [Plano de execução local](docs/infra/ambiente-local.md) | Interfaces e critérios para implementar Compose/gateway no repositório de infraestrutura |

## Repositórios de implementação

- [Backend](https://github.com/AuronForge/turma-bolao-backend)
- [Frontend](https://github.com/AuronForge/turma-bolao-frontend)
- [Infraestrutura](https://github.com/AuronForge/turma-bolao-infra)
- [E2E](https://github.com/AuronForge/turma-bolao-e2e)

## Backlog no discovery

- [Jogos com mais dezenas](https://github.com/AuronForge/turma-bolao-discovery/issues/1)
- [Integração com plataformas de pagamento](https://github.com/AuronForge/turma-bolao-discovery/issues/2)

## Origem do material

As jornadas e os cenários foram recuperados do commit `843e22118a1840cf64bccedc3f43a253479699f9` da branch documental do repositório de infraestrutura. O [PR de origem](https://github.com/AuronForge/turma-bolao-infra/pull/1) foi fechado sem merge para concentrar o discovery neste repositório.

O prazo de pagamento fica fixo após a abertura. O prazo de envios pode ser prorrogado enquanto o bolão estiver aberto, com histórico e aviso na página; o encerramento continua definitivo. Modalidade e número do concurso ficam fixos após a abertura; para mudar esses campos, o organizador cria outro bolão. A data/hora do sorteio pode ser corrigida com histórico e aviso na página. O WhatsApp do organizador pode ser atualizado com histórico e aviso na página. As datas configuradas devem respeitar: prazo de envios menor ou igual ao prazo de pagamento, e prazo de pagamento anterior ao sorteio. Essa sequência também vale nas prorrogações e correções de datas. Divergências de nome ou WhatsApp no mesmo e-mail exigem conferência manual e observação antes da confirmação, preservando os dados originais. As parcelas individuais serão arredondadas para baixo em centavos, e o resíduo ficará com o organizador, destacado no demonstrativo. Sem participantes confirmados, o cálculo do rateio fica bloqueado. Sem jogos válidos premiados, registra-se Sem premiação com valores zerados. Jogos válidos premiados exigem valor positivo para rateio; valores negativos ou inválidos impedem concluir. P01 a P05 estão resolvidas; o backlog inicial organiza o detalhamento técnico e a entrega das regras aprovadas.

## Próximo trabalho

Revisar e integrar a TB-US-008: [backend #10](https://github.com/AuronForge/turma-bolao-backend/pull/10), [frontend #8](https://github.com/AuronForge/turma-bolao-frontend/pull/8) e [E2E #8](https://github.com/AuronForge/turma-bolao-e2e/pull/8). O [registro da entrega](docs/entregas/tb-us-008.md) delimita escopo e evidências. TB-US-001 a TB-US-007 já foram integradas por merge commit. Depois, seguir para TB-US-009: resultado, classificação da premiação e rateio. E-mail de produção, regressão completa e operação de homologação/produção continuam no backlog.

- [Apuração e rateio — TB-US-009](docs/entregas/tb-us-009.md): resultado manual, precisão financeira, histórico e validação.

- [Revisão dos seis habilitadores](docs/entregas/revisao-habilitadores-2026-12-28.md): critérios, evidências, pendências e encaminhamentos.

- [TB-EN-005 — Perfis e qualificação E2E](docs/entregas/tb-en-005.md): rastreabilidade, controles de destino, instabilidade e recibo da combinação.
- [TB-EN-005 — Recuperação SMTP e comunicação manual](docs/entregas/tb-en-005-recuperacao-smtp-comunicacao.md): dois cenários integrados adicionais e atualização dos merges.

- [TB-EN-003 — Brevo Free para SMTP de produção](docs/entregas/tb-en-003-brevo.md): provedor escolhido, configuração prevista e validação pendente.

- [TB-EN-005 — Conteúdo do PNG](docs/entregas/tb-en-005-conteudo-png.md): comparação local do resumo e dos bytes baixados com os dados persistidos.

- [Validação OpenAPI — TB-EN-001/005](docs/entregas/tb-en-005-conformidade-openapi.md): gate das 31 operações, evidências, divergências e pendências.

- [Revisão cruzada — TB-EN-001](docs/entregas/tb-en-001-revisao-modelo-consistencia.md): nove jornadas, 23 tabelas, visibilidade após autorização, prazos após locks e proposta de encerramento após integração.
