# TB-EN-004 — Controles de CI e elegibilidade de promoção

Data: 31/12/2026. Situação: **Concluído**, após aprovação do responsável, integração por merge commit e conferência dos quatro CIs pós-merge. Não houve deploy nem homologação de ambiente real.

## Critérios e implementação

| Critério do habilitador | Evidência e comportamento |
| --- | --- |
| Checks obrigatórios e cobertura mínima | Nomes dos jobs obrigatórios preservados. Backend continua exigindo schema / schema e verify; frontend verify; infra local; E2E checks e qualification. As metas de 85% nas quatro métricas de frontend/backend permanecem |
| Falha impede elegibilidade de imagem | Backend publica depois de schema/verify; frontend depois de verify; bundle depois de local. O gate também confere os jobs oficiais, seu sucesso e a ordem temporal |
| Rastreabilidade por digest e commit | Recibo release-image.json com repositório, SHA, digest efetivamente publicado, workflow, execução e tentativa. Label OCI de revisão; artefatos retidos por 30 dias |
| Promoção da combinação qualificada | Gate manual/reutilizável exige fontes incorporadas, manifesto revisado, catálogo de migrações correspondente e evidência oficial de homologação real limpa da mesma combinação |
| Sem rebuild de produção | Não há publicação de imagem em PR para main nem em execução manual de main. O gate de promoção não constrói imagens e exige os digests registrados |
| Isolamento de executores e credenciais | PRs/builds permanecem em runners hospedados; nenhum job usa runner local ou Secret de produção. Gate operacional tem leitura e contexto restrito a main/acionamento manual |
| Fluxo de branches e merge commit | Política de origem dentro dos jobs já obrigatórios. Rulesets ativos relidos nos cinco repositórios, sem bypass, com PR, conversas resolvidas, checks estritos e somente merge commit |

A política aceita feature de história para develop, develop para release, release versionada para main e hotfix de história para main/develop. Nomes não comprovam o ponto de criação original de uma branch; a criação continua seguindo o processo aprovado. Para elegibilidade, a API confirma a inclusão dos commits na candidata e, em produção, na main; hotfix também exige inclusão na develop.

Os workflows passam a executar também em pushes de develop/release/hotfix. Isso confere checks ao commit realmente integrado e permite criar releases protegidas a partir de commits elegíveis, sem confundir o SHA temporário de merge de um PR com o commit que será promovido. Imagens de PR continuam úteis ao teste isolado, mas o gate operacional aceita somente recibos de push verificado.

## PRs e execuções

| Repositório | PR | Execução do pacote |
| --- | --- | --- |
| Backend | [#16](https://github.com/AuronForge/turma-bolao-backend/pull/16) | [API 52964346477](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52964346477) |
| Frontend | [#11](https://github.com/AuronForge/turma-bolao-frontend/pull/11) | [Frontend 52964354816](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52964354816) |
| Infraestrutura | [#5](https://github.com/AuronForge/turma-bolao-infra/pull/5) | [Local infrastructure 52964366193](https://github.com/AuronForge/turma-bolao-infra/actions/runs/52964366193) |
| E2E | [#15](https://github.com/AuronForge/turma-bolao-e2e/pull/15) | [MVP qualification 52964380243](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52964380243) |

Links de execução identificam as evidências a conferir; o início do run não comprova aprovação. O encerramento exige sucesso dos checks e integração do pacote por merge commit.

## Validação e casos de bloqueio

Localmente, passaram 27 testes de infraestrutura/política, incluindo 16 métodos de teste do gate com cenários positivos e negativos por subcaso. A mesma política de branches possui quatro testes em cada repositório. Os cinco YAML foram analisados; scripts Python foram compilados e a geração de recibos foi exercitada com variáveis sintéticas.

As provas negativas cobrem origem/destino proibidos, fork, tags, pacote incorreto, check ausente/duplicado/ignorado/falho, publicação iniciada antes dos checks, execução não concluída, tentativa antiga, digest/commit divergentes, evidência expirada/ausente, migrações omitidas, falta de Secret/contexto operacional e homologação isolada/instável/incompleta/de outra combinação. As provas positivas do gate usam um adaptador em memória, sem credenciais nem conexão a ambientes reais. As esteiras preservam os testes reais de aplicação/SQL/Compose e qualificação isolada existentes.

## Limite com os habilitadores operacionais

O [guia de promoção](https://github.com/AuronForge/turma-bolao-infra/blob/feature/TB-EN-004-controles-promocao/docs/promotion.md) contém o formato de manifesto e o contrato da evidência de homologação. A implementação é executável e bloqueia por padrão quando faltam pré-requisitos; não simula que a operação já está disponível.

Antes do uso operacional, cadastrar no infra o Secret **RELEASE_READ_TOKEN**, com Contents/Actions de leitura nos quatro repositórios privados, diretamente no GitHub. Nenhum token foi solicitado ou recebido. O token comum de um repositório não garante leitura dos demais; ausência de permissão bloqueia o gate.

O TB-EN-005 continua responsável pela regressão em homologação real e sua evidência. O contrato exige workflow E2E homologation.yml, com checks/qualification e recibo homologation-qualification da tentativa exata; esse produtor remoto ainda não existe. Os recibos atuais target=isolated são explicitamente recusados para produção.

O TB-EN-006 continua responsável por ambientes/runner, workflow manual de implantação que dependa do gate reutilizável e de eligible=true, aplicação das migrações, smoke, histórico durável, backups/alertas e recuperação. Este pacote não configura esses recursos nem autoriza publicação sem eles. Secret e workflow manual só serão utilizáveis quando as alterações forem promovidas à main pelo fluxo normal.

O TB-EN-003 permanece responsável pela instalação da chave Brevo e pela validação de entrega real. Os gates de CI não usam BREVO_API_KEY.

## Contabilização

O acompanhamento registra o TB-EN-004 como **Concluído**, com seus cinco pontos entregues. O total passa a **86/112 SP (76,8%)**, com 12 dos 15 itens concluídos. TB-EN-003/005 permanecem Em andamento e TB-EN-006 A fazer. O fechamento não certifica homologação ou produção reais.

## Prova de bloqueio e revisão final do fluxo

A [execução E2E inicial 52963130981](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52963130981) reprovou participação Firefox por leitura intermitente do UUID no PNG de Lotofácil com um jogo. O caso passou somente na repetição, foi classificado como flaky e qualification bloqueou a combinação. A evidência foi preservada em docs/promotion-ci.md no E2E; não se alteraram imagens, OCR, tolerâncias ou testes de aplicação. A instabilidade histórica continua no TB-EN-005.

A política final exige exatamente feature → develop → release → main e hotfix → main/develop. Feature direta para release/main é recusada; develop para release é coberto por teste positivo. Os mesmos PRs recebem o ajuste, sem PRs paralelos para a mesma frente.

Na conferência do pacote final, backend aprovou schema, 369 testes, build e imagem; frontend aprovou 189 testes, build e imagem; infraestrutura aprovou os 27 testes/políticas, Compose, Nginx, smoke local e bundle. Os links da tabela apontam para os heads finais. A qualificação E2E deve concluir limpa antes da integração; um resultado isolado não certifica homologação remota.

## Registro do impedimento anterior

A [execução final E2E 52964380243](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52964380243), no head 07a620c5eeddfc9c9f6cc2c2263da6bd264c3466 do PR #15, voltou a reprovar participação por OCR. Desta vez, o WebKit móvel não leu um UUID exato no PNG de Quina com dez jogos; o caso passou apenas na repetição e foi classificado como flaky. Os demais repositórios do pacote aprovaram seus checks e imagens.

Naquela execução, o gate permaneceu bloqueado. Não houve crédito dos cinco pontos, bypass ou dispensa da qualificação. A dependência do TB-EN-004 em relação ao TB-EN-005 já consta no backlog. Naquele momento, era necessário corrigir a leitura do UUID e obter qualificação limpa. O pacote inicial de política não havia alterado o leitor nem as aplicações; a correção posterior do OCR e sua qualificação estão registradas no encerramento abaixo.

## Encerramento confirmado — 31/12/2026

O responsável aprovou o pacote. Backend #16, frontend #11, infra #5, E2E #15 e discovery #30 estão incorporados; os cinco commits de merge possuem dois pais. Não havia outro PR aberto a integrar. Este registro apenas formaliza o resultado do pacote já aprovado, sem nova decisão de produto ou alteração de implementação.

A omissão de zeros foi corrigida no leitor do E2E #15, preservando a comparação exata e as imagens das aplicações. O leitor segmenta componentes de tinta, reconhece páginas individuais e exige um único UUID completo e inequívoco em duas configurações fixas de caixa, sem receber o valor esperado. As 14 regressões anteriores e os dois PNGs das falhas passam, além dos testes negativos de páginas ausentes, caracteres desconhecidos e leituras conflitantes.

| Repositório | Merge commit | CI pós-merge aprovado |
| --- | --- | --- |
| Backend #16 | 0fa083518d6f84cc7b9fa115ef3e049496a2f669 | [API 52976351781](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52976351781) |
| Frontend #11 | 43c2b8eaee768f32e1f45846fdac35681a363237 | [Frontend 52976358221](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52976358221) |
| Infra #5 | 328d97b69e740cf563d294e2eaf929896b241f15 | [Local infrastructure 52976367376](https://github.com/AuronForge/turma-bolao-infra/actions/runs/52976367376) |
| E2E #15 | e780d705372aa7b19ca37a6df14c4f9fc8a2dafc | [MVP qualification 52980546639](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52980546639) |

O discovery #30 foi incorporado por 8e7f4707d9563c7e9384a83d54a3d352c3ce594a. A qualificação pós-merge confirma 110 casos em 18 suítes sem falhas, skipped ou flaky. O run anterior de PR 52978296812 também foi aprovado. O fechamento usa a combinação fixada nos recibos; não implanta ambientes nem declara homologação remota.

Os controles de CI, publicação e elegibilidade estão concluídos. O uso operacional continua exigindo RELEASE_READ_TOKEN, manifesto real revisado, produtor oficial de evidência de homologação e workflow manual de deploy dependente do gate, conforme os TB-EN-005/006. Essas entregas permanecem abertas e o gate recusa produção sem seus pré-requisitos. O fechamento entrega 5 SP e mantém os demais habilitadores no estado anterior.
