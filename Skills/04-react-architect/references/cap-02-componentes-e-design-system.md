# 📚 Capítulo 4 & 5: Component Architecture e Design System Integration

---

## 4 — Component Architecture

### Objetivo
Padronizar as lógicas de componentizações, encapsulamentos e polimorfismos na camada cliente.

### Explicação técnica
Dividimos nossos componentes em três classificações físicas:
- **Atômicos (UI)**: Componentes indivisíveis (Inputs, Buttons, Badges) que não guardam estado de negócio e consomen design tokens.
- **Moleculares**: Agrupamento de átomos que realizam uma tarefa de visualização (ex: contêiner de formulário contendo inputs e labels).
- **Views/Features**: Páginas completas ou módulos que orquestram fluxos conectando múltiplos componentes moleculares e lógicas de hooks.

### Regras de implementação
- Componentes de UI atômicos devem estender as propriedades nativas correspondentes do HTML (ex: \`React.ButtonHTMLAttributes\`).
- Componentes não devem acessar diretamente o objeto global `window` ou localStorage do navegador sem checar sua existência (para evitar erros de Server-side rendering).

### Boas práticas
- Use `React.forwardRef` nos componentes de UI para permitir passagens de referências corretas.
- Favoreça Composition Pattern utilizando a prop `children` para flexibilidade.

### Anti padrões
- Passar classes CSS de estilizações ad-hoc de pixels brutos longas (`w-[143px]`) para os componentes de UI atômicos.

### Exemplos práticos
```tsx
// Componente de UI Atômico forwardsRef tipado
import * as React from "react";
import { cn } from "@/lib/utils";

export interface CardProps extends React.HTMLAttributes<HTMLDivElement> {}

export const Card = React.forwardRef<HTMLDivElement, CardProps>(
  ({ className, ...props }, ref) => {
    return (
      <div 
        ref={ref} 
        className={cn("rounded-xl border border-zinc-200 bg-white p-6 shadow-sm dark:border-zinc-800 dark:bg-zinc-950/50", className)} 
        {...props} 
      />
    );
  }
);
Card.displayName = "Card";
```

---

## 5 — Design System Integration

### Objetivo
Padronizar a injeção e o consumo do Design System corporativo em toda a árvore de componentes da aplicação.

### Explicação técnica
Toda a aparência física deriva das configurações estendidas do Tailwind config. Garantimos consistência visual proibindo cores hexadecimais brutas nas telas e adotando estritamente classes utilitárias do tema.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Design System Config tailwind] --> B[CSS index.css variables HSL]
    B --> C[Componentes Atômicos UI forwardRef]
    C --> D[Páginas e Módulos lógicos do App Router]
```

### Tabelas comparativas
| Componente | Tipo de Integração | Responsabilidade Visual |
|---|---|---|
| Button | variants CVA | Interações e cores de acentos |
| Input | register RHF / errors | Validações e aria-invalid |
| Modal | Radix Dialog | Focus Trap e Acessibilidade |

### Checklists de validação
- [ ] O componente de UI atômico declara `React.forwardRef` de forma padrão?
- [ ] A folha de estilo consome as variáveis HSL semânticas configuradas?
