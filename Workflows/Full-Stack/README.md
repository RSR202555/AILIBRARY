# WORKFLOW: Full Stack (07 — Full Stack)

---

## Objetivo
Mapear, unificar e governar o ciclo de vida completo do desenvolvimento de projetos Full Stack da software house, garantindo sincronização perfeita entre a engenharia de banco de dados, APIs de servidores backend, interfaces visuais de clientes frontend, testes integrados de ponta a ponta e automação de deploys na nuvem.

## Escopo
Aplica-se ao desenvolvimento de aplicações web completas corporativas, SaaS, portais transacionais e painéis de dados integrados que envolvam simultaneamente codificação de interfaces visuais e lógica persistente de servidores de dados.

## Quando utilizar
- Desenvolvimento de novos produtos de ponta a ponta (SaaS, CRMs, ERPs, E-commerce).
- Projetos completos que requeiram integrações fortes entre banco de dados relacional, APIs seguras e aplicações clientes dinâmicas.

## Quando NÃO utilizar
- Landing pages estáticas simples sem persistência lógica no banco (use o workflow de Landing Page).
- Aplicações móveis puras sem necessidade de codificação de portais web associados no mesmo ciclo de entregas (use o workflow Mobile).

## Pré-requisitos
- Definição do escopo funcional inicial detalhado (PRDs).
- Diagrama conceitual preliminar de banco de dados relacional.
- Infraestrutura e credenciais de nuvens (Vercel, Supabase, Coolify, Railway).

## Entradas
- Requisitos funcionais descritos pelo PM.
- Protótipos de interfaces de alta fidelidade desenhados pelo Product/UI Designer.
- Documentos de diretrizes técnicas e de segurança de dados (OWASP, RBAC).

## Saídas
- Aplicação Full Stack publicada rodando sob HTTPS em produção.
- Banco de dados PostgreSQL modelado com chaves, índices e políticas RLS operacionais.
- Suíte de testes automáticos (unitários, integração e E2E Playwright) integrada na esteira de CI/CD.

## Personas envolvidas
- **CTO**: Governança global de infraestrutura, custos e roadmaps.
- **Product Designer**: Mapeamento de fluxos visuais no Figma.
- **Backend Architect**: Lógica de rotas, middlewares de autenticação e controllers.
- **Database Architect**: Modelagem física de tabelas, chaves e políticas RLS.
- **Frontend Architect**: Desenvolvimento do cliente React/Next.js/Tailwind.
- **DevOps Engineer**: Automações de contêineres Docker e pipelines de CI/CD.

## Skills recomendadas
- `03-react-expert`: Para desenvolvimento avançado do cliente web.
- `10-supabase`: Governança de banco de dados e controle RLS.
- `11-node-api`: Arquitetura de APIs com TypeScript e validações estritas.

## Ferramentas utilizadas
- Figma (UX/UI e hand-off).
- Supabase CLI (Gerenciador local de migrations e emulação de ambiente local Docker).
- VS Code (IDE principal de codificação do projeto).

## Tecnologias
- **Stack Frontend**: Next.js App Router, TypeScript, Tailwind CSS, Radix UI.
- **Stack Backend**: Node.js APIs (Fastify/Express), Zod schemas.
- **Stack Database**: PostgreSQL com ORM Prisma (Transações ACID).

## Fluxo completo
1. **discovery & Requisitos**: PM e Designer alinham o escopo inicial e criam wireframes no Figma.
2. **Modelagem Relacional (SQL)**: Database Architect desenha as tabelas Postgres, chaves compostas e ativa RLS.
3. **Desenvolvimento de API**: Backend Architect programa rotas, middlewares JWT/RBAC e valida payloads com Zod.
4. **Interface do Cliente**: Frontend Architect traduz designs do Figma em componentes React modulares e hooks.
5. **Automação de CI/CD**: DevOps Engineer codifica workflows do Actions para rodar testes sintéticos e compactar contêineres Docker.
6. **QA, Auditoria & Deploy**: QA Engineer roda testes E2E do Playwright, valida performance Core Web Vitals e aciona deploy na Vercel/Coolify.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Discovery & Requisitos] --> B[Modelar Banco & Políticas RLS]
    B --> C[Codificar APIs & Validadores Zod]
    C --> D[Desenvolver Interface Web React Next.js]
    D --> E[Configurar Workflows de CI/CD GitHub Actions]
    E --> F[Testes Automatizados Playwright E2E]
    F --> G{Pipeline de CI/CD Passou?}
    G -- Não --> D
    G -- Sim --> H[Deploy de Produção na Nuvem Vercel / VPS Docker]
```

## Fases do projeto
1. **Fase 1: Concepção & BD**: Modelagem do banco, RLS e hand-off de wireframes do Figma.
2. **Fase 2: APIs & Middlewares**: Integrações, autenticações e validações do servidor.
3. **Fase 3: Codificação de Interfaces**: Desenvolvimento do cliente web e hooks dinâmicos.
4. **Fase 4: Testes, DevOps & Go-Live**: Pipelines CI/CD, auditorias de segurança e deploy final.

## Checklist por fase

### Fase 1: Concepção & BD
- [ ] A tabela Postgres possui RLS habilitado e políticas de acesso para todos os escopos?
- [ ] As tabelas de faturamentos possuem chaves estrangeiras devidamente indexadas?

### Fase 2: APIs & Middlewares
- [ ] A rota valida payloads de entrada com Zod schemas estritos?
- [ ] Implementei middlewares JWT e controle de cargos (RBAC) nas rotas de escrita?

### Fase 3: Codificação de Interfaces
- [ ] O cliente React consome componentes semânticos HTML5?
- [ ] A interface possui suporte nativo ao Dark Mode?

### Fase 4: Testes, DevOps & Go-Live
- [ ] O pipeline do GitHub Actions executa testes automatizados antes do deploy?
- [ ] A velocidade das rotas e carregamentos Core Web Vitals atende aos limites de performance?

## Critérios de qualidade
- As rotas da API devem responder a requisições de status em menos de 150ms sob cargas normais.
- A cobertura de testes unitários em lógica de negócios (use cases) deve ser superior a 80%.
- O Cumulative Layout Shift (CLS) do frontend deve ser mantido estritamente igual a zero.

## Critérios de aprovação
- O usuário consegue efetuar login, navegar por painéis operacionais, processar dados de banco, disparar webhooks e deslogar do sistema sem erros lógicos.
- Deploys automatizados ativados nas branches de feature e main sem erros sintáticos.
- Nenhuma chave privada ou credencial comitada no histórico do repositório Git.

## Entregáveis
- Repositório Git documentado contendo a base de código Full Stack.
- Migrations físicas do PostgreSQL integradas sob controle de versão.
- Especificação de APIs documentadas em Swagger/OpenAPI.

## Riscos
- **Inconsistência de Dados**: Falhas em conexões de bancos de dados concorrentes durante escritas complexas de tabelas correlacionadas.
- **Bundle Bloat**: Acúmulo de dependências npm pesadas e redundantes no frontend, degradando a velocidade do cliente.

## Mitigações
- Utilize transações nativas no banco e prepared statements para escritas em cascata de tabelas correlacionadas.
- Execute auditorias sintéticas de tamanho de arquivos compilados (bundles visualizer) de forma periódica no build de CI.

## Exemplos
### Exemplo de Cronograma de Entregas Full Stack

A tabela abaixo descreve as entregas parciais em um sprint típico de desenvolvimento:

| Sprint | Escopo de Entrega | Responsáveis Principais | Entregáveis Críticos |
|---|---|---|---|
| **Sprint 1** | Modelagem física e APIs de Autenticação | Database & Backend Architects | Migrations SQL, rotas JWT |
| **Sprint 2** | Telas de CRUDs de Clientes | Frontend Architect | Layout de telas, hooks |
| **Sprint 3** | Testes automatizados e Deploy | QA & DevOps Engineers | Workflows Actions, testes E2E |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO FULL STACK: [Nome do Projeto]

---

## 1. Stack Tecnológica Acordada
- **Frontend**: Next.js App Router (React 18+, TS)
- **Backend API**: Node.js Fastify API
- **Banco de Dados**: PostgreSQL (Supabase / pgvector)
- **Hospedagem**: Vercel (Front) + Railway VPS (Back/DB)

## 2. Status de Componentes e APIs

| Recurso | Tipo | Responsável | Status |
|---|---|---|---|
| Schema de Banco | Banco | [Database Architect] | `[Pendente / Done]` |
| API de Cadastro | Backend | [Backend Architect] | `[Pendente / Done]` |
| Interface do Dashboard | Frontend | [Frontend Architect] | `[Pendente / Done]` |
| Workflows Actions | DevOps | [DevOps Engineer] | `[Pendente / Done]` |

## 3. Credenciais de Ambientes Configurados (Secrets)
- `DATABASE_URL` (Segredo)
- `NEXT_PUBLIC_API_URL` (Configuração)
```
