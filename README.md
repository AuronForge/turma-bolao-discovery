# Turma Bolão — Discovery

Repositório dedicado ao discovery, às decisões de produto e ao planejamento da solução Turma Bolão, da AuronForge.

## Revisão das alterações

Alterações de documentação são propostas em branch própria e submetidas por pull request para revisão antes de serem incorporadas à main. As orientações estão em [CONTRIBUTING.md](CONTRIBUTING.md).

## Estado do trabalho

Refinamento em andamento. A documentação distingue decisões confirmadas, propostas técnicas e pendências. Os cenários E2E são uma matriz candidata; não são testes implementados ou executados.

## Documentos

| Arquivo | Conteúdo |
| --- | --- |
| [Jornadas do MVP](docs/jornadas-mvp.md) | Nove jornadas e regras de produto confirmadas |
| [Cenários E2E](docs/cenarios-e2e-mvp.md) | 57 cenários funcionais candidatos e oito verificações técnicas propostas |
| [Pendências](docs/pendencias.md) | P01 a P05 resolvidas; refinamento técnico em andamento |
| [Backlog de evoluções](docs/backlog-evolucoes.md) | Expansões pós-MVP e intenção de cobrança futura |
| [Planejamento de CI/CD](docs/planejamento-ci-cd.md) | Contexto técnico confirmado e fluxos ainda propostos |

## Repositórios de implementação

- [Backend](https://github.com/AuronForge/turma-bolao-backend)
- [Frontend](https://github.com/AuronForge/turma-bolao-frontend)
- [Infraestrutura](https://github.com/AuronForge/turma-bolao-infra)
- [E2E](https://github.com/AuronForge/turma-bolao-e2e)

## Backlog no discovery

- [Jogos com mais dezenas](https://github.com/AuronForge/turma-bolao--discovery-/issues/1)
- [Integração com plataformas de pagamento](https://github.com/AuronForge/turma-bolao--discovery-/issues/2)

## Origem do material

As jornadas e os cenários foram recuperados do commit `843e22118a1840cf64bccedc3f43a253479699f9` da branch documental do repositório de infraestrutura. O [PR de origem](https://github.com/AuronForge/turma-bolao-infra/pull/1) foi fechado sem merge para concentrar o discovery neste repositório.

O prazo de pagamento fica fixo após a abertura. O prazo de envios pode ser prorrogado enquanto o bolão estiver aberto, com histórico e aviso na página; o encerramento continua definitivo. Modalidade e número do concurso ficam fixos após a abertura; para mudar esses campos, o organizador cria outro bolão. A data/hora do sorteio pode ser corrigida com histórico e aviso na página. O WhatsApp do organizador pode ser atualizado com histórico e aviso na página. As datas configuradas devem respeitar: prazo de envios menor ou igual ao prazo de pagamento, e prazo de pagamento anterior ao sorteio. Essa sequência também vale nas prorrogações e correções de datas. Divergências de nome ou WhatsApp no mesmo e-mail exigem conferência manual e observação antes da confirmação, preservando os dados originais. As parcelas individuais serão arredondadas para baixo em centavos, e o resíduo ficará com o organizador, destacado no demonstrativo. Sem participantes confirmados, o cálculo do rateio fica bloqueado. Sem jogos válidos premiados, registra-se Sem premiação com valores zerados. Jogos válidos premiados exigem valor positivo para rateio; valores negativos ou inválidos impedem concluir. P01 a P05 estão resolvidas; as propostas técnicas e o planejamento de CI/CD continuam em refinamento.
