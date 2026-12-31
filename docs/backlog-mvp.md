# Backlog inicial de entrega do MVP — TurmaBolão

Consolidação de trabalho em 27/12/2026, vinculada à v1.0 incorporada pelo discovery PR #13.

## Situação e fontes

Este catálogo contém **nove histórias funcionais e seis habilitadores técnicos**, propostos para organizar a entrega. Os critérios funcionais derivam das decisões registradas; a divisão do trabalho, as dependências e a ordem sugerida foram incorporadas no discovery PR #13. Nenhum item é declarado implementado ou pronto para implementação apenas por constar aqui.

Fontes: [jornadas e regras](jornadas-mvp.md), [matriz de cenários](cenarios-e2e-mvp.md), [planejamento de CI/CD](planejamento-ci-cd.md) e [pendências consolidadas](pendencias.md). Evoluções fora do MVP continuam no [backlog próprio](backlog-evolucoes.md).

Os 68 cenários E2E e dez verificações técnicas são candidatos. Referenciá-los abaixo não representa execução ou aprovação de testes.

## Andamento do refinamento técnico

| Item | Situação documental em 29/12/2026 | Material |
| --- | --- | --- |
| TB-EN-001 | Em revisão: matriz das nove jornadas, 23 tabelas e correções de visibilidade/prazos no backend #14. Encerramento proposto após revisão e integração do pacote | [Revisão cruzada](entregas/tb-en-001-revisao-modelo-consistencia.md) |
| TB-EN-002 | Concluído: base, gateway e overlay integrados em infra #2/#3; encerramento formal incorporado no discovery #23 | [Infra #2](https://github.com/AuronForge/turma-bolao-infra/pull/2), [infra #3](https://github.com/AuronForge/turma-bolao-infra/pull/3) |
| TB-EN-003 | Em andamento. Brevo Free por API transacional no backend #15, com Secret BREVO_API_KEY nas Actions. Cadastro da chave, autenticação, injeção no servidor e entrega real pendentes. Mailpit mantido nos testes | [Configuração Brevo](entregas/tb-en-003-brevo.md) |
| TB-EN-004 | Concluído em 31/12/2026: pacote aprovado e integrado por merge commit nos cinco repositórios; quatro CIs pós-merge aprovados, incluindo 110 casos E2E limpos. Implantação operacional permanece no TB-EN-006 | [Encerramento e evidências](entregas/tb-en-004-controles-promocao.md) |
| TB-EN-005 | Em andamento. Comparação OCR e gate OpenAPI incorporados. Matriz PR de 110 execuções em 18 pilhas, uma verificação parcial (TEC-010) e homologação real pendente. E2E #14 qualifica a correção do backend #14 | [Conformidade OpenAPI](entregas/tb-en-005-conformidade-openapi.md), [revisão cruzada](entregas/tb-en-001-revisao-modelo-consistencia.md) |
| TB-EN-006 | Preparação de homologação/produção, backup e recuperação ainda não implementada | [Revisão dos habilitadores](entregas/revisao-habilitadores-2026-12-28.md) |
| TB-US-001 | Cadastro/ativação/reenvio integrados em develop por merge commit, com testes individuais e três cenários de integração aprovados | [PRs e evidências](entregas/tb-us-001.md) |
| TB-US-002 | Login, sessão, saída e recuperação integrados em develop por merge commit, com testes individuais e seis cenários integrados aprovados | [PRs e evidências](entregas/tb-us-002.md) e [contrato de acesso](api/acesso-organizador.md) |
| TB-US-003 | Configuração, histórico e isolamento integrados em develop por merge commit; nove cenários integrados aprovados | [PRs e evidências](entregas/tb-us-003.md) |
| TB-US-004 | Abertura, compartilhamento, página pública e encerramento definitivo integrados por merge commit | [PRs e evidências](entregas/tb-us-004.md) |
| TB-US-005 | Participação pública, idempotência, resumo imutável e PNG integrados por merge commit | [PRs e evidências](entregas/tb-us-005.md) |
| TB-US-006 | Consulta privada, revisão de divergência, confirmação integral e recusa explícita de atraso integradas por merge commit | [PRs e evidências](entregas/tb-us-006.md) |
| TB-US-007 | Interface geral de cancelamento de pendentes/confirmados integrada por merge commit. Reutiliza a API integrada na TB-US-006 | [PRs e evidências](entregas/tb-us-007.md) |
| TB-US-008 | Finalização/reabertura e consulta das composições versionadas integradas por merge commit. Encerramento dos envios integrado na TB-US-004 | [PRs e evidências](entregas/tb-us-008.md) |
| TB-US-009 | Resultado, classificação e rateio integrados por merge commit | [PRs e evidências](entregas/tb-us-009.md) |

Os dois OpenAPI documentam o contrato de referência. TB-US-001 e TB-US-002 implementam as nove operações de acesso. TB-US-003 acrescenta cinco operações privadas de configuração/histórico; TB-US-004 acrescenta abertura, encerramento e consulta pública; TB-US-005 acrescenta registro/recuperação e PNG, totalizando dez operações. TB-US-006 acrescenta duas consultas privadas, revisão de contato, confirmação e cancelamento (este antecipado como pré-requisito da recusa de atraso): 15 das 22 operações previstas para o domínio, além das nove de acesso. TB-US-007 acrescenta a interface geral sobre a operação existente; não aumenta a contagem de endpoints. TB-US-008 acrescenta quatro operações privadas de conferência/composição: 19 das 22 de domínio e 28 das 31 incluindo acesso. A TB-US-009 implementa as três restantes: 22 de domínio e 31 incluindo acesso. Seus quatro PRs foram integrados por merge commit. O registro da entrega identifica a cobertura efetiva; nenhuma conclusão automática dos habilitadores, da matriz completa ou da preparação operacional é atribuída aos PRs.

## Responsabilidades por frente

| Frente | Responsabilidade na história |
| --- | --- |
| Backend | Contratos, regras, autorização, persistência, migrações e testes unitários/de integração |
| Frontend | Telas, validações, estados de erro e integração com a API, com seus testes |
| Infraestrutura | Execução, configuração, e-mail por ambiente, CI/CD, publicação e recuperação |
| E2E/QA | Critérios e rastreabilidade, automação das jornadas e evidências de validação |

Cada história funcional reúne o resultado para o usuário e contém tarefas separadas para as frentes. Os habilitadores concentram o trabalho transversal, evitando repetir a configuração de infraestrutura em todas as histórias. Responsáveis individuais e estimativas serão definidos no refinamento.

## Catálogo e dependências

Dependências indicam pré-requisitos para concluir e integrar o item. Contratos e interfaces acordados permitem iniciar tarefas independentes em paralelo; não se exige concluir toda a infraestrutura de produção para trabalhar nas telas.

| ID | Entrega | Dependências |
| --- | --- | --- |
| TB-EN-001 | Definir contratos, modelo de dados e consistência | Nenhuma neste catálogo |
| TB-EN-002 | Preparar execução local e gateway | Nenhuma neste catálogo |
| TB-EN-003 | Configurar e-mail por ambiente | TB-EN-002 |
| TB-EN-004 | Implantar checks e publicação de imagens | TB-EN-001, TB-EN-002, TB-EN-005 |
| TB-EN-005 | Preparar automação E2E e evidências | TB-EN-001, TB-EN-002 |
| TB-EN-006 | Preparar implantação e recuperação operacional | TB-EN-003, TB-EN-004 |
| TB-US-001 | Cadastrar e ativar o organizador | TB-EN-001, TB-EN-002, TB-EN-003 |
| TB-US-002 | Entrar, sair e recuperar o acesso | TB-US-001 |
| TB-US-003 | Configurar os bolões do organizador | TB-US-002 |
| TB-US-004 | Abrir, compartilhar e manter a página do bolão | TB-US-003 |
| TB-US-005 | Enviar jogos e obter comprovante PNG | TB-US-004 |
| TB-US-006 | Conferir pagamentos e divergências | TB-US-005 |
| TB-US-007 | Cancelar comprovante com histórico | TB-US-005 |
| TB-US-008 | Encerrar envios e finalizar a composição | TB-US-006, TB-US-007 |
| TB-US-009 | Apurar o resultado e demonstrar o rateio | TB-US-008 |

## Sequência sugerida

1. Definir contratos e modelo (TB-EN-001) e execução local (TB-EN-002).
2. Preparar e-mail de teste (TB-EN-003), base E2E (TB-EN-005) e checks/imagens (TB-EN-004), evoluindo junto com as aplicações.
3. Entregar cadastro/ativação e acesso (TB-US-001 e TB-US-002) como primeiro fluxo integrado.
4. Entregar configuração e abertura (TB-US-003 e TB-US-004), participação/PNG (TB-US-005), conferência e cancelamento (TB-US-006 e TB-US-007).
5. Entregar finalização (TB-US-008) e apuração/rateio (TB-US-009).
6. Completar implantação/recuperação (TB-EN-006) e a regressão da combinação selecionada antes da primeira produção.

A ordem é uma proposta de planejamento, sem datas de entrega ou aprovação automática dos detalhes técnicos. A preparação operacional pode avançar junto às histórias. A liberação exige os gates já aprovados, não apenas a conclusão dos documentos.

## Habilitadores técnicos

### TB-EN-001 — Definir contratos, modelo de dados e consistência

**Frente responsável:** Backend, com frontend e QA.  
**Dependências:** nenhuma neste catálogo.  
**Referências:** planejamento de CI/CD; TEC-001, TEC-002, TEC-003, TEC-004, TEC-008, TEC-009.

**Entregáveis e tarefas:**

- Catálogo OpenAPI sob /api/v1 com schemas, status HTTP, códigos estáveis, fields quando aplicável e requestId correlacionado aos logs.
- Modelo MariaDB e plano de migrações para contas, bolões, comprovantes, jogos, histórico e versões da composição/apuração.
- Especificar isolamento por organizador, normalização, precisão monetária, representação dos instantes e limite exato dos prazos.
- Definir transações, concorrência, idempotência e acesso ao comprovante público, com cenários de falha sem efeitos parciais.

**Critério de conclusão:** Revisão cruzada dos contratos e modelo demonstra atendimento às nove jornadas e às verificações referenciadas; detalhes ainda não decididos são registrados antes de implementar o comportamento correspondente.

### TB-EN-002 — Preparar execução local e gateway

**Frente responsável:** Infraestrutura, com backend e frontend.  
**Dependências:** nenhuma neste catálogo.  
**Referências:** planejamento de CI/CD; TEC-006.

**Entregáveis e tarefas:**

- Definir Compose, MariaDB, Nginx, redes, volumes e configurações locais próprias, com instruções reproduzíveis.
- Encaminhar frontend/API pelo gateway e /api/v1; não publicar diretamente aplicação e banco na entrada externa.
- Separar configuração de desenvolvimento da integração temporária; usar dados sintéticos e documentar inicialização/limpeza local.

**Critério de conclusão:** Configurações de Compose e Nginx são validadas; ao integrar os componentes, a execução local e o roteamento passam nas verificações previstas, com dados isolados. Nenhum ambiente remoto de desenvolvimento é criado.

### TB-EN-003 — Configurar e-mail por ambiente

**Frente responsável:** Infraestrutura e backend, com QA.  
**Dependências:** TB-EN-002.  
**Referências:** planejamento de CI/CD; TEC-007, TEC-010.

**Entregáveis e tarefas:**

- Escolher serviço/configuração de produção e caixa de captura para desenvolvimento, CI e homologação; documentar acesso e falhas.
- Configurar testes sintéticos de ativação/recuperação sem entrega externa nos ambientes de teste.
- Documentar configuração e gestão de credenciais sem incluí-las no repositório; manter separados os alertas técnicos de backup.

**Critério de conclusão:** Mensagens e links de teste são inspecionáveis somente pela equipe autorizada e não saem dos ambientes de teste; integração de produção e mecanismos de falha são validados antes da liberação.

### TB-EN-004 — Implantar checks e publicação de imagens

**Frente responsável:** Backend, frontend, infraestrutura e E2E em seus repositórios.  
**Dependências:** TB-EN-001, TB-EN-002, TB-EN-005.  
**Referências:** planejamento de CI/CD.

**Entregáveis e tarefas:**

- Configurar GitHub Actions em runners hospedados, lint/tipos, unitários/integração, build e cobertura de frontend/backend: 85% em cada uma das quatro métricas, separadamente.
- Configurar validações de Compose/Nginx/workflows/scripts/manifestos no infra e checks/smoke temporário nos PRs E2E.
- Gerar imagens das aplicações em seus repositórios e publicar no GHCR privado, com digest e rastreabilidade dos commits.
- Verificar recursos disponíveis do plano GitHub e definir permissões, proteções e nomes dos checks conforme o fluxo aprovado com merge commit.

**Critério de conclusão:** Falha de qualquer check obrigatório impede elegibilidade para publicação; smoke aguarda resultado. Imagens elegíveis são identificadas por digest e nenhuma etapa de PR utiliza o runner de deploy.

**Encerramento:** confirmado em 31/12/2026 após os merges e os quatro CIs pós-merge. A dependência do TB-EN-005 foi atendida quanto ao harness, guardas, qualificação isolada e evidências de CI. A regressão em homologação real e a conexão do gate ao runner de implantação continuam nos TB-EN-005/006; produção segue bloqueada enquanto esses pré-requisitos estiverem ausentes.

### TB-EN-005 — Preparar automação E2E e evidências

**Frente responsável:** E2E/QA, com infraestrutura e aplicações.  
**Dependências:** TB-EN-001, TB-EN-002.  
**Referências:** planejamento de CI/CD; TEC-001, TEC-002, TEC-003, TEC-004, TEC-005, TEC-006, TEC-007, TEC-008, TEC-009, TEC-010.

**Entregáveis e tarefas:**

- Configurar Playwright Test + TypeScript, dados sintéticos e rastreabilidade dos 68 cenários e dez verificações; distribuir concorrência/falhas também em testes de integração quando apropriado.
- Definir subconjuntos de smoke e regressão, perfis móveis, paralelismo e referências exatas das aplicações.
- Configurar Chromium na integração/produção, Chromium/Firefox/WebKit e emulação de celular para jornadas dos participantes em homologação.
- Preservar evidências por 30 dias; permitir até uma repetição diagnóstica, bloquear promoção por teste instável em homologação e exigir nova execução limpa da mesma combinação.

**Critério de conclusão:** Harness e smoke são executáveis quando os fluxos correspondentes estiverem disponíveis; cada cenário possui destino rastreável. Produção utiliza apenas verificações não destrutivas. Matriz candidata não é contabilizada como teste executado.

### TB-EN-006 — Preparar implantação e recuperação operacional

**Frente responsável:** Infraestrutura, com backend e QA.  
**Dependências:** TB-EN-003, TB-EN-004.  
**Referências:** planejamento de CI/CD; TEC-006, TEC-010.

**Entregáveis e tarefas:**

- Provisionar homologação e produção separadas no servidor local, entrada pelo Tunnel/Nginx, homologação com Access e credencial técnica de teste; configurar runner local apenas para publicações manuais.
- Definir manifesto versionado no infra e registro automático de cada implantação: imagens, configuração, migrações, ambiente, responsável, datas, resultados e evidências; promover as mesmas imagens homologadas sem rebuild.
- Manter manifesto e histórico resumido durante a vida do projeto e evidências detalhadas por 30 dias; definir armazenamento, consulta e expiração.
- Implementar backup no servidor diário e antes de migrações de banco, retenção de 7 dias, RPO e RTO de até 24 horas; definir ferramenta, horários, validação e alertas por e-mail nas condições aprovadas.
- Documentar e testar recuperação antes da primeira produção, mensalmente isolada e após mudanças no processo. Falha no smoke exige recuperação manual após análise das migrações; restauração do banco é decisão separada.

**Critério de conclusão:** Antes da liberação, demonstrar separação dos ambientes, implantação manual com gates e digest preservado, registro/evidências e restauração com tempos/ponto recuperável medidos. Plano operacional inclui destinatário dos alertas, detecção de ausência de cópia válida em 24 horas e compatibilidade de migrações.

## Histórias funcionais

### TB-US-001 — Cadastrar e ativar o organizador

Como organizador, quero criar e ativar minha conta para gerir meus próprios bolões.

**Fonte:** J01.  
**Dependências:** TB-EN-001, TB-EN-002, TB-EN-003.  
**Cenários candidatos:** E2E-001, E2E-002, E2E-059, E2E-060, E2E-061, E2E-062, E2E-063, E2E-068.  
**Verificações relacionadas:** TEC-001, TEC-007, TEC-009, TEC-010.

**Critérios de aceite derivados do discovery:**

1. Cadastro exige nome, e-mail, senha e confirmação; senha com 8 a 64 caracteres, ao menos uma maiúscula, um número e um caractere especial.
2. Conta pendente não cria bolões; ativação usa link de 24 horas e uso único. Novo link substitui o anterior da mesma finalidade.
3. Solicitações de e-mail respeitam 60 segundos e 5 por hora por endereço e finalidade, com resposta genérica e normalização aprovada.
4. Falha de envio preserva a mesma conta pendente e oferece reenvio sujeito aos limites, sem criar outra conta.

**Tarefas por frente:**

- **Backend:** Persistir conta pendente, validar senha e e-mail, emitir/consumir links e aplicar limites e respostas genéricas.
- **Frontend:** Criar telas de cadastro, confirmação e reenvio, com validações e recuperação de falha de ativação.
- **E2E/QA:** Cobrir limites de senha, ativação vencida/reutilizada/substituída, normalização, contagens e falha de envio.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Caracteres especiais aceitos, detalhes do tratamento de e-mail já cadastrado, textos e contratos HTTP.

### TB-US-002 — Entrar, sair e recuperar o acesso

Como organizador, quero acessar a gestão e recuperar minha senha para continuar operando meus bolões.

**Fonte:** J02.  
**Dependências:** TB-US-001.  
**Cenários candidatos:** E2E-003, E2E-004, E2E-005, E2E-058, E2E-059, E2E-060, E2E-061, E2E-062, E2E-063.  
**Verificações relacionadas:** TEC-001, TEC-007, TEC-009, TEC-010.

**Critérios de aceite derivados do discovery:**

1. Login atende apenas conta ativa. Sair encerra o acesso; sessão termina em 30 minutos de inatividade ou 1 hora desde o login, o que ocorrer primeiro.
2. Após 5 tentativas incorretas em 15 minutos por conta, pausar novas tentativas por 15 minutos; preservar sessões existentes e contagens de outras contas.
3. Recuperação usa link de 30 minutos, único e substituído por novo link da mesma finalidade; solicitar não encerra sessões.
4. Redefinição aplica a política de senha e invalida todas as sessões; reenvio, resposta genérica e normalização seguem a política aprovada.

**Tarefas por frente:**

- **Backend:** Implementar autenticação, encerramento, controle de atividade e expiração, limites e revogação após redefinição.
- **Frontend:** Criar login, saída, solicitação e redefinição de senha; tratar expiração e bloqueios de novas tentativas.
- **E2E/QA:** Controlar o tempo de teste e validar limites de sessão e links, tentativas e revogação de múltiplas sessões.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Definição operacional de atividade, armazenamento/revogação de sessões, janelas de contagem e eventual limite adicional por IP.

### TB-US-003 — Configurar os bolões do organizador

Como organizador, quero configurar meus bolões para apresentar condições claras aos participantes.

**Fonte:** J03.  
**Dependências:** TB-US-002.  
**Cenários candidatos:** E2E-006, E2E-008, E2E-020, E2E-064, E2E-066.  
**Verificações relacionadas:** TEC-001, TEC-002, TEC-008, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Permitir ao organizador manter seus próprios bolões, isolando leitura e alteração dos dados de outros organizadores.
2. Configuração contempla os campos de J03: modalidade, concurso, sorteio, apelido, descrição, instruções, preço, rateio, limite por envio, prazos, Pix/favorecido e WhatsApp.
3. Limite por envio é inteiro de 1 a 10; modalidades e regras de rateio permanecem as aprovadas.
4. Descrição e instruções admitem edição após abertura com histórico; gravação desatualizada exige recarregar e revisar e não sobrescreve a alteração já confirmada.

**Tarefas por frente:**

- **Backend:** Implementar configuração, validações e autorização por proprietário, com persistência atômica de alteração e histórico.
- **Frontend:** Criar listagem dos bolões próprios e formulário de configuração; apresentar campos fixos/editáveis e conflitos.
- **E2E/QA:** Cobrir configuração válida/inválida, isolamento, histórico, limite por envio e conflito entre abas.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Schemas, limites de tamanho dos campos e detalhes de apresentação; preservar as regras de J03.

### TB-US-004 — Abrir, compartilhar e manter a página do bolão

Como organizador, quero abrir e compartilhar meu bolão para receber participações dentro das condições publicadas.

**Fonte:** J03, J04, J08.  
**Dependências:** TB-US-003.  
**Cenários candidatos:** E2E-006, E2E-007, E2E-008, E2E-046, E2E-047, E2E-048, E2E-049, E2E-050, E2E-051, E2E-064, E2E-066.  
**Verificações relacionadas:** TEC-001, TEC-002, TEC-008, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Abertura disponibiliza link e condições públicas e exige envios <= pagamento < sorteio.
2. Após abertura ficam fixos modalidade, concurso, apelido, preço, rateio, limite por envio, Pix, favorecido e prazo de pagamento.
3. Prorrogar envios exige bolão aberto e prazo vigente não vencido; correção de sorteio e prorrogação respeitam a sequência de datas sem ajuste automático de outros prazos.
4. Correção do sorteio e atualização do WhatsApp registram histórico e aviso; contato público usa o número atualizado. Nenhuma dessas ações reabre envios encerrados.

**Tarefas por frente:**

- **Backend:** Implementar abertura, consulta pública das condições e alterações permitidas, validando estado, propriedade, prazos e histórico.
- **Frontend:** Criar página pública, ação de compartilhamento e edição permitida com avisos e campos bloqueados.
- **E2E/QA:** Cobrir igualdade e limites das datas, alterações recusadas, campos fixos e persistência do encerramento.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Formato do link, limites de campos e tratamento de instantes no contrato técnico.

### TB-US-005 — Enviar jogos e obter comprovante PNG

Como participante, quero enviar meus jogos sem criar conta e obter o comprovante para encaminhá-lo ao organizador.

**Fonte:** J05.  
**Dependências:** TB-US-004.  
**Cenários candidatos:** E2E-009, E2E-010, E2E-011, E2E-012, E2E-013, E2E-014, E2E-015, E2E-016, E2E-017, E2E-018, E2E-019, E2E-020, E2E-021, E2E-022, E2E-023, E2E-024, E2E-025, E2E-031, E2E-043, E2E-049, E2E-063, E2E-067.  
**Verificações relacionadas:** TEC-002, TEC-003, TEC-005, TEC-008, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Exigir nome completo, WhatsApp com DDD e e-mail válido, sem login nem confirmação de e-mail; validar apostas simples e distintas da modalidade e limite de 1 a 10 do bolão.
2. Cada envio preserva dados originais, jogos imutáveis, valor recalculado, identificador e situação pendente. Agrupamento por e-mail é restrito ao bolão e não revela histórico na página pública.
3. Bloquear combinação repetida, independente da ordem, no próprio envio ou em comprovante pendente/confirmado do mesmo e-mail e bolão; cancelado permite reenvio e e-mails distintos podem usar a mesma combinação.
4. Resposta perdida após gravação recupera o mesmo comprovante. Falha do PNG mantém resumo e identificador e permite regenerar somente sua imagem, sem duplicação.
5. Revisão e PNG correspondem aos dados gravados e incluem os itens de J05; validar legibilidade com 1 e 10 jogos nas três modalidades. Backend impede envio após encerramento mesmo com formulário já aberto.

**Tarefas por frente:**

- **Backend:** Implementar envio, validações de combinação e contato, total, idempotência e recuperação do mesmo comprovante; definir a divisão técnica da geração do PNG.
- **Frontend:** Criar seleção/revisão de jogos, resumo, PNG, download e encaminhamento manual ao WhatsApp; tratar conexão perdida e regeneração.
- **E2E/QA:** Cobrir cada modalidade, repetições, normalização, privacidade, concorrência, expiração durante preenchimento e falha de PNG.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Payload, tamanhos de campos, mecanismo de idempotência, proteção de acesso ao comprovante e parâmetros de imagem.

### TB-US-006 — Conferir pagamentos e divergências

Como organizador, quero conferir os recebimentos e as divergências de contato para confirmar apenas participações verificadas.

**Fonte:** J05, J06.  
**Dependências:** TB-US-005.  
**Cenários candidatos:** E2E-014, E2E-026, E2E-027, E2E-028, E2E-043, E2E-044, E2E-045, E2E-052, E2E-053, E2E-065, E2E-066.  
**Verificações relacionadas:** TEC-001, TEC-004, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Confirmar exige conferência manual do recebimento integral; não registrar parcial como integral e não automatizar conciliação bancária.
2. Divergência de nome ou dígitos do WhatsApp no mesmo e-mail exige conferência registrada e observação antes da confirmação; máscara diferente não gera divergência.
3. Pagamento dentro do prazo pode ser conferido depois; aceitar ou recusar pagamento efetivamente atrasado é decisão registrada do organizador, sem mudar prazos ou reabrir envios.
4. Confirmação/cancelamento simultâneos preservam a primeira alteração válida; a outra exige revisão. Alteração e histórico são atômicos; composição finalizada exige reabertura explícita antes de mudanças.

**Tarefas por frente:**

- **Backend:** Implementar consulta de comprovantes próprios, conferência de divergências e confirmação integral com histórico e concorrência.
- **Frontend:** Criar painel de pendências, detalhes, sinalização de divergências e confirmação com observação quando exigida.
- **E2E/QA:** Cobrir valores parciais, datas do pagamento, decisão sobre atraso, bloqueio por divergência, isolamento e conflito com cancelamento.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Schemas das ações, apresentação das divergências e mecanismos transacionais definidos em TB-EN-001.

### TB-US-007 — Cancelar comprovante com histórico

Como organizador, quero cancelar um comprovante para corrigir ou invalidar o envio preservando sua rastreabilidade.

**Fonte:** J07.  
**Dependências:** TB-US-005.  
**Cenários candidatos:** E2E-017, E2E-024, E2E-029, E2E-030, E2E-033, E2E-045, E2E-065, E2E-066.  
**Verificações relacionadas:** TEC-001, TEC-004, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Cancelar comprovante pendente ou confirmado exige motivo e histórico e remove sua contribuição ao rateio.
2. Outros comprovantes da pessoa permanecem independentes; outro confirmado preserva sua elegibilidade.
3. Jogos gravados não são editados: correção exige cancelamento e novo envio enquanto o bolão estiver aberto.
4. Cancelamento continua possível depois do encerramento de envios, respeitando bloqueio da conferência finalizada e concorrência com confirmação; devolução permanece manual.

**Tarefas por frente:**

- **Backend:** Implementar transição de cancelamento, motivo, histórico e exclusão do comprovante dos cálculos elegíveis.
- **Frontend:** Apresentar ação de cancelamento e motivo obrigatório, resultado da ação e orientação sobre correção/devolução.
- **E2E/QA:** Cobrir cancelamento pendente/confirmado, motivo ausente, independência dos envios e reutilização da combinação.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Contratos, mensagens e detalhes do mecanismo de conflito; preservar imutabilidade dos jogos.

### TB-US-008 — Encerrar envios e finalizar a composição

Como organizador, quero encerrar envios e finalizar a conferência para congelar uma composição consistente antes de apurar.

**Fonte:** J08.  
**Dependências:** TB-US-006, TB-US-007.  
**Cenários candidatos:** E2E-031, E2E-032, E2E-033, E2E-034, E2E-035, E2E-036, E2E-037, E2E-046, E2E-047, E2E-051, E2E-054, E2E-066.  
**Verificações relacionadas:** TEC-001, TEC-003, TEC-004, TEC-008, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Envios encerram pelo prazo vigente ou manualmente; encerramento é definitivo e mantém conferências/cancelamentos disponíveis.
2. Finalização exige recebimento encerrado e todos os comprovantes confirmados ou cancelados; se aberto, orientar encerramento e, se pendente, listar o que resolver.
3. Finalizar verifica estado atualizado e gera versão identificando participantes, comprovantes e jogos, sem congelar uma composição inconsistente.
4. Correção posterior exige reabertura explícita com histórico, invalida a apuração vigente e preserva a anterior. Nova finalização gera nova versão sem reabrir envios.

**Tarefas por frente:**

- **Backend:** Implementar encerramento efetivo, pré-requisitos e transação da finalização, snapshot versionado e reabertura.
- **Frontend:** Distinguir encerrar envios e finalizar conferência; mostrar impedimentos, versão finalizada e efeito da reabertura.
- **E2E/QA:** Cobrir prazos, pendências, ausência de participantes, operações concorrentes, reabertura e nova versão.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Controle de tempo, representação das versões e transações; a interface não pode ser a única barreira ao encerramento.

### TB-US-009 — Apurar o resultado e demonstrar o rateio

Como organizador, quero informar o resultado e o valor destinado ao rateio para demonstrar a divisão entre os participantes elegíveis.

**Fonte:** J09.  
**Dependências:** TB-US-008.  
**Cenários candidatos:** E2E-030, E2E-036, E2E-037, E2E-038, E2E-039, E2E-040, E2E-041, E2E-042, E2E-043, E2E-054, E2E-055, E2E-056, E2E-057.  
**Verificações relacionadas:** TEC-001, TEC-002, TEC-004, TEC-009.

**Critérios de aceite derivados do discovery:**

1. Exigir conferência finalizada; resultado e valor são manuais. Classificar somente jogos válidos da composição nas faixas aprovadas: Mega-Sena 4/5/6, Lotofácil 11/12/13/14/15 e Quina 2/3/4/5.
2. Rateio igual conta cada e-mail elegível uma vez; proporcional soma jogos confirmados. Todos os elegíveis participam, não apenas autores dos jogos premiados.
3. Arredondar parcelas para baixo em centavos e destacar resíduo do organizador; parcelas mais resíduo reconciliam exatamente o total, sem duplicar a cota do organizador participante.
4. Sem participantes confirmados, bloquear cálculo; sem jogos premiados, registrar Sem premiação com zeros; havendo premiados, exigir valor positivo e recusar valores negativos/inválidos.
5. Apuração referencia composição, resultado e valor; corrigir resultado/valor gera nova apuração preservando a anterior. Comunicação e pagamento dos prêmios continuam manuais.

**Tarefas por frente:**

- **Backend:** Implementar classificação, regras de rateio e aritmética monetária exata, persistindo apurações versionadas.
- **Frontend:** Criar entrada/revisão do resultado e valor, demonstrativo, situação Sem premiação e histórico de apurações.
- **E2E/QA:** Cobrir todas as faixas/modalidades, ambos os rateios, resíduo, condições de bloqueio e reprodução de versões anteriores.
- **Infraestrutura:** consumir a base comum de execução, e-mail, CI e publicação dos habilitadores; registrar eventual configuração específica identificada no refinamento.

**Detalhamento técnico antes da implementação correspondente:** Representação monetária, validação detalhada do resultado, contratos de consulta e apresentação do demonstrativo.

## Condição para iniciar e concluir uma história

Antes de implementar cada comportamento, revisar seus contratos e critérios com as frentes envolvidas, resolver as pendências técnicas que o afetam e detalhar/dividir tarefas quando necessário. Uma decisão que altere regra ou escopo deve voltar à revisão do responsável pelo produto; escolhas técnicas compatíveis podem ser registradas no refinamento.

Para concluir: código revisado e integrado pelo fluxo aprovado, documentação/contratos atualizados, checks aplicáveis aprovados e evidências dos critérios. Frontend e backend mantêm cobertura mínima de 85% em cada métrica; os cenários podem ser distribuídos entre testes de integração e E2E preservando rastreabilidade.

Branches de implementação seguem `feature/<ID>-<nome-da-historia>` a partir de `develop`, com PR para `develop` e merge commit. Se já existir PR aberto para o mesmo trabalho, atualizá-lo. Discovery mantém branch documental e PR para `main`.

Este catálogo não cria issues nos repositórios de implementação, não provisiona ambientes, não publica aplicações e não encerra o refinamento técnico.

## Evidência da implementação inicial

- [Backend PR #3](https://github.com/AuronForge/turma-bolao-backend/pull/3): [Schema aprovado](https://github.com/AuronForge/turma-bolao-backend/actions/runs/52132234506), com 18 casos SQL e ciclo dbmate na imagem MariaDB 11.4.14.
- [Infra PR #2](https://github.com/AuronForge/turma-bolao-infra/pull/2): [Local infrastructure aprovado](https://github.com/AuronForge/turma-bolao-infra/actions/runs/52132046088), com seis testes, Compose/Nginx, inicialização e smoke HTTPS/Mailpit.

São entregas de schema e dependências locais em PRs para develop. Os endpoints e as jornadas de aplicação ainda não estão implementados; a matriz E2E segue candidata. Os PRs permanecem sujeitos à revisão e integração por merge commit.
