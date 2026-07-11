# 📚 Capítulo 5, 6, 7 & 8: Design Systems, Tokens, Grids e Layouts

---

## 5 — Design Systems

### Objetivo
Padronizar a criação e evolução de componentes atômicos consistentes e reutilizáveis na biblioteca de design.

### Explicação
Design Systems representam a maturidade da engenharia de interface. Não criamos layouts isolados. Todos os botões, modais, inputs e tags consumidos em telas devem pertencer a uma biblioteca compartilhada atômica. Um Design System consistente acelera o desenvolvimento, reduz a fragmentação visual e facilita correções globais. Componentes devem possuir variantes e estados previsíveis de foco, hover e desabilitação.

### Boas práticas
- Separe componentes estruturais (como contêineres e grids) de componentes de dados atômicos.
- Escreva documentações claras de uso para cada componente do sistema.
- Force a tipagem rígida TypeScript de propriedades em 100% dos componentes.

### Exemplos
```tsx
// Componente de Badge Premium reutilizável com Variants
import { cva } from "class-variance-authority";

export const badgeVariants = cva(
  "inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-semibold transition-colors",
  {
    variants: {
      theme: {
        success: "bg-emerald-50 text-emerald-700 dark:bg-emerald-950/30 dark:text-emerald-400",
        warning: "bg-amber-50 text-amber-700 dark:bg-amber-950/30 dark:text-amber-400",
      },
    },
    defaultVariants: {
      theme: "success",
    },
  }
);
```

### Contraexemplos
```tsx
// INCORRETO: Declarar estilos soltos sem usar variantes padronizadas
export function RawBadge({ label }: { label: string }) {
  return <span className="bg-[#E0F2FE] text-[#0369A1] px-2 py-1 rounded">{label}</span>;
}
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Design System] --> B[Componentes Atômicos Buttons / Inputs]
    A --> C[Componentes Moleculares Cards / Modals]
    A --> D[Layouts e Templates Grids / Views]
```

---

## 6 — Tokens

### Objetivo
Gerenciar e modularizar variáveis estéticas fundamentais (cores, cantos, tipografias) por meio de design tokens HSL.

### Explicação
Design Tokens são as menores unidades de estilo de uma marca. Evitamos strings de cores hexadecimais brutas. Mapeamos variáveis semânticas CSS em HSL no arquivo global de temas do Tailwind, facilitando o suporte a temas de forma integrada.

### Boas práticas
- Use nomes semânticos para as cores em vez de nomes físicos (ex: use `var(--primary)` e evite `var(--blue-500)`).
- Limite a paleta de cores primárias para preservar a identidade visual.

### Exemplos
```css
/* Configuração de design tokens semânticos no CSS global */
:root {
  --background: 0 0% 100%;
  --foreground: 240 10% 3.9%;
  --primary: 240 5.9% 10%;
  --border: 240 5.9% 90%;
}
```

---

## 7 — Grid

### Objetivo
Organizar e alinhar layouts e alinhamentos geométricos por meio de grades baseadas em múltiplos de 8px.

### Explicação
Toda interface premium adota uma grade matemática rigorosa de 8px (ou múltiplos de 4px). A harmonia visual depende da previsibilidade geométrica dos espaçamentos. Todos os componentes devem alinhar-se perfeitamente seguindo essa escala.

### Exemplos
```html
<!-- Grid de 3 colunas responsivo estruturado com a escala de 8px -->
<div class="grid grid-cols-1 gap-6 md:grid-cols-3 p-8">
  <div class="h-32 bg-zinc-100 rounded-xl dark:bg-zinc-800"></div>
  <div class="h-32 bg-zinc-100 rounded-xl dark:bg-zinc-800"></div>
  <div class="h-32 bg-zinc-100 rounded-xl dark:bg-zinc-800"></div>
</div>
```

---

## 8 — Layout

### Objetivo
Estruturar visões de telas que organizem o conteúdo em seções responsivas consistentes e equilibradas.

### Explicação
O layout organiza a jornada em tela. Adotamos estruturas de barra lateral de navegação ou barra de menus no topo, preservando a consistência dos painéis e mantendo áreas de conteúdos centrais contidas dentro de limites de leitura confortáveis (máximo de 1440px de largura física).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Layout Root] --> B[Sidebar Navigation]
    A --> C[Main Content Area]
    C --> D[Header Status / User]
    C --> E[Body / Grid Cards]
```

### Tabelas
| Token de Layout | Valor Padrão | Cenário de Uso |
|---|---|---|
| Max-Width | 1440px (`max-w-7xl`) | Limite de leitura de dashboards |
| Sidebar Width | 256px (`w-64`) | Navegação lateral persistente |
| Spacing Main | 32px (`p-8`) | Respiro principal de contêineres |

### Checklists
- [ ] O grid de espaçamentos adota estritamente múltiplos de 8px?
- [ ] A interface possui limite físico de largura máxima para telas ultra-wide?

### Casos reais
A refatoração de um painel administrativo que usava espaçamentos soltos (margin de 13px, padding de 21px), alterando todos os valores para múltiplos de 8px com redução de 40% na percepção de desalinhamento de tela.

### Referências
- *Material Design Layout Principles* (Documentação Google).
