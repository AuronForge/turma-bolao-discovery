# TB-US-001 — Cadastro e ativação do organizador

Situação em 27/12/2026: implementado em PRs para develop, com validação integrada ainda pendente. Esta entrega não publica homologação/produção e não implementa login.

## Entregas para revisão

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#4](https://github.com/AuronForge/turma-bolao-backend/pull/4) | Fastify/MariaDB, três endpoints, validação, Argon2id, links e contadores transacionais, SMTP após resposta e histórico atômico |
| Frontend | [#1](https://github.com/AuronForge/turma-bolao-frontend/pull/1) | React/TypeScript, cadastro, ativação explícita, reenvio e erros/espera |
| Infraestrutura | [#3](https://github.com/AuronForge/turma-bolao-infra/pull/3) | apps-up, migrações sob lock, chave estável, proxy e limpeza da stack integrada; bundle privado sem segredos |
| E2E | [#1](https://github.com/AuronForge/turma-bolao-e2e/pull/1) | Três casos Chromium com aplicação real, captura de e-mail, imagens por digest e evidências por 30 dias |

Os PRs anteriores de base (backend #3 e infra #2) já foram integrados, assim como discovery #13. Os novos PRs desta tabela ainda exigem revisão e integração por merge commit. Atualizações do mesmo trabalho permanecem nesses PRs.

## Evidências obtidas

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API: lint, tipos, build e testes | 40 testes aprovados, incluindo 12 integrações em MariaDB; cobertura de instruções 98,27%, branches 98,94%, funções 95,34%, linhas 99,15% | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52146276149) |
| Schema SQL | 18 cenários de integridade aprovados | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52146276137) |
| Interface: lint, tipos, build e testes | 11 testes aprovados; instruções/funções/linhas 100%, branches 97,26% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52146283176) |
| Infraestrutura | Sete testes de guardas/limpeza, Compose/Nginx/TLS e publicação do bundle aprovados | [Infra CI](https://github.com/AuronForge/turma-bolao-infra/actions/runs/52146415698) |
| Smoke integrado | Bloqueado no download do bundle privado; testes de navegador ainda não executados | [Execução](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52146279259) |

O CI exige 85% em cada uma das quatro métricas de frontend/backend. Os testes de integração cobrem unicidade, concorrência, expiração, substituição de link, limites e rollback do histórico. Cobertura de código não equivale à aprovação de toda a matriz funcional.

A combinação de imagens está versionada em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/feature/TB-US-001-cadastro-ativacao/.ci/images.json). O teste extrai configuração do bundle e migrações da imagem do backend. Não há cópia paralela de aplicação nem serviços simulados.

## Acesso pendente e continuação

O GitHub confirmou o digest do bundle publicado; o pacote está privado e somente seu repositório de origem tem acesso pelo Actions. Para concluir o smoke é necessário conceder a AuronForge/turma-bolao-e2e leitura dos pacotes turma-bolao-infra-bundle, turma-bolao-backend e turma-bolao-frontend. A ampliação de acesso está pendente de autorização; visibilidade privada, ausência de escrita e uso de GITHUB_TOKEN temporário devem ser preservados.

Após a autorização: concluir os downloads, executar a stack real, corrigir eventuais falhas, registrar evidências e preparar os PRs para revisão. A próxima história funcional é TB-US-002 (login, sessão de no máximo uma hora/30 minutos de inatividade, saída e recuperação). Demais jornadas, serviço de e-mail de produção e preparação operacional permanecem no backlog.
