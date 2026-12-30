# Modelo de dados — bolões e apuração

Data: 27/12/2026. Proposta técnica de TB-EN-001 para TB-US-003 a TB-US-009. Não é migração aplicada ou DDL executável.

A [revisão cruzada de 29/12/2026](entregas/tb-en-001-revisao-modelo-consistencia.md) verifica as 23 tabelas e as nove jornadas contra o runtime. O backend #14 corrige a visibilidade após autorização com READ COMMITTED por transação, mantendo o bloqueio do bolão antes de ler ou alterar seus filhos. O encerramento técnico está em revisão até a integração dos PRs do pacote.

Referências: [jornadas](jornadas-mvp.md), [contrato de domínio](api/dominio-mvp.md), [OpenAPI](api/openapi-dominio.json) e [modelo de acesso](modelo-dados-acesso.md).

## Convenções e isolamento

Manter InnoDB, instantes UTC com microssegundos, IDs UUID e comparação binária de chaves normalizadas conforme o modelo de acesso. Cada entidade de negócio carrega pool_id ou é alcançada por FK obrigatória ao bolão. Consultas privadas sempre começam pelo bolão e seu organizer_id da sessão.

Propor FKs compostas para impedir associação entre entidades de bolões diferentes, além das verificações da aplicação. Nomear constraints de forma única no banco. A posse de UUID ou código público não autoriza gestão.

Valores são inteiros de centavos. Armazenar importâncias em BIGINT UNSIGNED, com validação do teto de transporte de 18 dígitos e proibição de negativos; calcular produtos, divisões e somas com inteiros exatos no backend. Verificar limites antes da gravação e nunca converter valores/pesos grandes para Number sem checagem de precisão.

O envio mantém dados originais; as chaves de comparação ficam em campos separados. Nenhum dado de participante é compartilhado automaticamente entre bolões.

## Relações principais

```mermaid
erDiagram
    POOLS ||--o{ POOL_PARTICIPANTS : agrupa
    POOL_PARTICIPANTS ||--o{ PARTICIPATIONS : envia
    PARTICIPATIONS ||--|{ PARTICIPATION_GAMES : contem
    POOLS ||--o{ COMPOSITION_VERSIONS : finaliza
    COMPOSITION_VERSIONS ||--o{ APPORTIONMENTS : fundamenta
    APPORTIONMENTS ||--o{ APPORTIONMENT_SHARES : distribui
```

O diagrama apresenta agregados principais; as 16 tabelas propostas abaixo também representam histórico, proteção de duplicidade e snapshots.

## Tabelas do agregado

### 1. pools

- id PK UUID; organizer_id FK obrigatória para organizer_accounts; public_code UUID UNIQUE, sem reutilização.
- Configuração: modality, contest_number, draw_at, nickname, description, instructions, price_per_game_cents, sharing_rule, max_games_per_submission, submission_deadline, payment_deadline, pix_key, pix_beneficiary, organizer_whatsapp_original e organizer_whatsapp_digits.
- Campos podem ser nulos/incompletos no rascunho; a abertura exige o conjunto obrigatório do contrato. Depois de aberta, a configuração fica completa e os campos fixos são protegidos pela aplicação.
- entry_status: DRAFT, OPEN ou CLOSED; conference_status: CHECKING ou FINALIZED.
- revision BIGINT positivo, opened_at, submissions_closed_at, closure_recorded_at, composition_counter, current_composition_version nullable, current_apportionment_id nullable, created_at e updated_at.
- submission_closed_at registra o horário efetivo: ação manual ou prazo vigente. O recebimento encerrado não pode voltar a aberto.
- Índices: organizer_id/created_at/id para listagem e public_code para consulta publicada. Validar limites de jogos, valores e enums também com constraints quando aplicável.

Ponteiros vigentes devem referenciar composição/apuração do mesmo pool. Criar as FKs desses ponteiros depois das tabelas de destino; não remover integridade para resolver a ordem de migração.

### 2. pool_participants

- id UUID PK; pool_id FK; email_normalized com comparação binária.
- Nome de referência após trim, WhatsApp de referência em dígitos e first_participation_id. Referência proposta: primeiro envio persistido daquele e-mail no bolão, preservada após cancelamento.
- UNIQUE(pool_id, email_normalized) e UNIQUE(pool_id, id) para FKs do mesmo agregado.

A referência serve à sinalização técnica; não reescreve os comprovantes. Pontos e sufixos + permanecem no endereço. O mesmo e-mail em outro pool gera grupo independente.

### 3. participations

- id UUID PK; pool_id e participant_id com FK composta para o grupo do mesmo bolão.
- name_original, whatsapp_original e email_original preservados; campos auxiliares de comparação separados. Dimensionar o original (por exemplo, TEXT para e-mail antes do trim) conforme o corpo aceito, evitando truncar espaços que a normalização remove apenas da chave.
- issued_at, immutable_pool_snapshot, total_cents, issued_payment_status=PENDING.
- payment_status: PENDING, CONFIRMED ou CANCELLED; contact_divergence boolean.
- paid_at, confirmed_at/by, cancelled_at/by, cancellation_reason e marcação de decisão sobre pagamento atrasado quando houver.
- UNIQUE(pool_id, id) e UNIQUE(pool_id, id, participant_id); índices(pool_id, payment_status, issued_at, id) e (pool_id, participant_id).

Snapshot contém as condições completas da emissão. Dados originais, jogos e valor não são atualizados por confirmação/cancelamento nem pela regeneração do PNG.

### 4. participation_games

- id UUID PK; pool_id, participation_id, participant_id; position; numbers_json com dezenas originais e canonical_combination.
- UNIQUE(participation_id, position), UNIQUE(pool_id, id) e UNIQUE(pool_id, id, participant_id, canonical_combination); FKs compostas ligam o jogo ao comprovante/grupo corretos.
- canonical_combination é a sequência crescente de dezenas validadas, com dois dígitos e vírgulas (até 44 caracteres nas apostas simples do MVP).
- Quantidade, unicidade e faixa validadas por modalidade antes de gravar; JSON válido no banco não substitui a validação de negócio.

Não há unicidade permanente de combinação nessa tabela: jogos de comprovantes cancelados permanecem como evidência e podem reaparecer em novo envio autorizado.

### 5. active_game_reservations

- pool_id, participant_id, canonical_combination formam chave UNIQUE/PK.
- game_id e participation_id identificam o jogo/comprovante que mantém a reserva.
- FKs compostas vinculam a reserva ao jogo, participante e pool correspondentes.

Criar reserva apenas para comprovante pendente/confirmado. Cancelamento remove suas reservas na mesma transação de mudança/histórico, preservando participation_games. A restrição única impede repetições concorrentes de um e-mail no mesmo bolão, mesmo com ordem diferente das dezenas.

### 6. participation_requests

- pool_id + idempotency_key UUID formam PK.
- receipt_secret_digest, canonical_payload_digest, canonicalization_version, participation_id e created_at.
- participation_id é FK para comprovante do mesmo pool e único por envio lógico.

Essa linha é gravada na mesma transação do envio; não confirmar linha pendente sem participação. A chave é específica do pool, o segredo só autoriza aquele comprovante e a representação canônica do payload preserva campos/ordem dos arrays. Guardar somente digests derivados por bibliotecas estabelecidas; nunca o segredo em claro.

Manter a associação enquanto o comprovante existir, sem janela curta que transforme uma repetição tardia em novo envio. Política de retenção/exclusão dos dados de participantes é trabalho de implementação/governança separado; não presumir a retenção de 30 dias das evidências de CI para esses registros.

### 7. contact_reviews

- id UUID PK; pool_id, participation_id, organizer_id, observation, reviewed_at e request_id.
- FK para comprovante do mesmo pool; observação obrigatória não vazia.
- Índice(participation_id, reviewed_at).

Conferência atende somente à divergência do comprovante imutável revisado, não altera nome/telefone/e-mail e não confirma recebimento automaticamente. Cada confirmação divergente verifica a existência da conferência exigida.

### 8. pool_history

- id UUID PK; pool_id FK; revision, occurred_at, request_id, actor_type, actor_organizer_id nullable, action e details com campos explicitamente permitidos.
- UNIQUE(pool_id, revision) e UNIQUE(pool_id, id); índice(pool_id, occurred_at, id).

Uma ação lógica gera um evento nessa revisão. Detalhes podem conter IDs e alterações permitidas, mas nunca credenciais ou corpo completo da requisição. Qualquer mudança de negócio e seu evento pertencem à mesma transação.

A revisão inicial é criada com o rascunho. Ações anônimas têm actor_type=PARTICIPANT sem atribuir identidade de conta; encerramento automático usa SYSTEM. O snapshot original é mantido nas entidades próprias.

### 9. pool_notices

- id UUID PK; pool_id, history_event_id, field, changed_at e public_message.
- FK para evento do mesmo pool; field restrito a submissionDeadline, drawAt e organizerWhatsApp.

Avisos públicos são produzidos somente para as alterações aprovadas e não expõem observações da gestão, dados de participantes ou conteúdo integral do histórico. Descrição/instruções mantêm histórico sem obrigar aviso não definido nas jornadas.

## Tabelas de composição

### 10. composition_versions

- PK(pool_id, version), version alocada pelo composition_counter sob lock do pool.
- finalized_at/by, sharing_rule_snapshot e contagens de elegíveis, comprovantes confirmados e jogos confirmados.
- Dados da versão são imutáveis após commit. Referência vigente fica em pools.

Preservar a versão anterior mesmo após reabertura. A nova finalização incrementa o contador; não sobrescrever versão anterior ou inferir composição a partir de situações atuais.

### 11. composition_members

- PK(pool_id, version, participant_id); FK para composition_versions e grupo daquele pool.
- email_normalized_snapshot, weight_in_games e campos de identificação necessários ao demonstrativo.
- Apenas participantes com ao menos um comprovante confirmado entram nessa tabela.

Um membro representa um e-mail, não um comprovante. No rateio igual o peso financeiro é 1; no proporcional usa weight_in_games. O organizador só tem cota regular se for um membro elegível pelo mesmo critério.

### 12. composition_receipts

- PK(pool_id, version, participation_id); FKs compostas para versão e comprovante do mesmo pool.
- participant_id, payment_status_snapshot (CONFIRMED ou CANCELLED), original_receipt_snapshot e decisão de inclusão/exclusão.
- Preservar status e dados considerados, sem depender de nova consulta ao status mutável da participação.

Não pode existir PENDING nesse snapshot. Cancelados são mantidos para explicação e não integram os pesos; comprovante confirmado liga-se ao membro elegível correspondente.

### 13. composition_games

- PK(pool_id, version, game_id); FK para composition_receipts da mesma versão/pool.
- participation_id, participant_id, numbers_snapshot e included_in_apportionment.
- Jogo de comprovante confirmado tem inclusão verdadeira; cancelado tem inclusão falsa.

Copiar as dezenas do jogo e sua relação de origem no mesmo snapshot. Classificação de prêmio opera somente sobre os incluídos.

## Tabelas de apuração

### 14. apportionments

- id UUID PK; pool_id, composition_version com FK composta para versão daquele pool.
- result_snapshot, total_prize_cents, sharing_rule_snapshot, outcome (PRIZE ou NO_PRIZE), organizer_remainder_cents, algorithm_version, created_at/by.
- validity (CURRENT, SUPERSEDED ou INVALIDATED), superseded_at/by_id e invalidated_at/history_event_id quando aplicável.
- UNIQUE(pool_id, id) e UNIQUE(pool_id, id, composition_version); índices(pool_id, created_at, id).

Inputs, parcelas e classificações são imutáveis; a marcação de validade registra o efeito de nova apuração/reabertura. A referência atual é controlada no pool sob lock, garantindo uma apuração vigente. Reabrir limpa esse ponteiro e marca o vigente inválido sem apagar dados.

Guardar algorithm_version permite reproduzir um cálculo histórico mesmo após evolução da implementação. Não tratar a versão do algoritmo como autorização para mudar regra de produto.

### 15. apportionment_shares

- PK(apportionment_id, participant_id), com pool_id e composition_version para FKs compostas ao cálculo/membro corretos.
- email_normalized_snapshot, weight e amount_cents.
- Somente membros elegíveis da composição referenciada.

Resíduo pertence a apportionments, não é uma parcela adicional nem um participante sintético. Em Sem premiação, parcelas e resíduo são zero. Sem membros elegíveis, a apuração é recusada.

### 16. apportionment_game_classifications

- PK(apportionment_id, game_id), com pool_id e composition_version ligados à mesma apuração e ao jogo da mesma composição.
- hits e prize_tier nullable.
- Somente jogos included_in_apportionment=true são classificados.

Faixas: Mega-Sena 4/5/6, Lotofácil 11/12/13/14/15, Quina 2/3/4/5. Não persistir como premiado um jogo abaixo da menor faixa nem inferir valor financeiro automático.

## Ordem de transações

Para escrita autenticada, seguir ordem de locks compatível com acesso: conta/sessão necessária para validar revogação, pool, grupos/comprovantes e filhos em ordem estável. Envios anônimos não bloqueiam conta do organizador; começam pelo pool. Nenhum fluxo pode bloquear pool e depois tentar adquirir a conta, invertendo a ordem.

| Operação | Unidade de gravação |
| --- | --- |
| Alterar configuração | Verificar proprietário/versão/estado/prazos; gravar configuração, revisão, histórico e avisos aplicáveis |
| Enviar participação | Sob pool: resolver replay, validar prazo/limites, criar grupo se necessário, comprovante/jogos/reservas/chave e histórico; uma única confirmação |
| Confirmar pagamento | Revalidar sessão, revisão, conferência e divergência; gravar estado/decisão, revisão e histórico |
| Cancelar | Revalidar estado/revisão; cancelar, liberar reservas, registrar motivo/revisão/histórico |
| Fechar por prazo | Sob pool, registrar CLOSED e evento de sistema uma única vez; horário efetivo é o prazo |
| Finalizar | Revalidar encerramento e ausência de pendentes; copiar composição completa, atualizar ponteiro/estado/revisão/histórico |
| Reabrir | Marcar apuração vigente inválida, limpar ponteiros vigentes e registrar CHECKING/revisão/histórico; manter CLOSED |
| Apurar | Ler somente snapshot vigente, calcular com inteiros, persistir resultado/classificações/parcelas/resíduo, atualizar validade/ponteiro/revisão/histórico |

A seleção para lock deve ocorrer dentro de transação InnoDB. Constraints de unicidade e FKs são a última barreira; não depender de uma consulta anterior sem lock para impedir concorrência.

Rollback remove todos os efeitos da ação e seu histórico. A materialização de encerramento por relógio é uma ação de sistema própria; sua confirmação não significa que a ação do usuário que detectou prazo vencido também foi aceita.

Imagem PNG, envio de mensagens e comunicação externa acontecem fora da transação de gravação da participação. Falha da imagem mantém a participação e permite regenerar o mesmo snapshot.

## Invariantes para revisão e implementação

- Nenhum jogo/receipt/participante/composição de outro pool pode ser associado por troca de ID.
- Apenas combinações ativas são reservadas; cancelamento não apaga jogos antigos.
- Replay com chave/segredo/corpo iguais retorna o mesmo identificador, inclusive após encerramento.
- Situação pública de emissão permanece PENDING; situação atual é privada e não reescreve o comprovante.
- Finalização não admite pendências e referencia snapshots completos, inclusive sob concorrência.
- Cada apuração mantém resultado, valor, pesos e composição originais.
- Soma das parcelas mais resíduo reconcilia exatamente o total; sem prêmio tudo é zero; sem elegíveis não há cálculo.
- Nova apuração/reabertura não remove cálculos anteriores nem permite novos envios.

## Migrações e verificação

1. Criar pools, grupos, participações, jogos, reservas, chaves, conferências e histórico/avisos.
2. Criar versões/snapshots de composição.
3. Criar apurações, parcelas e classificações; adicionar ponteiros/FKs vigentes com validação de mesmo pool.
4. Validar criação em banco vazio e evolução de uma versão anterior de teste, incluindo rollback de transações e compatibilidade entre versões.
5. Exercitar duplicidade concorrente, perda de resposta, conflito confirmar/cancelar, fechamento no limite, finalização concorrente e preservação dos rateios anteriores.
6. Antes de migração publicada, executar cópia adicional do banco e aplicar o procedimento de compatibilidade/recuperação aprovado no CI/CD.

O DDL, ferramenta de migração, regras de serialização JSON, instrumentação e execução dos testes permanecem para implementação. Esta rodada documenta todas as jornadas, sem declarar TB-EN-001 concluído ou modelo validado contra um banco real.

## Referências técnicas

- [MariaDB — FOR UPDATE](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/for-update): locks dentro de transação.
- [Modelo de acesso](modelo-dados-acesso.md): conta, sessões e convenções de integridade.
- [Contrato de domínio](api/dominio-mvp.md): transporte, erros, precisão e revisões.

