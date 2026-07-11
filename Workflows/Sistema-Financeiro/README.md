# WORKFLOW: Sistema Financeiro (09 — Sistema Financeiro)

---

## Objetivo
Estabelecer os padrões rigorosos de segurança física de dados, conformidade contábil, isolamento multi-tenant, transações ACID blindadas, logs de auditoria imutáveis e conciliação de faturamentos de **Sistemas Financeiros**.

## Escopo
Aplica-se à criação de módulos de faturamento e pagamentos de planos, processamento de transferências monetárias, carteiras virtuais de moedas, faturas eletrônicas e relatórios de fluxo de caixa de alta precisão.

## Quando utilizar
- Desenvolvimento de módulos financeiros corporativos ou gateways de pagamentos.
- Sistemas bancários corporativos ou carteiras digitais que manipulem saldos financeiros de clientes.
- Módulos contábeis que exijam conformidade fiscal estrita e conciliações imutáveis.

## Quando NÃO utilizar
- Landing pages promocionais ou sites institucionais estáticos sem transações.
- Aplicativos móveis simples de fitness ou chats conversacionais sem faturamento local.

## Pré-requisitos
- Mapeamento das regras de contabilidade e contatos com provedores financeiros (gateways).
- Políticas de conformidade e segurança física de dados (PCI DSS).
- Banco de dados relacional com isolamento de transações no nível máximo (Serializable).

## Entradas
- Requisitos funcionais e contábeis de lançamentos financeiros passados pelo PM.
- Protótipos visuais Figma de telas de extratos e faturas.
- Chaves privadas de APIs de provedores bancários homologadas.

## Saídas
- Módulo financeiro ativo integrado com gateways de faturamentos operacionais.
- Banco de dados PostgreSQL modelado contendo tabelas de lançamentos e triggers.
- Logs de auditoria criptografados e imutáveis de transações gravadas.

## Personas envolvidas
- **CTO**: Governança de segurança cibernética e riscos de infraestrutura de dados.
- **Backend Architect**: Codificação de lógicas ACID financeiras e middlewares.
- **Database Architect**: Modelagem física de tabelas de saldos e restrições.
- **Security Engineer**: Auditorias OWASP de criptografias e acessos.

## Skills recomendadas
- `10-supabase`: Governança de banco de dados e controle RLS.
- `13-payments`: Integração de assinaturas financeiras e idempotência.
- `16-code-review`: Auditoria de regras e boas práticas de código limpo.

## Ferramentas utilizadas
- DBeaver (Auditoria e visualizações de banco de dados).
- VS Code (IDE principal de codificação em TypeScript).
- Postman (Validação e simulação de webhooks financeiros).

## Tecnologias
- **Framework Principal**: Node.js Fastify API com TypeScript.
- **Banco de Dados**: PostgreSQL com ORM Prisma (Transações fortes).
- **Segurança**: Criptografia AES-256 no banco para dados PII financeiros.

## Fluxo completo
1. **Modelagem de Partidas Dobradas**: Projetar o banco utilizando conceitos de partidas dobradas (Double-entry bookkeeping), onde todo débito possui um crédito correspondente em outra conta.
2. **Ativação de RLS & Permissões**: Habilitar RLS no PostgreSQL e configurar políticas rigorosas limitando a leitura e escrita estritamente a usuários proprietários autorizados.
3. **Lógica Transacional ACID**: Codificar chamadas de faturamento e manipulação de saldos utilizando transações isoladas (`Serializable` no banco) para evitar o problema de Double Spend (gasto duplo).
4. **Logs de Auditoria Imutáveis**: Implementar triggers procedimentais PL/pgSQL que salvem logs imutáveis na tabela `financial_audit_logs`, bloqueando comandos `UPDATE` e `DELETE`.
5. **Criptografia PII (Repouso)**: Aplicar criptografia simétrica (AES-256) em colunas que armazenem informações sensíveis (PII) dos usuários (ex: número de conta bancária, CPF).
6. **QA & Auditorias**: Testar exaustivamente a conciliação de faturas, simular falhas de rede em webhooks, validar com linter e deploy.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Mapear Partidas Dobradas] --> B[Modelar Postgres com Isolamento Serializable]
    B --> C[Aplicar Criptografia AES-256 em Dados Sensíveis]
    C --> D[Ativar RLS e Escrever Políticas PostgreSQL]
    D --> E[Implementar Transações ACID de Saldos & Faturas]
    E --> F[Configurar Triggers de Auditoria Imutáveis]
    F --> G[Testar Gasto Duplo Concorrente & Webhooks]
    G --> H[Deploy em Ambiente VPS com Tráfego HTTPS Rígido]
```

## Fases do projeto
1. **Fase 1: Modelagem Contábil & DB**: Tabelas de partidas dobradas, restrições e políticas de RLS.
2. **Fase 2: APIs, Transações & Criptografia**: Middlewares, assinaturas e criptografia de colunas.
3. **Fase 3: Conciliação & Webhooks**: Lógicas de webhooks, idempotência e tratamento de retornos.
4. **Fase 4: Auditorias de Segurança, QA & Deploy**: Testes de gasto duplo, SAST linter e deploy.

## Checklist por fase

### Fase 1: Modelagem Contábil & DB
- [ ] O banco de dados PostgreSQL adota o princípio contábil de partidas dobradas?
- [ ] Habilitei o RLS em todas as tabelas de carteiras e lançamentos financeiros?

### Fase 2: APIs, Transações & Criptografia
- [ ] As transações críticas de manipulação de saldos utilizam isolamento Serializable?
- [ ] Os dados bancários sensíveis dos clientes estão salvos com criptografia AES-256 em repouso?

### Fase 3: Conciliação & Webhooks
- [ ] Os endpoints de webhooks validam a idempotência através de chaves exclusivas de eventos?
- [ ] O sistema trata de forma íntegra transições de pagamentos pendentes, cancelados e estornados?

### Fase 4: Auditorias de Segurança, QA & Deploy
- [ ] As triggers de banco bloqueiam qualquer tentativa de `UPDATE` ou `DELETE` na tabela de logs de auditoria?
- [ ] Conduzi testes automáticos de concorrência simulando solicitações duplicadas simultâneas de saque?

## Critérios de qualidade
- Balanço zerado: A soma de débitos e créditos de todas as transações do sistema deve ser estritamente igual a zero.
- Chaves de idempotência em 100% dos fluxos de escrita financeira.
- A cobertura de testes automatizados de lógicas de faturamento deve atingir 95% de aprovação.

## Critérios de aprovação
- O usuário consegue efetuar um pagamento, visualizar o saldo atualizar de forma atômica no extrato, baixar a fatura e o log de auditoria registrar o evento com sucesso.
- O sistema de controle de faturamento recupera-se de falhas de rede em webhooks de terceiros sem gerar faturamento duplo.
- Auditoria do Security Engineer validando conformidade com diretrizes OWASP e PCI DSS.

## Entregáveis
- Repositório Git contendo o código da API Fastify do sistema financeiro.
- Scripts SQL físicos de migrações, tabelas e triggers contábeis.
- Relatório técnico de auditoria de conformidade de segurança e logs.

## Riscos
- **Gasto Duplo (Double Spend)**: Dois processos lendo o mesmo saldo inicial concorrente simultaneamente, aprovando duas transferências acima do saldo disponível do usuário.
- **Invasão de Dados Bancários**: Vazamento de informações sensíveis (PII) de faturamentos de clientes devido a falhas de RLS.

## Mitigações
- Utilize travamento pessimista estrito (`SELECT FOR UPDATE` ou isolamento `Serializable`) no banco de dados para bloquear transações concorrentes na mesma carteira.
- Criptografe os dados de colunas PII no banco e valide as políticas RLS antes do deploy.

## Exemplos
### Exemplo de Entidades Relacionais Financeiras (Double-Entry Bookkeeping)

A tabela abaixo descreve as entidades e as colunas de controle contábil:

| Tabela | Colunas de Controle | Tipo de Dado | Regra de Negócio |
|---|---|---|---|
| `accounts` | `id` (UUID), `balance` | `numeric(15,4)` | Saldo atual da conta do cliente |
| `transactions` | `id` (UUID), `idempotency_key` | `text` (Unique) | Registro unificado do evento de movimentação |
| `entries` | `transaction_id`, `amount` | `numeric(15,4)` | Lançamento atômico (débito negativo / crédito positivo) |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO FINANCEIRO: [Nome do Sistema]

---

## 1. Regras Contábeis Acordadas
- **Escala Decimal**: 4 casas decimais para cálculos (`numeric(15,4)`), 2 casas para exibição.
- **Moeda Base**: BRL (Real Brasileiro)
- **Nível de Isolamento do Banco**: `SERIALIZABLE`

## 2. Status de Controles de Conformidade

| Requisito de Segurança | Tipo | Status | Validador |
|---|---|---|---|
| Criptografia AES-256 PII | Código | `[Pendente / Done]` | [Security Engineer] |
| Triggers Imutáveis Logs | Banco | `[Pendente / Done]` | [Database Architect] |
| Chaves de Idempotência | API | `[Pendente / Done]` | [Backend Architect] |

## 3. Webhooks de Integração Financeira Mapeados
- **Gateway**: [Stripe / Asaas / Gateway Custom]
- **Endpoint Webhook**: `POST /api/v1/payments/webhook`
- **Validação de Assinatura Criptográfica**: Habilitada
```
