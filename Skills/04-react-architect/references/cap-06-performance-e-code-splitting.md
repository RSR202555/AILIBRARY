# 📚 Capítulo 13 & 14: Performance Optimization, Lazy Loading e Code Splitting

---

## 13 — Performance Optimization

### Objetivo
Padronizar práticas de desenvolvimento que garantam renderizações limpas, rápidas e sem desperdícios de ciclos de processamento de CPU.

### Explicação técnica
Renderizações excessivas e desnecessárias no React degradam a experiência de uso. Otimizamos a performance controlando:
1. **Evitar Re-renderizações Cíclicas**: Evite passar funções ou objetos literais diretamente nas props de componentes filhos sem envolvê-los em `useCallback` ou `useMemo`.
2. **Debounce em Entradas de Texto**: Use debounce em campos de buscas dinâmicas em tempo real para evitar requisições duplicadas de APIs e banco a cada caractere digitado.
3. **Windowing / Virtualização**: Utilize virtualização de tabelas e listas longas para renderizar apenas os elementos visíveis na viewport (ex: com TanStack Virtual).

### Regras de implementação
- Memoize lógicas complexas de arrays utilizando `useMemo`.
- Adote carregamento preguiçoso de imagens (`loading="lazy"`) e defina dimensões físicas de largura e altura explícitas para evitar CLS.

### Boas práticas
- Use `React.memo` em componentes moleculares de listas longas.
- Monitore re-renderizações indesejadas utilizando ferramentas de profiling do React DevTools.

### Anti padrões
- Armazenar estados locais pesados reativos no contexto global superior de toda a aplicação.

### Exemplos práticos
```tsx
// Memoização correta de dados calculados e callbacks
import React, { useMemo, useCallback } from "react";

interface Item { id: string; price: number }

export function PriceCalculator({ items }: { items: Item[] }) {
  const totalPrice = useMemo(() => {
    return items.reduce((acc, curr) => acc + curr.price, 0);
  }, [items]);

  const handleLog = useCallback(() => {
    console.log("Calculated Price:", totalPrice);
  }, [totalPrice]);

  return <button onClick={handleLog}>Preço Total: R$ {totalPrice}</button>;
}
```

---

## 14 — Lazy Loading & Code Splitting

### Objetivo
Reduzir o tamanho inicial do bundle JavaScript enviado ao navegador por meio do carregamento preguiçoso de componentes.

### Explicação técnica
Em vez de enviar todo o código do sistema no primeiro carregamento de página, dividimos o bundle em pedaços (code splitting). Carregamos componentes secundários pesados (ex: modais complexos, gráficos de faturamentos, dashboards analíticos) apenas no momento de exibição.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Usuário abre Página Principal] --> B[Carregar apenas Bundle Inicial leve]
    B --> C[Usuário clica em 'Exibir Gráficos']
    C --> D[Carregar preguiçosamente React.lazy Gráficos component]
    D --> E[Renderizar componente com suspense fallback]
```

### Checklists de validação
- [ ] Os gráficos de estatísticas e painéis analíticos utilizam a instrução `React.lazy`?
- [ ] O componente de listagem longa adota paginações ou virtualização de linhas?
