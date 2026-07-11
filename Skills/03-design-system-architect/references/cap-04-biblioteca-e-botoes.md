# 📚 Capítulo 9 & 10: Biblioteca de Componentes Base e Sistema de Botões

---

## 9 — Component library base

### Objetivo
Mapear e governar o desenvolvimento de componentes atômicos consistentes e interoperáveis.

### Explicação técnica
Nossa biblioteca de componentes base assenta-se sobre primitivos desacoplados do Radix UI estilizados com classes utility-first do Tailwind CSS. Componentes devem ser agnósticos a lógicas de transporte HTTP de dados e receberem dados parametrizados estritamente via propriedades tipadas interfaces (TypeScript).

---

## 10 — Botões (Button System)

### Objetivo
Padronizar o desenvolvimento estético e de interações físicas de botões por meio de variantes CVA.

### Explicação técnica
Botões são os principais elementos de ações lógicas da interface. Para evitar acúmulos desorganizados de classes nos arquivos de páginas, usamos variantes estruturadas no arquivo do componente de botão local com auxílio do CVA (Class Variance Authority).

### Regras de implementação
- Mapeie variantes para: `premium` (botão principal de preenchimento escuro), `outline` (borda cinza Zinc) e `ghost` (sem preenchimentos ou bordas).
- Use `React.forwardRef` para permitir a passagem de referências Radix de foco.

### Boas práticas
- Configure anéis de contornos de focos de teclados acessíveis (`focus-visible:ring-2`).
- Bloqueie cliques duplicados no botão de envio desabilitando-o durante carregamentos (`disabled={isSubmitting}`).

### Anti padrões
- Mapear múltiplos botões primários com cores chamativas concorrentes na mesma área de visualização de tela.

### Exemplos práticos
```tsx
// Componente Button com variantes CVA e forwardRef
import * as React from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

export const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-lg text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-zinc-950 focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 dark:focus-visible:ring-zinc-300",
  {
    variants: {
      variant: {
        premium: "bg-zinc-950 text-white hover:bg-zinc-800 dark:bg-white dark:text-zinc-950 dark:hover:bg-zinc-200",
        outline: "border border-zinc-200 bg-white text-zinc-900 hover:bg-zinc-50 dark:border-zinc-800 dark:bg-zinc-950 dark:text-zinc-50",
      },
    },
    defaultVariants: {
      variant: "premium",
    },
  }
);

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement>, VariantProps<typeof buttonVariants> {}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, ...props }, ref) => {
    return <button className={cn(buttonVariants({ variant, className }))} ref={ref} {...props} />;
  }
);
Button.displayName = "Button";
```

### Contraexemplos
```tsx
// INCORRETO: Classes de estilização Tailwind duplicadas inline sem controle de variantes
export function UglyButton({ onClick, label }: { onClick: () => void; label: string }) {
  return (
    <button onClick={onClick} className="bg-black hover:bg-zinc-800 text-white font-bold py-2 px-4 rounded focus:outline-none">
      {label}
    </button>
  );
}
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Componente Button] --> B[Variante Premium - Ação Primária]
    A --> C[Variante Outline - Ações Secundárias]
    A --> D[Variante Ghost - Ações Opcionais / Discretas]
```

### Checklists de validação
- [ ] O componente Button possui os atributos de foco de teclado focus-visible ativos?
- [ ] O componente suporta a propriedade \`disabled\` inativando interações de hover?
