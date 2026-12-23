# Planejamento de CI/CD

Situação: planejamento em refinamento. A política de acionamento das publicações está aprovada; os workflows ainda não foram criados.

## Contexto confirmado

| Tema | Decisão |
| --- | --- |
| Frontend | React + TypeScript |
| Backend | Node.js + Fastify |
| Banco | MariaDB |
| Primeira hospedagem | Servidor local |
| Entrada externa | Cloudflare Tunnel |
| Proteção da entrada da API | Gateway |
| Contrato HTTP | API versionada |
| Estrutura | Repositórios separados para backend, frontend, infraestrutura e e2e |
| Validações em PRs | Automáticas |
| Publicação em homologação | Acionamento manual, condicionado às verificações aprovadas |
| Publicação em produção | Acionamento manual, condicionado às verificações aprovadas |

## Política de acionamento aprovada

- PRs executam as verificações de integração contínua automaticamente; a lista de checks e seus limites será fechada no refinamento.
- Homologação e produção exigem acionamento manual explícito para a versão selecionada.
- Uma falha nas verificações impede publicar em qualquer um desses ambientes. O acionamento manual não dispensa os gates.
- O merge ou a preparação de uma versão candidata não publicam a aplicação automaticamente.

O acionamento manual inicia a automação da publicação. As etapas de preparação, implantação e verificação serão executadas pelo pipeline, segundo a implementação que for aprovada. A forma concreta de acionamento será definida com a ferramenta de orquestração.

## Componentes propostos

- Nginx como gateway e prefixo `/api/v1` na API.
- GitHub Actions para orquestração.
- Playwright Test + TypeScript para E2E.
- Docker Compose para os ambientes locais e temporários.
- Build de imagens identificadas por commit e promoção dos mesmos artefatos homologados.
- Manifesto de entrega no repositório de infraestrutura para vincular versões de frontend, backend, configuração e suíte E2E.
- Runner dedicado à publicação local, separado dos jobs de pull request.
- Homologação isolada, com a forma de provisionamento ainda a detalhar. O acionamento manual de homologação e produção está confirmado acima.

Os nomes dos workflows, as permissões, os eventos das validações e os critérios obrigatórios ainda serão fechados. Para homologação e produção, o acionamento manual já foi escolhido.

## Fluxo proposto

| Etapa | Gatilho candidato | Resultado |
| --- | --- | --- |
| Validação de alteração | PR de feature para develop | Lint, tipos quando aplicável, testes, cobertura e build |
| Integração | Merge em develop | Artefatos por commit e smoke em ambiente temporário |
| Homologação | Acionamento manual para uma versão candidata com verificações aprovadas | Combinação de versões fixada e regressão E2E |
| Produção | Acionamento manual após incorporação à main e verificações aprovadas | Promoção dos artefatos homologados e smoke |
| Correção urgente | Fluxo de hotfix | Validações e retorno da correção para develop |

A forma de acionamento de homologação e produção está confirmada. Os demais detalhes da tabela continuam em refinamento.

## Pontos a fechar

- Gates por repositório e distribuição dos testes entre integração e E2E.
- Cobertura: a meta de 85% para frontend e backend foi proposta, sem aprovação explícita registrada.
- Matriz de navegadores, paralelismo, retries, testes instáveis e retenção.
- Registry, credenciais, acesso entre repositórios e permissões de publicação.
- Planos e recursos disponíveis para repositórios privados, proteções e aprovações.
- Migrações, backup, recuperação e compatibilidade entre versões.
- Detalhamento da implantação no servidor e futura migração de hospedagem.

As jornadas e a matriz candidata estão em [jornadas-mvp.md](jornadas-mvp.md) e [cenarios-e2e-mvp.md](cenarios-e2e-mvp.md). A promoção deve aguardar o resultado dos testes; disparar uma execução não comprova aprovação.
