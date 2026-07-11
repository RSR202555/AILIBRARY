# WORKFLOW: CRM (04 — CRM)

---

## Objetivo
Mapear, padronizar e orientar o processo completo de arquitetura de dados, definição de entidades de negócios, pipelines de vendas (funis), automações de marketing e relatórios de métricas de conversão de clientes de sistemas de CRM (Customer Relationship Management).

## Escopo
Aplica-se à criação de módulos de vendas, gestão de contatos, controle de pipelines de oportunidades (Kanban boards), automações baseadas em gatilhos de eventos e painéis de conversão de leads.

## Quando utilizar
- Construção de sistemas corporativos de gestão de relacionamento com clientes.
- Desenvolvimento de módulos de pipelines de vendas e negociações comerciais.
- Automação de réguas de comunicação de marketing baseadas em alterações de status de negócios.

## Quando NÃO utilizar
- Landing pages estáticas simples de um único produto.
- Sistemas de gestão física de estoque complexo (ERPs de manufatura pura).

## Pré-requisitos
- Mapeamento das etapas do funil de vendas corporativo da empresa (ex: Prospecção, Contato, Proposta, Fechado).
- Regras lógicas das automações desejadas (ex: enviar e-mail ao mover para proposta).
- Definição do escopo de dados de clientes a serem capturados.

## Entradas
- Requisitos funcionais de vendas e fluxos de negócios detalhados no PRD pelo PM.
- Protótipos visuais de quadros Kanban de alta fidelidade desenhados no Figma.
- Variáveis secretas de gateways de envios de e-mails/SMS (ex: Resend, Twilio).

## Saídas
- Sistema CRM operacional com funil Kanban interativo (Drag and Drop).
- Banco de dados PostgreSQL modelado com chaves estrangeiras íntegras.
- Workflows e regras de automações de segundo plano ativas.

## Personas envolvidas
- **Product Manager**: Detalha as lógicas e etapas do funil de vendas.
- **Backend Architect**: Implementa as APIs de eventos e transições de status.
- **Database Architect**: Modelagem das tabelas relacionais de contatos e leads.
- **Frontend Architect**: Codifica o quadro Kanban interativo responsivo.

## Skills recomendadas
- `03-react-expert`: Para renderização otimizada e manipulação de estado do Kanban.
- `10-supabase`: Configuração de segurança RLS no banco relacional de clientes.
- `11-node-api`: Lógicas de middlewares de eventos e integrações.

## Ferramentas utilizadas
- Figma (UX/UI das telas de clientes e funis).
- VS Code (Desenvolvimento de código TypeScript).
- Postman (Testes de APIs de integrações de webhooks).

## Tecnologias
- **Stack Principal**: Next.js, TypeScript, Tailwind CSS.
- **Biblioteca Interativa**: `@hello-pangea/dnd` ou `@dnd-kit` (Kanban drag and drop).
- **Serviços de E-mail/Automações**: Resend API, BullMQ (Fila de processamento).

## Fluxo completo
1. **Modelagem de Entidades**: Definir as tabelas centrais do banco relacional (`contacts`, `leads`, `opportunities`, `deals`).
2. **Arquitetura de API**: Codificar controladores HTTP de CRUDs e middlewares de escopo de permissões (RBAC).
3. **Quadro Kanban de Vendas**: Implementar o frontend interativo, configurando persistência imediata de mudança de coluna no banco.
4. **Fila de Automações**: Configurar BullMQ no backend para processar tarefas assíncronas baseadas em gatilhos de eventos em segundo plano.
5. **Painel de Relatórios**: Plotar gráficos de taxas de ganho de leads (Win Rate) e tempos médios de fechamento de negócios.
6. **Auditoria & QA**: Validar concorrências no Kanban, testar webhooks sob estresse, rodar linter e deploy.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Mapear Entidades & Funil] --> B[Modelar Postgres no Prisma/Drizzle]
    B --> C[Codificar APIs de Gestão de Contatos & Oportunidades]
    C --> D[Criar Interface Kanban Drag & Drop no Frontend]
    D --> E[Implementar Fila de Processamento de Automações BullMQ]
    E --> F[Codificar Gráficos Analíticos de Conversão]
    F --> G[Testar Concorrência de Mudanças no Kanban]
    G --> H[Deploy de Produção na Nuvem via Docker]
```

## Fases do projeto
1. **Fase 1: Estruturas Relacionais**: Criação de tabelas, chaves primárias e relacionamentos fortes.
2. **Fase 2: APIs & Eventos**: Lógicas de escrita e leitura de negócios de contatos e transições.
3. **Fase 3: Interface Kanban & Dashboards**: Desenvolvimento de layouts e gráficos.
4. **Fase 4: Automações & QA**: Regras de envio de mensagens e testes de estresse de faturas.

## Checklist por fase

### Fase 1: Estruturas Relacionais
- [ ] A tabela `deals` possui chave estrangeira indexada para a tabela `contacts`?
- [ ] O RLS está habilitado garantindo que vendedores vejam apenas suas respectivas carteiras de leads?

### Fase 2: APIs & Eventos
- [ ] A rota de alteração de coluna no Kanban valida se a transição de etapa é lógica?
- [ ] Criei logs de auditoria detalhados registrando qual vendedor alterou cada negócio?

### Fase 3: Interface Kanban & Dashboards
- [ ] O componente de Kanban Drag and Drop suporta reordenação responsiva no celular?
- [ ] Valores de faturamentos médios (Pipeline Value) utilizam a classe `tabular-nums`?

### Fase 4: Automações & QA
- [ ] O envio de e-mails pelo Resend está encapsulado em filas de segundo plano para evitar lentidões na requisição principal?
- [ ] Validei o tratamento de concorrências em caso de dois vendedores editarem o mesmo lead ao mesmo tempo?

## Critérios de qualidade
- As trocas de colunas (drag and drop) devem persistir no banco de dados local em menos de 100ms.
- As consultas ao banco não devem resultar em concorrências ou loops em triggers procedimentais PL/pgSQL.
- O painel deve ser compatível com acessibilidade por teclado no gerenciamento de contatos.

## Critérios de aprovação
- O vendedor consegue arrastar um card no funil de vendas, disparar o e-mail automático associado e visualizar os dados no relatório financeiro de faturamentos de forma correta.
- O sistema de fila se recupera automaticamente de quedas de conexões de rede de APIs externas.
- As chaves de segredos e credenciais de provedores estão protegidas na nuvem.

## Entregáveis
- Repositório Git documentado com o código do CRM.
- Diagrama ERD do banco de dados relacional.
- Manual técnico das APIs de integração de leads (OpenAPI/Swagger specs).

## Riscos
- **Quedas de APIs Externas**: O envio imediato de e-mails/SMS falhando por instabilidade no Resend/Twilio, travando a requisição principal do usuário.
- **Concorrência de Status**: Dois usuários movendo o mesmo card de lead simultaneamente, deixando o banco em estado inconsistente.

## Mitigações
- Encapsule 100% das chamadas a serviços de terceiros em filas assíncronas (BullMQ/Redis) com políticas de retentativas automáticas em caso de falhas de conexão.
- Implemente travamento otimista (optimistic locking) ou controle de concorrências via versão do registro no banco de dados.

## Exemplos
### Exemplo de Entidades de Banco de Dados de CRM

A tabela abaixo descreve as entidades e suas chaves primárias e estrangeiras típicas:

| Tabela | Chave Primária | Chaves Estrangeiras | Colunas de Status / Controle |
|---|---|---|---|
| `contacts` | `id` (UUID) | `owner_id` (UUID) | `name`, `email`, `phone`, `company` |
| `deals` | `id` (UUID) | `contact_id`, `tenant_id` | `title`, `stage` (enum), `value` (numeric) |
| `activities` | `id` (UUID) | `deal_id`, `created_by` | `type` (enum), `notes`, `due_date` |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO: [Nome do CRM]

---

## 1. Etapas do Funil de Vendas (Kanban Stages)
- `lead_inbound` (Lead Recebido)
- `contact_made` (Primeiro Contato)
- `proposal_sent` (Proposta Enviada)
- `deal_won` (Ganho - Sucesso)
- `deal_lost` (Perdido - Falha)

## 2. Automações de Eventos Mapeadas

| Gatilho (Trigger) | Condição | Ação Automática |
|---|---|---|
| Transição para `proposal_sent` | Deal Value > R$ 5.000 | Disparar e-mail com anexo da proposta |
| Transição para `deal_lost` | Nenhuma | Criar tarefa de follow-up em 30 dias |

## 3. APIs de Entrada de Leads Inbound
- **Webhook Endpoint**: `POST /api/v1/webhooks/leads`
- **Payload Requerido**: `name`, `email`, `phone`, `source`
```
