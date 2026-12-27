# Matriz inicial de cenários E2E — Turma Bolão

Versão de trabalho: 0.1. Derivada de [jornadas-mvp.md](jornadas-mvp.md).

Esta é uma matriz candidata para revisão. Os testes e workflows ainda não foram implementados ou executados. A ferramenta e as etapas de execução estão aprovadas: Playwright Test + TypeScript, smoke na integração em develop, regressão completa em homologação e smoke não destrutivo após deploy em produção. A seleção individual dos casos por suíte e os detalhes de execução continuam em refinamento.

## Ambiente e dados propostos

- Desenvolvimento aprovado somente na máquina de cada desenvolvedor, com dados próprios; o ambiente temporário de integração no GitHub é distinto e descartado ao final. Não haverá desenvolvimento compartilhado publicado no servidor.
- Homologação e produção aprovadas inicialmente no mesmo servidor, com serviços, redes, bancos MariaDB, volumes e credenciais separados e endereços distintos. Homologação terá acesso restrito via Cloudflare Access para pessoas autorizadas e credencial técnica específica para os testes automatizados, usando somente dados sintéticos. Testes e limpeza desse ambiente não atuarão no banco de produção; promover imagens não copia os dados de homologação.
- Ferramenta aprovada: Playwright Test + TypeScript no repositório turma-bolao-e2e.
- Docker Compose aprovado para definir serviços, redes e volumes dos ambientes locais e temporários. A configuração específica do ambiente isolado de teste, com frontend, gateway, backend e MariaDB e versões identificadas, será detalhada.
- Nginx aprovado como gateway; acesso do frontend à API pelo gateway, com prefixo versionado `/api/v1`.
- Dados sintéticos, organizadores independentes e participantes com e-mails de teste.
- Separação de e-mails aprovada: ativação e recuperação são capturadas em desenvolvimento, CI e homologação, em caixa de testes consultável pela equipe e sem entrega externa. Produção envia aos destinatários reais pelo serviço configurado; serviço e configurações serão definidos na implementação.
- Cenários parametrizados para Mega-Sena, Lotofácil e Quina.
- Matriz aprovada: Chromium na integração e no smoke de produção; Chromium, Firefox e WebKit em homologação. As jornadas dos participantes em homologação também incluem emulação de celular; perfis e tamanhos de tela ainda serão detalhados. Emulação não substitui validação em aparelhos físicos.
- Comparações da imagem PNG com o registro persistido: identificador, modalidade, concurso, jogos, valor, situação inicial e instruções essenciais. A técnica de leitura/validação da imagem será definida na implementação.
- Relatórios HTML, screenshots e traces de falhas como artefatos privados da execução.
- Reset e limpeza restritos ao ambiente de teste. Pagamentos e comunicação por WhatsApp são simulados no teste; não haverá transação bancária nem envio real de mensagem.

## Cenários derivados das decisões de produto

Na coluna Suite, S = smoke candidato; R = regressão candidata. Os cenários são descrições funcionais; a organização dos arquivos e dos testes poderá reunir ou dividir casos.

| ID | Jornada | Cenário e resultado esperado | Suite |
| --- | --- | --- | --- |
| E2E-001 | J01 | Cadastro com senha válida de 8 a 64 caracteres, incluindo pelo menos uma maiúscula, um número e um caractere especial, cria conta aguardando confirmação; ativação permite acesso à gestão. Cobrir os limites inclusivos e a rejeição de senhas fora do comprimento ou sem algum requisito obrigatório | S |
| E2E-002 | J01 | Conta ainda não ativada não consegue criar bolão; link de ativação vencido após 24 horas ou já consumido não ativa a conta | R |
| E2E-003 | J02 | Organizador recupera senha por link de uso único enviado ao e-mail, dentro da validade de 30 minutos; solicitar o link preserva as sessões existentes. Concluir a redefinição invalida todas elas e exige novo login com a nova senha. A nova senha deve cumprir a política do cadastro: 8 a 64 caracteres, pelo menos uma maiúscula, um número e um caractere especial | S |
| E2E-004 | J02 | Link de recuperação vencido após 30 minutos ou já consumido em uma redefinição bem-sucedida não permite redefinir a senha novamente | R |
| E2E-005 | J02 | Sair encerra o acesso autenticado à gestão. A sessão termina ao atingir 30 minutos sem atividade ou 1 hora desde o login, o que ocorrer primeiro. Uma sessão encerrada por inatividade ou token expirado não autoriza acesso à gestão nem às rotas autenticadas, exigindo novo login; atividade não estende o limite máximo de 1 hora | R |
| E2E-006 | J03/J04 | Organizador configura modalidade, concurso manual, datas, preço, rateio, limite inteiro de 1 a 10 jogos por envio e Pix; abre e compartilha o bolão | S |
| E2E-007 | J03/J04 | Após abrir, modalidade, número do concurso, preço, rateio, limite por envio, apelido, chave Pix, favorecido e prazo de pagamento ficam fixos | R |
| E2E-008 | J03 | Descrição e instruções podem ser alteradas após a abertura; o histórico registra a edição | R |
| E2E-009 | J05 | Envio válido para cada modalidade cria comprovante pendente com a quantidade simples de dezenas correta | S |
| E2E-010 | J05 | Quantidade incorreta de dezenas, repetição dentro do jogo ou número fora da modalidade bloqueiam o envio | R |
| E2E-011 | J05 | Nome, WhatsApp com DDD e e-mail são obrigatórios; formato inválido impede concluir | R |
| E2E-012 | J05 | Pessoa sem conta envia a participação sem login e sem confirmação de e-mail | S |
| E2E-013 | J05 | Dois envios com o mesmo e-mail normalizado no mesmo bolão geram comprovantes agrupados para a mesma pessoa; variar maiúsculas ou espaços externos não altera o agrupamento, e cada comprovante preserva os dados informados no envio | R |
| E2E-014 | J05 | Mesmo e-mail normalizado com nome ou dígitos do WhatsApp divergentes é aceito e sinalizado; diferenças apenas na máscara do WhatsApp não geram divergência. Cada comprovante mantém os dados originais do envio | R |
| E2E-015 | J05 | Mesma combinação repetida no próprio envio é bloqueada, inclusive com dezenas em outra ordem | R |
| E2E-016 | J05 | Combinação já presente em comprovante pendente ou confirmado do mesmo e-mail normalizado e bolão é bloqueada em novo envio, inclusive com variações apenas de maiúsculas ou espaços externos no e-mail | R |
| E2E-017 | J05 | Combinação de comprovante cancelado pode ser enviada novamente enquanto o bolão está aberto | R |
| E2E-018 | J05 | E-mails diferentes podem enviar a mesma combinação no mesmo bolão | R |
| E2E-019 | J05 | Agrupamento e bloqueio de repetição de um bolão não impedem o envio da pessoa em outro bolão | R |
| E2E-020 | J03/J05 | Configuração aceita limite inteiro de 1 a 10 jogos por envio e recusa zero, valores acima de 10 ou fracionários. O envio respeita o limite do bolão e o teto de 10; excesso é recusado na interface e no backend, inclusive por chamada direta à API. Cobrir os limites inferior e superior nas três modalidades | R |
| E2E-021 | J05 | Revisão e comprovante apresentam o total consistente com a quantidade de jogos e o preço do bolão | S |
| E2E-022 | J05 | Resposta perdida após gravação e nova tentativa recuperam o mesmo comprovante, sem duplicar participação | R |
| E2E-023 | J05 | Após concluir, resumo e PNG correspondem ao envio persistido e apresentam Aguardando confirmação de pagamento; validar geração e legibilidade com 1 e 10 jogos nas três modalidades, quando o limite do bolão permitir | S |
| E2E-024 | J05/J07 | Jogo enviado fica imutável; correção exige cancelamento e novo envio antes do encerramento | R |
| E2E-025 | J05 | Página pública não revela dados dos envios anteriores ao informar um e-mail já usado | R |
| E2E-026 | J06 | Organizador registra recebimento integral após conferência e o comprovante fica confirmado | S |
| E2E-027 | J06 | Recebimento parcial não é registrado como pagamento integral confirmado | R |
| E2E-028 | J06 | Conferência posterior ao prazo aceita pagamento realizado dentro do prazo configurado | R |
| E2E-029 | J07 | Cancelar comprovante pendente ou confirmado exige motivo e mantém histórico | S |
| E2E-030 | J07/J09 | Cancelar um comprovante não cancela os demais da pessoa; só os confirmados restantes compõem o rateio | R |
| E2E-031 | J08 | Prazo de envio vigente vencido bloqueia novo registro mesmo com formulário aberto anteriormente, considerando a última prorrogação válida | S |
| E2E-032 | J08 | Encerramento manual antecipado bloqueia novos envios e preserva a data de pagamento configurada | R |
| E2E-033 | J08 | Após encerramento, conferência e cancelamento dos registros existentes continuam disponíveis | R |
| E2E-034 | J08 | Finalizar conferência com recebimento ainda aberto é bloqueado e orienta encerrar os envios primeiro, mesmo sem comprovantes pendentes. Com envios encerrados, pendências também bloqueiam a finalização e são apresentadas para resolução | S |
| E2E-035 | J08 | Envios encerrados e todos os comprovantes confirmados ou cancelados permitem finalizar e gerar uma versão da composição que identifica participantes, comprovantes e jogos considerados; alterações simultâneas não permitem ignorar pré-requisitos ou congelar dados desatualizados | S |
| E2E-036 | J08/J09 | Resultado e apuração ficam indisponíveis antes da finalização da conferência | R |
| E2E-037 | J08/J09 | Reabrir conferência registra a ação, invalida a apuração vigente e preserva a anterior no histórico, mantendo novos envios bloqueados. Nova finalização gera outra versão da composição; um novo cálculo deve referenciá-la | R |
| E2E-038 | J09 | Resultado manual válido classifica cada jogo válido da composição finalizada: Mega-Sena com 4, 5 ou 6 acertos; Lotofácil com 11, 12, 13, 14 ou 15; Quina com 2, 3, 4 ou 5. Cobrir todas as faixas; a apuração registra a versão da composição, o resultado e o valor informado pelo organizador | S |
| E2E-039 | J09 | Rateio igual considera cada e-mail elegível uma vez, mesmo com vários comprovantes confirmados | S |
| E2E-040 | J09 | Rateio proporcional soma apenas os jogos dos comprovantes confirmados de cada e-mail | S |
| E2E-041 | J09 | Nos dois modelos de rateio, parcelas são arredondadas para baixo em centavos; o resíduo fica destacado para o organizador e, somado às parcelas, reconcilia o total. Cobrir resíduo zero e positivo e organizador com ou sem participação elegível, sem duplicar sua cota regular | R |
| E2E-042 | J09 | Corrigir o resultado ou o valor destinado ao rateio gera nova apuração e preserva a anterior no histórico; cada apuração mantém referências à composição, ao resultado e ao valor originais para explicar e reproduzir o cálculo correspondente | R |
| E2E-043 | J05/J06/J09 | Instruções de comunicação apontam para o WhatsApp do organizador; o teste não envia mensagem real | R |
| E2E-044 | J06 | Organizador aceita recebimento integral realizado fora do prazo, confirma o comprovante e registra a decisão; permanecem inalterados o prazo configurado e o bloqueio de novos envios | R |
| E2E-045 | J06/J07 | Organizador recusa pagamento realizado fora do prazo e cancela o comprovante com motivo e histórico; eventual devolução segue manual | R |
| E2E-046 | J03/J08 | Organizador prorroga o prazo de envios com o bolão aberto, antes do vencimento vigente; registra histórico, exibe aviso, mantém o prazo de pagamento e passa a usar o novo limite para aceitar envios e encerrar automaticamente | R |
| E2E-047 | J08 | Bolão encerrado manualmente ou por vencimento não permite prorrogação que reabra envios; reabrir conferência também mantém o recebimento encerrado | R |
| E2E-048 | J03/J04 | Organizador corrige data/hora do sorteio após a abertura; mantém modalidade e número do concurso, registra histórico, exibe aviso e preserva os prazos de envio e pagamento e o encerramento já ocorrido | R |
| E2E-049 | J03/J04/J05 | Organizador atualiza seu WhatsApp após a abertura; a alteração fica no histórico, há aviso na página e os links de contato públicos passam a usar o número atualizado | R |
| E2E-050 | J03/J04 | Abertura aceita prazo de envios menor ou igual ao de pagamento e pagamento anterior ao sorteio; bloqueia envios após pagamento e pagamento no mesmo instante ou depois do sorteio | R |
| E2E-051 | J03/J08 | Prorrogação dos envios ou correção da data/hora do sorteio que viole envios <= pagamento < sorteio é recusada, preservando a configuração anterior e sem ajustar outros prazos automaticamente | R |
| E2E-052 | J05/J06 | Comprovante com divergência sinalizada não permite confirmar pagamento sem conferência manual registrada e observação preenchida | R |
| E2E-053 | J05/J06 | Organizador registra a conferência e a observação e pode confirmar o pagamento integral; histórico identifica ação, responsável e data/hora, mantendo dados originais e agrupamento por e-mail | R |
| E2E-054 | J08/J09 | Composição finalizada sem participantes confirmados bloqueia o cálculo do rateio e não atribui automaticamente o total ao organizador | R |
| E2E-055 | J09 | Ausência de jogos válidos premiados registra Sem premiação, com parcelas e resíduo zerados; jogos com menos de 4 acertos na Mega-Sena, 11 na Lotofácil ou 2 na Quina não são classificados como premiados | R |
| E2E-056 | J09 | Jogos válidos premiados e participantes elegíveis exigem valor positivo para calcular o rateio; zero ou ausência de valor impedem concluir o cálculo | R |
| E2E-057 | J09 | Valor negativo ou inválido impede concluir a apuração financeira | R |
| E2E-058 | J02 | A quinta tentativa de login incorreta em uma janela de 15 minutos por conta aciona uma pausa de 15 minutos nas novas tentativas; as sessões já abertas permanecem válidas e outra conta mantém sua contagem independente | R |
| E2E-059 | J01/J02 | Solicitações de e-mail respeitam intervalo mínimo de 60 segundos e máximo de 5 por hora, por endereço e por finalidade; cobrir ativação e recuperação, excesso de solicitações e independência entre endereços e finalidades | R |
| E2E-060 | J01/J02 | Emitir novo link de ativação ou recuperação invalida o anterior da mesma finalidade; o novo link respeita sua validade e uso único e não invalida links de outra finalidade | R |
| E2E-061 | J01/J02 | Solicitações de e-mail retornam resposta genérica para endereços cadastrados e não cadastrados, sem revelar a existência da conta | R |
| E2E-062 | J01/J02 | Maiúsculas e espaços externos no e-mail são desconsiderados na identificação da conta, no login, nas solicitações de e-mail e nos limites por endereço; essas variações não criam outra identificação nem reiniciam as contagens | R |
| E2E-063 | J01/J02/J05 | Pontos e sufixos `+` permanecem na normalização do e-mail; endereços que diferem por esses elementos mantêm identificações e agrupamentos distintos, sem aplicar equivalências específicas de provedores | R |
| E2E-064 | J03 | Duas abas alteram um rascunho a partir do mesmo estado; a alteração válida já gravada é preservada, e salvar a versão desatualizada exige recarregar e revisar, sem sobrescrita silenciosa | R |
| E2E-065 | J06/J07 | Confirmação e cancelamento simultâneos do mesmo comprovante aceitam a primeira alteração válida gravada; a outra ação exige recarregar e revisar o estado atual antes de uma nova tentativa | R |
| E2E-066 | J03/J06/J07/J08 | Falha na gravação da alteração ou do histórico desfaz a operação inteira; não ficam dados alterados sem histórico nem evento que indique uma operação não realizada | R |
| E2E-067 | J05 | Após gravar o envio, falha na geração do PNG preserva a participação e mantém resumo e identificador na tela. Tentar gerar novamente produz a imagem do mesmo comprovante, com os mesmos jogos e valor, sem criar outra participação | R |
| E2E-068 | J01 | Falha no envio da ativação após gravar o cadastro preserva a mesma conta aguardando ativação; a tela orienta Reenviar ativação, respeitando os limites e a resposta genérica. Nova tentativa reutiliza a conta, e criar bolões permanece bloqueado até confirmar o e-mail | R |

## Verificações técnicas propostas

Estes itens detalham confiabilidade e controle de acesso. Seus contratos exatos serão fechados na implementação.

| ID | Verificação |
| --- | --- |
| TEC-001 | Organizador não consulta nem modifica bolões e comprovantes de outro organizador, inclusive por chamada direta à API |
| TEC-002 | Backend recalcula valores e valida modalidade, limites e prazos, sem confiar apenas na interface |
| TEC-003 | Envios concorrentes não ultrapassam as regras de combinação repetida, nem duplicam uma requisição idempotente |
| TEC-004 | Finalização concorrente com confirmação/cancelamento verifica o estado atualizado, exige envios encerrados, bloqueia pendências e mantém composição consistente e identificável; alterações posteriores da composição exigem reabertura explícita |
| TEC-005 | Falha na geração do PNG após a gravação mantém a participação, o resumo e o identificador; Tentar gerar novamente repete apenas a geração da imagem do mesmo comprovante, preservando jogos e valor sem duplicação |
| TEC-006 | Nginx roteia frontend e API em `/api/v1` e mantém aplicação/banco sem publicação direta de portas externas |
| TEC-007 | Recuperação de senha trata respostas, tentativas e falhas de e-mail conforme a política técnica definida |
| TEC-008 | Datas são comparadas por instantes consistentes; validar antes, no limite exato e depois segundo o contrato de prazo definido |
| TEC-009 | Endpoints seguem o contrato documentado em OpenAPI; respostas de erro preservam `code`, `message`, `requestId` e erros em `fields` quando aplicável, permitindo tratamento consistente e correlação com logs sem expor dados de outros organizadores ou participantes |
| TEC-010 | Ativação e recuperação de senha são capturadas na caixa de testes em desenvolvimento, CI e homologação, sem entrega externa; validar links e falhas com dados sintéticos. Entrega aos destinatários reais é reservada à configuração de produção |

## Decisões de produto consolidadas

P01 a P05 possuem decisão de produto registrada. Os resultados esperados abaixo são candidatos a implementação e revisão; os testes ainda não foram executados.

A pendência P01 foi resolvida: as regras de edição estão registradas em J03 e a sequência configurada envios <= pagamento < sorteio é coberta por E2E-050 e E2E-051.

A pendência P02 foi resolvida: aceitar ou recusar o pagamento fora do prazo é decisão do organizador, coberta por E2E-044 e E2E-045. Mantém-se a exigência de reabertura explícita para alterações da composição após a finalização, conforme E2E-037.

A pendência P03 foi resolvida: E2E-052 e E2E-053 cobrem a conferência manual da divergência com observação e preservação dos dados originais, antes da confirmação do pagamento.

A pendência P04 foi resolvida: E2E-041 cobre parcelas arredondadas para baixo em centavos e resíduo destinado ao organizador, destacado no demonstrativo e conciliado com o total.

A pendência P05 foi resolvida: E2E-054 a E2E-057 cobrem ausência de participantes confirmados, Sem premiação, valor positivo quando há jogos válidos premiados e rejeição de valores negativos ou inválidos.

## Uso aprovado no CI/CD

| Etapa | Execução aprovada | Navegadores |
| --- | --- | --- |
| Integração em develop | Smoke em ambiente temporário com as versões exatas dos componentes | Chromium |
| Homologação | Regressão completa das jornadas aprovadas, incluindo cenários negativos e as três modalidades; emulação de celular nas jornadas dos participantes | Chromium, Firefox e WebKit |
| Produção, após deploy | Smoke de disponibilidade e navegação não destrutivas; entrada externa pelo Tunnel e verificação interna quando aplicável | Chromium |

A regressão de homologação reprovada bloqueia a promoção para produção. O smoke de produção terá conjunto próprio de verificações não destrutivas; as marcações S da matriz são candidatas ao smoke em ambiente isolado e não autorizam criação ou alteração de dados reais em produção.

Se o smoke após deploy em produção falhar, a implantação será marcada como reprovada e suas evidências serão preservadas. O retorno à última versão estável será acionado manualmente, após verificar a compatibilidade com o estado do banco e as migrações executadas. Uma eventual restauração do banco será uma decisão separada, considerando os dados registrados após o deploy. Os procedimentos operacionais serão detalhados no planejamento de CI/CD.

A credencial técnica do Cloudflare Access permite aos testes alcançar a homologação; ela não substitui as contas de teste nem os cenários de autenticação e autorização da aplicação. A configuração e a gestão dessa credencial serão detalhadas na implementação.

No CI isolado, o gateway é testado na rede temporária. A entrada real pelo Cloudflare Tunnel será verificada depois da implantação no ambiente correspondente.

Política de repetições aprovada: até uma repetição automática por teste E2E que falhar, para diagnóstico, totalizando no máximo duas tentativas. As evidências da falha original e da repetição, quando realizada, são preservadas. Um teste que falha inicialmente e passa na repetição é classificado como instável (flaky).

Em homologação, tanto testes reprovados quanto instáveis bloqueiam a promoção. O desbloqueio exige investigação e nova execução aprovada da suíte exigida para a mesma combinação de imagens; passar somente na repetição não qualifica a versão. A retenção das evidências detalhadas está aprovada em 30 dias; formato, armazenamento e mecanismo de expiração continuam em refinamento.

Os casos longos e de concorrência podem ser distribuídos entre integração de backend e E2E, mantendo rastreabilidade nesta matriz.

A promoção deverá aguardar o resultado da suíte; o simples disparo de uma execução não comprova sua aprovação. Detalhes dos eventos, proteções de branch, aprovações e configuração da retenção serão fechados no planejamento de CI/CD, preservando os prazos já aprovados.

## Rastreabilidade para a entrega

O [backlog inicial do MVP](backlog-mvp.md) relaciona os 68 cenários às nove histórias funcionais e as dez verificações aos habilitadores e histórias correspondentes. A referência orienta implementação e revisão; não significa teste automatizado existente ou resultado aprovado. A base de automação e a distribuição por suíte são tratadas em TB-EN-005.
