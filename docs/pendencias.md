# Pendências do discovery

Referência de produto: [jornadas-mvp.md](jornadas-mvp.md).

P01 a P05 estão resolvidas no refinamento de produto. As decisões estão registradas abaixo para rastreabilidade. Consolidação v1.0 incorporada pelo PR #13; o detalhamento técnico segue no [backlog inicial do MVP](backlog-mvp.md).

## P01 — Resolvida

- O prazo de pagamento divulgado fica fixo após a abertura. O organizador continua podendo aceitar ou recusar individualmente um pagamento atrasado, sem alterar o prazo configurado.
- O prazo de envios pode ser prorrogado para uma data/hora posterior enquanto o bolão estiver aberto e antes do vencimento vigente, com histórico e aviso na página.
- A prorrogação dos envios não muda o prazo de pagamento e não permite reabrir recebimentos encerrados.
- Modalidade e número do concurso ficam fixos após a abertura; para mudá-los, o organizador cria outro bolão.
- A data/hora do sorteio pode ser corrigida após a abertura, mantendo modalidade e número do concurso, com histórico e aviso na página. A correção não altera automaticamente os prazos nem reabre envios encerrados.
- O WhatsApp do organizador pode ser atualizado após a abertura, com histórico e aviso na página.
- As datas configuradas devem respeitar: prazo de envios <= prazo de pagamento < data/hora do sorteio. Envios e pagamento podem ter o mesmo limite; o sorteio deve ser posterior.
- A sequência é exigida na abertura, na prorrogação dos envios e na correção da data/hora do sorteio. Uma alteração incompatível é recusada, preservando os demais prazos.
- A regra de configuração não elimina a decisão individual do organizador sobre aceitar pagamentos atrasados.

## P02 — Resolvida

Aceitar ou recusar pagamento realizado fora do prazo é decisão do organizador. A ação fica no histórico e respeita a composição congelada: alterações após a finalização seguem a reabertura explícita da conferência.

O atraso não altera automaticamente o prazo configurado e não reabre o recebimento de participações.

## P03 — Resolvida

Quando um mesmo e-mail apresentar divergência de nome ou WhatsApp, o envio continua aceito e sinalizado. Antes de confirmar o pagamento, o organizador registra que conferiu a divergência e preenche uma observação obrigatória.

A ação fica no histórico com responsável e data/hora. Os dados originais de cada comprovante e o agrupamento pelo e-mail no bolão são preservados. Registrar a conferência permite seguir com a confirmação; não confirma o pagamento automaticamente.

## P04 — Resolvida

Cada parcela é calculada pela regra de rateio do bolão e arredondada para baixo em centavos. O valor restante fica com o organizador e aparece separadamente no demonstrativo.

A soma das parcelas mais o resíduo deve reconciliar exatamente o total informado. Se o organizador também for participante elegível, sua parcela regular e o resíduo são apresentados separadamente, sem duplicação da participação.

Sem participantes elegíveis, o cálculo do rateio fica bloqueado; não se atribui automaticamente o total do prêmio ao organizador.

## P05 — Resolvida

- Sem participantes confirmados na composição finalizada, bloquear o cálculo do rateio.
- Sem jogos válidos premiados, registrar Sem premiação com valores zerados, inclusive parcelas e resíduo.
- Com jogos válidos premiados e participantes elegíveis, exigir um valor positivo para calcular o rateio.
- Valores negativos ou inválidos impedem concluir a apuração financeira.

## Refinamento técnico

As políticas de senha, sessão, links, tentativas, reenvios e normalização já estão aprovadas nas jornadas. Também estão aprovados os comportamentos de concorrência, histórico atômico, versionamento, recuperação do PNG e padrão de erros. O que falta é definir e implementar seus mecanismos, sem reabrir as decisões de produto.

| Frente | Detalhamento remanescente | Destino no backlog |
| --- | --- | --- |
| Contratos e dados | Endpoints/schemas OpenAPI, status e códigos de erro, modelo MariaDB, migrações, identificadores, instantes e representação monetária | TB-EN-001 |
| Acesso | Caracteres especiais, atividade da sessão, revogação, janelas dos limites, proteção adicional por IP e textos/contratos | TB-US-001, TB-US-002 |
| Consistência e versões | Transações, concorrência, idempotência, persistência de histórico e versões | TB-EN-001, TB-US-005 a TB-US-009 |
| E-mail | Serviço, configuração por ambiente, caixa de testes e mecanismos de falha/reenvio | TB-EN-003, TB-US-001, TB-US-002 |
| Participação e PNG | Payload, limites de campos, acesso ao comprovante e parâmetros de geração/legibilidade | TB-US-005 |
| CI/CD e validação | Ferramentas/comandos, configuração dos checks, cobertura, GHCR, testes, evidências e permissões | TB-EN-004, TB-EN-005 |
| Operação | Servidor/runner, endereços, Access, manifesto/registros, migrações, backups, alertas e procedimentos de recuperação | TB-EN-006 |

As listas detalhadas permanecem em [Refinamento técnico posterior](jornadas-mvp.md#refinamento-técnico-posterior) e [Pontos a fechar](planejamento-ci-cd.md#pontos-a-fechar). Cada detalhe deve ser resolvido antes de implementar ou liberar o comportamento afetado; não é necessário transformar escolhas rotineiras de implementação em nova entrevista de produto.

## Próxima etapa

As nove histórias funcionais estão integradas por merge commit. A [revisão dos seis habilitadores](entregas/revisao-habilitadores-2026-12-28.md) separa critérios demonstrados e pendências por item.

1. TB-EN-002 concluído pelo discovery #23. Backend #12 incorporou o gate de schema/API e E2E #10 incorporou os perfis, rastreabilidade e qualificação. Esses merges foram confirmados por merge commit.
2. O [pacote E2E #11](entregas/tb-en-005-recuperacao-smtp-comunicacao.md) foi incorporado com o discovery #24: falha real de SMTP com reenvio pela tela e comunicação manual na apuração. A combinação do PR aprovou 110 execuções isoladas.
3. O [gate OpenAPI das 31 operações e 47 schemas](entregas/tb-en-005-conformidade-openapi.md) foi incorporado por backend #13, E2E #13 e discovery #27, confirmados por merge commit. A [revisão cruzada do modelo e das transações](entregas/tb-en-001-revisao-modelo-consistencia.md) propõe corrigir a visibilidade após autorização e os prazos após locks no backend #14, com qualificação no E2E #14. TB-EN-001 está em revisão para encerramento após os merges; nenhum ponto é creditado antecipadamente.
4. A [comparação dos campos do PNG rasterizado](entregas/tb-en-005-conteudo-png.md) foi incorporada por E2E #12 e discovery #26; TEC-009 tem gate de contratos e TEC-010 permanece parcial. TB-EN-005 continua em andamento. Executar captura/controle de acesso na homologação real após provisionamento e validar proteções/permissões e controles de promoção no TB-EN-004.
5. Brevo Free escolhido para produção no TB-EN-003. Remetente AuronForge <auron.forge@gmail.com> verificado conforme responsável. Validar o endereço efetivo após a substituição pela Brevo, configurar os segredos e validar a integração conforme o [registro Brevo](entregas/tb-en-003-brevo.md). Servidor, endereços dos ambientes, políticas Access, runner, credenciais, cópias/alertas e testes medidos de recuperação permanecem no TB-EN-006.

Nenhum ambiente foi implantado por esta revisão. Encerrar uma história funcional não encerra os habilitadores nem autoriza promover uma combinação sem os gates e a validação do ambiente.

## Fora do MVP

EVOL-001 a EVOL-004 permanecem pós-MVP. EVOL-005 é o estudo de custos de armazenamento externo de backups planejado para a próxima versão, sem fornecedor ou contratação escolhidos. Esses itens estão no [backlog de evoluções](backlog-evolucoes.md) e não são pendências de decisão de P01 a P05.
