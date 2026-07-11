# 📚 Capítulo 33, 34, 35, 36, 37 & 38: UX Writing, Refatoração e Templates Oficiais

---

## 33 — UX Writing

### Objetivo
Padronizar a escrita e o tom de voz técnico de mensagens de erros, alertas e rótulos da interface de forma concisa.

### Explicação
Evitamos parágrafos longos ou termos vagos (como "Erro 500: Ocorreu um problema"). A escrita técnica da software house deve ser pragmática, concisa, ativa e orientada à resolução ("Sua transação de faturamento falhou devido a falta de fundos. Por favor, utilize outro método de pagamento").

---

## 34 — Anti Patterns (Erros Comuns)

### Objetivo
Identificar e alertar contra vícios estéticos e operacionais que degradam a qualidade da interface.

### Explicação
Evitamos os seguintes vícios em toda a base de código do produto:
1. **Bordas Grossas e Escuras**: Substitua bordas sólidas pretas por tons de cinza muito claros (`border-zinc-100`).
2. **Cores Saturadas de Navegadores**: Rejeite o uso de vermelho ou azul puro de fábrica.
3. **Spinners Bloqueantes de Telas**: Substitua spinners por loaders skeletons fluídos locais.

---

## 35 — Refatoração Visual

### Objetivo
Estabelecer o passo a passo cirúrgico de limpeza estética de interfaces genéricas ou desalinhadas.

### Explicação
Ao refatorar uma tela, o roteiro mental deve seguir:
1. **Organização de Grids**: Alinhe todos os elementos lógicos em grades baseadas na escala de 8px.
2. **Redução de Divisores**: Elimine bordas desnecessárias que poluem o visual.
3. **Substituição Tipográfica**: Aplique tipografia semântica e `tabular-nums` nos números.

---

## 36 — Checklist de Revisão (Design Review Checklist)

### Objetivo
Fornecer um roteiro rápido de homologação visual antes de fundir PRs na branch principal.

### Checklists
- [ ] A interface suporta modo claro e escuro de forma harmoniosa?
- [ ] Os botões e inputs possuem foco visual visível de teclados (`focus-visible`)?
- [ ] Todos os números e dados financeiros utilizam `tabular-nums`?
- [ ] Imagens e banners possuem dimensões estáticas para evitar o CLS?

---

## 37 — Template Oficial

### Objetivo
Fornecer o template cru em Markdown para especificações e validações de novas telas e layouts.

### Exemplos
```markdown
# UI/UX SPECIFICATION: [Módulo / Tela]
- **Grid Layout**: 8px Grid system
- **Typography Scale**: Inter HSL scale
- **Loading State**: local Skeletons
- **Accessibily Level**: WCAG AA
```

---

## 38 — Roadmap

### Objetivo
Definir a esteira de evolução de ferramentas e automações visuais da software house.

### Explicação
O roadmap de engenharia de design prevê:
- **Q3 2026**: Testes automatizados de contrastes de cores HSL em rotinas de CI/CD.
- **Q4 2026**: Biblioteca unificada completa de Skeletons customizáveis no shadcn.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Roadmap de Engenharia de Design] --> B[Q3 2026: CI/CD a11y auto-test]
    A --> C[Q4 2026: Skeletons Library integration]
```

### Tabelas
| Anti-pattern | Substituição Correta | Vantagem Principal |
|---|---|---|
| Border-black-2px | Border-zinc-100-1px | Suavidade visual e elegância |
| Global loading Spinner | local Table Skeleton | Redução de CLS perceptível |
| Hex color hardcoded | CSS HSL custom theme | Suporte facilitado a dark mode |

### Casos reais
A refatoração de um formulário administrativo, removendo bordas grossas pretas e substituindo por bordas suaves Zinc-200, resultando em diminuição de 15% na rejeição de preenchimentos por novos clientes.

### Referências
- *Design Systems* por Alla Kholmatova.
