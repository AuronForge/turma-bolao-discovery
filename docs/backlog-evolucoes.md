# Backlog de evoluções

Os itens abaixo são posteriores ao MVP. A prioridade e a versão numérica de entrega ainda não foram definidas; EVOL-005 já tem o estudo de custos previsto para a próxima versão. O trabalho do MVP está no [backlog inicial de entrega](backlog-mvp.md).

## EVOL-001 — Jogos com mais dezenas

Acompanhamento: [discovery #1](https://github.com/AuronForge/turma-bolao-discovery/issues/1).
Origem: [backend #1](https://github.com/AuronForge/turma-bolao-backend/issues/1).

## Decisão de escopo do MVP

O MVP terá somente Mega-Sena, Lotofácil e Quina, com um concurso por bolão e apenas apostas simples:

| Modalidade | Quantidade de dezenas por jogo no MVP |
| --- | ---: |
| Mega-Sena | 6 |
| Lotofácil | 15 |
| Quina | 5 |

O organizador define o valor por jogo de cada bolão. Essa decisão não inclui suporte a jogos com mais dezenas no MVP.

## Evolução solicitada

Registrar no backlog a expansão para jogos com mais dezenas nas três modalidades do MVP.

**Horizonte:** pós-MVP.
**Situação:** aguardando refinamento.
**Prioridade e versão de entrega:** a definir.

## Pontos para refinamento futuro

- Quantidades de dezenas admitidas e validações por modalidade.
- Configuração de quantidade fixa por bolão ou coexistência de tamanhos diferentes.
- Configuração dos valores por tipo de jogo.
- Tratamento de jogos de tamanhos diferentes no rateio proporcional.
- Adequação da conferência de resultados e dos comprovantes.
- Compatibilidade com os registros e contratos existentes.

Esses pontos são pendências de refinamento; as soluções ainda não foram aprovadas.

## Frentes envolvidas

| Repositório | Impacto previsto |
| --- | --- |
| turma-bolao-backend | Modelo de dados, validações, contratos versionados e regras de conferência |
| turma-bolao-frontend | Configuração do bolão, formulário de jogos, revisão e apresentação dos valores |
| turma-bolao-e2e | Cenários por modalidade e compatibilidade com apostas simples |
| turma-bolao-infra | Planejamento de migrações e implantação, conforme a solução futura |

## Condição para iniciar a implementação

Refinar e aprovar as regras, os critérios de aceite e a estratégia de compatibilidade antes de implementar a expansão.


## EVOL-002 — Plataformas de pagamento

Acompanhamento: [discovery #2](https://github.com/AuronForge/turma-bolao-discovery/issues/2).
Origem: [backend #2](https://github.com/AuronForge/turma-bolao-backend/issues/2).

## Decisão para o MVP

- Recebimento das participações somente por Pix.
- Chave Pix e nome do favorecido informados pelo organizador para cada bolão.
- Dados de pagamento apresentados na página e no comprovante de participação em imagem PNG.
- Comprovante bancário encaminhado pelo participante ao WhatsApp do organizador.
- Confirmação manual pelo organizador após conferir o recebimento integral.

## Possível evolução

Avaliar integração com plataformas de pagamento em uma etapa posterior ao MVP.

**Situação:** ideia para refinamento futuro.
**Prioridade, versão de entrega e provedor:** a definir.

## Pontos para refinamento

- Escopo da integração e experiência do participante e do organizador.
- Criação e identificação de cobranças por comprovante.
- Tratamento de notificações, conciliação, idempotência e divergências.
- Regras para cancelamentos, devoluções e falhas.
- Histórico das confirmações e compatibilidade com os registros manuais.
- Estratégia de testes com ambientes de teste dos provedores.

O eventual modelo de cobrança ao organizador pelo uso da plataforma é uma decisão de produto separada. O uso da plataforma pelo organizador permanece gratuito no MVP.

## Frentes previstas

Backend, frontend, infraestrutura e E2E, conforme a solução que for refinada e aprovada.

Este item registra uma possibilidade futura; não define fornecedor nem autoriza provisionamento, contratação ou implementação de uma integração agora.


## EVOL-003 — Cobrança ao organizador

- Intenção declarada de cobrar futuramente pelo uso da plataforma pelo organizador.
- O uso da plataforma pelo organizador será gratuito no MVP.
- Modelo, preços, critérios e integrações serão refinados futuramente.
- Esta cobrança de uso da plataforma deve ser distinguida do valor dos jogos e do recebimento de participações pelo organizador.


## EVOL-004 — Reduzir a perda máxima de dados para 15 minutos

- **Decisão para o MVP:** meta de perda máxima de dados (RPO) de até 24 horas, opção C.
- **Evolução escolhida:** reduzir o RPO para até 15 minutos, opção A.
- **Horizonte:** pós-MVP.
- **Situação:** aguardando refinamento técnico e planejamento.
- **Prioridade e versão de entrega:** a definir.

A meta trata do ponto de dados recuperável em caso de falha; o tempo para restabelecer o serviço é uma decisão separada. A evolução não altera o escopo de recuperação de dados do MVP.

### Pontos para refinamento futuro

- Estratégia de cópia e recuperação compatível com a meta de 15 minutos.
- Frequência, armazenamento, retenção e acompanhamento das cópias.
- Testes de recuperação que comprovem o ponto recuperável.
- Recursos necessários e impacto operacional no servidor.
- Procedimentos de restauração e conciliação dos registros afetados.

Frentes previstas: infraestrutura e backend; participação de E2E conforme o procedimento de validação escolhido. Nenhuma ferramenta, contratação ou implantação foi definida por esta decisão.


## EVOL-005 — Estudar custos de armazenamento externo de backups

- **Decisão para o MVP:** backups somente no próprio servidor, opção C de armazenamento.
- **Trabalho escolhido para a próxima versão:** estudo de custos para manter cópias fora do servidor.
- **Situação:** estudo planejado; alternativas e custos ainda não avaliados.
- **Versão numérica e prioridade:** a definir no planejamento da próxima versão.

### Escopo do estudo

- Avaliar alternativas de armazenamento externo, incluindo nuvem e outro equipamento.
- Estimar custos de armazenamento, transferência, recuperação e operação.
- Avaliar capacidade necessária, acesso, proteção e procedimento de recuperação.
- Apresentar alternativas para uma decisão posterior sobre o destino das cópias.

A realização do estudo na próxima versão não define fornecedor nem implica contratação ou implantação de armazenamento externo. A meta de perda máxima de até 15 minutos permanece como evolução separada em EVOL-004.

Frente principal: infraestrutura.
