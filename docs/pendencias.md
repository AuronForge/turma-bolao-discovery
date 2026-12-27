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

O discovery PR #13 e as bases [backend #3](https://github.com/AuronForge/turma-bolao-backend/pull/3) e [infra #2](https://github.com/AuronForge/turma-bolao-infra/pull/2) foram integrados. Contratos/modelos cobrem todas as jornadas, sem representar implementação de todas elas.

Cadastro, reenvio e ativação já possuem API, telas, SMTP de captura, testes unitários/transacionais e imagens privadas nos PRs da TB-US-001. A revisão técnica apresenta Argon2id, janela por IP e encaminhamento pelo proxy como escolhas concretas da implementação. Veja [registro, evidências e PRs](entregas/tb-us-001.md).

A validação integrada ainda depende de autorizar leitura dos três pacotes GHCR privados para o Actions do repositório E2E. A execução que falhou parou no download da configuração, antes das jornadas. Isso não é reprovação dos testes de negócio nem sucesso de E2E. A autorização amplia acesso entre repositórios e está sendo solicitada ao responsável.

Depois do smoke e da revisão/integração da TB-US-001, seguir para TB-US-002. Permanecem pendentes demais jornadas, serviço de e-mail de produção, regressão completa e preparação operacional. Propostas técnicas não se tornam aprovadas automaticamente por terem uma implementação em PR.

## Fora do MVP

EVOL-001 a EVOL-004 permanecem pós-MVP. EVOL-005 é o estudo de custos de armazenamento externo de backups planejado para a próxima versão, sem fornecedor ou contratação escolhidos. Esses itens estão no [backlog de evoluções](backlog-evolucoes.md) e não são pendências de decisão de P01 a P05.
