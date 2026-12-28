# TB-US-004 — Abertura, compartilhamento e página pública

Situação em 28/12/2026: integrado em develop por merge commit nos três repositórios e registro documental em main pelo discovery #17. Não representa implantação de homologação/produção.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#7](https://github.com/AuronForge/turma-bolao-backend/pull/7) | POST /pools/{poolId}/opening, POST /pools/{poolId}/submission-closure e GET /public/pools/{publicCode}; abertura completa, condições públicas, encerramento e histórico atômicos |
| Frontend | [#4](https://github.com/AuronForge/turma-bolao-frontend/pull/4) | Revisão/confirmação de abertura e encerramento, compartilhamento e página pública responsiva com condições, avisos e contato atualizado |
| E2E | [#4](https://github.com/AuronForge/turma-bolao-e2e/pull/4) | Quatro novos cenários de publicação/fechamento e nove casos anteriores, em stacks isoladas |

A TB-US-003 foi integrada por merge commit: backend #6, frontend #3 e E2E #3 em develop; discovery #16 em main. O registro anterior foi atualizado com os commits de integração. A infraestrutura reutiliza o bundle validado; não há nova migração, nova permissão de pacote ou implantação nesta entrega.

## Comportamentos e decisões técnicas

- Abrir exige configuração obrigatória completa e envios <= pagamento < sorteio. DRAFT é o único estado inicial permitido; campos fixos continuam protegidos após abertura. Não foi adicionada antecedência mínima.
- O link estável é `/bolao/{publicCode}` na origem do frontend. Código público não autoriza consultas privadas. Cópia usa clipboard com seleção manual como alternativa.
- Publicação apresenta modalidade/concurso junto ao apelido, preço exato em reais, rateio, limite de jogos, prazos, Pix/favorecido, informações complementares, avisos e WhatsApp atual. Datas aparecem no fuso do navegador. Não consulta sessão, proprietário, participações, histórico privado ou observações financeiras.
- Rascunho/desconhecido retorna o mesmo 404 público; UUID inválido retorna 422. Respostas no-store; limite técnico 60/minuto/IP/rota. Na gestão, ações exigem sessão, Origin, CSRF e revisão positiva/segura; conflito 409 STALE_VERSION exige recarga e nova confirmação explícita. O catálogo de erros documenta POOL_NOT_DRAFT para nova abertura de bolão já publicado.
- No instante exato do prazo, os envios estão encerrados. A API verifica o relógio após obter o lock, incluindo espera que atravesse o vencimento, e revalida a sessão na transação. Abrir prazo vencido publica CLOSED e grava abertura/expiração juntos.
- O encerramento automático é materializado por consulta pública, detalhe/lista/histórico privado e antes de mudanças/ações. Há um único evento SYSTEM SUBMISSIONS_EXPIRED; occurredAt/effectiveAt indica o prazo e recordedAt indica a gravação. Não depende de job.
- A materialização pode preceder uma ação desatualizada: o fechamento de sistema permanece e a ação é recusada sem suas alterações, com X-Pool-Revision atual (PATCH 412; ações 409). Falha técnica no histórico reverte estado/evento juntos.
- Encerramento manual é definitivo, com confirmação explícita na interface e histórico SUBMISSIONS_CLOSED. Esse pré-requisito da TB-US-008 foi antecipado; não finaliza a conferência. A API não reabre envios por nova abertura, extensão, correção de sorteio ou alteração de contato.
- Prorrogação só ocorre antes do prazo vigente e com envios abertos; mantém pagamento fixo e publica aviso. Correções permitidas de sorteio/WhatsApp e edições de descrição/instruções preservam histórico; a página usa os dados atuais.
- A interface bloqueia publicação com edições não salvas, preserva campos editáveis em conflito e exige revisão. O relógio local deixa de apresentar envios abertos ao chegar ao prazo; a API permanece autoritativa. Atualizar condições consulta novos avisos/contato/estado.

## Evidências individuais

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 147 testes: 28 unitários/HTTP e 119 integrações MariaDB; lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52369794075) |
| Cobertura da API | Instruções 98,69%; branches 96,96%; funções 96,85%; linhas 99,71% | Gate de 85% em cada métrica |
| Schema | 18 cenários SQL aprovados; duas migrações existentes, 23 tabelas | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52369794058) |
| Interface | 65 testes; lint, tipos e build; instruções 99,55%, branches 96,57%, funções/linhas 100% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52370124867) |

MariaDB cobre campos obrigatórios, igualdade/limites de datas, concorrência, expiração observada por diferentes rotas, isolamento/CSRF, avisos, encerramento independente da ação recusada e rollback por falha no histórico. A espera por lock real atravessando o prazo também é exercitada. Testes da interface cobrem confirmação, conflito sem retry automático, cópia/fallback e prazo local.

## Integração e rastreabilidade

[Treze cenários Chromium aprovados](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52370448288): core com nove casos em 13,7s e public com quatro casos em 6,0s, sem retries na execução final. Cada job removeu seus cinco contêineres de serviços, três redes e dois volumes da stack descartável. Artifacts core `18081317092` e public `18081158413` disponíveis até 27/01/2027. A captura móvel foi revisada, incluindo ausência de rolagem horizontal.

Os quatro casos novos percorrem: publicação e visitante anônimo no celular; avisos/contato atual e encerramento manual; conflito de abertura com recarga/revisão; abertura vencida nas três modalidades; prorrogação e correção de datas sem reabrir envios. São quatro casos, com vários passos verificáveis. Os nove anteriores permanecem na regressão.

A execução usa dois grupos em stacks independentes: core (nove casos) e public (quatro). Isso preserva o isolamento dos testes e os limites de requisições da aplicação por IP, sem aumentar limites nem injetar cabeçalhos de confiança. Relatórios `mvp-evidence-core` e `mvp-evidence-public`, incluindo captura móvel sintética, são retidos por 30 dias. Cada job remove sua própria stack.

| Referência candidata | Cobertura deste recorte e limites |
| --- | --- |
| E2E-006, E2E-007, E2E-008 | Abertura/compartilhamento e edição após abertura na aplicação real; campos fixos e histórico também cobertos em MariaDB |
| E2E-046, E2E-047 | Prorrogação, avisos e encerramento permanente; aceitação de participações após extensão é TB-US-005 e reabertura da conferência é TB-US-008 |
| E2E-048, E2E-049 | Correção de sorteio/contato, avisos e página usando dados atuais; comprovante/PNG é TB-US-005 |
| E2E-050, E2E-051 | Igualdade e limites das datas, prorrogação/correção e preservação de prazos; verificações HTTP/MariaDB e E2E no recorte |
| E2E-064, E2E-066 | Conflito entre abas preservado da TB-US-003, conflito de abertura adicional e rollback real do histórico; demais ações futuras não são declaradas cobertas |

As referências da matriz de 68 cenários são candidatas; esta evidência não equivale à execução integral da matriz ou à homologação de todo o MVP.

## Combinação imutável

A combinação está em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/cf9ab339230c693dbea4935c98394ba7eb0f92f6/.ci/images.json). Migrações e configuração são extraídas das mesmas imagens testadas. Todas as imagens são privadas e fixadas por digest.

| Componente | Referência testada | Commit de origem da aplicação |
| --- | --- | --- |
| Backend | ghcr.io/auronforge/turma-bolao-backend@sha256:6e6fe7ef91b4ba4a3db078cfa92518803c2916f8b1dd205d2d3b7cb3e3bcbac1 | `d720313d4d45c53ea928cd101a2090dd00de56ad` |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:04936cbc14375b0b066045a79d970f7c83af5c5b4916eaed90dc699c097494ee | `40db94e21b802b2a3ac779bc1eef485ac0c68c35` |
| Infraestrutura | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 | `31596caa5f6ef5c174a7884142b358e348555127` |

## Continuidade

Integrações: backend `2fe6193c6c8e635b50520787de4dc008d6acd0b9`, frontend `7fc95b24a88dd125b100ce1e19d06759c139b4cb`, E2E `dd651cbb8271e0d1947aae9a4036a55dfb3f4975` e discovery `c7dd1ece4fe770217958d6715fa03896c293e765`. Continuidade na [TB-US-005](tb-us-005.md): envio de jogos e comprovante PNG, com idempotência, acesso específico e recuperação da imagem. Conferência, cancelamento, composição, rateio, e-mail de produção, regressão completa e preparação operacional continuam pendentes. As mesmas imagens devem ser promovidas somente após os gates aplicáveis; nenhum ambiente foi implantado por esta entrega.
