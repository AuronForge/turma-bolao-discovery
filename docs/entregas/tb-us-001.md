# TB-US-001 — Cadastro e ativação do organizador

Situação em 27/12/2026: implementado e validado em PRs para develop, preparado para revisão e integração. Esta entrega não publica homologação/produção e não implementa login.

## Entregas para revisão

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#4](https://github.com/AuronForge/turma-bolao-backend/pull/4) | Fastify/MariaDB, três endpoints, validação, Argon2id, links e contadores transacionais, SMTP após resposta e histórico atômico |
| Frontend | [#1](https://github.com/AuronForge/turma-bolao-frontend/pull/1) | React/TypeScript, cadastro, ativação explícita, reenvio e erros/espera |
| Infraestrutura | [#3](https://github.com/AuronForge/turma-bolao-infra/pull/3) | apps-up, migrações sob lock, chave estável, proxy e limpeza da stack integrada; bundle privado sem segredos |
| E2E | [#1](https://github.com/AuronForge/turma-bolao-e2e/pull/1) | Três casos Chromium com aplicação real, captura de e-mail, imagens por digest e evidências por 30 dias |

Os PRs anteriores de base (backend #3 e infra #2) já foram integrados, assim como discovery #13. Os novos PRs desta tabela estão prontos para revisão e exigem integração por merge commit. Atualizações do mesmo trabalho permanecem nesses PRs.

## Evidências obtidas

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API: lint, tipos, build e testes | 40 testes aprovados, incluindo 12 integrações em MariaDB; cobertura de instruções 98,27%, branches 98,94%, funções 95,34%, linhas 99,15% | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52146276149) |
| Schema SQL | 18 cenários de integridade aprovados | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52146276137) |
| Interface: lint, tipos, build e testes | 11 testes aprovados; instruções/funções/linhas 100%, branches 97,26% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52146283176) |
| Infraestrutura | Sete testes de guardas/limpeza, Compose/Nginx/TLS e publicação do bundle aprovados | [Infra CI](https://github.com/AuronForge/turma-bolao-infra/actions/runs/52146415698) |
| Smoke integrado | Três cenários Chromium aprovados, sem repetição de casos; stack real e limpeza completa aprovadas | [E2E CI — tentativa 2](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52146696735/attempts/2) |

O CI exige 85% em cada uma das quatro métricas de frontend/backend. Os testes de integração cobrem unicidade, concorrência, expiração, substituição de link, limites e rollback do histórico. Cobertura de código não equivale à aprovação de toda a matriz funcional.

A combinação de imagens está versionada em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/5a2e634c460cb2a4d036c9c482a7b54efb2ddb36/.ci/images.json). O teste extrai configuração do bundle e migrações da imagem do backend. Não há cópia paralela de aplicação nem serviços simulados.

## Acesso e continuação

Foi concedida ao Actions de AuronForge/turma-bolao-e2e a função Read nos três pacotes: turma-bolao-infra-bundle, turma-bolao-backend e turma-bolao-frontend. Os pacotes continuam privados, com uso de GITHUB_TOKEN temporário e sem escrita para o consumidor.

O smoke de 27/12/2026 executou cadastro pela interface, captura do e-mail, remoção do fragmento da URL, ativação explícita e rejeição do uso repetido. Também verificou erro de senha e resposta genérica/intervalo de reenvio. Os três casos passaram na primeira execução de cada teste, em 2,6 segundos, após a preparação da stack. A falha anterior ocorreu no download do pacote, antes dos testes, e foi resolvida pela permissão de leitura.

O artefato registration-evidence está disponível na execução do E2E e é retido por 30 dias. A limpeza removeu os cinco contêineres de serviços, três redes e dois volumes do projeto de teste. Os demais cenários da matriz seguem nas respectivas histórias; este smoke não equivale à regressão completa de homologação.

A próxima ação é revisar e integrar estes PRs por merge commit em develop. Depois, seguir para TB-US-002 (login, sessão de no máximo uma hora/30 minutos de inatividade, saída e recuperação). Demais jornadas, serviço de e-mail de produção e preparação operacional permanecem no backlog.
