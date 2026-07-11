# WORKFLOW: ERP (05 — ERP)

---

## Objetivo
Mapear e definir as regras de governança, arquitetura modular, modelagem de banco de dados, transações ACID rigorosas e controle de acessos corporativos (RBAC) para o desenvolvimento de sistemas de ERP (Enterprise Resource Planning).

## Escopo
Aplica-se à criação de módulos financeiros (contas a pagar/receber), controle físico de estoque (inventário), compras, gestão de faturamentos de vendas, controle de usuários e logs de auditoria de conformidade (Auditing Logs).

## Quando utilizar
- Desenvolvimento de sistemas de gestão empresarial integrados e modulares.
- Controle financeiro rígido que exija conciliações e logs imutáveis.
- Gestão de fluxos logísticos complexos de estoque, inventário e expedição.

## Quando NÃO utilizar
- Landing pages promocionais ou sites institucionais simples.
- Aplicativos móveis puros focados apenas em chats conversacionais.

## Pré-requisitos
- Mapeamento das regras fiscais e contábeis de faturamento da região do cliente.
- Definição do escopo de módulos necessários para a primeira entrega (MVP).
- Infraestrutura de banco de dados relacional com isolamento de transações alto (Serializable / Read Committed).

## Entradas
- Documentação de fluxos operacionais internos do cliente (processos de faturamentos e estoques).
- Protótipos de alta fidelidade Figma dos painéis e formulários do sistema.
- Lista de integrações de serviços fiscais de terceiros para emissões de faturas.

## Saídas
- Sistema ERP modular com os painéis operacionais ativos e integrados.
- Banco de dados PostgreSQL modelado com chaves estrangeiras, constraints e triggers.
- Logs de auditoria corporativos registrando todas as alterações financeiras do sistema.

## Personas envolvidas
- **CTO**: Validação de escalabilidade da infraestrutura do banco.
- **Backend Architect**: Implementação de transações ACID complexas e integrações fiscais.
- **Database Architect**: Modelagem física relacional, constraints e query tuning.
- **QA Engineer**: Validação de integridade física de estoques e faturamentos.

## Skills recomendadas
- `10-supabase`: Governança de banco de dados PostgreSQL e controle de segurança RLS.
- `11-node-api`: Arquitetura de APIs com TypeScript e validações estritas de inputs.
- `13-payments`: Lógicas financeiras de processamento e conciliações contábeis.

## Ferramentas utilizadas
- DBeaver (Cliente SQL e análise de banco).
- VS Code (Desenvolvimento de código TypeScript).
- Postman (Testes de endpoints fiscais e APIs).

## Tecnologias
- **Stack Principal**: Next.js, Node.js, TypeScript.
- **Banco de Dados**: PostgreSQL com ORM Prisma (Transações ACID).
- **Serviços Fiscais**: APIs de emissão de faturas (ex: Focus NFe, PlugNotas).

## Fluxo completo
1. **Mapeamento Modular**: Separar a aplicação em pacotes/módulos isolados e independentes (Finances, Inventory, Sales, Purchases, Users).
2. **Modelagem Relacional (SQL)**: Criar tabelas com restrições (`FOREIGN KEY`, `CHECK`), chaves compostas e ativar RLS.
3. **Transações Financeiras (ACID)**: Codificar controladores backend utilizando transações do ORM para garantir que a dedução no estoque ocorra junto com a inserção da venda de forma atômica.
4. **Segurança & RBAC**: Implementar controle de acesso baseado em papéis (ex: Admin, Finance, Inventory Operator, Viewer) restringindo rotas de APIs e menus.
5. **Logs de Auditoria**: Configurar triggers de banco que salvem logs imutáveis na tabela `audit_logs` a cada alteração crítica (`INSERT`, `UPDATE`, `DELETE`).
6. **QA & Homologação**: Testar integridade física do banco com simulações de vendas simultâneas, linter e deploy.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Mapear Módulos ERP] --> B[Modelar Postgres com Constraints Rígidas]
    B --> C[Implementar RBAC Middlewares de Controle de Acesso]
    C --> D[Codificar Transações ACID Vendas + Estoque]
    D --> E[Configurar Triggers de Logs de Auditoria no Banco]
    E --> F[Desenvolver Telas Modulares no Frontend Next.js]
    F --> G[Testar Integridade Física & Concorrência de Estoque]
    G --> H[Deploy de Produção via Contêineres Docker]
```

## Fases do projeto
1. **Fase 1: Modelagem Relacional & RBAC**: Configurações lógicas de tabelas, chaves e cargos de acesso.
2. **Fase 2: Módulos de Estoque & Compras**: Lógicas físicas de inventários, entradas e saídas de produtos.
3. **Fase 3: Módulos Financeiros & Vendas**: Emissões fiscais, transações ACID e conciliações de caixas.
4. **Fase 4: Auditoria, QA & Deploy**: Auditorias de logs de segurança, testes de carga de banco e deploy.

## Checklist por fase

### Fase 1: Modelagem Relacional & RBAC
- [ ] A tabela de usuários possui controle de permissões (RBAC) definido no banco?
- [ ] As políticas de RLS estão habilitadas e testadas de forma isolada?

### Fase 2: Módulos de Estoque & Compras
- [ ] A tabela `inventory_logs` registra todas as entradas e saídas com quantidades associadas?
- [ ] Mapeei constraints de checagem (`CHECK (quantity >= 0)`) na tabela de estoque para evitar quantidades negativas?

### Fase 3: Módulos Financeiros & Vendas
- [ ] A inserção de vendas e a respectiva dedução do estoque estão agrupadas em uma transação ACID unificada?
- [ ] Valores monetários e decimais de faturamentos utilizam a tipagem `numeric(12,2)` no banco?

### Fase 4: Auditoria, QA & Deploy
- [ ] As triggers de auditoria registram as alterações críticas de dados na tabela `audit_logs`?
- [ ] Conduzi testes de concorrência com acessos simultâneos de escrita simulando estresse?

## Critérios de qualidade
- Transações ACID garantidas: Nenhuma inconsistência lógica de faturamentos ou estoques negativos deve ocorrer.
- Logs de auditoria imutáveis: A tabela `audit_logs` deve impedir alterações (`UPDATE` ou `DELETE` bloqueados via triggers).
- A latência média de queries de busca de relatórios não deve ultrapassar 100ms (query tuning ativo).

## Critérios de aprovação
- O operador do sistema consegue registrar a entrada de um produto, gerar uma venda, emitir a fatura associada, ver o estoque deduzir de forma automática e visualizar a alteração gravada nos logs de auditoria sem falhas lógicas.
- Backups automáticos de banco configurados e validados na infraestrutura de nuvem.
- Certificação de segurança física de APIs e dados pelo Security Engineer.

## Entregáveis
- Repositório Git contendo o painel web frontend e API modular do ERP.
- Scripts SQL físicos de migrações e triggers de logs de auditoria.
- Manual técnico das integrações fiscais de terceiros.

## Riscos
- **Estoque Negativo**: Falhas de transações concorrentes deduzindo o mesmo produto simultaneamente, deixando o saldo de estoque negativo ou inconsistente.
- **Vazamento Financeiro**: Acesso indevido de usuários comuns a relatórios financeiros confidenciais por falha em middlewares RBAC.

## Mitigações
- Utilize restrições de checagem nativas de banco (`CHECK quantity >= 0`) e travamentos pessimistas (`SELECT FOR UPDATE`) em fluxos críticos de concorrência de estoque.
- Implemente validações RBAC redundantes de permissões tanto no lado do cliente (UI) quanto nos endpoints de APIs backend.

## Exemplos
### Exemplo de Configuração de Módulos Modulares de ERP

A tabela abaixo descreve os módulos integrados típicos:

| Módulo | Entidades Principais | Responsável Primário | Funcionalidades Críticas |
|---|---|---|---|
| **Financeiro** | `invoices`, `bank_accounts` | Administrador Financeiro | Conciliações bancárias, contas a pagar, faturamentos |
| **Estoque** | `products`, `stock_movements` | Operador de Estoque | Inventário físico, controle de lote, reposições |
| **Vendas** | `orders`, `order_items` | Vendedor | Cadastro de orçamentos, faturamento de pedidos |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO: [Nome do ERP]

---

## 1. Módulos Ativos do Projeto
- `[x]` Módulo de Usuários & Controle de Permissões (RBAC)
- `[ ]` Módulo de Estoque (Inventário Físico)
- `[ ]` Módulo Financeiro & Vendas (Conciliações)
- `[ ]` Módulo de Compras (Gestão de Fornecedores)

## 2. Matriz de Cargos e Permissões (RBAC Specs)

| Cargo (Role) | Módulo Estoque | Módulo Financeiro | Auditoria de Logs |
|---|---|---|---|
| **Admin** | Leitura/Escrita | Leitura/Escrita | Apenas Leitura |
| **Finance** | Apenas Leitura | Leitura/Escrita | Bloqueado |
| **Inventory** | Leitura/Escrita | Bloqueado | Bloqueado |

## 3. Logs de Auditoria Críticos Mapeados
- **Triggers Ativas**: `trg_audit_products`, `trg_audit_financials`
- **Frequência de Backup**: Diária, às 02h00 UTC.
```
