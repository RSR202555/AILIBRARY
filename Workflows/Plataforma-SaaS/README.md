# WORKFLOW: Plataforma SaaS (02 — Plataforma SaaS)

---

## Objetivo
Mapear e normatizar o processo completo de arquitetura, modelagem de banco de dados, desenvolvimento backend/frontend, integração de pagamentos recorrentes (assinaturas) e infraestrutura de deploys de plataformas SaaS (Software as a Service) seguras e multi-tenant.

## Escopo
Aplica-se a aplicações SaaS web corporativas e painéis logados contendo fluxos de assinaturas mensais, gerenciamento de limites de uso (quotas), controle de acessos baseados em papéis (RBAC) e relatórios dinâmicos.

## Quando utilizar
- Construção de produtos SaaS com modelo de faturamento por assinatura ou consumo.
- Aplicações web multi-tenant contendo isolamento estrito de dados por organização.
- Sistemas logados que necessitam de dashboards analíticos complexos de gerenciamento.

## Quando NÃO utilizar
- Landing pages estáticas e institucionais sem área logada.
- Aplicativos móveis puros sem necessidade de painel administrativo web de retaguarda.

## Pré-requisitos
- Definição das regras de negócios, planos de preços e quotas de uso de cada plano.
- Contas de homologação em provedor de pagamentos (ex: Stripe, Asaas).
- Infraestrutura de banco de dados relacional multi-tenant configurada.

## Entradas
- PRDs contendo especificações funcionais das rotas e telas do painel.
- Protótipos de interfaces de alta fidelidade Figma.
- Variáveis secretas de gateways de pagamentos e conexões de servidores.

## Saídas
- Plataforma SaaS ativa com área logada e painel administrativo responsivo.
- Banco de dados PostgreSQL modelado com políticas RLS integradas.
- Fluxo de checkout de assinatura integrado e webhook operacional.

## Personas envolvidas
- **Backend Architect**: Construção de APIs robustas e lógicas de negócios.
- **Database Architect**: Modelagem relacional e políticas RLS multi-tenant.
- **Frontend Architect**: Codificação do painel administrativo no Next.js.
- **DevOps Engineer**: Automação do pipeline de CI/CD e instâncias de VPS.

## Skills recomendadas
- `10-supabase`: Governança de banco de dados e controle RLS.
- `12-authentication`: Lógica de autenticação JWT e gerenciamento de sessões.
- `13-payments`: Integração de assinaturas financeiras e idempotência.

## Ferramentas utilizadas
- Figma (UX/UI do painel).
- Supabase CLI (Gerenciamento local de migrations e RLS).
- Postman (Testes e auditorias de rotas de APIs).

## Tecnologias
- **Stack Principal**: Next.js App Router, TypeScript, Tailwind CSS.
- **Banco de Dados**: PostgreSQL com políticas RLS (Supabase).
- **Gateway de Pagamento**: Stripe API (Node SDK).

## Fluxo completo
1. **Requisitos & Discovery**: Mapear os fluxos de cadastros, assinaturas e regras de limites de quotas por plano.
2. **Modelagem Relacional (SQL)**: Criar tabelas com campos tenant_id, ativar RLS, criar chaves estrangeiras e índices compostos.
3. **Lógica de API & Auth**: Implementar rotas Express/Next.js, criar middlewares de validação Zod e tokens JWT/RBAC.
4. **Integração Financeira**: Integrar o checkout Stripe, mapear produtos de planos, configurar webhook local e log de transações.
5. **Painel Frontend**: Desenhar o dashboard, menus responsivos, skeletons loaders e tratamento de erros amigável.
6. **Deploy & QA**: Executar testes unitários e de integração de pagamentos, rodar migrations no banco e deploy na nuvem.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Discovery & Requisitos] --> B[Modelar Banco & Habilitar RLS]
    B --> C[Implementar Autenticação & Rotas no Servidor]
    C --> D[Integrar Checkout Stripe & Webhook]
    D --> E[Codificar Dashboard Frontend Next.js]
    E --> F[Testar Fluxos E2E com QA]
    F --> G[Deploy Contínuo na VPS via Git]
```

## Fases do projeto
1. **Fase 1: Fundações & DB**: Modelagem lógica física de tabelas e restrições de isolamento RLS.
2. **Fase 2: Serviços & API**: Lógicas de autenticação, cadastro de tenants e integração Stripe.
3. **Fase 3: Interface & Dash**: Codificação do painel administrativo frontend responsivo.
4. **Fase 4: QA, Deploy & Go-live**: Testes automatizados na CI, sincronização de schemas e deploy.

## Checklist por fase

### Fase 1: Fundações & DB
- [ ] O banco de dados PostgreSQL possui RLS habilitado em todas as novas tabelas?
- [ ] As tabelas de faturamentos possuem índices nas chaves estrangeiras (`tenant_id`)?

### Fase 2: Serviços & API
- [ ] As chamadas de webhook do Stripe validam a assinatura criptográfica?
- [ ] Os middlewares de rota bloqueiam acessos caso o tenant exceda a cota do plano?

### Fase 3: Interface & Dash
- [ ] O painel administrativo possui suporte nativo a modo claro e modo escuro?
- [ ] A interface adota esqueletos loaders (Skeletons) para chamadas de APIs lentas?

### Fase 4: QA, Deploy & Go-live
- [ ] Testei o fluxo completo de assinatura e cancelamento no Stripe Sandbox?
- [ ] As variáveis confidenciais de ambiente estão configuradas no Railway/Coolify?

## Critérios de qualidade
- Isolamento absoluto de dados: Um tenant **nunca** deve ler dados de outro tenant (auditoria RLS zero-leak).
- Tratamento de idempotência em transações financeiras críticas do Stripe Webhook.
- A cobertura de testes automatizados unitários nos casos de faturamentos deve passar de 85%.

## Critérios de aprovação
- O usuário consegue logar, assinar um plano, navegar pelo painel administrativo e cancelar sua assinatura sem erros lógicos.
- As migrations rodam automaticamente no CI/CD antes do deploy de produção.
- Logs de erros e eventos de auditoria financeira salvos de forma íntegra.

## Entregáveis
- Repositório Git com a base de código contendo o painel web frontend e API backend.
- Migrations físicas do PostgreSQL integradas sob controle de versão.
- Documentação OpenAPI e Swagger dos endpoints de APIs.

## Riscos
- **Vazamento de Dados (Data Leak)**: Falha de configuração RLS expondo dados de faturamento de um cliente a outro.
- **Inconsistência de Webhook**: Falhas na rede ou concorrência fazendo com que eventos de pagamentos não sejam persistidos.

## Mitigações
- Utilize testes unitários específicos de RLS que emulem acessos anonimizados e autenticados de diferentes tenants.
- Use filas de processamento (RabbitMQ/BullMQ) ou bancos de transação forte para persistir eventos de webhooks do Stripe antes de processar.

## Exemplos
### Exemplo de Configuração de Limites de Quotas de Planos SaaS

A tabela abaixo descreve as restrições por tipo de licença de faturamento:

| Plano | Preço Mensal | Limite de Clientes | Recursos Incluídos |
|---|---|---|---|
| **Free / Starter** | R$ 0,00 | Até 50 cadastros | Relatórios básicos em texto |
| **Pro** | R$ 99,00 | Até 1000 cadastros | Exportação PDF/CSV, suporte e-mail |
| **Enterprise** | Personalizado | Ilimitado | Customizações, suporte dedicado e SLAs |

---

## Template reutilizável
```markdown
# ESPECIFICAÇÃO DE PROJETO: [Nome da Plataforma SaaS]

---

## 1. Planos & Preços (Stripe IDs)
- **Plano Starter (Stripe Price ID)**: `price_starter_123`
- **Plano Pro (Stripe Price ID)**: `price_pro_123`

## 2. Tabelas do Banco & RLS

| Tabela | RLS Ativo | Política de Acesso Criada |
|---|---|---|
| `organizations` | `[Sim]` | `auth.uid() = owner_id` |
| `subscriptions` | `[Sim]` | `tenant_id = auth.jwt() -> 'tenant_id'` |

## 3. Variáveis Obrigatórias no Produção
- `NEXT_PUBLIC_SUPABASE_URL`
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
```
