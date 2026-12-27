# Jornadas do MVP — Turma Bolão

Consolidação candidata v1.0, atualizada em 27/12/2026 a partir das decisões de produto e técnicas registradas. A incorporação desta consolidação permanece em revisão por PR.

Este documento registra comportamentos acordados e identifica pendências. Não representa implementação, execução de testes ou aprovação das decisões ainda abertas. A matriz derivada está em [cenarios-e2e-mvp.md](cenarios-e2e-mvp.md).

## Escopo e atores

- Organizador: cadastro público, confirmação do e-mail e acesso autenticado à gestão dos seus bolões.
- Participante: participação sem conta ou login, com nome completo, WhatsApp com DDD e e-mail obrigatórios. O e-mail informado não exige confirmação.
- O MVP atende somente Mega-Sena, Lotofácil e Quina, com um concurso por bolão e apostas simples.
- O uso da plataforma pelo organizador será gratuito no MVP.
- A gestão e os dados de cada organizador devem permanecer isolados.

| Modalidade | Dezenas distintas por jogo | Números disponíveis |
| --- | ---: | --- |
| Mega-Sena | 6 | 01 a 60 |
| Lotofácil | 15 | 01 a 25 |
| Quina | 5 | 01 a 80 |

As quantidades da tabela delimitam o formato aceito no MVP. As faixas de premiação por quantidade de acertos estão aprovadas em J09; os detalhes de implementação da validação serão definidos posteriormente.

## Padronização de contatos aprovada

| Campo | Regra aprovada |
| --- | --- |
| E-mail | Remover espaços no início e no fim e comparar sem diferenciar maiúsculas de minúsculas |
| Pontos e sufixos `+` no e-mail | Permanecem parte do endereço e não são removidos |
| WhatsApp | Exigir DDD e comparar somente os dígitos, desconsiderando a máscara |
| Dados de cada envio | Preservar os dados informados no comprovante e usar a versão normalizada para comparações e agrupamento |

A regra de e-mail vale para a identificação das contas de organizador, o login, as solicitações de e-mail e seus limites e o agrupamento das participações dentro de cada bolão. Variações apenas de maiúsculas ou espaços externos correspondem ao mesmo e-mail normalizado.

Pontos e sufixos `+` são preservados, sem regras específicas de provedores. Por exemplo, `Ana@Exemplo.com` e `ana@exemplo.com` correspondem ao mesmo e-mail; `ana+grupo@exemplo.com` permanece distinto de `ana@exemplo.com`.

Uma diferença apenas na máscara do WhatsApp não caracteriza divergência de contato. Uma diferença nos dígitos continua sujeita à conferência prevista em J05. A normalização para comparação não reescreve os dados originais de cada envio.

## J01 — Cadastro e ativação do organizador

**Objetivo:** permitir que uma pessoa obtenha acesso para organizar bolões.

**Fluxo principal:**

1. Selecionar Criar conta.
2. Informar nome, e-mail, senha e confirmação da senha. A senha deve respeitar a política de comprimento e composição aprovada abaixo.
3. A conta aguarda confirmação do e-mail; a plataforma envia um link de ativação válido por 24 horas, de uso único.
4. Confirmar o e-mail.
5. A conta fica ativa e pode acessar a gestão e criar bolões.

A criação de bolões fica bloqueada antes da ativação. O link de ativação é válido por 24 horas e de uso único; links expirados ou já consumidos não ativam a conta. O reenvio segue os limites de e-mail aprovados abaixo; um novo link emitido invalida o anterior da mesma finalidade. O tratamento de e-mail já cadastrado será detalhado no refinamento técnico; a falha no envio da ativação segue o comportamento aprovado abaixo. Os textos específicos das respostas serão definidos no refinamento técnico, preservando a resposta genérica nas solicitações de e-mail.

**Falha no envio do e-mail de ativação após o cadastro:**

- A conta já criada permanece aguardando ativação; a falha de envio preserva o cadastro.
- A tela orienta o organizador a usar **Reenviar ativação**, respeitando o intervalo e a quantidade de solicitações aprovados.
- A nova tentativa reutiliza a conta existente.
- Criar bolões continua bloqueado até a confirmação do e-mail.
- As solicitações de reenvio preservam a resposta genérica já aprovada e a regra de substituição do link anterior quando um novo link for emitido.

## J02 — Login, saída e recuperação de senha

**Objetivo:** permitir acesso à gestão e recuperação autônoma da conta.

- O organizador entra com sua conta ativa e pode encerrar a sessão.
- A sessão tem duração máxima de 1 hora, correspondente ao tempo de vida do token de autenticação. Ao expirar, o token deixa de autorizar o acesso e é necessário novo login.
- A sessão também é encerrada após 30 minutos sem atividade. Vale o limite que ocorrer primeiro: 30 minutos de inatividade ou 1 hora desde o login.
- Para recuperar a senha, informa o e-mail e recebe um link válido por 30 minutos, de uso único. Solicitar esse link não encerra as sessões existentes.
- O link permite definir uma nova senha, respeitando a mesma política de comprimento e composição do cadastro.
- A redefinição concluída invalida todas as sessões existentes e exige novo login com a nova senha.
- Links de recuperação expirados, já consumidos ou substituídos por um novo link da mesma finalidade não permitem redefinir a senha. As solicitações de recuperação seguem os limites e a resposta genérica definidos abaixo; os textos específicos serão detalhados no refinamento técnico.

A recuperação autônoma por e-mail está aprovada.

### Política de acesso aprovada

| Item | Decisão |
| --- | --- |
| Comprimento da senha | Entre 8 e 64 caracteres, inclusive |
| Letra maiúscula | Pelo menos uma |
| Número | Pelo menos um |
| Caractere especial | Pelo menos um |
| Duração máxima da sessão | 1 hora, correspondente ao tempo de vida do token |
| Inatividade | Encerrar a sessão após 30 minutos sem atividade |
| Redefinição da senha concluída | Invalidar todas as sessões existentes e exigir novo login |
| Link de ativação | Validade de 24 horas, de uso único |
| Link de recuperação de senha | Validade de 30 minutos, de uso único |

A política de senha aplica-se ao cadastro e à redefinição. A lista de caracteres especiais aceitos e os detalhes da validação serão definidos na implementação.

Uma ativação ou redefinição de senha bem-sucedida consome o respectivo link, impedindo sua reutilização.

A sessão termina no primeiro limite atingido: 30 minutos sem atividade ou 1 hora desde o login. A solicitação do link de recuperação preserva as sessões; a invalidação de todas elas ocorre somente após a redefinição bem-sucedida da senha.


### Limites de login e solicitações de e-mail aprovados

| Item | Regra aprovada |
| --- | --- |
| Tentativas de login | Após 5 tentativas incorretas em 15 minutos por conta, pausar novas tentativas por 15 minutos |
| Intervalo entre solicitações de e-mail | Mínimo de 60 segundos, por endereço e por finalidade |
| Quantidade de solicitações de e-mail | Máximo de 5 por hora, por endereço e por finalidade |
| Reenvio de link | Um novo link emitido invalida o anterior da mesma finalidade |
| Resposta das solicitações de e-mail | Genérica, sem revelar se o endereço está cadastrado |

Os limites de e-mail aplicam-se às solicitações de ativação e recuperação de senha, avaliadas separadamente por endereço e por finalidade. A pausa de login restringe novas tentativas daquela conta e preserva as sessões que já estavam abertas.

A emissão de um link de recuperação continua sem encerrar sessões. Todas as sessões são invalidadas somente após a redefinição bem-sucedida da senha, conforme J02.

Os limites adicionais por IP, a implementação das janelas de contagem e os textos específicos das respostas serão definidos na implementação.

### E-mails de ativação e recuperação por ambiente aprovados

| Ambiente | Comportamento aprovado |
| --- | --- |
| Desenvolvimento, CI e homologação | Capturar as mensagens em uma caixa de testes consultável pela equipe, sem entrega externa |
| Produção | Enviar aos destinatários reais pelo serviço configurado |

Os ambientes de teste usam dados sintéticos para validar links e falhas de envio. O serviço específico, as configurações e o acesso à caixa de testes serão definidos na implementação.

Esta separação aplica-se aos e-mails de ativação e recuperação de senha. Os alertas técnicos de backup seguem sua política específica no planejamento de CI/CD.

## J03 — Configurar um bolão

**Objetivo:** preparar as condições apresentadas aos participantes.

O organizador escolhe a modalidade e informa manualmente o número do concurso e a data/hora prevista do sorteio. Cada bolão pertence a um único concurso.

| Configuração | Decisão |
| --- | --- |
| Modalidade | Escolhida pelo organizador; fixa após a abertura |
| Número do concurso | Informado pelo organizador; fixo após a abertura |
| Data/hora prevista do sorteio | Pode ser corrigida após a abertura, com histórico e aviso na página, mantendo modalidade e número do concurso |
| Apelido do concurso naquele bolão | Opcional; fixo após a abertura |
| Descrição | Opcional; editável após a abertura, com histórico |
| Instruções adicionais | Opcionais; editáveis após a abertura, com histórico |
| Preço por jogo | Definido pelo organizador; fixo após a abertura |
| Regra de rateio | Escolhida pelo organizador; fixa após a abertura |
| Limite de jogos por envio | Definido pelo organizador como inteiro de 1 a 10, inclusive; fixo após a abertura |
| Prazo de recebimento de envios | Data/hora de encerramento automático; pode ser prorrogado enquanto o bolão estiver aberto, com histórico e aviso na página |
| Prazo de pagamento | Data/hora próprias, definidas pelo organizador na configuração; fixas após a abertura |
| Pagamento | Somente Pix no MVP |
| Chave Pix e favorecido | Obrigatórios; fixos após a abertura |
| WhatsApp do organizador | Pode ser atualizado após a abertura, com histórico e aviso na página |

A apresentação mantém modalidade e número do concurso visíveis junto ao apelido. Descrição e instruções complementam as regras estruturadas. O contato de WhatsApp do organizador deverá estar disponível para o fluxo manual; o local de sua configuração será detalhado.

O prazo de pagamento fica fixo após a abertura. O prazo de envios pode ser prorrogado enquanto o bolão estiver aberto. Modalidade e número do concurso ficam fixos após a abertura; para mudar esses campos, o organizador cria outro bolão. A data/hora do sorteio pode ser corrigida após a abertura, com histórico e aviso na página, mantendo modalidade e número do concurso. Essa correção não altera automaticamente os prazos de envio ou pagamento e não reabre envios encerrados. O WhatsApp do organizador pode ser atualizado após a abertura, com histórico e aviso na página.

## J04 — Abrir e compartilhar

**Objetivo:** disponibilizar o bolão para recebimento de participações.

O organizador abre o bolão e compartilha seu link. A página permite consultar suas informações, condições, prazos, regra de rateio e dados de pagamento antes do envio.

Os campos explicitamente fixos em J03 passam a ser bloqueados para edição.

A abertura exige a sequência: **prazo de envios <= prazo de pagamento < data/hora do sorteio**. Envios e pagamentos podem ter o mesmo limite; o sorteio deve ser posterior a ambos.

A prorrogação dos envios e a correção da data/hora do sorteio também devem respeitar essa sequência. Configurações incompatíveis são recusadas, sem alterar automaticamente outros prazos. A regra trata das datas configuradas; a aceitação individual de pagamentos atrasados continua a critério do organizador, conforme J06.

## J05 — Registrar participação e obter imagem

**Objetivo:** permitir que a pessoa envie seus jogos e receba um comprovante de participação.

1. Acessar o link e consultar as condições do bolão.
2. Informar nome completo, WhatsApp com DDD e e-mail.
3. Preencher um ou mais jogos simples da modalidade, respeitando o limite por envio definido no bolão, que deve estar entre 1 e 10 jogos.
4. Revisar os dados, os jogos e o valor total.
5. Concluir o envio.
6. Receber resumo na tela e comprovante em imagem PNG, inicialmente Aguardando confirmação de pagamento.
7. Baixar a imagem e encaminhá-la ao WhatsApp do organizador.

O comprovante contém identificador, dados do participante, modalidade, concurso, jogos, valor, regra de rateio e instruções de pagamento, incluindo o prazo configurado.

**Limite de jogos por envio:**

- O teto da plataforma no MVP é de 10 jogos por envio, nas três modalidades.
- O organizador define para cada bolão um limite inteiro de 1 a 10, inclusive; esse limite fica fixo após a abertura.
- Um envio deve respeitar o limite configurado e o teto da plataforma. A validação ocorre na interface e no backend.
- A pessoa pode continuar fazendo vários envios, cada um com identificador, comprovante e situação de pagamento próprios.
- A geração e a legibilidade do PNG serão validadas também para o limite de 10 jogos.

**Identificação e vários envios:**

- Uma pessoa pode fazer vários envios no mesmo bolão.
- Cada envio possui identificador, comprovante, jogos, valor e situação de pagamento próprios.
- O agrupamento de participantes usa o e-mail normalizado dentro de cada bolão, conforme a padronização aprovada.
- E-mail e telefone têm validação de formato; o e-mail do participante não exige confirmação.
- Um novo envio com o mesmo e-mail normalizado e nome ou WhatsApp divergentes é aceito e sinalizado ao organizador. No WhatsApp, a comparação usa somente os dígitos; diferenças apenas na máscara não geram divergência.
- Cada comprovante preserva os dados daquele envio.
- Quando houver divergência sinalizada, o organizador deve registrar a conferência manual e uma observação antes de confirmar o pagamento do comprovante.
- A conferência fica no histórico, com identificação do organizador, data/hora e observação. Ela não altera os dados originais dos comprovantes nem o agrupamento por e-mail.
- A página pública não apresenta os dados de envios anteriores.

**Combinações repetidas:**

- Para o mesmo e-mail normalizado no mesmo bolão, uma combinação já presente em comprovante pendente ou confirmado é bloqueada, inclusive em outro envio.
- A ordem de seleção das dezenas não torna a combinação diferente.
- Comprovantes cancelados não impedem novo envio da combinação.
- Pessoas identificadas por e-mails diferentes podem informar combinações iguais.
- Dentro de um jogo, as dezenas são sempre distintas.

**Falha na geração do PNG:**

- Se o envio já foi gravado, a participação permanece registrada mesmo quando a geração da imagem falhar.
- A tela mantém o resumo e o identificador do comprovante.
- O botão **Tentar gerar novamente** repete somente a geração da imagem, usando o mesmo comprovante.
- A nova tentativa preserva identificador, jogos e valor e não cria outra participação.

**Consistência do envio:**

- Nova tentativa após falha de conexão recupera o mesmo comprovante quando o envio já tiver sido gravado.
- Jogos enviados ficam imutáveis.
- Para corrigi-los, o organizador cancela o comprovante original e a pessoa faz novo envio, com outro identificador e imagem, enquanto o bolão estiver aberto.
- O backend valida o prazo mesmo quando o formulário foi aberto antes do encerramento.
- O acompanhamento posterior é manual pelo WhatsApp, sem portal de consulta do participante no MVP.

## J06 — Conferir pagamentos

**Objetivo:** registrar a conferência integral do recebimento.

- O participante envia o comprovante bancário ao WhatsApp do organizador, acompanhado do identificador da participação.
- O organizador verifica o recebimento no banco e confirma o comprovante na plataforma.
- A confirmação exige o recebimento integral do valor daquele comprovante.
- Até a confirmação, seus jogos não compõem o rateio.
- O prazo para realizar o pagamento é configurado no bolão. A conferência pode acontecer depois, considerando a data do pagamento.
- Não há acompanhamento de pagamentos parciais no MVP.
- O organizador decide se aceita ou recusa um pagamento efetivamente realizado fora do prazo. O atraso, por si só, não impõe recusa automática.
- Ao aceitar, o organizador pode confirmar o recebimento integral; ao recusar, cancela o comprovante e trata eventual devolução manualmente.
- A decisão fica no histórico e respeita o bloqueio da composição após a finalização. Correções posteriores seguem a reabertura explícita da conferência prevista em J08.
- O prazo de pagamento permanece fixo após a abertura. Aceitar um pagamento atrasado não altera esse prazo nem reabre novos envios.

## J07 — Cancelar comprovante

**Objetivo:** invalidar um envio, preservando o histórico.

- O organizador pode cancelar comprovantes pendentes ou confirmados.
- O motivo é obrigatório, e a ação fica no histórico.
- O comprovante cancelado deixa de contar no rateio.
- Os demais comprovantes da pessoa permanecem independentes.
- Se houver outro comprovante confirmado, a pessoa continua elegível ao rateio.
- Uma eventual devolução é tratada manualmente pelo organizador.
- A correção de jogos segue o fluxo de cancelamento e novo envio descrito em J05.

## J08 — Encerrar envios e finalizar conferência

São duas etapas distintas.

**Encerrar envios:**

- Acontece automaticamente na data/hora vigente, considerando as prorrogações registradas, ou por ação manual antecipada.
- Enquanto o bolão estiver aberto e o prazo vigente não tiver vencido, o organizador pode prorrogá-lo para uma data/hora posterior, com histórico e aviso na página.
- A prorrogação dos envios preserva o prazo de pagamento configurado, que permanece fixo após a abertura.
- Depois do encerramento manual ou do vencimento do prazo vigente, uma alteração de data não permite reabrir o recebimento de envios.
- Bloqueia novos envios de forma definitiva no MVP.
- Não impede a conferência dos pagamentos e os cancelamentos dos registros existentes.

**Finalizar conferência:**

- Exige que o recebimento de novos envios já esteja encerrado, por ação manual ou pelo vencimento do prazo vigente.
- Se ainda estiver recebendo participações, a plataforma bloqueia a finalização e orienta o organizador a encerrar os envios primeiro.
- Exige que todos os comprovantes estejam confirmados ou cancelados.
- Havendo pendências, a plataforma lista os comprovantes a resolver e bloqueia a finalização.
- Congela a composição válida do bolão para o rateio, verificando o estado atualizado mesmo quando houver alterações simultâneas.
- Cada finalização válida gera uma versão da composição, identificando participantes, comprovantes e jogos considerados.
- Deve ocorrer antes do registro do resultado e da apuração.

**Correções posteriores:**

- Exigem reabertura explícita da conferência e histórico.
- Invalidam a apuração vigente até nova finalização e apuração, preservando a anterior no histórico. A nova finalização gera uma nova versão da composição.
- Reabrir a conferência não reabre o recebimento de participações.

### Concorrência e histórico aprovados

As regras abaixo aplicam-se às alterações de bolões, à confirmação ou ao cancelamento de comprovantes e à finalização da conferência.

| Situação | Comportamento aprovado |
| --- | --- |
| Salvar dados desatualizados | Preservar a alteração já gravada e pedir para recarregar antes de tentar novamente |
| Confirmar e cancelar simultaneamente o mesmo comprovante | Aceitar a primeira alteração válida gravada; a outra exige recarregar e revisar a situação atual |
| Finalizar a conferência durante uma alteração | Verificar o estado atualizado, exigir envios encerrados, impedir finalização com pendências e congelar uma composição consistente |
| Gravar alteração e histórico | Persistir os dois juntos, em uma operação atômica; se uma parte falhar na gravação, desfazer a operação inteira |

Uma alteração baseada em dados desatualizados não sobrescreve a mudança já confirmada. O organizador deve recarregar e revisar o estado atual antes de tentar novamente.

A finalização deve respeitar os dados atualizados no momento da operação, inclusive verificar se os envios estão encerrados e se todos os comprovantes foram confirmados ou cancelados. Alterações da composição após a finalização continuam exigindo reabertura explícita da conferência, com histórico e invalidação da apuração anterior conforme as regras já aprovadas.

A falha na gravação do histórico não pode deixar a alteração de dados efetivada sem o evento correspondente; a falha na alteração também não pode deixar um histórico que indique uma operação não realizada.

Os mecanismos de controle de concorrência, o formato das versões e os contratos de erro e apresentação do aviso serão detalhados na implementação.

## J09 — Informar resultado, apurar e calcular rateio

**Objetivo:** conferir os jogos e calcular a divisão do valor informado pelo organizador.

1. Com a conferência finalizada, informar manualmente o resultado do concurso.
2. Revisar e confirmar as dezenas.
3. Comparar o resultado com os jogos e identificar os acertos e as faixas premiadas conforme a modalidade.
4. Identificar os jogos premiados válidos e seus comprovantes.
5. Se houver jogos válidos premiados, informar um valor positivo destinado ao rateio; caso contrário, registrar Sem premiação com valores zerados.
6. Calcular as proporções e os valores individuais sobre a composição congelada; registrar na apuração a versão da composição, o resultado e o valor utilizados.
7. O organizador comunica o resultado e o rateio pelo WhatsApp.

O total destinado ao rateio é informado pelo organizador; sua obtenção automática a partir de um provedor não foi definida. O pagamento do prêmio aos participantes não é automatizado por esta jornada.

### Classificação dos jogos na apuração aprovada

Cada jogo válido da composição finalizada será classificado pela modalidade e pela quantidade de acertos em relação ao resultado informado manualmente pelo organizador.

| Modalidade | Quantidades de acertos premiadas | Referência oficial |
| --- | --- | --- |
| Mega-Sena | 4, 5 ou 6 | [CAIXA — Mega-Sena](https://loterias.caixa.gov.br/Paginas/mega-sena.aspx) |
| Lotofácil | 11, 12, 13, 14 ou 15 | [CAIXA — Lotofácil](https://loterias.caixa.gov.br/paginas/lotofacil.aspx) |
| Quina | 2, 3, 4 ou 5 | [CAIXA — Quina](https://loterias.caixa.gov.br/Paginas/Quina.aspx) |

As regras acima aplicam-se às apostas simples já delimitadas para o MVP. Quantidades de acertos abaixo da menor faixa premiada não classificam o jogo como premiado.

O resultado e o valor total destinado ao rateio permanecem informados manualmente pelo organizador. A classificação dos acertos não substitui essa informação financeira nem altera a regra de rateio configurada no bolão.

**Condições de apuração e cálculo:**

- Sem participantes confirmados na composição finalizada, bloquear o cálculo do rateio, sem atribuir automaticamente o total ao organizador.
- Sem jogos válidos premiados, registrar Sem premiação com valores zerados, inclusive resíduo.
- Com jogos válidos premiados e participantes elegíveis, exigir valor positivo para calcular o rateio.
- Valores negativos ou inválidos impedem concluir a apuração financeira.

| Regra escolhida no bolão | Base do cálculo |
| --- | --- |
| Igual por pessoa confirmada | Uma parte por e-mail com pelo menos um comprovante confirmado, independentemente da quantidade de jogos ou envios |
| Proporcional aos jogos pagos | Soma dos jogos dos comprovantes confirmados de cada e-mail |

O prêmio compartilhado segue a regra do bolão para todos os participantes elegíveis, não apenas para quem enviou o jogo premiado.

**Centavos:** calcular a parcela de cada participante conforme a regra do bolão e arredondá-la para baixo em centavos. O resíduo, igual ao total informado menos a soma das parcelas, fica com o organizador e é destacado separadamente no demonstrativo.

A soma das parcelas individuais mais o resíduo do organizador deve ser exatamente igual ao total destinado ao rateio. A regra vale para os dois modelos de rateio. Se o organizador também for participante elegível, sua parcela regular e o resíduo aparecem separados, sem contar sua participação duas vezes.

Exemplo: R$ 100,00 divididos igualmente entre três pessoas resultam em R$ 33,33 para cada uma e R$ 0,01 de resíduo para o organizador. Essa regra pressupõe um rateio válido; sem participantes elegíveis, o cálculo fica bloqueado.

Correções do resultado ou do valor destinado ao rateio geram nova apuração, preservando a anterior no histórico. Alterações da composição seguem a reabertura de conferência de J08.

### Versionamento da composição e da apuração aprovado

| Registro | Regra aprovada |
| --- | --- |
| Composição | Cada finalização da conferência gera uma versão que identifica participantes, comprovantes e jogos considerados |
| Apuração | Registra a versão da composição, o resultado e o valor utilizados no cálculo |
| Correção do resultado ou do valor destinado ao rateio | Gera nova apuração e preserva a anterior no histórico |
| Reabertura da conferência | Invalida a apuração vigente até nova finalização e cálculo |

As versões permitem explicar e reproduzir cada rateio com os dados usados naquele momento. Uma apuração anterior mantém a referência à sua composição, resultado e valor originais, mesmo após novas correções ou conferências.

A nova finalização após uma reabertura produz outra versão da composição; o novo cálculo referencia essa versão. Reabrir a conferência continua sem permitir novos envios.

O formato dos identificadores, a representação das versões, a persistência e os contratos de consulta serão detalhados na implementação.

## Pendências de produto

As pendências P01 a P05 foram resolvidas no refinamento de produto. As decisões estão consolidadas abaixo e seguem o processo de revisão por PR. O refinamento técnico permanece em andamento.

Não há decisão em aberto em P01 a P05. Os detalhes técnicos remanescentes estão relacionados abaixo e serão tratados nas histórias correspondentes do [backlog inicial do MVP](backlog-mvp.md), preservando as regras aprovadas.

## Decisões de pendências resolvidas

| ID | Decisão |
| --- | --- |
| P01 | Modalidade, número do concurso e prazo de pagamento fixos; sorteio e WhatsApp atualizáveis com histórico e aviso; envios prorrogáveis apenas enquanto abertos; sequência obrigatória de envios <= pagamento < sorteio |
| P02 | Aceitação ou recusa de pagamento fora do prazo a critério do organizador, com histórico e respeito à finalização da conferência |
| P03 | Divergência conferida manualmente com observação e histórico antes da confirmação do pagamento; dados originais e agrupamento por e-mail preservados |
| P04 | Parcelas arredondadas para baixo em centavos; resíduo destinado ao organizador e destacado separadamente, com conciliação exata do total |
| P05 | Sem participantes confirmados: cálculo bloqueado; sem jogos válidos premiados: Sem premiação e valores zero; com jogos válidos premiados: valor positivo; valores negativos ou inválidos impedem concluir |

## Contrato da API e padrão de erros aprovados

Os endpoints da API serão documentados em OpenAPI. O contrato HTTP mantém o prefixo versionado `/api/v1` e o acesso pelo gateway já aprovados.

As respostas de erro da API terão um formato único com os seguintes campos:

| Campo | Finalidade aprovada |
| --- | --- |
| `code` | Código estável para o frontend identificar o problema |
| `message` | Mensagem clara para apresentação ao usuário |
| `fields` | Erros associados aos campos, quando aplicável |
| `requestId` | Identificador para localizar a ocorrência nos logs |

O padrão deve permitir tratar de forma consistente campos inválidos, sessão expirada, limites de tentativas e dados desatualizados, preservando o isolamento dos dados de organizadores e participantes.

O catálogo de endpoints, os schemas, os tipos e a estrutura detalhada de `fields`, os códigos de erro, os status HTTP e o mecanismo de correlação com os logs ainda serão definidos na implementação. Esta decisão registra o formato e a documentação escolhidos; não representa uma especificação OpenAPI completa ou endpoints implementados.

## Refinamento técnico posterior

- Detalhamento dos caracteres especiais aceitos e da validação da senha de 8 a 64 caracteres com pelo menos uma maiúscula, um número e um caractere especial; duração máxima da sessão e do token já aprovada em 1 hora.
- Implementação dos limites aprovados de login e solicitações de e-mail, limites adicionais por IP, janelas de contagem, textos das respostas, definição operacional de atividade, expiração e invalidação das sessões e aplicação da padronização aprovada de contatos. As regras de tentativas, reenvio, resposta genérica e normalização estão aprovadas nas seções correspondentes.
- Limites técnicos de payload e parâmetros de geração e legibilidade das imagens. Já aprovados: teto de 10 jogos por envio nas três modalidades, limite configurável de 1 a 10 por bolão e nova tentativa de geração do PNG sobre o mesmo comprovante gravado, mantendo resumo, identificador, jogos e valor sem duplicar participação.
- Mecanismos de concorrência entre fechamento, envio, cancelamento, confirmação e finalização. Já aprovados: rejeitar alterações com dados desatualizados, preservar a primeira alteração válida nos conflitos, revalidar o estado ao finalizar a conferência e gravar alteração e histórico de forma atômica.
- Implementação da persistência atômica do histórico, formato dos identificadores e representação das versões. Já aprovados: gravação conjunta sem efeitos parciais, composição versionada a cada finalização e apuração vinculada à composição, ao resultado e ao valor usados, com preservação das anteriores no histórico.
- Serviço e configurações da integração de e-mail, mecanismos de falha e reenvio e acesso à caixa de testes. Já aprovados: captura de ativação e recuperação em desenvolvimento, CI e homologação, sem entrega externa; entrega real em produção. Na falha de ativação após o cadastro, preservar a conta pendente e permitir reenvio nos limites definidos, reutilizando a conta.
- Catálogo de endpoints, schemas, tipos, estrutura detalhada de `fields`, códigos de erro, status HTTP e correlação com logs, sem expor dados de outros organizadores ou participantes. Documentação em OpenAPI e padrão de erros com `code`, `message`, `fields` quando aplicável e `requestId` já aprovados.

## Contexto técnico e CI/CD

**Confirmado na conversa:** React + TypeScript; Node.js + Fastify; MariaDB; desenvolvimento somente na máquina de cada desenvolvedor, com ambiente e dados próprios e separado do ambiente temporário do CI; homologação e produção inicialmente no mesmo servidor local, com serviços, redes, bancos, volumes e credenciais separados e endereços distintos; homologação com acesso restrito via Cloudflare Access para pessoas autorizadas e credencial técnica específica para testes automatizados, usando somente dados sintéticos; Cloudflare Tunnel; Nginx como gateway entre a entrada pública e o backend; API versionada com prefixo `/api/v1`, acessada pelo frontend através do gateway; Docker Compose para definir serviços, redes e volumes dos ambientes locais e temporários; GitHub Actions como orquestrador, CI nos runners do GitHub e publicação manual em runner local dedicado; imagens Docker privadas da AuronForge no GHCR, geradas pelo CI e baixadas pelo servidor local; promoção das mesmas imagens homologadas para produção, sem novo build; infra responsável por prover e operar os ambientes e executar o deploy das versões elegíveis, preservando builds e testes nos respectivos repositórios; Playwright Test + TypeScript para E2E, com smoke na integração em develop, regressão completa em homologação e smoke não destrutivo após deploy em produção; regressão reprovada bloqueia a promoção; até uma repetição automática por teste E2E que falhar, para diagnóstico e com preservação das evidências; teste instável em homologação bloqueia a promoção até investigação e nova execução aprovada; falha no smoke de produção reprova a implantação e preserva evidências, com retorno manual à última versão estável condicionado à compatibilidade das migrações e restauração do banco tratada separadamente; Chromium na integração e no smoke de produção, Chromium/Firefox/WebKit em homologação e emulação de celular nas jornadas dos participantes em homologação; cobertura mínima de 85% por métrica (linhas, instruções, funções e ramificações) separadamente para frontend e backend.

**Ainda a detalhar tecnicamente:** configurações de Compose e gateway; convenções de nomes e tags das imagens; formatos e armazenamento do manifesto, registro de implantação e evidências; seleção de cenários por suíte e perfis móveis; configuração dos runners, instrumentação e escopo da cobertura. As políticas já aprovadas — incluindo acionamento, retenção, navegadores, repetições e critérios de promoção — permanecem no [planejamento de CI/CD](planejamento-ci-cd.md). O [backlog inicial](backlog-mvp.md) organiza sua execução.

O refinamento das jornadas antecede a criação dos workflows. Este registro não cria pipelines, provisiona ambientes ou publica aplicações.

## Evoluções futuras

| Item | Situação |
| --- | --- |
| Jogos com mais dezenas nas três modalidades | [Backlog discovery #1](https://github.com/AuronForge/turma-bolao-discovery/issues/1), pós-MVP |
| Integração com plataformas de pagamento | [Backlog discovery #2](https://github.com/AuronForge/turma-bolao-discovery/issues/2), possibilidade pós-MVP |
| Cobrança ao organizador pelo uso da plataforma | Intenção de evolução; modelo e preços a definir; MVP gratuito |
