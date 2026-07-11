# 📚 Capítulo 25, 26 & 27: SaaS UX, CRM UX e ERP UX

---

## 25 — SaaS UX

### Objetivo
Modelar fluxos e cadastros de produtos recorrentes multi-tenant de forma clara e ágil.

### Conceitos
A experiência de uso em produtos SaaS corporativos baseia-se na retenção de clientes. Fluxos críticos (como trocas de organizações, cadastros de colaboradores ou faturamentos no Stripe) devem ser autoexplicativos. Toda ação perigosa (ex: deletar projetos) deve exigir confirmações lógicas.

### Processo de decisão
Decida sobre modais de exclusão exigindo a digitação do nome do recurso a ser deletado como barreira de segurança física de dados no banco.

### Boas práticas
- Permita transições dinâmicas entre planos com recálculos (prorata) transparentes de valores.
- Forneça atalhos rápidos de acessos a faturas no Stripe na tela de cobranças.

### Más práticas
- Ocultar links de cancelamentos de planos de faturamento na área administrativa.

---

## 26 — CRM UX

### Objetivo
Otimizar a visualização e gestão de leads por meio de funis interativos Kanban de alta performance.

### Conceitos
A produtividade comercial depende da velocidade de operação. Painéis Kanban de CRMs devem suportar interações fluidas de arrastar e soltar (drag and drop) com feedbacks dinâmicos de salvamentos lógicos nos bastidores no banco de dados.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Mapear Funil de Vendas Kanban] --> B[Arrastar Card de Lead para Nova Etapa]
    B --> C[Otimistic UI: Atualiza Estado Local em 50ms]
    C --> D[Disparar Requisição de Escrita API]
    D --> E{Retornou Sucesso do Banco?}
    E -- Sim --> F[Consolidar Atualização e Registrar Histórico]
    E -- Não --> G[Rollback UI e Exibir Toast de Alerta Erro]
```

---

## 27 — ERP UX

### Objetivo
Projetar painéis de controles complexos para fechar contabilidades de estoques e faturamentos de forma previsível e segura.

### Conceitos
Sistemas ERP gerenciam lógicas e transações complexas de negócios. A simplicidade visual deve reinar sobre decorações. Adotamos listagens de tabelas paginadas do lado do servidor, tabelas limpas de linhas pretas grossas com tipografia monoespaçada `tabular-nums` e preenchimentos automáticos baseados em cadastros.

### Tabelas
| Tipo de Produto | Principais Requisitos UX | Vantagem Comercial |
|---|---|---|
| Plataforma SaaS | Fluxos de checkouts e onboarding rápidos | Redução de taxa de rejeição inicial |
| CRM Comercial | Kanban drag and drop com Otimistic UI | Aumento na velocidade de fechamento |
| ERP Corporativo | Tabelas paginadas tabular-nums e imports | Redução de erros de digitações de dados |

### Checklists
- [ ] O fluxo de exclusão de projetos críticos exige a digitação manual de confirmação?
- [ ] O painel Kanban do CRM adota a técnica Otimistic UI para evitar delays de rede?

### Casos reais
A reestruturação completa de um Kanban de leads comercial de um CRM, aplicando a técnica Otimistic UI (atualiza o card em tela antes do retorno da API), com redução na percepção de lentidão da ferramenta de 3 segundos para 0 segundo.
