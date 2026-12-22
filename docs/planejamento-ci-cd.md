# Planejamento de CI/CD

Situação: proposta em refinamento, anterior à criação dos workflows.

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

## Componentes propostos

- Nginx como gateway e prefixo `/api/v1` na API.
- GitHub Actions para orquestração.
- Playwright Test + TypeScript para E2E.
- Docker Compose para os ambientes locais e temporários.
- Build de imagens identificadas por commit e promoção dos mesmos artefatos homologados.
- Manifesto de entrega no repositório de infraestrutura para vincular versões de frontend, backend, configuração e suíte E2E.
- Runner dedicado à publicação local, separado dos jobs de pull request.
- Homologação isolada e produção com acionamento manual.

Os nomes, as permissões, os triggers e os critérios obrigatórios ainda serão fechados.

## Fluxo proposto

| Etapa | Gatilho candidato | Resultado |
| --- | --- | --- |
| Validação de alteração | PR de feature para develop | Lint, tipos quando aplicável, testes, cobertura e build |
| Integração | Merge em develop | Artefatos por commit e smoke em ambiente temporário |
| Homologação | Preparação de release | Combinação de versões fixada e regressão E2E |
| Produção | Entrega incorporada à main e acionamento manual | Promoção dos artefatos homologados e smoke |
| Correção urgente | Fluxo de hotfix | Validações e retorno da correção para develop |

## Pontos a fechar

- Gates por repositório e distribuição dos testes entre integração e E2E.
- Cobertura: a meta de 85% para frontend e backend foi proposta, sem aprovação explícita registrada.
- Matriz de navegadores, paralelismo, retries, testes instáveis e retenção.
- Registry, credenciais, acesso entre repositórios e permissões de publicação.
- Planos e recursos disponíveis para repositórios privados, proteções e aprovações.
- Migrações, backup, recuperação e compatibilidade entre versões.
- Detalhamento da implantação no servidor e futura migração de hospedagem.

As jornadas e a matriz candidata estão em [jornadas-mvp.md](jornadas-mvp.md) e [cenarios-e2e-mvp.md](cenarios-e2e-mvp.md). A promoção deve aguardar o resultado dos testes; disparar uma execução não comprova aprovação.
