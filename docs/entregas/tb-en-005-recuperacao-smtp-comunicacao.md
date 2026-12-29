# TB-EN-005 — Recuperação SMTP e comunicação manual

Data: 29/12/2026. Continuação dos perfis/rastreabilidade incorporados no [E2E #10](https://github.com/AuronForge/turma-bolao-e2e/pull/10). O [E2E #11](https://github.com/AuronForge/turma-bolao-e2e/pull/11) acrescenta dois cenários integrados. TB-EN-005 permanece em andamento.

## Base incorporada

Os três PRs da etapa anterior estão integrados por merge commit:

| PR | Destino | Commit de merge |
| --- | --- | --- |
| Backend #12 | develop | ad198a863982fb8c4d1f417c0a1bdd8524db3b0a |
| E2E #10 | develop | 3e77452ea277a84e2cc68d1e52a3d5ef43e02442 |
| Discovery #23 | main | 1cb77ced8b25f430c3d411281e617d0574551bde |

O merge do discovery #23 formalizou o encerramento do TB-EN-002 conforme seus critérios demonstrados. O gate de schema/API do backend está incorporado, mas proteções de branches e controles de promoção mantêm TB-EN-004 em andamento. A planilha registra 73/112 SP (65,2%), com dez dos quinze itens concluídos. Estimativas e agrupamentos continuam propostas. Esta etapa não recebe crédito parcial adicional.

## E2E-068 — Falha real de SMTP e reenvio

O cenário interrompe somente o contêiner Mailpit da pilha descartável corrente. Cadastra pela interface com frontend/API/banco reais, sem mock da resposta HTTP. Confere 202 e mensagem genérica, a mesma conta pendente preservada e a tentativa FAILED persistida. Login ainda é recusado. O contêiner é restaurado em finally.

Após respeitar o intervalo real de 60 segundos, o teste reenvia pela tela, confere uma única mensagem, nova tentativa ACCEPTED_BY_PROVIDER e manutenção do identificador, nome e data de criação da conta. Ativa pelo link da caixa local e autentica pela tela com a senha original. Não altera relógios, timestamps ou dados para abreviar o intervalo.

O helper exige TB_E2E_TARGET=isolated, TB_E2E_ALLOW_MAIL_FAULT=true, APP_ENV=local, projeto exclusivo turmabolao-local-e2e-<oito hexadecimais>, origem HTTPS em loopback/porta correspondente, engine local, digests declarados e labels de projeto/serviço. O snapshot usa SELECTs exclusivamente sobre a identidade sintética, sem ler hashes, tokens ou credenciais. Sete testes de guardas cobrem recusas antes de qualquer uso do Docker. O workflow mantém limpeza em always mesmo em falha.

O arquivo tests/isolated/activation-delivery.spec.ts não é coletado na homologação remota. O teste de política verifica a exclusão. O smoke separado de produção também não o coleta. Não houve interrupção de serviço publicado nem entrega a destinatários reais.

## E2E-043 — Comunicação manual após apuração

O cenário registra uma apuração real e confere a indicação de pagamento/comunicação manual. Valida a ausência de botões de envio/pagamento automático, a manutenção da situação dos comprovantes e nenhuma mensagem nova no Mailpit durante a apuração. Na página pública, valida o link do WhatsApp do organizador sem abri-lo. Hosts de WhatsApp são interceptados/abortados caso requisitados, e o contador deve ficar zero.

Isso verifica o comportamento observado na interface e na caixa local, sem constituir auditoria universal de tráfego externo. Não envia WhatsApp nem executa pagamento. A cobertura anterior do encaminhamento manual do PNG e da atualização do contato continua na suíte de participação.

## Matriz e validação

| Escopo | Casos | Pilhas | Situação desta etapa |
| --- | --- | --- | --- |
| Chromium isolado | 54 | Dez grupos | Coletado |
| PR para develop | 110 | 18 | CI aprovado. Zero falhas, flaky ou skipped |
| Full isolado | 190 | 34 | Configurado/coletado. Não executado integralmente nesta etapa |
| Homologação remota | 187 | Ambiente real | Coletado com valores sintéticos e --list. Nenhum servidor contatado |
| Produção | Um teste de leitura | Ambiente real | Configuração separada preservada. Não executado em servidor real |

Os 54 casos isolados são 52 anteriores mais dois novos. O PR executa 54 em Chromium e 14 jornadas de participantes em cada um dos quatro perfis adicionais. Full possui 54 em cada desktop e 14 em cada perfil móvel. Homologação exclui o único teste de falha por desktop: 53 x 3 + 14 x 2 = 187, sem criar skipped artificiais.

Validação local: lint/tipos aprovados, 17 testes de política, 15 testes Python (oito de qualificação e sete dos guardas SMTP) e integridade dos 78 destinos com três parciais explícitos. As imagens de .ci/images.json são as mesmas da etapa anterior; nenhuma aplicação foi reconstruída.

Head submetido do E2E: 9ed3f74599a47d8a5126db2cad073aeb86c7a72a. [CI da combinação](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52530747213). Os 21 jobs e as 18 limpezas passaram. O recibo qualification-receipt foi baixado e conferido: status passed, scope pr, target isolated, 110 casos e 18 suítes, runId 52530747213, ref de merge de teste 7ccb29be5588739670937929259e0595ea070299 e combinação 53d9e017ebfcdcd4b6266b02cfb411ec2b8a4284101d8279e9ee008615eda063. A ref de merge do CI é distinta do head submetido e de um futuro merge definitivo. O recibo declara productionOrHomologationCertified=false.

Os artefatos de core e payout correspondem à mesma ref/execução: dez e cinco casos aprovados, respectivamente, sem flaky/skipped. A prova smtp-recovery-proof registra conta preservada, falha persistida, reenvio aceito e ativação/login aprovados. A captura comunicacao-manual-apuracao.png foi inspecionada. Evidências e recibo são retidos por 30 dias no CI.

## Pendências preservadas

| Item | Trabalho restante |
| --- | --- |
| E2E-023 | Comparar automaticamente todo o texto rasterizado do PNG com os campos persistidos |
| TEC-009 | Certificar conformidade integral de schemas OpenAPI, além de presença de rotas e respostas específicas |
| TEC-010 | Executar captura/controle de acesso na homologação real após provisionamento |

A cobertura nova está proposta no E2E #11. Não confundir mapeamento com resultado de execução, coleta com execução completa, emulação com aparelho físico ou CI isolado com homologação certificada. Nenhum outro habilitador é encerrado por este pacote.
