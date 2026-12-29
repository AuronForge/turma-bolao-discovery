# TB-US-009 — Apuração e rateio

Situação em 28/12/2026: concluída e integrada por merge commit nos quatro PRs. Checks individuais e integração no navegador aprovados. Não representa implantação de homologação/produção ou fechamento dos habilitadores.

## Entregas

| Frente | PR | Escopo |
| --- | --- | --- |
| Backend | [#11](https://github.com/AuronForge/turma-bolao-backend/pull/11) | Resultado, classificação, rateio exato e versões históricas |
| Frontend | [#9](https://github.com/AuronForge/turma-bolao-frontend/pull/9) | Entrada/revisão manual, demonstrativo, histórico e recuperação explícita |
| E2E | [#9](https://github.com/AuronForge/turma-bolao-e2e/pull/9) | Dez cenários novos sobre imagens verificadas, além dos 42 anteriores |
| Discovery | Este PR para main | Contratos, rastreabilidade, evidências e integração da TB-US-008 |

A TB-US-008 está integrada por merge commit: backend #10 (`49c496a3d4380cd91d208b2f9d5f202794a7e4a2`), frontend #8 (`a44ceae99e21e2e313d59830a1114a29e68f896a`), E2E #8 (`f9a308716d3206a2dacf8fff44e3a73f30e2e108`) e discovery #21 (`93447209da2b9f1248f7683cd6fa740058f0422b`). Cada merge tem dois pais e contém o head revisado. A planilha registrou essa conclusão antes desta história.

## Contrato e escolhas técnicas

Reutiliza três operações do contrato de referência: POST /pools/{id}/apportionments, GET da lista e GET do detalhe por ID. Completa 22 operações de domínio e 31 incluindo acesso. Não acrescenta schema, migração, dependência ou infraestrutura. O catálogo OpenAPI acrescenta NO_PRIZE_VALUE_CONFLICT para o valor positivo incompatível com Sem premiação; regras de produto permanecem as aprovadas em J09.

- POST exige conferência FINALIZED, compositionVersion vigente, sessão/propriedade, Origin exata, CSRF e revisão observada. Mantém JSON até 64 KiB e 60 chamadas/minuto/IP/rota. Valida modalidade coincidente, quantidade, faixa e unicidade das dezenas.
- Somente jogos incluídos na composição são classificados. Mega-Sena: 4/5/6; Lotofácil: 11/12/13/14/15; Quina: 2/3/4/5. Os demais jogos confirmados ficam com prizeTier null; cancelados são excluídos. Não consulta resultado externo.
- Membros elegíveis, jogos e regra vêm do snapshot. Igual usa peso um por e-mail; proporcional soma os jogos confirmados daquele e-mail. Todos os elegíveis compartilham, inclusive autores sem jogo premiado. Organizador participante entra uma vez na composição.
- Valores são strings canônicas de centavos até 18 dígitos. BigInt calcula floor(total × peso / soma dos pesos); total menos parcelas é o resíduo destacado para o organizador. Algoritmo persistido: integer-floor-v1. Sem elegíveis, bloquear sem atribuir valor ao organizador. Sem premiados, zero/omissão gera NO_PRIZE com parcelas/resíduo zero. Havendo premiados, exigir positivo. Não usa ponto flutuante ou rateio automático do resíduo.
- Cada cálculo válido gera novo ID. Correção de resultado/valor marca a anterior CURRENT como SUPERSEDED e guarda referência ao sucessor/horário, preservando inputs/outputs. Reabrir invalida somente a vigente; nova finalização exige nova versão da composição. A validação desta história usa apurações reais, complementando a fixture histórica da TB-US-008.
- Apuração, parcelas, classificações, ponteiro, revisão e APPORTIONMENT_CREATED são atômicos sob o lock compartilhado do agregado. Tempo/sessão são revalidados depois de espera. Conflito exige recarga, sem sobrescrever a primeira gravação válida. Falha reverte inclusive a validade da anterior.
- GETs leem cálculos persistidos, sem reconstrução pelos comprovantes atuais. Lista por created_at/id decrescentes, cursor vinculado ao proprietário/bolão, padrão 20/máximo 100. Empates de horário não duplicam/omitem registros na paginação. Vigência vem da validade/ponteiro, sem inferir sucessão por ID. X-Pool-Revision acompanha os dados da mesma transação.
- Tela informa dezenas e reais com vírgula decimal. Validação ocorre antes da revisão e novamente no servidor. Declaração manual e segunda confirmação mostram resultado, composição, regra, valor e apuração a substituir. Detalhe mostra parcelas, pesos, classificações, responsável, horário, resíduo e link para a composição original. Distingue vigente, substituída e invalidada.
- Leituras/paginação combinam revisões iguais. Conflito, resposta inesperada ou perda de resposta bloqueia escrita até recarregar e conferir o histórico; campos são mantidos e declarações limpas. Não repete ações, não faz polling nem armazena dados privados no navegador. 401 usa o fluxo de acesso existente. Pagamentos dos prêmios e comunicação pelo WhatsApp continuam manuais.

## Evidências

| Verificação | Resultado | Execução |
| --- | --- | --- |
| API | 300 testes: 33 unitários/HTTP/imagem e 267 integrações MariaDB, incluindo 37 novos; lint, tipos e build aprovados | [API CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52420706331) |
| Cobertura API | Instruções 98,77%; branches 96,75%; funções 98,30%; linhas 99,83% | Gate de 85% em cada métrica |
| Schema | 18 cenários SQL, duas migrações existentes e 23 tabelas | [Schema CI](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52420706289) |
| Frontend | 189 testes, incluindo 36 novos; lint, tipos e build aprovados. Cobertura: 98,99% / 96,83% / 99,38% / 100% | [Frontend CI](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52420716793) |
| Integração | 52 casos Chromium aprovados em dez grupos isolados, sem retries | [MVP smoke](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52421335288) |

Os 37 casos MariaDB adicionais verificam todas as faixas/modalidades, igualdade/proporção, agrupamento, cancelados excluídos, participantes sem jogo premiado, cota regular do organizador, resíduo zero/positivo, teto de 18 dígitos, Sem premiação, entradas e estados inválidos, histórico, paginação com horários iguais, sessão/isolamento, CSRF/revisão, concorrência cálculo/cálculo e cálculo/reabertura. Gatilhos sintéticos em apuração, parcelas, classificações, ponteiro e histórico comprovam rollback integral, incluindo restauração da validade anterior.

Os 36 testes de interface cobrem conversão/formatação exata, validações, bloqueios, declaração/revisão, transporte e cabeçalhos, demonstrativo, histórico/paginação, versões incompatíveis, Sem premiação, correção, 401/404, resultados malformados, conflito e perda de resposta, preservação de campos e descarte de resultados após sair da tela. Não são prova isolada da integração entre aplicações; esta usa o smoke real acima.

A integração concluiu nove casos core, quatro public, dez participation, sete payments, cinco cancellation, quatro conference, três versions, quatro payout, três results e três payout-history. Os dez jobs passaram e removeram cada um seus cinco contêineres, três redes e dois volumes. A inspeção visual das capturas de revisão, demonstrativo vigente e histórico a 390 px confirmou legibilidade e ausência de rolagem horizontal. Trace de rede permanece desativado nas jornadas com segredos de recibo; relatórios e capturas sintéticas são retidos por 30 dias.

A correção real alterou resultado e valor, preservou o cálculo anterior, invalidou a vigente por reabertura e produziu nova apuração sobre composição versão dois. O teste de perda de resposta grava no servidor antes de interromper a resposta no navegador e confirma um único POST/apuração após recarregar.

## Rastreabilidade dos critérios

| Cenários de referência | Evidência no recorte |
| --- | --- |
| E2E-030, 036, 054 | Composição/cancelados, pré-finalização e ausência de elegíveis: MariaDB, interface e grupo payout |
| E2E-038 | Todas as faixas e abaixo da faixa nas três modalidades: MariaDB e grupo results |
| E2E-039, 040 | Agrupamento de vários comprovantes e duas regras de peso: MariaDB e grupo payout |
| E2E-041 | Centavos exatos, resíduo zero/positivo e organizador participante: MariaDB, interface, payout/results |
| E2E-037, 042 | Correção de resultado/valor, histórico, reabertura e nova composição: MariaDB e payout-history |
| E2E-055 a 057 | Sem premiação, valor positivo exigido e valor inválido: MariaDB, interface e payout |
| E2E-043 | Orientações manuais de pagamento/comunicação; teste não envia WhatsApp |

Os 68 cenários candidatos e dez verificações técnicas permanecem a matriz de referência. Cobertura distribuída entre camadas não declara automaticamente que toda a matriz foi executada ou homologada.

## Combinação reproduzível

Heads revisados:

- Backend: `c403188531a210cc69d37347e5743ca444f53dda`.
- Frontend: `c25dd962c0d6522569152c5f271c9c749702fa6d`.
- E2E: `5991b2cddbd92d13fd16f952e22433403194d257`.

Imagens privadas fixadas em .ci/images.json:

- Backend: `ghcr.io/auronforge/turma-bolao-backend@sha256:20c5c27d3acfae0cdf07f1f5e7b5170b84e99855f3e48e949001a1c8e936b3e0`.
- Frontend: `ghcr.io/auronforge/turma-bolao-frontend@sha256:5e07180b644aca793dc6ad00e6a57b5e8ceb0849e642fbe83897c5f8747a6bee`.
- Infraestrutura, sem mudança: `ghcr.io/auronforge/turma-bolao-infra-bundle@sha256:c43cee68bc36dc4e01d8410729dd729142a7a23b5de535771527195aaa9fd835`.

## Acompanhamento e próximo trabalho

A planilha mantém TB-US-001 a TB-US-008 concluídas e registra TB-US-009 em revisão. Estimativas e agrupamento de épicos continuam propostas: 60/68 SP das histórias entregues e 60/112 SP incluindo habilitadores. Não somar os oito pontos da TB-US-009 antes dos merges confirmados.

Depois da integração, verificar critérios remanescentes dos seis habilitadores e a rastreabilidade da matriz. E-mail de produção, revisão cruzada e preparação operacional continuam pendentes. Nenhum ambiente foi publicado nesta entrega.

## Integração confirmada

Backend #11: `7e40d8405c9aadf56bfd9ded47a1561e3880826d`; frontend #9: `aa0207c774a5becdef87960090b0c4c74bbb81ec`; E2E #9: `279caede3e77192003d425e2d0e9a1085b5ef6ac`; discovery #22: `6a4eec068304e7626c45717b8238a1202ab3e131`. Os merges têm dois pais e contêm os heads revisados. A planilha registra as nove histórias funcionais concluídas, com 68/68 SP propostos; o MVP incluindo habilitadores permanece com 68/112 SP (60,7%) até seus respectivos encerramentos.
