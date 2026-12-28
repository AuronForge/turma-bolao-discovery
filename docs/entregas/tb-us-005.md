# TB-US-005 — Participação pública e comprovante PNG

Situação em 28/12/2026: integrado por merge commit em develop; documentação integrada em main pelo discovery #18. Não representa implantação de homologação/produção nem conclusão de todo o MVP.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#8](https://github.com/AuronForge/turma-bolao-backend/pull/8) | Registro/recuperação pública, jogos e reservas, contatos originais/divergência, total exato, resumo imutável e PNG protegido |
| Frontend | [#5](https://github.com/AuronForge/turma-bolao-frontend/pull/5) | Seleção/revisão, sessão da aba para recuperação, resumo, download e regeneração de PNG e contato atualizado |
| E2E | [#5](https://github.com/AuronForge/turma-bolao-e2e/pull/5) | Dez casos novos e 13 anteriores em stacks isoladas; seis PNGs e capturas móveis sintéticos |

A TB-US-004 foi integrada por merge commit, contendo os heads revisados: backend #7 (`2fe6193c6c8e635b50520787de4dc008d6acd0b9`), frontend #4 (`7fc95b24a88dd125b100ce1e19d06759c139b4cb`), E2E #4 (`dd651cbb8271e0d1947aae9a4036a55dfb3f4975`) e discovery #17 (`c7dd1ece4fe770217958d6715fa03896c293e765`). O registro anterior foi atualizado. Não há nova migração nem mudança no bundle de infraestrutura; fontes/fontconfig fazem parte da imagem do backend.

Merges da TB-US-005 confirmados: backend #8 (`ca9bc64aaedc9a0403d27d14cf9a332330224d76`), frontend #5 (`f0358bdc0feadf7da8cb175b06b4103efffed8dd`), E2E #5 (`41a0f5404d4a0d87265b34f2ee893527b83bb3af`) e discovery #18 (`42eb5f120219dc4779232a16473558c0ffd06a16`). Evidências abaixo são históricas deste recorte; a [TB-US-006](tb-us-006.md) registra os fluxos subsequentes.

## Comportamentos e limites

- Participação sem conta/confirmação de e-mail; nome, WhatsApp com DDD e e-mail obrigatórios. Cada bolão usa sua modalidade e limite de um a dez jogos simples: Mega-Sena seis dezenas de 1 a 60, Lotofácil quinze de 1 a 25, Quina cinco de 1 a 80. Inteiros/distintos e combinações distintas no próprio envio.
- O servidor recalcula o total com BigInt usando o preço fixado; cliente não envia preço/total/situação. Total acima do teto técnico de 18 dígitos é recusado sem escrita. Resumo original inclui ID, instante, participante, condições, jogos e situação emitida PENDING, sem revelar a situação financeira atual.
- E-mail usa trim/minúsculas apenas para agrupamento no bolão; pontos/sufixos + permanecem. Contatos originais são preservados. Primeiro nome após trim e dígitos do telefone definem referência; divergência posterior é aceita/sinalizada no modelo. Sua conferência/visualização de gestão é TB-US-006.
- Combinação canônica ignora ordem das dezenas e é reservada para o participante no bolão enquanto pendente/confirmada. Outros e-mails/bolões são independentes. Cancelados permitem reutilização quando a reserva é liberada; o fluxo de cancelamento é TB-US-007.
- A transação bloqueia o agregado e verifica replay antes de prazo/validação/repetição. Mesma chave/segredo/corpo canônico retorna o mesmo recibo com 200, inclusive após fechamento, cancelamento ou finalização. Corpo diferente retorna 409 IDEMPOTENCY_CONFLICT; segredo incorreto e recurso fora do escopo retornam 404 genérico antes de revelar erros do corpo.
- Canonicalização v1 ordena chaves de objetos e preserva arrays/textos. O banco mantém somente digests SHA-256 da credencial e corpo canônico. Criação grava participante, recibo, jogos, reservas, digests, revisão e PARTICIPATION_SUBMITTED juntos; falhas revertem tudo. Não existe edição pública de jogos nem busca pública por e-mail.
- Nova gravação exige OPEN e relógio depois do lock anterior ao prazo; no instante exato já está encerrado. Fechamento por prazo persiste mesmo quando o novo envio é recusado, sem participação parcial. Testes incluem espera por lock atravessando o vencimento.
- POSTs públicos exigem Origin exata, chave UUID v4/segredo específico conforme operação e aceitam JSON até 64 KiB, com limite técnico de 30/minuto/IP/rota. Segredo não aparece em URL, DOM, PNG ou logs da aplicação.
- A interface gera UUID/32 bytes aleatórios via Web Crypto e grava chave/segredo/corpo em sessionStorage antes de enviar. Falha de armazenamento impede o POST. Falha incerta mantém os mesmos dados; recuperação é explícita, inclusive após reload e fechamento, sem gerar outra chave. Respostas definitivas de validação/duplicidade permitem correção explícita.
- PNG é uma operação separada sobre o resumo imutável. Falha retorna IMAGE_GENERATION_FAILED e mantém resumo/ID; regeneração não cria participação. Renderização usa sharp 0.35.6, fontes DejaVu, largura 1080 px, texto escapado e quebra sem hifenização automática de dados. Horários declaram America/Sao_Paulo.
- O contato do WhatsApp é atualizado pela página após gerar a imagem, sem reescrever o snapshot. A pessoa baixa o PNG e encaminha manualmente a imagem e o comprovante de pagamento. Fazer outro envio remove a recuperação anterior da aba após orientar a guardar o PNG/ID.

## Evidências

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 191 testes: 33 unitários/HTTP/imagem e 158 integrações MariaDB; lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52381017357) |
| Cobertura da API | Instruções 98,64%; branches 96,47%; funções 97,46%; linhas 99,77% | Gate de 85% em cada métrica |
| Schema | 18 cenários SQL; duas migrações existentes, 23 tabelas | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52381017421) |
| Interface | 96 testes; lint, tipos e build; instruções 99,38%, branches 96,21%, funções/linhas 100% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52379738312) |
| Integração | 23 cenários Chromium; nove core, quatro public e dez participation | [MVP smoke](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52381523574) |

Os testes MariaDB exercitam as três modalidades, inválidos/tampering, limites/overflow, normalização, divergência, duplicidade, escopo, replay/corpo canônico, concorrência, prazo exato/espera por lock, rollback nas tabelas de jogos/reservas/chaves/histórico e proteção/falha de imagem. Confirmado/cancelado/finalizado são fixtures para compatibilidade, sem implementar os fluxos futuros.

A regressão preserva as jornadas anteriores e usa aplicações reais, gateway, MariaDB e Mailpit. Perda de resposta é simulada no navegador depois do 201 real; indisponibilidade do PNG é simulada depois da renderização real. Ambos recuperam o mesmo ID sem novo registro. Não há endpoint de preparação/falha na aplicação nem envio real de mensagem/pagamento.

Seis PNGs de um/dez jogos por modalidade foram conferidos quanto a conteúdo e legibilidade, junto ao download pelo celular e ausência de rolagem horizontal. A revisão visual removeu a hifenização automática que podia acrescentar caracteres em e-mails longos. Nomes/IDs/contatos nos artifacts são sintéticos.

A execução final passou sem retries: core com nove casos em 11,6s, public com quatro em 5,9s e participation com dez em 26,3s. Artifacts mvp-evidence-core `18086317100`, mvp-evidence-public `18086216627` e mvp-evidence-participation `18085374421`, disponíveis até 27/01/2027. Cada job concluiu também a limpeza de sua stack.

Cada job usa sua stack e os limites reais da aplicação, sem aumentar limites nem injetar cabeçalhos de confiança. Trace de rede é desativado no spec de recibos para não persistir credenciais sintéticas; relatório, capturas e PNGs permanecem por 30 dias. Cada stack remove seus cinco contêineres, três redes e dois volumes.

## Rastreabilidade dos cenários candidatos

| Referências | Evidência neste recorte e limites |
| --- | --- |
| E2E-009, E2E-012, E2E-021, E2E-023 | Seis casos reais de um/dez jogos, nas três modalidades, sem login; resumo, total e PNG baixado |
| E2E-010, E2E-011, E2E-020 | Validações/limites na interface, HTTP/MariaDB e geração nos limites; não aceita valores derivados do cliente |
| E2E-013, E2E-014, E2E-063 | Agrupamento, contatos originais, máscara/divergência e preservação de pontos/+ em MariaDB; conferência de gestão pendente na TB-US-006 |
| E2E-015 a E2E-019 | Duplicidade interna/ativa, escopos e compatibilidade de reservas; novo envio/correção no navegador; cancelamento real é TB-US-007 |
| E2E-022, E2E-025, E2E-067 | Resposta perdida/reload, privacidade entre abas e regeneração de PNG sem duplicação na aplicação real |
| E2E-024 | Sem rota pública de edição; corpo alterado em replay é recusado; cancelamento e novo envio por esse fluxo são TB-US-007 |
| E2E-031 | Prazo exato/lock em MariaDB e formulário revisado antes do encerramento no navegador; prorrogação mantém seu recorte validado na TB-US-004 |
| E2E-043, E2E-049 | Link de WhatsApp atual após a imagem, snapshot original preservado e encaminhamento manual; sem envio de mensagem real |

As referências identificam contribuição dos testes à matriz de 68 cenários, sem declarar execução integral de cada candidato ou homologação de todo o MVP.

## Combinação imutável

A combinação está em [.ci/images.json](https://github.com/AuronForge/turma-bolao-e2e/blob/1e55253a23dd6b3e530f090b8705bfc3321ccf19/.ci/images.json). Configuração e migrações são extraídas das mesmas imagens. Sem rebuild entre teste e eventual promoção após os gates operacionais.

| Componente | Referência testada | Referência do código revisado |
| --- | --- | --- |
| Backend | ghcr.io/auronforge/turma-bolao-backend@sha256:b976dbddb08e46bc8d6e24dcee7b1230608c0f8fa3709a29d7d7aee206de4874 | `260675f60cd54cd79e0fa95c504b988ee32f6be1` |
| Frontend | ghcr.io/auronforge/turma-bolao-frontend@sha256:fe36ce2902a024fdda23a7429a452d984a6c2a78ebe6e8e49f20e261efbb588b | `c9c92b0ec65a0ddf919d82a78e98934ea378e200` |
| Infraestrutura | ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835 | `31596caa5f6ef5c174a7884142b358e348555127` |

## Continuidade

Após a integração, a TB-US-006 implementa conferência de pagamentos e divergências, conforme seu registro próprio. Cancelamento, finalização/reabertura de conferência, apuração/rateio, e-mail de produção, regressão completa e preparação operacional continuam no backlog. Nenhum ambiente foi implantado por esta entrega.
