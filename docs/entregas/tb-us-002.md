# TB-US-002 — Acesso e recuperação do organizador

Situação em 27/12/2026: implementado e validado em PRs para develop, prontos para revisão e integração. Nenhum ambiente é publicado por esta entrega.

## Entregas para revisão

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#5](https://github.com/AuronForge/turma-bolao-backend/pull/5) | Seis operações restantes do contrato de acesso; cookie seguro, sessão no MariaDB, limites de login, recuperação e revogação atômica |
| Frontend | [#2](https://github.com/AuronForge/turma-bolao-frontend/pull/2) | Telas /entrar, /conta, /recuperar e /redefinir; CSRF em memória, atividade explícita, tratamento de erros/espera e novo login após reset |
| E2E | [#2](https://github.com/AuronForge/turma-bolao-e2e/pull/2) | Três novos cenários Chromium e preservação dos três cenários de cadastro; combinação privada por digest |

A TB-US-001 foi integrada antes desta história. A infraestrutura reutiliza o bundle validado e o acesso Read já concedido ao Actions do E2E. Todos os PRs de implementação usam develop como base e integração por merge commit.

## Comportamentos entregues

- Sessão opaca no cookie __Host-tb_session: HttpOnly, Secure, SameSite=Lax, Path=/ e sem Domain. O segredo de 32 bytes aleatórios é persistido somente em digest.
- Limites de uma hora absoluta e 30 minutos de inatividade são verificados no servidor; no instante exato do prazo a sessão já é inválida. Consulta não registra atividade. Interação visível no frontend registra atividade no máximo uma vez por minuto, sem heartbeat ou polling.
- Alterações da sessão exigem origem exata e CSRF da sessão. Logout já inválido é idempotente e limpa o cookie.
- Quinta falha em janela de 15 minutos inicia pausa de 15 minutos, também para endereço sem conta ativa; recusas não estendem a pausa. Sucesso/fim da pausa reiniciam a contagem.
- Recuperação mantém resposta genérica, intervalo de 60 segundos/cinco por hora independente de ativação, link de 30 minutos/uso único e geração separada.
- Redefinição grava senha/versão, consumo do link, revogação de todas as sessões e histórico atomicamente. Senha antiga e sessão de versão anterior são recusadas, inclusive sob concorrência. Não há login automático.
- A captura SMTP permanece local nos testes; falha do provedor preserva as credenciais e permite reemissão explícita. As tabelas existentes atendem ao recorte, sem alteração de migrações.

## Evidências individuais

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 62 testes (28 unitários/HTTP e 34 integrações MariaDB), lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52183897507) |
| Cobertura da API | Instruções 98,64%; branches 97,07%; funções 95,31%; linhas 99,52% | Gate de 85% em cada métrica |
| Schema SQL | 18 cenários de integridade aprovados | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52183897496) |
| Interface | 28 testes, lint, tipos e build aprovados; instruções/funções/linhas 100%, branches 96,23% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52183899698) |

Os testes MariaDB incluem expiração exata, contagem/janelas de login, CSRF, consumo concorrente, substituição/expiração do reset, falha SMTP, rollback de login/logout/reset e concorrência de redefinição contra login/atividade. Cobertura de código não equivale à aprovação da matriz completa.

## Combinação integrada

As versões imutáveis estão em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/b49435f8703748ce857791a9ead2d6bae1e199ba/.ci/images.json). Backend e frontend foram gerados após seus checks; os commits seguintes nesses dois PRs alteram somente a documentação. O E2E extrai a configuração do bundle e migrações da mesma imagem do backend testado.

| Componente | Referência testada |
| --- | --- |
| Backend | ghcr.io/auronforge/turma-bolao-backend@sha256:06eb1b311164d237cdb3b9268abeaca3813a59c42632028c86abb42d556fcbb9 |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:3572dda46db6ef006454aa7db2b23155b1e553d8ccbbbfb985ec82dffcd372dd |
| Infraestrutura | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 |

[Smoke integrado aprovado](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52184180951): seis cenários Chromium passaram sem repetição de casos na execução final. O fluxo verificou os atributos do cookie e a restauração sem atividade, revogação de duas sessões após redefinição, uso único do link e pausa da quinta falha. Os três cenários anteriores de cadastro também passaram. O artefato registration-evidence é retido por 30 dias; a limpeza removeu os cinco contêineres de serviços, três redes e dois volumes da stack descartável.

## Continuação

Revisar e integrar os PRs por merge commit. A próxima história é TB-US-003, configuração dos bolões do organizador. As demais jornadas e a operação de homologação/produção permanecem no backlog; o smoke não substitui a regressão completa nos navegadores previstos.
