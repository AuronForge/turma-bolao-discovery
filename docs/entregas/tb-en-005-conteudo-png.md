# TB-EN-005 — Conteúdo do PNG contra o recibo persistido

Data: 29/12/2026. O [E2E #12](https://github.com/AuronForge/turma-bolao-e2e/pull/12) amplia os seis casos existentes de um/dez jogos nas três modalidades para comparar resumo e imagem com os dados persistidos. TB-EN-005 permanece em andamento.

## Verificação integrada

Após registrar a participação, o teste faz uma consulta privada da API e exige que o recibo relido seja igual à resposta de criação. O resumo final da interface é conferido com seus campos apresentados. O PNG baixado pela tela tem seus bytes processados por Tesseract local, sem serviço externo, HTML, markup do renderer ou texto embutido nos metadados como oráculo.

São 17 grupos contratuais renderizados: situação emitida, identificador, emissão, fuso, apelido, modalidade/concurso, sorteio, identidade do participante, jogos, preço por jogo, total, rateio, chave Pix, favorecido, prazo de pagamento, prazo de envio e instruções. São os dados apresentados da jornada J05, não todos os atributos internos do JSON. IDs de cada jogo e WhatsApp do organizador não são impressos no renderer atual.

Quantidade, ordem, posição e dezenas dos jogos devem coincidir exatamente. Valores em centavos usam BigInt; datas são esperadas em pt-BR e America/Sao_Paulo. Os casos de um jogo usam rateio igual e os de dez, proporcional. O e-mail sintético é curto, com ponto e sufixo +; outros cenários mantêm identidades aleatórias.

## Normalização e limites

O OCR usa idioma eng e PSM 6. Uma leitura geral é complementada por uma leitura com alfabeto hexadecimal restrito para o identificador, resolvendo a ambiguidade 0/O e 1/l. Deve haver exatamente um UUID igual ao persistido, sem comparação aproximada entre valores hexadecimais válidos.

A comparação normaliza caixa, acentos e espaços. O separador entre modalidade/concurso admite ponto, hífen ou dois-pontos; somente o título fixo de instruções tolera variação do OCR. O conteúdo das instruções é comparado integralmente após normalização. Campos textuais delimitados e valores exatos impedem aceitar um valor errado que apenas contenha o esperado como prefixo.

Isso não certifica cada acento/glifo, texto de comprimento arbitrário, todos os dados Unicode ou toda combinação de layout possível. A legibilidade permanece limitada aos casos e condições registrados. Falta de OCR, erro do processo ou divergência reprova o teste; não há fallback, ajuste do PNG, limiar de similaridade ou aprovação por retry instável.

## Execução e evidências

O workflow instala tesseract-ocr e tesseract-ocr-eng somente nos jobs de participação. Aplicações, imagens e infraestrutura publicada não foram alteradas. A versão efetiva do leitor fica na prova de cada comparação.

As contagens permanecem 54 casos lógicos, 110 execuções em 18 pilhas no PR, full isolado de 190 em 34 e homologação remota de 187 coletados. No PR são seis comparações em cada um dos cinco perfis, totalizando 30 imagens. Coleta/full configurado não equivale a execução integral ou homologação real.

Cada comparação anexa texto OCR e prova com SHA-256 dos bytes baixados, identificador sintético, origem dos dados, versão do Tesseract, idioma, parâmetros, grupos conferidos e número de jogos. São dados sintéticos com retenção de 30 dias. Trace de participação continua desligado para não registrar segredos dos recibos. O recibo global exige a mesma execução, commit e imagens para toda a matriz.

Validação local: seis PNGs renderizados com um/dez jogos nas três modalidades passaram; lint/tipos, 37 testes Node (17 de política e 20 de comparação) e 15 testes Python aprovados. Os testes negativos usam amostra textual literal independente e comprovam rejeição de campos, jogos e valores divergentes. Não reutilizam o renderer para gerar o texto esperado.

Head submetido: 1ad008541c35da0680aff89677a4aaf6aef508e2. [CI da combinação](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52568883399): em execução. Resultado e 30 provas serão conferidos antes de liberar os PRs para revisão.

## Pendências e acompanhamento

E2E-023 recebe destino integrado no pacote proposto. Continuam parciais TEC-009 (conformidade integral OpenAPI) e TEC-010 (captura/controle de acesso na homologação real). Mapear não equivale a aprovação individual nem porcentagem de cobertura.

O total permanece 73/112 SP (65,2%). Nenhum habilitador recebe crédito parcial. TB-EN-003 ainda depende dos segredos e validação real da Brevo; TB-EN-004, das proteções/promoção; TB-EN-006, de provisionamento/recuperação. As estimativas continuam propostas. O [registro Brevo](tb-en-003-brevo.md) permanece vigente, incorporado no discovery #25.
