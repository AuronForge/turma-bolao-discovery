# TB-US-003 — Configuração dos bolões do organizador

Situação em 28/12/2026: integrado em develop por merge commit nos três repositórios; registro documental integrado em main pelo discovery #16.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#6](https://github.com/AuronForge/turma-bolao-backend/pull/6) | GET/POST /pools, GET/PATCH /pools/{poolId}, GET /pools/{poolId}/history; configuração, validações, isolamento e histórico/avisos atômicos |
| Frontend | [#3](https://github.com/AuronForge/turma-bolao-frontend/pull/3) | Meus bolões, listagem paginada, rascunhos, formulário completo, histórico e recuperação de conflitos |
| E2E | [#3](https://github.com/AuronForge/turma-bolao-e2e/pull/3) | Configuração no celular, conflito entre abas e isolamento entre organizadores, além dos seis casos de cadastro/acesso |

As histórias TB-US-001/TB-US-002 já foram integradas por merge commit. A infraestrutura reutiliza a configuração validada; as permissões de pacotes permanecem somente Read para o E2E. Não há nova migração, endpoint de preparação de testes ou implantação de ambiente nesta entrega.

## Comportamento e limites

- Rascunhos podem ser incompletos; estado/proprietário são definidos pelo servidor. O organizador lê e altera somente seus bolões; recurso alheio usa o mesmo 404 do inexistente.
- Configuração inclui as três modalidades, concurso/sorteio, apelido, descrição/instruções, preço, duas regras de rateio, limite inteiro de 1 a 10, prazos, Pix/favorecido e WhatsApp com DDD.
- Valores monetários são strings exatas de centavos, com até 18 dígitos. Datas RFC 3339 com offset são convertidas para UTC; pares presentes respeitam envios <= pagamento < sorteio. A interface apresenta reais e horários no fuso do navegador e envia somente campos alterados.
- Sessão, versão de credenciais, CSRF e propriedade são revalidados dentro da transação antes da escrita, serializando com logout/reset. Histórico e avisos pertencem à mesma gravação; falhas desfazem seus efeitos.
- GET/PATCH retornam ETag forte da representação; PATCH exige If-Match exato. Ausência retorna 428 e divergência retorna 412, inclusive validador fraco/lista/wildcard. PATCH vazio é recusado; valores já iguais preservam revisão/histórico.
- Conflito mantém as edições locais. Recarregar incorpora os demais valores atuais e preserva somente campos alterados que continuem editáveis; condições agora fixas são recarregadas do servidor. Exige revisão e novo salvamento, sem repetição automática.
- Após abertura, campos fixos são recusados mesmo com o mesmo valor. Descrição/instruções são editáveis com histórico. Sorteio/WhatsApp e prorrogação válida geram aviso atômico. Prorrogação exige OPEN, prazo ainda vigente e novo prazo posterior, sem mudar pagamento ou reabrir CLOSED.
- Abertura, página pública e materialização do encerramento automático são TB-US-004. Estados OPEN/CLOSED são fixtures dos testes MariaDB nesta história; o smoke atual percorre rascunhos pela aplicação real.

## Evidências

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 111 testes: 28 unitários/HTTP e 83 integrações MariaDB; lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52315208783) |
| Cobertura da API | Instruções 98,89%; branches 97%; funções 97,36%; linhas 99,67% | Gate de 85% em cada métrica |
| Schema | 18 cenários SQL aprovados | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52315208752) |
| Interface | 48 testes; lint, tipos e build; instruções 99,73%, branches 96,51%, funções/linhas 100% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52315677465) |

A integração MariaDB cobre propriedade, paginação, limites, valores exatos, datas, ETag, concorrência, histórico/avisos após abertura, rollback e redefinição concorrente com escrita. Os testes da interface incluem campos que ficam fixos entre a edição e o recarregamento de um conflito.

## Combinação e continuidade

[Nove cenários Chromium aprovados](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52316108206), sem repetição de casos na execução final. Relatório registration-evidence retido por 30 dias. Limpeza completa dos cinco contêineres de serviços, três redes e dois volumes da stack descartável.

A combinação imutável está em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/c293525397fab6b3f9c3303b8fd6373d80402a4c/.ci/images.json). Migrações e configuração são extraídas das mesmas imagens usadas no teste. O commit seguinte ao build validado do backend altera somente o README; o frontend foi validado na imagem final do ajuste de conflitos.

| Componente | Referência testada |
| --- | --- |
| Backend | ghcr.io/auronforge/turma-bolao-backend@sha256:259e358aa31e3e1b233bd63fdfc1f170dbc74d3110117b083547129681b485de |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:e05d1abb348eb456858bd0f11cc16c5e65944354a9b72e2bbc4d8279bcf2a544 |
| Infraestrutura | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 |

O smoke cobre o recorte de configuração com a aplicação real, preservando os casos anteriores de cadastro/acesso. Não equivale à matriz completa de homologação.

Integrações: backend `02f3f8af478b76e1b4c6cf36cac940b412299c7f`, frontend `2e78bbd11d1287cb3310377f47b138475539cbe2`, E2E `77336fd12bbead6e4b04f7686e822924f8af0758` e discovery `eabc9a0f16bcdc03bb120807968c0b9af0c070c8`. A continuidade está na [TB-US-004](tb-us-004.md). As demais jornadas, e-mail de produção, regressão completa e operação de homologação/produção permanecem no backlog.
