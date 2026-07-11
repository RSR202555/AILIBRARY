# 📚 Capítulo 4, 5 & 6: Tipagem em React, Componentes e Hooks

---

## 4 — Tipagem em React

### Objetivo
Padronizar a tipagem de elementos, ciclos de renderizações, eventos e contextos nativos do React.

### Explicação técnica
Ao integrar o TypeScript com React, garantimos que toda transferência de props, gatilhos de eventos e dados de estados locais sigam regras rígidas do compilador. Evitamos acoplamentos inadequados usando tipos semânticos do pacote `@types/react` (ex: `React.MouseEvent` no clique, `React.ChangeEvent` na digitação de inputs).

### Regras de implementação
- Mapeie tipos de propriedades usando a palavra-chave `interface` para que sejam extensíveis.
- Evite declarar o tipo genérico `React.FC` ou `React.FunctionComponent` nos componentes; declare os tipos das propriedades diretamente na assinatura da função.

### Boas práticas
- Declare tipos de eventos nativos do React de forma explícita nas callbacks.
- Use `React.ComponentPropsWithoutRef` para herdar propriedades nativas de tags HTML.

### Anti padrões
- Declarar o tipo `any` em assinaturas de funções de eventos ou callbacks de componentes.

### Exemplos práticos
```tsx
// Tipagem explícita de propriedades e de cliques de eventos
import React from "react";

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant: "primary" | "secondary";
}

export function Button({ variant, onClick, children, ...props }: ButtonProps) {
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    if (onClick) onClick(e);
  };

  return (
    <button onClick={handleClick} {...props}>
      {children}
    </button>
  );
}
```

---

## 5 — Tipagem em componentes

### Objetivo
Padronizar a tipagem de componentes complexos, genéricos e polimórficos na árvore da aplicação.

---

## 6 — Tipagem em hooks

### Objetivo
Padronizar a tipagem de retornos e parâmetros de Custom Hooks reativos do React.

### Explicação técnica
Custom Hooks gerenciam a reatividade local. Tipamos estritamente seus retornos para que componentes consumidores saibam exatamente os tipos de dados e funções expostos.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Componente consome useMyHook] --> B{Possui tipo de retorno explícito?}
    B -- Não --> C[Compilador infere como tupla ou tipos mistos fracos]
    B -- Sim --> D[Autocompletar seguro e validação de propriedades TypeScript]
```

### Checklists de validação
- [ ] O componente declara suas propriedades tipadas de forma estrita e sem heranças genéricas FC?
- [ ] O Custom Hook retorna um objeto contendo propriedades tipadas estruturadas?
