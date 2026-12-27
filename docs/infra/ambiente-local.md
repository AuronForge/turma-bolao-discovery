# Execução local e gateway — plano técnico

Data: 27/12/2026. Proposta de detalhamento de TB-EN-002, com interfaces para TB-EN-003/TB-EN-005.

A arquitetura e os ambientes estão aprovados no [planejamento de CI/CD](../planejamento-ci-cd.md). Este plano define responsabilidades e critérios para os arquivos que serão implementados no repositório de infraestrutura; não representa Compose/Nginx executáveis nem ambiente provisionado.

## Serviços e interfaces

| Serviço | Responsabilidade | Entrada proposta |
| --- | --- | --- |
| gateway | Nginx, mesma origem para frontend e API, terminação TLS local | Somente loopback da máquina do desenvolvedor |
| frontend | React/TypeScript e recarga durante desenvolvimento | Rede Compose, encaminhada pelo gateway |
| backend | Node.js/Fastify e API | Rede Compose; gateway mantém o caminho /api/v1 |
| database | MariaDB, esquema e volume próprios do desenvolvedor | Rede interna, acessível somente ao backend e às tarefas de migração/teste |
| mailbox | Capturar ativação/recuperação, sem entrega externa | Recebimento interno e consulta local restrita pelo gateway |

Certificados de desenvolvimento são gerados/confiados localmente e ficam fora do Git. Usar HTTPS local para exercitar cookie Secure/HttpOnly e same-origin do [contrato de acesso](../api/acesso-organizador.md). Host/porta concretos, gerador de certificados e versões/digests dos serviços serão fixados nos arquivos do infra.

Não há Tunnel nem ambiente de desenvolvimento publicado. O ambiente temporário de CI tem projeto, volumes/dados, rede e credenciais próprios e é descartado ao final. Homologação/produção não reutilizam dados nem credenciais locais.

## Contrato de configuração

| Grupo | Configuração esperada |
| --- | --- |
| Origem | URL externa do gateway daquele ambiente; allowlist Origin exata |
| Banco | Endereço interno, nome, usuário/senha e timezone UTC |
| Aplicações | Porta interna e modo de execução/recarga |
| E-mail | Host/porta de captura e URL da tela usada nos links |
| Sessão | Nome/atributos do cookie e configuração das bibliotecas de tokens/senha |
| Limites | Políticas aprovadas e parâmetros técnicos documentados |
| Logs | requestId e redação de Authorization, Cookie, senhas e tokens |
| Dados | Volume nomeado exclusivo e seed sintético opcional |

Segredos são fornecidos em configuração local ignorada pelo Git, com exemplo sem valores reais. Logs de gateway/aplicação não registram corpos sensíveis nem fragmentos/tokens. O banco é acessado por conta de aplicação com permissões necessárias, separada da conta de administração/migração.

## Entregáveis no repositório de infraestrutura

1. Compose de desenvolvimento e configuração Nginx com rota do frontend, API e consulta da caixa de teste.
2. Exemplo de configuração, documentação de certificado local e comandos reproduzíveis de subir/parar/recriar.
3. Execução de migrações explicitamente coordenada antes de liberar o backend.
4. Validações de configuração, dependências/prontidão e smoke local, incluindo roteamento /api/v1 e caixa de e-mail.
5. Limpeza explícita apenas dos recursos locais do projeto. Remover dados exige comando específico e não pode atingir outro ambiente.

As aplicações mantêm seus comandos de instalação, teste e recarga em seus próprios repositórios. O infra apenas as integra; não duplica suas regras de build.

## Critérios de validação futura

- Uma configuração limpa sobe os componentes disponíveis e encaminha frontend/API pela mesma origem HTTPS.
- Cadastro de teste gera mensagem consultável na caixa local sem envio externo; sua ativação e login funcionam pelo gateway.
- Cookie e proteção de origem/anti-CSRF seguem o contrato, inclusive em requisição direta à API.
- Portas de backend e banco não ficam publicadas externamente.
- Reiniciar os contêineres preserva o volume local; recriar dados é uma ação explícita e limitada ao projeto.
- Nenhum recurso remoto de homologação/produção é necessário para desenvolver.

A execução desses critérios depende da implementação dos componentes. TB-EN-002 está parcialmente refinado, sem ambiente executado nesta etapa. O serviço de captura e o serviço real de e-mail permanecem em TB-EN-003.
