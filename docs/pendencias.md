# Pendências do discovery

Referência de produto: [jornadas-mvp.md](jornadas-mvp.md).

| ID | Decisão em aberto |
| --- | --- |
| P05 | Apuração com zero participantes válidos, ausência de jogos premiados ou valores inconsistentes |

## P01 — Resolvida

- O prazo de pagamento divulgado fica fixo após a abertura. O organizador continua podendo aceitar ou recusar individualmente um pagamento atrasado, sem alterar o prazo configurado.
- O prazo de envios pode ser prorrogado para uma data/hora posterior enquanto o bolão estiver aberto e antes do vencimento vigente, com histórico e aviso na página.
- A prorrogação dos envios não muda o prazo de pagamento e não permite reabrir recebimentos encerrados.
- Modalidade e número do concurso ficam fixos após a abertura; para mudá-los, o organizador cria outro bolão.
- A data/hora do sorteio pode ser corrigida após a abertura, mantendo modalidade e número do concurso, com histórico e aviso na página. A correção não altera automaticamente os prazos nem reabre envios encerrados.
- O WhatsApp do organizador pode ser atualizado após a abertura, com histórico e aviso na página.
- As datas configuradas devem respeitar: prazo de envios <= prazo de pagamento < data/hora do sorteio. Envios e pagamento podem ter o mesmo limite; o sorteio deve ser posterior.
- A sequência é exigida na abertura, na prorrogação dos envios e na correção da data/hora do sorteio. Uma alteração incompatível é recusada, preservando os demais prazos.
- A regra de configuração não elimina a decisão individual do organizador sobre aceitar pagamentos atrasados.

## P02 — Resolvida

Aceitar ou recusar pagamento realizado fora do prazo é decisão do organizador. A ação fica no histórico e respeita a composição congelada: alterações após a finalização seguem a reabertura explícita da conferência.

O atraso não altera automaticamente o prazo configurado e não reabre o recebimento de participações.

## P03 — Resolvida

Quando um mesmo e-mail apresentar divergência de nome ou WhatsApp, o envio continua aceito e sinalizado. Antes de confirmar o pagamento, o organizador registra que conferiu a divergência e preenche uma observação obrigatória.

A ação fica no histórico com responsável e data/hora. Os dados originais de cada comprovante e o agrupamento pelo e-mail no bolão são preservados. Registrar a conferência permite seguir com a confirmação; não confirma o pagamento automaticamente.

## P04 — Resolvida

Cada parcela é calculada pela regra de rateio do bolão e arredondada para baixo em centavos. O valor restante fica com o organizador e aparece separadamente no demonstrativo.

A soma das parcelas mais o resíduo deve reconciliar exatamente o total informado. Se o organizador também for participante elegível, sua parcela regular e o resíduo são apresentados separadamente, sem duplicação da participação.

O tratamento de ausência de participantes elegíveis permanece em P05; não se atribui automaticamente o total do prêmio ao organizador nessa situação.

## Refinamento técnico

Políticas de sessão e senha, expiração de links, normalização de contatos, limites de payload e imagem, concorrência e contratos de erro serão definidos no refinamento técnico. Esses detalhes devem ser rastreáveis às jornadas e às decisões correspondentes.
