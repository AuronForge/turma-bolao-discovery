# Planejamento de CI/CD

Situação: TB-EN-004 concluído em 31/12/2026, com controles de fluxo, checks, publicação de imagens e gate de elegibilidade integrados e quatro CIs pós-merge aprovados. As nove histórias funcionais permanecem integradas. A [evidência de encerramento](entregas/tb-en-004-controles-promocao.md) registra os commits e resultados. E-mail real, homologação remota, implantação/promoção operacional e recuperação permanecem nos TB-EN-003/005/006.

## Contexto confirmado

| Tema | Decisão |
| --- | --- |
| Frontend | React + TypeScript |
| Backend | Node.js + Fastify |
| Banco | MariaDB |
| Meta de perda máxima de dados no MVP (RPO) | Até 24 horas |
| Meta de tempo de recuperação no MVP (RTO) | Restabelecer o serviço em até 24 horas após a identificação do incidente |
| Evolução futura do RPO | Até 15 minutos, após o MVP |
| Armazenamento dos backups no MVP | Somente no próprio servidor, opção C de armazenamento |
| Frequência dos backups no MVP | Backup automático diário e cópia adicional antes de migrações que alterem o banco |
| Retenção dos backups no MVP | 7 dias |
| Testes de recuperação | Antes da primeira publicação em produção, mensalmente em ambiente isolado e após mudanças no processo de backup ou restauração |
| Alertas de backup e recuperação | Registrar a ocorrência e avisar o responsável técnico por e-mail em falhas de backup, ausência de cópia válida nas últimas 24 horas ou reprovação de teste de recuperação |
| Estudos de custos de armazenamento externo | Próxima versão, conforme EVOL-005 |
| Primeira hospedagem | Servidor local |
| Desenvolvimento | Somente na máquina de cada desenvolvedor, com ambiente e dados próprios |
| Homologação e produção iniciais | Mesmo servidor local, com serviços, redes, bancos, volumes e credenciais separados e endereços distintos |
| Acesso e dados de homologação | Cloudflare Access para pessoas autorizadas e credencial técnica específica para testes automatizados; somente dados sintéticos |
| E-mails de ativação e recuperação | Capturados em desenvolvimento, CI e homologação, sem entrega externa; envio real aos destinatários em produção |
| Entrada externa | Cloudflare Tunnel |
| Proteção da entrada da API | Nginx como gateway |
| Contrato HTTP | API versionada com prefixo `/api/v1`, acessada pelo frontend através do gateway |
| Documentação dos endpoints | OpenAPI |
| Padrão de erros da API | `code`, `message`, `fields` quando aplicável e `requestId` |
| Definição dos ambientes | Docker Compose para serviços, redes e volumes dos ambientes locais e temporários |
| Estrutura | Repositórios separados para backend, frontend, infraestrutura e e2e |
| Fluxo de branches dos repositórios de implementação | feature → develop → release → main, com hotfix a partir de main |
| Nomes das branches de história | `feature/<ID>-<nome-da-historia>` |
| Método de merge dos PRs de implementação | Merge commit em todos os fluxos aprovados |
| Validações em PRs | Automáticas |
| Orquestrador | GitHub Actions |
| Execução de CI | Runners hospedados pelo GitHub |
| Execução da publicação | Runner local dedicado à publicação |
| Registro de imagens | GitHub Container Registry (GHCR), com imagens privadas na AuronForge |
| Artefatos das aplicações | Imagens Docker geradas pelo CI e baixadas pelo servidor local na versão selecionada |
| Promoção para produção | Mesmas imagens aprovadas em homologação, sem novo build |
| Repositório de infraestrutura | Prover e operar os ambientes e executar o deploy das versões elegíveis |
| Manifesto da entrega | Versionado no repositório de infraestrutura e submetido a revisão |
| Registro de implantação | Gerado automaticamente para cada execução, com versões, ambiente, responsável, datas, resultados e evidências |
| Retenção dos manifestos e do histórico resumido | Durante toda a vida do projeto |
| Retenção das evidências detalhadas | 30 dias para logs, relatórios detalhados, capturas de tela e rastros dos testes |
| Ferramenta E2E | Playwright Test + TypeScript |
| Repetições E2E | Até uma repetição automática por teste que falhar, para diagnóstico, preservando as evidências |
| Testes instáveis em homologação | Bloqueiam a promoção até investigação e nova execução aprovada |
| Falha no smoke de produção | Implantação reprovada, evidências preservadas e recuperação acionada manualmente |
| Retorno à versão estável | Condicionado à compatibilidade com as migrações; restauração do banco tratada separadamente |
| Navegadores E2E | Chromium na integração e produção; Chromium, Firefox e WebKit em homologação |
| Cobertura móvel E2E | Emulação de celular nas jornadas dos participantes em homologação |
| Execução E2E por etapa | Smoke na integração em develop, regressão completa em homologação e smoke não destrutivo após deploy em produção |
| Checks de frontend e backend | Lint, tipos quando aplicável, testes unitários e integração, cobertura e build, todos obrigatórios |
| Checks de infraestrutura | Validação de Docker Compose, Nginx, workflows, scripts e estrutura dos manifestos de entrega, obrigatória nos PRs |
| Checks de E2E | Lint, tipos, configuração do Playwright e smoke em ambiente temporário com dados sintéticos, obrigatórios nos PRs |
| Publicação em homologação | Acionamento manual, condicionado às verificações aprovadas |
| Publicação em produção | Acionamento manual, condicionado às verificações aprovadas |
| Cobertura de frontend e backend | Mínimo de 85% em linhas, instruções, funções e ramificações, avaliadas separadamente |

## Desenvolvimento local aprovado

O desenvolvimento acontecerá somente na máquina de cada desenvolvedor. Não haverá ambiente de desenvolvimento compartilhado publicado no servidor.

O ambiente local terá banco, configurações e dados de teste próprios. A infraestrutura necessária ao trabalho local será definida no repositório de infraestrutura com Docker Compose, conforme a escolha já aprovada; os comandos de execução e recarga das aplicações ainda serão detalhados.

O ambiente temporário do CI é distinto do desenvolvimento local: executa nos runners do GitHub para validar a integração e é descartado ao final. A branch `develop` integra o código e não implica criar um ambiente de desenvolvimento hospedado.

## Organização dos ambientes aprovada

| Ambiente | Local de execução | Finalidade e dados |
| --- | --- | --- |
| Desenvolvimento | Máquina de cada desenvolvedor | Programação e depuração, com banco, configurações e dados de teste próprios |
| Integração temporária | Runners do GitHub | Smoke de integração em ambiente descartado ao final |
| Homologação | Servidor local inicial | Regressão da versão candidata, com somente dados sintéticos e acesso restrito |
| Produção | Mesmo servidor local inicial | Uso público da plataforma e dados reais |

Homologação e produção serão instalações separadas, com projetos Compose, serviços, redes, bancos MariaDB, volumes e credenciais próprios. Cada ambiente terá seu endereço e seu gateway Nginx; a entrada externa permanece pelo Cloudflare Tunnel. O acesso à homologação será controlado pelo Cloudflare Access, permitindo pessoas autorizadas e testes automatizados com credencial técnica específica.

O backend de cada ambiente utilizará somente seu banco correspondente. Os testes e a limpeza de homologação atuarão somente nesse ambiente. A promoção leva para produção as imagens aprovadas, sem copiar o banco ou os dados fictícios de homologação.

Os dois ambientes compartilham CPU, memória, disco e disponibilidade do servidor. Limites de recursos, endereços e parâmetros de provisionamento serão detalhados, preservando a possibilidade de hospedá-los em máquinas diferentes no futuro.

## E-mails de ativação e recuperação por ambiente aprovados

Em desenvolvimento, no CI e em homologação, as mensagens de ativação e recuperação de senha serão capturadas em uma caixa de testes consultável pela equipe, sem entrega externa. A validação dos links e das falhas usa dados sintéticos.

Em produção, as mensagens serão enviadas aos destinatários reais pela Brevo no plano Free, escolhida em 29/12/2026. O [registro do TB-EN-003](entregas/tb-en-003-brevo.md), atualizado em 30/12/2026, documenta a API transacional, o repository Secret BREVO_API_KEY e as validações pendentes. Remetente informado: AuronForge <auron.forge@gmail.com>, verificado na Brevo conforme responsável. O endereço efetivo será conferido na entrega real. Armazenamento/injeção dos segredos, validação real e acesso à caixa de homologação permanecem na implementação.

A política de alertas técnicos de backup permanece na seção correspondente; esta separação trata dos e-mails de ativação e recuperação da aplicação.

## Controle de acesso à homologação aprovado

O Cloudflare Access protegerá a entrada de homologação, com autorização para pessoas e uma credencial técnica específica para os testes automatizados.

A autorização para alcançar o ambiente é distinta da autenticação da aplicação: os testes continuam exercitando os fluxos de cadastro, ativação, login e permissões definidos para o MVP.

A lista de pessoas autorizadas, o método de autenticação humana, as políticas de acesso, o armazenamento e a rotação da credencial técnica serão detalhados na implementação. Esta decisão não cria contas, políticas ou credenciais nesta etapa.

## Política de acionamento aprovada

- PRs executam as verificações de integração contínua automaticamente. Os checks de frontend, backend, infraestrutura e E2E estão aprovados nas seções correspondentes; ferramentas e comandos específicos ainda serão detalhados. O limite de cobertura de código aprovado aplica-se ao frontend e ao backend.
- Homologação e produção exigem acionamento manual explícito para a versão selecionada.
- Uma falha nas verificações impede publicar em qualquer um desses ambientes. O acionamento manual não dispensa os gates.
- O merge ou a preparação de uma versão candidata não publicam a aplicação automaticamente.

O acionamento manual inicia a automação da publicação. As etapas de preparação, implantação e verificação serão executadas pelo pipeline, segundo a implementação que for aprovada. O acionamento ocorrerá em um workflow manual do GitHub Actions; nomes, entradas e permissões serão detalhados.

## Fluxo de branches aprovado

A política abaixo aplica-se aos repositórios de backend, frontend, infraestrutura e E2E.

| Branch | Finalidade e destino |
| --- | --- |
| `feature/<ID>-<nome-da-historia>` | Implementar uma história a partir de `develop`, com PR para `develop` |
| `develop` | Integrar as alterações aprovadas e servir de base à preparação da release |
| `release/<versao>` | Preparar e corrigir a versão candidata à homologação, com PR de liberação para `main` |
| `main` | Manter o código das versões liberadas para produção |
| `hotfix/<ID>-<descricao>` | Corrigir um problema urgente a partir de `main`, com PR para `main` e PR para `develop` |

O fluxo normal é **feature/* → develop → release/* → main**, com revisão por PR nas incorporações. Hotfixes partem de `main` e são incorporados em `main` e `develop`. O identificador e o nome da história compõem a branch de implementação; releases usam a versão, e hotfixes usam o identificador e a descrição da correção.

Todos os PRs desses fluxos devem ser integrados por **merge commit**, preservando os commits da branch e registrando sua integração. Essa escolha vale para os repositórios de backend, frontend, infraestrutura e E2E.

A homologação qualifica a versão candidata preparada na release. A liberação para `main` mantém o acionamento manual da publicação em produção e os gates já aprovados. O fluxo de hotfix também preserva as verificações e o acionamento manual das publicações.

A promoção continua utilizando as mesmas imagens aprovadas em homologação, por digest e sem novo build. O merge entre branches não publica automaticamente as aplicações.

O repositório de discovery mantém seu processo de documentação em branch própria com PR para `main`, conforme [CONTRIBUTING.md](../CONTRIBUTING.md).

As proteções foram aplicadas e verificadas em 30/12/2026, conforme o registro abaixo. Os cinco repositórios permitem somente merge commit. A promoção dos ambientes continua pendente.

## Orquestração e execução aprovadas

| Trabalho | Executor |
| --- | --- |
| Lint, checagem de tipos, testes unitários e de integração, cobertura e build | Runners hospedados pelo GitHub |
| Validações de infraestrutura e checks dos PRs de E2E, incluindo smoke temporário | Runners hospedados pelo GitHub |
| Publicação manual em homologação e produção, após os gates | Runner local dedicado à publicação |

O GitHub Actions orquestra os dois grupos. O runner local será destinado aos jobs de publicação das versões validadas; jobs de pull request e builds de aplicação executarão nos runners hospedados pelo GitHub.

Sistema operacional, registro, labels, permissões, acesso ao servidor e configuração do runner local ainda serão detalhados. Essa escolha não instala ou registra um runner nesta etapa.

## Responsabilidades dos repositórios aprovadas

| Repositório | Responsabilidade |
| --- | --- |
| Frontend e backend | Manter seus checks, gerar e publicar suas próprias imagens |
| E2E | Validar a combinação selecionada de versões e produzir evidências dos testes |
| Infraestrutura | Prover e operar ambientes, redes, volumes, banco, gateway e túnel; implantar as imagens selecionadas e verificar sua disponibilidade |

O workflow de deploy fica no repositório de infraestrutura e recebe o ambiente e as referências exatas das imagens. Para homologação, a versão candidata precisa ter os checks de CI aprovados; para produção, as imagens precisam ter aprovação em homologação.

O infra mantém o registro das versões e configurações implantadas como estado do ambiente. Ele aplica uma entrega elegível; builds, testes da aplicação e produção de imagens permanecem nos respectivos repositórios, e a validação da combinação permanece no E2E.

O manifesto versionado e o registro automático de implantação estão aprovados conforme a seção abaixo. O formato técnico, o armazenamento dos registros, as entradas do workflow e o mecanismo de consulta dos resultados ainda serão detalhados.

## Manifesto da entrega e registro de implantação aprovados

Cada versão candidata terá uma ficha que identifica o que se pretende publicar, complementada pelo registro automático do que ocorreu em cada implantação.

| Registro | Conteúdo aprovado |
| --- | --- |
| Manifesto da entrega | Identificador da entrega; imagens exatas de frontend e backend, por digest; versão da configuração de infraestrutura; migrações previstas |
| Registro automático de implantação | Entrega selecionada; ambiente; responsável pelo acionamento; datas da execução; versões efetivamente implantadas; migrações executadas; resultado da implantação e das verificações; referências aos logs e às evidências de CI e E2E |

O manifesto será versionado no repositório de infraestrutura e passará por revisão por PR. O registro de implantação será produzido pela automação para cada execução, preservando a distinção entre o conteúdo planejado e o que foi efetivamente aplicado, inclusive quando houver falha.

### Fluxo aprovado

1. O responsável pela publicação seleciona uma entrega para homologação e aciona a implantação manualmente, respeitando os checks de CI.
2. A automação instala a combinação selecionada e registra os resultados da implantação e da regressão exigida.
3. Antes de publicar em produção, o pipeline confere se as imagens selecionadas correspondem exatamente às aprovadas em homologação e se as evidências atendem aos gates já definidos.
4. A produção recebe as mesmas imagens por digest, sem novo build, mediante acionamento manual.
5. A automação registra o resultado da implantação e do smoke de produção. Uma falha não transforma a entrega em versão estável.

Alterar as imagens exige nova validação em homologação. A configuração de cada ambiente deve permanecer rastreável, preservando a separação de bancos, credenciais e dados; promover a entrega não copia dados de homologação para produção.

Os registros devem permitir identificar a versão efetivamente publicada e a última versão estável para apoiar eventual recuperação. Essa identificação não autoriza retorno automático nem comprova compatibilidade com o banco: continuam valendo a recuperação manual e a verificação de migrações já aprovadas.

A escolha do formato dos arquivos, dos caminhos e do armazenamento dos registros e evidências, bem como os comandos e as permissões dos workflows, permanece em refinamento. Os prazos de retenção estão aprovados na seção seguinte. Credenciais e dados reais de participantes ficam fora dos documentos e das evidências registradas. Esta decisão é documental; não cria manifestos de entregas reais, workflows ou implantações.

## Retenção do histórico e das evidências aprovada

| Informação | Retenção aprovada |
| --- | --- |
| Manifestos das entregas e histórico resumido das implantações | Durante toda a vida do projeto |
| Logs, relatórios detalhados, capturas de tela e rastros dos testes | 30 dias |

O histórico resumido preserva a identificação da entrega, as versões efetivamente publicadas, o ambiente, o responsável, as datas e os resultados das verificações. Ele deve ser registrado de forma durável antes da expiração das evidências detalhadas, permitindo identificar a versão publicada e a última versão estável durante a vida do projeto.

A retenção de 30 dias aplica-se também às evidências de falhas e repetições dos testes. Após esse prazo, os arquivos detalhados poderão expirar; o histórico resumido e os manifestos permanecem. A expiração de um arquivo não altera o resultado registrado nem deve ser apresentada como disponibilidade permanente daquela evidência.

O armazenamento, a consulta e o mecanismo de expiração serão detalhados na implementação, respeitando esses prazos. Essa decisão trata de histórico de entregas e evidências de CI/CD. A retenção das imagens no GHCR continua em refinamento; a política de backups do banco está registrada nas seções específicas deste documento.

## Registro de imagens aprovado

O GitHub Container Registry (GHCR) será usado para armazenar as imagens Docker privadas da AuronForge. As imagens de frontend e backend serão geradas e publicadas pelo CI nos runners do GitHub.

O servidor local baixará a versão selecionada para implantação pelo runner dedicado à publicação. A disponibilidade de uma imagem no registro não publica a aplicação automaticamente: continuam valendo o acionamento manual e os gates aprovados.

Nomes dos pacotes, credenciais de publicação e download, acesso entre repositórios, retenção e convenções de tags ainda serão detalhados. A política de promoção das mesmas imagens está aprovada abaixo. Esta decisão registra o desenho; não cria pacotes ou credenciais nesta etapa.

## Promoção das mesmas imagens aprovada

1. O CI gera e publica as imagens da versão candidata no GHCR.
2. A homologação utiliza essa versão e registra a identificação exata das imagens e os resultados das verificações.
3. A produção recebe exatamente as imagens aprovadas em homologação, sem executar novo build durante a promoção.

A implantação deve referenciar a identidade imutável da imagem pelo digest, mantendo a rastreabilidade da versão homologada. Tags e nomes amigáveis poderão auxiliar a seleção, mas não substituirão a identificação exata do artefato aprovado.

Uma mudança no código exige novas imagens e nova validação em homologação. A parametrização de cada ambiente será detalhada de modo a preservar o uso do mesmo artefato. A disponibilização de imagens no GHCR continua independente do acionamento manual da publicação.

## Distribuição E2E aprovada

A suíte será implementada com Playwright Test + TypeScript no repositório de E2E.

| Etapa | Suíte | Objetivo |
| --- | --- | --- |
| PRs do repositório E2E | Smoke em ambiente temporário com dados sintéticos | Validar a alteração da suíte como verificação obrigatória do PR |
| Integração em develop | Smoke em ambiente temporário | Validar as jornadas essenciais da combinação selecionada |
| Homologação | Regressão completa das jornadas aprovadas | Qualificar a combinação de imagens para produção |
| Produção, após deploy | Smoke não destrutivo | Verificar disponibilidade e navegação sem alterar dados reais |

Uma falha na regressão de homologação bloqueia a promoção para produção. A evidência da aprovação deve corresponder à combinação exata das imagens selecionadas. Disparar a suíte sem aguardar seu resultado não libera a promoção.

O smoke de produção terá seleção própria de verificações não destrutivas, distinta dos cenários de integração que criam ou alteram dados sintéticos. A política de falha após a implantação e recuperação manual está aprovada abaixo; os procedimentos operacionais ainda serão detalhados.

## Matriz de navegadores aprovada

| Etapa | Navegadores | Cobertura |
| --- | --- | --- |
| Integração em develop | Chromium | Smoke em ambiente temporário |
| Homologação | Chromium, Firefox e WebKit | Regressão completa das jornadas aprovadas |
| Produção, após deploy | Chromium | Smoke não destrutivo |

Em homologação, as jornadas dos participantes também serão verificadas com emulação de celular. Perfis de dispositivo, tamanhos de tela e associação dos cenários aos projetos Playwright serão detalhados na implementação. A emulação complementa a cobertura desktop e não representa validação em aparelhos físicos.

Os resultados da matriz de homologação compõem o gate já aprovado: uma falha impede promover a combinação de imagens para produção.

## Repetições e testes instáveis — política aprovada

Nas execuções E2E automatizadas, cada teste que falhar poderá ter até uma repetição automática para diagnóstico: no máximo duas tentativas no total. A repetição não apaga o resultado nem as evidências da tentativa original.

| Resultado do teste | Classificação | Consequência em homologação |
| --- | --- | --- |
| Passa na primeira tentativa | Aprovado | Atende a esse critério do gate |
| Falha inicialmente e passa na repetição | Instável (flaky) | Bloqueia a promoção para produção |
| Continua falhando após a repetição, ou não é repetido | Reprovado | Bloqueia a promoção para produção |

Uma execução de homologação com teste instável não qualifica a combinação de imagens para produção. O desbloqueio exige investigação e nova execução aprovada da suíte exigida para a mesma combinação; o sucesso isolado da repetição não substitui essa validação.

As evidências da falha original e da repetição, quando realizada, devem ser preservadas por 30 dias e vinculadas à execução, com o resultado resumido mantido durante toda a vida do projeto. Formato, armazenamento e controle de acesso aos artefatos ainda serão detalhados. A recuperação após falha no smoke de produção segue a política manual abaixo.

## Recuperação manual após falha em produção — política aprovada

Se o smoke após o deploy em produção falhar, a implantação será marcada como reprovada e suas evidências serão preservadas. O retorno à última versão estável será acionado manualmente.

Antes do retorno, deverá ser verificada a compatibilidade da versão anterior com o estado atual do banco e com as migrações executadas. Sem compatibilidade confirmada, o retorno não deverá ser executado; o caminho de recuperação dependerá da análise do incidente.

Uma eventual restauração do banco será tratada como decisão e procedimento separados, considerando os dados registrados após a implantação e o ponto de recuperação disponível. O retorno das imagens da aplicação não implica restaurar automaticamente o banco.

A implementação do procedimento e os critérios técnicos de compatibilidade ainda serão detalhados. As decisões de RPO, armazenamento, frequência e retenção dos backups estão registradas nas seções seguintes. Esta decisão registra a política para o MVP e não executa rollback nem restauração.

## Meta de recuperação de dados aprovada

RPO é a meta de perda máxima de dados em caso de recuperação do banco, medida pela distância entre a falha e o ponto de dados recuperável.

| Horizonte | Meta aprovada |
| --- | --- |
| MVP — opção C | Perda máxima de até 24 horas de registros de produção |
| Evolução futura — opção A | Reduzir a perda máxima para até 15 minutos |

No MVP, o procedimento de backup e recuperação deverá buscar um ponto recuperável de no máximo 24 horas antes da falha. Essa meta abrange os dados persistidos, incluindo participações, confirmações de pagamento e alterações dos bolões. Deve ser validada por testes de recuperação; esta decisão não comprova sua implementação ou atendimento.

A meta de 24 horas será buscada com backup automático diário e cópia adicional antes de migrações que alterem o banco, com retenção de 7 dias. O destino aprovado para o MVP é somente o próprio servidor. Horário, ferramenta e procedimentos de validação e recuperação permanecem em refinamento. O tempo para restabelecer o serviço está aprovado em até 24 horas após a identificação do incidente, conforme a seção seguinte, e é distinto da janela de perda de dados.

A redução para 15 minutos foi escolhida como evolução pós-MVP e está registrada em [EVOL-004](backlog-evolucoes.md). Estratégia técnica, prioridade e versão de entrega serão refinadas posteriormente.

## Meta de tempo de recuperação do MVP aprovada

Para o MVP, a meta de tempo de recuperação (RTO) é restabelecer o serviço em até 24 horas após a identificação do incidente. A contagem começa na identificação do incidente e termina no restabelecimento do serviço.

Essa meta é diferente do RPO: o RPO limita a janela de dados que podem ser perdidos; o RTO estabelece o tempo pretendido para restaurar o banco, quando necessário, e colocar a aplicação novamente em operação. As duas metas são de até 24 horas no MVP, mas medem aspectos diferentes.

A meta de RTO será validada nos testes de restauração, registrando os tempos medidos. O procedimento operacional, os responsáveis, a identificação dos incidentes e os critérios de verificação do serviço restaurado ainda serão detalhados. O acionamento da recuperação permanece manual, conforme a política aprovada.

## Armazenamento dos backups no MVP aprovado

Para o MVP, foi escolhida a opção C de armazenamento: os backups ficarão somente no próprio servidor. A rotina diária, a cópia adicional antes de migrações e a retenção de 7 dias estão aprovadas na seção seguinte. Caminhos, volumes, ferramenta e procedimentos de validação das cópias ainda serão definidos.

Essa decisão não inclui uma segunda cópia em nuvem ou em outro equipamento. A perda do servidor pode comprometer simultaneamente o banco e os backups; a meta de RPO de até 24 horas depende da existência de uma cópia recuperável e não representa cobertura dessa perda conjunta.

O estudo de custos de armazenamento externo ficará para a próxima versão, registrado em [EVOL-005](backlog-evolucoes.md). A decisão é realizar o estudo nessa etapa; destino, fornecedor e eventual contratação dependerão de avaliação posterior. A evolução do RPO para até 15 minutos permanece separada em EVOL-004.

## Rotina de backups do MVP aprovada

| Item | Decisão aprovada |
| --- | --- |
| Cópia periódica | Backup automático diário, visando a meta de perda máxima de dados de até 24 horas |
| Cópia adicional | Backup antes de migrações que alterem o banco |
| Retenção | Manter as cópias por 7 dias no próprio servidor |
| Validação | Validar a recuperação por testes |

A retenção de 7 dias se aplica às cópias diárias e às adicionais antes de migrações. O horário, a ferramenta, os caminhos e a implementação da expiração serão definidos posteriormente.

O agendamento de uma cópia não comprova que ela pode ser restaurada nem que a meta de recuperação foi atendida. Os testes deverão validar o procedimento de recuperação e o ponto recuperável. A frequência dos testes está aprovada na seção seguinte. As condições de alerta e o canal por e-mail estão aprovados na seção de alertas. A implementação da detecção, o tratamento operacional das falhas e os procedimentos para cumprir o RTO aprovado continuam em refinamento.

Essa política de 7 dias se refere aos backups do banco. A retenção das evidências de CI/CD é tratada separadamente no planejamento correspondente. Esta decisão registra a rotina; não configura ou executa backups nem restaurações.

## Frequência dos testes de recuperação aprovada

| Quando executar | Decisão aprovada |
| --- | --- |
| Antes da primeira publicação em produção | Validar a recuperação antes do início da operação |
| Uma vez por mês | Executar teste de recuperação em ambiente isolado |
| Após mudanças no processo de backup ou restauração | Revalidar o processo alterado |

O teste deve confirmar que a cópia pode ser restaurada, verificar os dados recuperados e medir o tempo necessário para restabelecer o serviço. Os resultados devem permitir avaliar as metas de RPO e RTO já aprovadas.

O ambiente de teste deve permanecer isolado da operação de produção, preservando a separação de bancos, volumes e dados definida para os ambientes. Homologação permanece restrita a dados sintéticos. O procedimento, a seleção das cópias e dos dados de teste, a agenda mensal, as ferramentas e os responsáveis ainda serão detalhados.

Esta decisão registra a frequência e o objetivo das verificações; não representa testes executados nem comprova que as metas foram atendidas.

## Alertas de backup e recuperação aprovados

No MVP, a plataforma deve registrar a ocorrência e enviar e-mail ao responsável técnico nas seguintes situações:

| Ocorrência | Condição de alerta |
| --- | --- |
| Falha de backup | Uma execução de backup falha |
| Cópia desatualizada ou ausente | Não há cópia válida nas últimas 24 horas |
| Falha na validação da recuperação | Um teste de recuperação reprova |

O aviso deve incluir data, ambiente, motivo e referência aos logs. O destinatário, o mecanismo de envio, a implementação e a periodicidade da detecção e os critérios técnicos de validade da cópia serão definidos posteriormente.

O envio do alerta mantém o acionamento manual da recuperação conforme a política aprovada. Esta decisão registra as condições e o canal de aviso; não configura destinatários, monitoramento ou envio de mensagens nesta etapa.

## Verificações obrigatórias de frontend e backend

| Verificação | Critério de aprovação |
| --- | --- |
| Lint | Análise de lint aprovada |
| Tipos | Checagem de tipos aprovada, quando aplicável ao projeto |
| Testes | Testes unitários e de integração aprovados |
| Cobertura | Cada uma das quatro métricas atende ao mínimo de 85%, separadamente por repositório |
| Build | Build do projeto concluído com sucesso |

Esses checks são obrigatórios nos PRs dos repositórios de frontend e backend. Qualquer falha aplicável reprova o CI e impede publicar a versão. A escolha das ferramentas, dos comandos e dos ambientes de execução será detalhada na implementação aprovada.

## Verificações obrigatórias de infraestrutura e E2E

| Repositório | Verificações aprovadas para os PRs |
| --- | --- |
| Infraestrutura | Validar arquivos do Docker Compose, configuração do Nginx, workflows, scripts e estrutura dos manifestos de entrega |
| E2E | Lint, checagem de tipos, validação da configuração do Playwright e execução de smoke em ambiente temporário com dados sintéticos |

As verificações são obrigatórias. Uma falha reprova o CI e impede liberar a alteração. As ferramentas, os comandos, as configurações e os nomes dos checks serão definidos na implementação.

O smoke dos PRs de E2E complementa o smoke de integração em `develop`. A regressão completa permanece na homologação, e produção mantém o smoke não destrutivo após a publicação. O ambiente temporário dos PRs utiliza dados sintéticos e permanece separado dos ambientes publicados.

A configuração do smoke de PR, incluindo seleção de cenários, navegador e referências das aplicações usadas no teste, será detalhada na implementação. A cobertura mínima de 85% continua sendo uma política de código de frontend e backend; nenhuma nova meta de cobertura foi definida para infraestrutura ou E2E nesta decisão.

## Cobertura mínima aprovada

| Métrica | Frontend | Backend |
| --- | ---: | ---: |
| Linhas | 85% | 85% |
| Instruções | 85% | 85% |
| Funções | 85% | 85% |
| Ramificações (branches) | 85% | 85% |

Cada métrica será avaliada separadamente em cada repositório. O limite é inclusivo: 85% atende; qualquer métrica abaixo de 85% reprova a verificação. Uma média entre métricas ou entre repositórios não compensa um resultado abaixo do mínimo.

Essa reprovação impede publicar a versão conforme a política de gates. Ferramenta de medição, escopo de arquivos e eventuais exclusões justificadas ainda serão definidos. A meta de cobertura de código se aplica ao frontend e ao backend; a matriz E2E é acompanhada por jornadas e critérios de aceite.

## Base de infraestrutura aprovada

- Docker Compose definirá os serviços, redes e volumes dos ambientes locais e temporários.
- Nginx será o gateway, encaminhando ao backend as chamadas da API.
- O contrato público da API terá o prefixo `/api/v1`; o frontend acessará a API através do gateway.

A entrada externa continua pelo Cloudflare Tunnel. Os arquivos de Compose e a configuração do gateway pertencem ao repositório de infraestrutura, conforme a responsabilidade já aprovada. Configurações específicas de cada ambiente e regras detalhadas do gateway serão refinadas antes da implementação.

## Componentes e detalhes propostos
- Convenções de nomes e tags das imagens e rastreabilidade dos commits; a promoção por identidade exata das mesmas imagens homologadas, sem novo build, está confirmada.
- Formatos e caminhos do manifesto versionado no infra e do registro automático de implantação; o conteúdo mínimo e a separação entre entrega planejada e resultado executado estão aprovados. Armazenamento e consulta ainda serão detalhados; os prazos de retenção do histórico resumido e das evidências detalhadas estão aprovados.
- Detalhes de provisionamento de homologação e produção no mesmo servidor, com serviços e dados separados conforme a organização aprovada; endereços, limites de recursos e configuração das políticas do Cloudflare Access ainda serão definidos.

Os nomes dos workflows, as permissões, o detalhamento dos eventos e as ferramentas, os comandos e as configurações dos checks ainda serão fechados. Acionamento manual das publicações, verificações obrigatórias dos quatro repositórios, limites de cobertura de frontend/backend, ferramenta e distribuição E2E já foram escolhidos.

## Relação entre branches e CI/CD

| Etapa | Gatilho candidato | Resultado |
| --- | --- | --- |
| Validação de alteração | PRs conforme o fluxo de branches aprovado | Verificações obrigatórias de frontend/backend, infraestrutura e E2E conforme as seções aprovadas |
| Integração | Merge em develop | Artefatos por commit e smoke em ambiente temporário |
| Homologação | Acionamento manual para uma versão candidata com verificações aprovadas | Combinação de versões fixada e regressão E2E |
| Produção | Acionamento manual após incorporação à main e verificações aprovadas | Promoção dos artefatos homologados e smoke |
| Correção urgente | `hotfix/<ID>-<descricao>` a partir de `main`, com PRs para `main` e `develop` | Validações e incorporação por merge commit nos dois destinos |

O fluxo de branches, o uso de merge commit em todos os PRs de implementação e o acionamento manual de homologação e produção estão aprovados. Os checks e as proteções estão configurados conforme o registro abaixo. A implantação e os controles de promoção permanecem pendentes.

## Pontos a fechar

O [backlog inicial do MVP](backlog-mvp.md) encaminha estes itens principalmente aos habilitadores TB-EN-002 a TB-EN-006. A divisão e a ordem de execução são propostas; as políticas já aprovadas abaixo permanecem preservadas.

- Formato técnico e caminhos do manifesto; armazenamento, consulta e mecanismo de expiração dos registros e evidências, preservando os conteúdos e prazos de retenção aprovados.
- Ferramentas, comandos e configurações dos checks de infraestrutura e E2E, incluindo a seleção de cenários, o navegador e as referências das aplicações para o smoke de PR. As verificações obrigatórias dos quatro repositórios e a distribuição E2E por etapa já estão aprovadas.
- Instrumentação de cobertura, escopo de arquivos e eventuais exclusões justificadas, respeitando o mínimo aprovado de 85% em cada métrica.
- Perfis de emulação móvel e seleção dos cenários por projeto, paralelismo e configuração da retenção de 30 dias das evidências; matriz de navegadores e política de até uma repetição para diagnóstico com bloqueio de testes instáveis em homologação aprovadas.
- Autenticação e permissões de publicação/download no GHCR, acesso entre repositórios, nomes/tags dos pacotes e retenção; GHCR privado e promoção das mesmas imagens já estão escolhidos.
- Concluir os controles de promoção e a configuração dos ambientes. Proteções ativas em repositórios privados verificadas em 30/12/2026; zero aprovações externas obrigatórias no fluxo atual de conta única.
- Destinatário e mecanismo dos alertas por e-mail, implementação e periodicidade da detecção e critérios técnicos de validade das cópias; condições de alerta aprovadas: falha de backup, ausência de cópia válida nas últimas 24 horas e reprovação de teste de recuperação.
- Procedimentos de migração, horário e ferramenta das cópias, caminhos e volumes no servidor, implementação da expiração, validação e tratamento de falhas dos backups, procedimentos de restabelecimento do serviço e critérios de compatibilidade entre versões. Aprovados para o MVP: RPO de até 24 horas, RTO de até 24 horas após a identificação do incidente, armazenamento somente no servidor, backup automático diário, cópia adicional antes de migrações que alterem o banco, retenção de 7 dias e validação da recuperação por testes antes da primeira publicação em produção, mensalmente em ambiente isolado e após mudanças no processo de backup ou restauração. Evolução do RPO para até 15 minutos em EVOL-004 e estudo de custos de armazenamento externo na próxima versão em EVOL-005. Recuperação manual após falha no smoke de produção aprovada.
- Configuração e permissões do runner local de publicação, detalhamento da implantação no servidor e futura migração de hospedagem.

As jornadas e a matriz candidata estão em [jornadas-mvp.md](jornadas-mvp.md) e [cenarios-e2e-mvp.md](cenarios-e2e-mvp.md). A promoção deve aguardar o resultado dos testes; disparar uma execução não comprova aprovação.

## Revisão do gate de imagem — TB-EN-004

O backend #12 propõe usar schema.yml por workflow_call dentro de API, no mesmo commit, e publicar a imagem apenas após sucesso de schema e verify. O schema conserva execução manual isolada e deixa de ter um segundo gatilho de PR. O job emitido é `schema / schema`; verify e image preservam seus nomes. A prova negativa e a positiva estão no registro da revisão.

Essa alteração cobre o gate do backend, preservando runners hospedados, permissões mínimas e bloqueio de publicação por forks. Não implementa implantação de ambientes nem encerra o TB-EN-004. Na revisão anterior, develop estava sem proteção e squash/rebase estavam habilitados. Essa pendência foi resolvida em 30/12/2026, conforme o registro abaixo; os controles de promoção continuam pendentes.

## Preparação da qualificação E2E — TB-EN-005

O E2E #10 propõe cinco perfis, mapeamento dos 68 cenários/dez verificações e seleção distinta de testes com escrita e smoke de produção apenas com GETs. O CI qualifica somente pilhas isoladas; homologação real exige origem, Access/TLS e marcador do gateway antes das escritas. O recibo bloqueia resultados ausentes, falhos, ignorados, instáveis ou de combinações diferentes. Não autoriza deploy nem certifica ambiente real. Evidências, comandos e cinco coberturas parciais constam no [registro do pacote](entregas/tb-en-005.md).

## Proteções de branches aplicadas — TB-EN-004 — 30/12/2026

As regras abaixo foram salvas no GitHub e relidas pela API. Todos os repositórios permanecem privados. São exigidos PR, resolução das conversas e merge commit; exclusão e force push são bloqueados. Não há atores de bypass, inclusive para a conta administradora atual. Histórico linear permanece desabilitado para permitir merge commits. Squash e rebase também foram desabilitados nas opções gerais dos cinco repositórios.

| Repositório | Branches abrangidas | Checks obrigatórios (GitHub Actions) | Regra ativa |
| --- | --- | --- | --- |
| backend | `main`, `develop`, `release/**/*` | `verify`, `schema / schema` | [30899378](https://github.com/AuronForge/turma-bolao-backend/rules/30899378) |
| frontend | `main`, `develop`, `release/**/*` | `verify` | [30899853](https://github.com/AuronForge/turma-bolao-frontend/rules/30899853) |
| infra | `main`, `develop`, `release/**/*` | `local` | [30899999](https://github.com/AuronForge/turma-bolao-infra/rules/30899999) |
| e2e | `main`, `develop`, `release/**/*` | `checks`, `qualification` | [30900124](https://github.com/AuronForge/turma-bolao-e2e/rules/30900124) |
| discovery | `main` | Sem workflow de CI; PR e conversas obrigatórios | [30900226](https://github.com/AuronForge/turma-bolao-discovery/rules/30900226) |

Os checks exigem branch atualizada com a base e não há dispensa na criação de branches. A criação de uma release deve partir de um commit elegível com os checks exigidos; não se autoriza bypass para criá-la. A cobertura mínima de 85% em cada métrica continua aplicada pelo verify de frontend/backend.

O fluxo permanece feature/* → develop → release/* → main, com hotfix/* → main e develop. As regras atuam no destino: não restringem automaticamente o nome da branch de origem nem implementam deploy. A verificação de origem e a promoção por digest permanecem no escopo dos controles de entrega.

São exigidas zero aprovações externas porque os PRs atuais são criados e operados pela mesma conta; isso não constitui revisão independente. A aprovação do responsável continua no processo do projeto. A inclusão de um segundo revisor permite elevar essa exigência posteriormente, por decisão explícita.

Os filtros de pull_request foram ampliados para incluir `release/**`, preservando jobs, permissões e comandos existentes. Mudanças pendentes de merge: [backend #14](https://github.com/AuronForge/turma-bolao-backend/pull/14), [frontend #10](https://github.com/AuronForge/turma-bolao-frontend/pull/10), [infra #4](https://github.com/AuronForge/turma-bolao-infra/pull/4) e [E2E #14](https://github.com/AuronForge/turma-bolao-e2e/pull/14). Backend e E2E reutilizam os PRs abertos. O registro integra o [discovery #28](https://github.com/AuronForge/turma-bolao-discovery/pull/28).

Validação desta alteração: leitura após gravação dos cinco rulesets e das opções gerais, sem bypass e somente merge commit; leitura dos quatro workflows confirmou alteração apenas no filtro de destino. Não foram executados pushes destrutivos para testar bloqueios. As execuções de CI acionadas pelos PRs precisam concluir; iniciar uma execução não comprova aprovação. O TB-EN-004 segue Em andamento, sem crédito parcial: implantação dos controles de promoção permanece pendente. Total mantido em 73/112 SP.

### Impedimento do CI após a configuração

Na consulta de 30/12/2026, os checks dos quatro PRs de implementação terminaram com falha. A [execução Frontend 52772226984](https://github.com/AuronForge/turma-bolao-frontend/actions/runs/52772226984) informa que o job verify não iniciou porque pagamentos recentes da conta falharam ou o limite de gastos precisa ser aumentado. A mensagem solicita verificar Billing & plans; não identifica qual dessas duas condições se aplica.

É necessário regularizar a cobrança/limite do GitHub Actions antes de executar novamente os checks e integrar os ajustes de CI. Nenhum plano, limite, pagamento, bypass ou exigência de check foi alterado para contornar o bloqueio. As proteções permanecem ativas e o merge permanece bloqueado. A planilha mantém o TB-EN-004 Em andamento e 73/112 SP.

## Pacote de controles de promoção — TB-EN-004 — 31/12/2026

Os [controles de elegibilidade](entregas/tb-en-004-controles-promocao.md) complementam as proteções já ativas com política de origem dos PRs nos checks obrigatórios, CI dos commits incorporados e recibos de digest/commit/execução/tentativa. O gate manual e reutilizável no infra exige o manifesto revisado e, para produção, a homologação real limpa da mesma combinação. Não reconstrói imagens nem implanta ambientes.

O pacote está em revisão nos PRs backend #16, frontend #11, infra #5, E2E #15 e no registro de discovery correspondente. Execução real depende do Secret RELEASE_READ_TOKEN e do produtor remoto de evidência de homologação. Instalação do runner, conexão do gate ao workflow de deploy e operação dos ambientes continuam nos TB-EN-005/006. Nenhum recibo de CI isolado autoriza produção.

A situação corrente do acompanhamento é 81/112 SP; o acréscimo de 5 SP do TB-EN-004 depende de aprovação, checks e integração. Os registros anteriores de bloqueio de cobrança e PRs pendentes descrevem sua consulta histórica; as execuções desta etapa devem ser conferidas nos links do pacote atual.

### Registro do bloqueio anterior — 31/12/2026

Backend #16, frontend #11 e infra #5 aprovaram as esteiras finais. O E2E #15 reprovou por leitura intermitente do UUID em PNG, inclusive na execução final 52964380243. A qualificação permanece obrigatória; o [registro do pacote](entregas/tb-en-004-controles-promocao.md) preserva as duas falhas por instabilidade. TB-EN-004 fica Bloqueado pela dependência TB-EN-005, com 81/112 SP mantidos e sem acréscimo dos cinco pontos. Corrigir o OCR e obter execução limpa é pré-requisito do encerramento.

## Fechamento do TB-EN-004 — 31/12/2026

Os PRs backend #16, frontend #11, infra #5, E2E #15 e discovery #30 foram aprovados e incorporados por merge commit. Os quatro CIs dos commits integrados aprovaram; o E2E 52980546639 confirmou qualificação limpa de 110 casos em 18 suítes. A correção do leitor de UUID preserva as verificações exatas e conta com 16 PNGs de regressão. O impedimento de OCR relatado acima foi resolvido pelo E2E #15.

O habilitador está Concluído, com 5 SP entregues e total de 86/112 SP (76,8%). O [registro de encerramento](entregas/tb-en-004-controles-promocao.md) discrimina os resultados e as fronteiras: TB-EN-003/005 continuam Em andamento e TB-EN-006 A fazer. Não houve implantação ou homologação real, e o gate continua bloqueando promoção sem seus pré-requisitos operacionais.
