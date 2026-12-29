# Revisão dos habilitadores e preparação operacional

Revisão iniciada em 28/12/2026 e consolidada em 29/12/2026, após integração das nove histórias funcionais. Este registro encaminha o encerramento formal da base local e uma correção do gate de imagem do backend. Não encerra os seis habilitadores em conjunto, não implanta ambientes e não aprova estimativas.

## Resultado por item

| Item | Evidência já integrada | Resultado da revisão e pendências |
| --- | --- | --- |
| TB-EN-001 — Contratos, dados e consistência | Nove operações de acesso e 22 de domínio registradas; duas migrações/23 tabelas; testes de isolamento, transações, instantes, valores e versões nas histórias | Em andamento. Inventário confirma rotas existentes, sem certificar schemas de resposta. Falta fechar revisão cruzada de contratos/modelo e rastreabilidade de TEC-001/002/003/004/008/009 |
| TB-EN-002 — Execução local e gateway | Infra #2/#3 incorporados; CI da base e 52 cenários de aplicações reais, com gateway e recursos isolados | Critérios técnicos demonstrados. Encerramento formal em revisão neste PR; cinco pontos propostos continuam sem crédito até a integração do registro |
| TB-EN-003 — E-mail por ambiente | Captura Mailpit, ativação/recuperação e falhas sintéticas integradas; configuração SMTP separada por ambiente | Em andamento. Serviço/remetente/domínio de produção e validação da entrega real pendentes; homologação ainda não provisionada |
| TB-EN-004 — Checks e imagens | Checks, cobertura, imagens privadas e digests integrados nas histórias | Em andamento. Backend #12 encadeia schema/API antes da imagem; proteções, permissões, disponibilidade no plano e demais controles de elegibilidade/promoção seguem pendentes |
| TB-EN-005 — E2E e evidências | Playwright/TypeScript; 52 casos Chromium, dez grupos isolados, captura móvel pontual, evidências por 30 dias e até uma repetição diagnóstica | Em andamento. Falta rastreabilidade integral dos 68 cenários/dez verificações, projetos Firefox/WebKit/móvel de homologação, bloqueio por instabilidade e smoke não destrutivo de produção |
| TB-EN-006 — Implantação e recuperação | Políticas aprovadas no planejamento | A fazer. Sem provisão de homologação/produção, runner de publicação, manifesto/registro executável, rotina de backup/alertas ou recuperação medida |

A contagem de 52 casos executáveis não tem a mesma granularidade dos 68 cenários candidatos. Não calcular porcentagem de cobertura dividindo esses números. A conclusão das nove histórias não substitui a revisão dos requisitos transversais.

## TB-EN-002: evidências por critério

| Critério do backlog | Evidência verificável |
| --- | --- |
| Compose, MariaDB, Nginx, redes, volumes e configuração local reproduzível | [Infra #2](https://github.com/AuronForge/turma-bolao-infra/pull/2) e [#3](https://github.com/AuronForge/turma-bolao-infra/pull/3), incorporados em develop. Compose e overlay versionados, .env/certificados fora do Git, instruções e comandos no helper local |
| Configuração validada e gateway HTTPS funcional | [CI Local infrastructure](https://github.com/AuronForge/turma-bolao-infra/actions/runs/52146415698): sete testes de guardas, init/config, nginx -t, inicialização e smoke TLS/Mailpit aprovados |
| Frontend/API na mesma origem, preservando /api/v1 | [MVP smoke TB-US-009](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52421335288): 52 casos através do gateway com frontend, backend, MariaDB e Mailpit reais |
| Aplicação e banco sem portas publicadas diretamente | compose.yaml publica somente gateway em 127.0.0.1; backend/frontend usam expose interno; banco sem ports; redes app/data internas. Nginx mantém /api/v1 e encaminha o frontend |
| Integração temporária separada e limpeza limitada | Cada um dos dez jobs E2E criou projeto/segredos/redes/volumes próprios e confirmou remoção de cinco contêineres, três redes e dois volumes. Helper recusa APP_ENV diferente de local e contexto Docker remoto; reset exige opção explícita |
| Desenvolvimento sem ambiente remoto compartilhado | Os comandos locais e as pilhas descartáveis de CI não dependem de Tunnel, homologação ou produção. O fechamento deste item não inclui provisionar esses ambientes |

A revisão usa artefatos incorporados e execuções existentes; não declara uma nova implantação local ou remota. O merge do presente registro formaliza o encerramento do TB-EN-002. E-mail real e operação permanecem em TB-EN-003/TB-EN-006.

## TB-EN-004: lacuna e correção

Antes desta revisão, API/image dependia somente de verify. A validação de schema rodava em outro workflow e uma falha de reversão SQL não era uma dependência formal da publicação da imagem.

O [backend #12](https://github.com/AuronForge/turma-bolao-backend/pull/12) passa a chamar schema.yml no mesmo commit por workflow_call e declara image.needs=[schema, verify]. O schema mantém workflow_dispatch para diagnóstico isolado, sem publicar imagem, e deixa de ter um gatilho adicional de PR. Não duplica o job de schema no PR. Mantém runners hospedados, permissões mínimas e bloqueio de publicação em forks. A execução manual de API também exige os dois gates.

### Prova negativa

- Commit de teste: `55b4622267eb13eeae4f974dbbbc22cd3d966f07`.
- [Execução controlada](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52433153871).
- Migração temporária: subida SELECT 1; reversão com SIGNAL SQLSTATE 45000 e mensagem intentional CI gate probe.
- verify: aprovado, com 300 testes da API, cobertura e build.
- schema / schema: reprovado na reversão SQL, após executar os 18 testes de integridade. O log identifica Reverse migration failed e a mensagem do probe.
- image: ignorado. Nenhuma imagem foi publicada por essa execução.
- O teste usa banco descartável e o teardown SQL remove esse banco mesmo após a falha.

O commit final remove o arquivo temporário. O diff para develop não contém migração adicional nem mudança de aplicação. Os commits de prova permanecem no histórico da branch; o estado a ser incorporado contém somente workflows e documentação.

### Prova positiva

- Head final do backend: `c5f53fcf2f7265474d365a84e49a1d13be3cd2e3`.
- [Execução final](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52433473132): aprovada.
- schema / schema: 18 testes SQL e ciclo dbmate aprovados; verify: 300 testes, lint, tipos, quatro métricas de cobertura acima de 96% e build aprovados.
- image: aprovado. Metadados dos jobs confirmam, em America/Sao_Paulo em 28/12/2026: schema terminou às 23:30:48, verify às 23:30:55 e image iniciou às 23:30:58, depois de ambos. A publicação terminou às 23:31:42.
- Digest publicado: `ghcr.io/auronforge/turma-bolao-backend@sha256:be213be3ed2a26f234899fa6f9d8af4ec42afd7ac97e42b22d30718e6fd77abc`.
- O diff final contém seis arquivos de workflows/documentação; nenhuma migração de teste ou alteração de aplicação.
- A imagem produzida por esse gate não substitui automaticamente a combinação selecionada no E2E e não executa deploy.

### Controles ainda abertos

A leitura dos metadados confirmou develop sem proteção nos quatro repositórios de implementação. Os quatro permitem merge commit e ainda oferecem squash/rebase. Os merges verificados das entregas usaram dois pais, conforme a política do projeto, mas essa política ainda não está imposta nas opções/proteções do GitHub.

Falta confirmar os recursos disponíveis no plano e aplicar/validar regras compatíveis: checks obrigatórios, revisão e merge commit no fluxo feature → develop → release → main e hotfix → main/develop. O novo nome de job de schema é `schema / schema`; verify e image mantêm seus nomes. Alterar o gate de publicação não configura automaticamente proteção de branch, bloqueio de merge nem gates de deploy.

## Demais habilitadores: trabalho remanescente

### TB-EN-001

O inventário de rotas foi realizado sobre o backend integrado `7e40d8405c9aadf56bfd9ded47a1561e3880826d`: as 31 operações declaradas nos dois OpenAPI possuem rota registrada. Trata-se apenas de registro HTTP, sem invocar banco ou certificar payloads/status/schemas. A evidência funcional continua nos testes reais de cada história. Revisão cruzada deve conferir requests/respostas/erros, headers, cursores, transações, modelo e os cenários técnicos, registrando divergências encontradas antes de fechar o item.

### TB-EN-003

A configuração atual restringe ambientes de teste à caixa local, exige credenciais SMTP em produção e usa TLS obrigatório no transporte de produção. Testes sintéticos de falha e inspeção de links já foram integrados. Falta escolher/configurar o serviço real e remetente/domínio, validar entrega/links/falhas antes da liberação e demonstrar acesso restrito à caixa de homologação. Não enviar mensagens reais ou inserir credenciais no Git para certificar esse item.

### TB-EN-005

A configuração atual tem somente o projeto Chromium. Há emulação pontual a 390 px nas jornadas e até uma repetição diagnóstica, mas ainda não há projetos completos de homologação Chromium/Firefox/WebKit/móvel nem um gate de promoção que reprove execução instável. Os 68 cenários e dez verificações precisam de destino rastreável por teste/camada e indicação explícita dos casos ainda parciais. Produção deve usar exclusivamente verificações não destrutivas; as suítes atuais criam/cancelam dados sintéticos e não devem ser apontadas para produção.

### TB-EN-006

Os dados e decisões operacionais ainda necessários são:

- Servidor, sistema operacional, recursos e caminhos; endereços distintos de homologação/produção; projetos, serviços, bancos, volumes e credenciais separados.
- Tunnel, políticas Cloudflare Access, pessoas autorizadas e credencial técnica de homologação; publicação do runner local, labels e permissões.
- Manifesto versionado com digests/configuração/migrações e execução manual com gates; registro automático e evidências de cada publicação. Promoção das mesmas imagens sem rebuild ou cópia de dados de homologação.
- Ferramenta/horário/caminhos de backup diário e pré-migração, expiração em sete dias e destinatário/meio de alerta. Detectar ausência de cópia válida nas últimas 24 horas.
- Procedimento e ensaio isolado de restauração, verificando dados e medindo ponto recuperável e tempo para as metas de RPO/RTO de até 24 horas. Repetir antes da primeira produção, mensalmente e após alterações do processo.
- Análise de compatibilidade de migrações para retorno à versão estável; restauração de banco permanece decisão separada. Evidências detalhadas por 30 dias e manifesto/histórico resumido durante a vida do projeto.

Credenciais serão mantidas no mecanismo de segredos adotado; o registro do projeto precisa somente dos nomes dos parâmetros e referências de configuração. A política continua com backups no próprio servidor no MVP; estudos de custos externos permanecem na próxima versão.

## Fontes e baselines

| Repositório | Commit integrado usado na revisão |
| --- | --- |
| Backend | `7e40d8405c9aadf56bfd9ded47a1561e3880826d` |
| Frontend | `aa0207c774a5becdef87960090b0c4c74bbb81ec` |
| Infraestrutura | `31596caa5f6ef5c174a7884142b358e348555127` |
| E2E | `279caede3e77192003d425e2d0e9a1085b5ef6ac` |
| Discovery | `6a4eec068304e7626c45717b8238a1202ab3e131` |

Referências: [critérios dos habilitadores](../backlog-mvp.md#habilitadores-técnicos), [planejamento aprovado](../planejamento-ci-cd.md), [execução local](../infra/ambiente-local.md), [entrega TB-US-009](tb-us-009.md), [workflows reutilizáveis](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) e [dependências entre jobs](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds).

## Acompanhamento

A planilha mantém as nove histórias concluídas e coloca o TB-EN-002 em revisão para encerramento. TB-EN-001/003/004/005 continuam em andamento; TB-EN-006 permanece a fazer. Pontos e agrupamentos continuam propostas. O total entregue permanece em 68/112 SP (60,7%): não somar os cinco pontos propostos do TB-EN-002 antes da integração deste registro, nem os pontos do TB-EN-004 por uma correção parcial.

Após revisar/incorporar os PRs desta etapa, confirmar o fechamento do TB-EN-002 e priorizar a revisão cruzada/rastreabilidade e perfis de homologação, enquanto os dados operacionais são definidos para e-mail e publicação/recuperação.

## Avanço do TB-EN-005 em 29/12/2026

O [pacote de perfis e qualificação](tb-en-005.md) é proposto no E2E #10. Acrescenta projetos desktop/móvel, controles de destino, smoke separado de produção com apenas GETs, mapeamento dos 78 itens e gate que reprova instabilidade ou resultados incompletos/de combinações diferentes. O discovery #23 existente incorpora o registro. Cinco coberturas parciais e a homologação real permanecem explícitas; TB-EN-005 continua em andamento e sem pontos entregues por esse avanço parcial.
