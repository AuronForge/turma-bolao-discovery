# TB-EN-001/005 — Validação OpenAPI

Data: 29/12/2026. Pacote proposto em revisão no [backend #13](https://github.com/AuronForge/turma-bolao-backend/pull/13), [E2E #13](https://github.com/AuronForge/turma-bolao-e2e/pull/13) e [discovery #27](https://github.com/AuronForge/turma-bolao-discovery/pull/27). Não há merge ou publicação de ambiente por este registro.

## Resultado

O inventário anterior identificava as 31 rotas, mas não comparava sistematicamente os schemas. O novo gate valida as trocas HTTP exercitadas pela suíte real do backend com os dois OpenAPI 3.1.2 congelados por commit e SHA-256. Compila os 47 componentes e os schemas de parâmetros, corpos e cabeçalhos. Exige sucesso e erro em cada uma das 31 operações, preservando a cobertura mínima de 85% nas quatro métricas.

São verificados status/media type declarados, JSON, propriedades adicionais/obrigatórias, tipos, formatos, parâmetros, cabeçalhos, correlação de requestId, ausência de corpo em 204 e assinatura PNG. Controles negativos provam recusa de divergências. PNG rasterizado permanece na comparação OCR do E2E. A validação não altera dados JSON para fazê-los passar; os e-mails das requisições seguem a normalização explicitamente contratada.

## Divergências resolvidas

1. O OpenAPI original exigia X-CSRF-Token também na saída idempotente, mas o backend aceitava a ausência para sessão inativa. O backend agora rejeita ausência/vazio com 403/CSRF_REJECTED antes de consultar o repositório. Com um cabeçalho informado, a saída de sessão inativa continua em 204 e limpa o cookie; para sessão ativa, continua exigida correspondência. Origin permanece obrigatório. O frontend já envia o cabeçalho.
2. GET e DELETE de `/auth/session` já aplicavam limite adicional por IP. O contrato documenta 429/Retry-After nas duas operações, com testes que atingem o limite. Nenhum novo limite de produto foi criado.

## Evidência do backend

| Verificação | Resultado observado |
| --- | --- |
| Head revisado | `a552a1c0ad516d18889fd6e223e3ff00adc75c26` |
| [CI API 52625877534](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52625877534) | Sucesso em verify, schema / schema e image |
| Combinação sintética testada | `63b8ce65415af3a5343857842a955fd0e5e0c54a`, com pais develop `ad198a863982fb8c4d1f417c0a1bdd8524db3b0a` e o head acima |
| Testes | 337 aprovados em dez arquivos, sem skipped |
| Cobertura | Statements 98,77%. Branches 96,78%. Functions 98,31%. Lines 99,83%. |
| Relatório OpenAPI | 2.114 trocas da suíte unitária e de integração conformes. 31 operações com sucesso e erro. 47 schemas compilados. Nenhuma falha de contrato. |
| Status observados | 200, 201, 202, 204, 400, 401, 403, 404, 409, 412, 413, 415, 422, 428, 429 e 503 |
| Artefato de cobertura | `backend-coverage`, ID `18187284202`, contendo `openapi.json` e cobertura V8 |
| Imagem verificada | `ghcr.io/auronforge/turma-bolao-backend@sha256:606524430c237e5835fe563f5cdc43dbf45bd9b10f5b0c8518e5f379d9febd75` |

O artefato foi baixado e conferido: run ID, combinação, hashes, ausência de falhas e sucesso/erro por operação. O CI usa MariaDB 11.4.14 descartável. As migrações e o ciclo dbmate mantiveram seus gates.

A execução inicial [52587542789](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52587542789), head `4aea81b49f6e58011d36e12f08646322d0deaf3d`, demonstra recusa efetiva: os 332 testes então existentes passaram individualmente, mas o hook identificou a divergência de CSRF, verify falhou e image foi ignorado. A execução final aprovou a correção e seus testes adicionais.

## Contratos congelados

| Documento | Commit do discovery | SHA-256 |
| --- | --- | --- |
| openapi-acesso.json | `12c3c0593010ba8b7f5767e5b89b46ac79b37f4c` | `702e4a05e89f0efe2dd26eaeb5922a48bc0837d94fb0df7d0ede3277de8d4804` |
| openapi-dominio.json | `6a6878d74355622d6e29adff65a7fce1d02dcb0c` | `b3b8c5abc23f8ab12502b3486a695c52da59f0dd72bda496d1a45a51fb3890ee` |

O backend mantém cópias idênticas em test/contracts e confere os hashes antes de validar. O teste não precisa de token de outro repositório nem consulta os contratos pela rede.

## Qualificação de navegador

O E2E #13 usa a nova imagem de backend e mantém os digests anteriores de frontend/infra. Mantém 54 cenários lógicos, 110 execuções PR em 18 pilhas e 30 comparações PNG. O índice de TEC-009 passa a apontar para testes e agregador do backend por commit/blob. O [CI MVP qualification 52626435365](https://github.com/AuronForge/turma-bolao-e2e/actions/runs/52626435365) aprovou a matriz completa do PR no head c47489a28030a3327eb10d484d8cfdc377087bc9: 110 execuções em 18 pilhas, sem falhas, flaky ou skipped. Todos os 21 jobs e as 18 limpezas passaram. O job checks aprovou 39 testes Node de política/comparação, 12 PNGs de regressão real e 15 testes Python.

O recibo de qualificação, artefato 18188734779, foi baixado e conferido. Registra scope=pr, target=isolated, testCommit=0c2b6e3d610dfb728f334d4a1b577f1d3faf2eba e combinationSha256=0adb941e80d223da1aedbe1a4e62f7cdc3d1ecc0a0ff31c780de61be39dcc439. A combinação sintética tem como pais develop 3b0cbe6cb8fd2e365333425e3e7bce6bcbac9906 e o head revisado. As cinco evidências de participação foram conferidas: 30 UUIDs únicos, 17 grupos por imagem e hashes dos PNGs original/derivado correspondentes aos bytes anexados.

Os perfis full e a homologação remota mantêm suas coletas anteriores. Nenhuma homologação real ou produção foi executada por este pacote.

## Estabilidade do OCR

A qualificação da nova combinação identificou confusão entre caracteres legais de UUID no leitor anterior de página inteira. O E2E #13 acrescenta localização do rótulo Identificador por TSV do raster, recorte da região à direita, preservação dos pixels nativos e borda branca fixa. O leitor de linha usa PSM 7 e alfabeto hexadecimal, com dicionários de palavras desligados. Não recebe o UUID esperado, não seleciona tentativas por coincidência e não corrige caracteres válidos. Todo o texto do recorte deve formar um único UUID exato. O PNG original é preservado e a prova inclui retângulo e hashes original/derivado.

O job checks executa 12 PNGs sintéticos congelados pelos executáveis reais: seis capturas anteriores, três regressões e três exemplos em maiúsculas. ImageMagick/convert passa a ser dependência local de leitura junto ao Tesseract. Faltas dos executáveis, divergência ou instabilidade continuam reprovando o gate. O renderer apresenta o UUID em maiúsculas para reduzir ambiguidades visuais. O JSON e o banco mantêm o valor canônico em minúsculas. Parâmetros UUID são normalizados, com cobertura integrada de código público e comprovante, preservando cookies/CSRF/segredos. A amostra local de 128 PNGs com UUIDs distintos passou sem falhas; isso não substitui a qualificação do digest publicado.

## Pendências e contabilização

Mapear TEC-009 identifica um destino executável e não constitui prova exaustiva de todas as entradas, status ou combinações. Status não observados não são certificados. Health e rota inexistente têm testes próprios e estão fora dos dois OpenAPI. Revisão de modelo, transações, concorrência e semântica permanece no TB-EN-001.

TEC-010 continua parcial: captura e controle de acesso na homologação real dependem do TB-EN-006. O gate de contratos não implanta ambientes nem configura SMTP real, Access, proteções de branch, backups ou promoção.

TB-EN-001/005 continuam em andamento. A planilha mantém 73/112 SP (65,2%), sem atribuir pontos parciais ao pacote. Estimativas Fibonacci e agrupamentos de épicos continuam propostas.

Referências: [contrato de acesso](../api/openapi-acesso.json), [contrato de domínio](../api/openapi-dominio.json), [gate do backend](https://github.com/AuronForge/turma-bolao-backend/blob/a552a1c0ad516d18889fd6e223e3ff00adc75c26/docs/openapi-conformance.md), [rastreabilidade proposta](https://github.com/AuronForge/turma-bolao-e2e/blob/c47489a28030a3327eb10d484d8cfdc377087bc9/docs/rastreabilidade.md) e [planejamento](../planejamento-ci-cd.md).
