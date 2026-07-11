# 📚 Capítulo 11 & 12: Inputs, Formulários, Cards e Contêineres

---

## 11 — Inputs e formulários

### Objetivo
Padronizar o desenvolvimento de campos de entrada de formulários de alta performance e com feedbacks de erros acessíveis.

### Explicação técnica
Inputs e formulários devem ser desenhados visando à digitação rápida e livre de atrasos de renderização de telas (lags). Adotamos o uso do React Hook Form eschemas de validação Zod. Inputs devem declarar atributos ARIA semânticos de acessibilidade e focos claros.

### Regras de implementação
- Inputs com erros de validações lógicas devem possuir o atributo `aria-invalid="true"`.
- Use \`React.forwardRef\` para permitir a passagem de referências Radix e hooks de registros do formulário.

### Boas práticas
- Posicione as mensagens de erros abaixo do campo afetado na cor semântica vermelha (`text-rose-600`).
- Configure contornos de anéis de foco nítidos Zinc-950 no clique.

### Anti padrões
- Mapear múltiplos inputs com auto-focos concorrentes na mesma tela.

### Exemplos práticos
```tsx
// Input acessível customizado com forwardRef
import * as React from "react";
import { cn } from "@/lib/utils";

export interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: string;
}

export const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ className, type, error, ...props }, ref) => {
    return (
      <div className="space-y-1 w-full">
        <input
          type={type}
          className={cn(
            "flex h-10 w-full rounded-lg border border-zinc-200 bg-white px-3 py-2 text-sm ring-offset-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-zinc-950 focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 dark:border-zinc-800 dark:bg-zinc-950 dark:ring-offset-zinc-950 dark:focus-visible:ring-zinc-300",
            error && "border-rose-500 focus-visible:ring-rose-500",
            className
          )}
          ref={ref}
          aria-invalid={error ? "true" : "false"}
          {...props}
        />
        {error && <span className="text-xs text-rose-500 mt-1 block">{error}</span>}
      </div>
    );
  }
);
Input.displayName = "Input";
```

---

## 12 — Cards e containers

### Objetivo
Padronizar a exibição de blocos lógicos estruturados e relatórios gerenciais por meio de contêineres e cards com relevos sofisticados.

### Explicação técnica
Cards delimitam e agrupam conteúdos correlacionados (Leis de Gestalt de proximidade). Evitamos contornos berrantes de cores saturadas, adotando bordas finas com baixa opacidade e sombras de múltiplas camadas suaves configuradas via CSS.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Card Container] --> B[Padding Interno p-6]
    A --> C[Borda Fina border-zinc-200/800]
    A --> D[Arredondamento rounded-xl 12px]
    A --> E[Sombras shadow-sm / shadow-premium]
```

### Checklists de validação
- [ ] O contêiner de inputs do formulário adota o atributo \`aria-invalid\` ao falhar na validação?
- [ ] As bordas do Card adotam a cor cinza Zinc sutil e cantos arredondados de 12px?
