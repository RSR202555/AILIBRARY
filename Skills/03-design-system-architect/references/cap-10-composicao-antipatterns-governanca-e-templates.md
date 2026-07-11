# 📚 Capítulo 26, 27, 28, 29, 30, 31 & 32: Regras, Governança e Templates do Design System

---

## 26 — Consistência visual

### Objetivo
Assegurar a previsibilidade estética em todos os fluxos de telas da aplicação, reduzindo a fragmentação visual.

### Explicação técnica
Consistência visual constrói confiança. Se o botão primário de compras na home é azul, ele não deve mudar para vermelho no carrinho. Padronizamos a navegação lateral Sidebar e os layouts de contêineres de cards analíticos, reduzindo o esforço cognitivo de aprendizado inicial do usuário.

---

## 27 — Regras de composição

### Objetivo
Padronizar o agrupamento de componentes atômicos em views complexas de forma modular.

### Explicação técnica
Utilize o modelo Composition Pattern do React para manter a hierarquia de componentes desacoplada de dados lógicos complexos:
```tsx
// Composição correta de contêineres e botões
export function ActionPanel({ children, title }: { children: React.ReactNode; title: string }) {
  return (
    <div className="border border-border bg-card p-6 rounded-xl space-y-4">
      <h3 className="text-lg font-bold">{title}</h3>
      <div className="flex justify-end gap-3">{children}</div>
    </div>
  );
}
```

---

## 28 — Anti patterns de UI (Erros Comuns)

### Objetivo
Identificar e alertar contra vícios estéticos e operacionais de interface.

### Explicação técnica
Banimos os seguintes erros em todo repositório da software house:
- **Bordas Grossas e Escuras**: Substitua bordas sólidas pretas por tons de cinza muito claros (`border-zinc-100/200`).
- **Hex Colors Hardcoded**: Proibido fixar valores de cores hexadecimais brutas direto no código.
- **Spinners Bloqueantes de Telas**: Substitua spinners por loaders skeletons fluídos locais.

---

## 29 — Governança do design system

### Objetivo
Definir a esteira de evolução do Design System e as responsabilidades das equipes envolvidas.

### Explicação técnica
O Design System deve possuir uma esteira clara de contribuição. Qualquer desenvolvedor pode propor correções, mas alterações estruturais exigem validação e aprovação conjunta do Principal Design System Architect.

---

## 30 — Evolução e versionamento

### Objetivo
Gerenciar mudanças do Design System de forma previsível utilizando controle SemVer.

### Explicação técnica
Modificações de códigos que alterem ou quebrem layouts antigos devem incrementar a versão MAJOR da biblioteca. Correções simples de lints incrementam PATCH.

---

## 31 — Checklist de qualidade

### Objetivo
Fornecer um roteiro rápido de homologação de UI antes de comitar códigos de interfaces.

### Checklists de validação
- [ ] A interface suporta modo claro e escuro de forma harmoniosa?
- [ ] Todos os dados numéricos utilizam a tipografia tabular-nums?
- [ ] O componente animado respeita a preferência de redução de movimentos do sistema?

---

## 32 — Template oficial

### Objetivo
Fornecer a estrutura crua em Markdown para especificações e validações de novos componentes do Design System.

### Exemplos práticos
```markdown
# DESIGN SYSTEM SPECIFICATION: [Componente]
- **Radix Primitive**: [Ex: Popover]
- **Tailwind Config**: Semântico estendido
- **Accessibily Level**: WCAG AA
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Roadmap de Evolução] --> B[Q3 2026: CI/CD design testing automatized]
    A --> C[Q4 2026: Skeletons components libraries integration]
```

### Tabelas comparativas
| Anti-pattern de UI | Substituição Correta | Vantagem Principal |
|---|---|---|
| Border-black-2px | Border-zinc-100-1px | Suavidade visual e elegância |
| Global loading Spinner | local Table Skeleton | Redução de CLS perceptível |
| Hex color hardcoded | CSS HSL custom theme | Suporte facilitado a dark mode |

### Casos reais
A refatoração de um formulário de ERP, removendo bordas grossas pretas e substituindo por bordas suaves Zinc-200, resultando em diminuição de 15% na rejeição de preenchimentos.

### Referências
- *Design Systems* por Alla Kholmatova.
