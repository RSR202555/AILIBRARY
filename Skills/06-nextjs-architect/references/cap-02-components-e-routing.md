# 📚 Capítulo 4, 5 & 6: Server vs Client Components, Rotas e Sistema de Layouts no Next.js

---

## 4 — Server Components vs Client Components

### Objetivo
Padronizar a divisão lógica de renderização, maximizando o uso de Server Components e isolando componentes clientes.

### Explicação técnica
React Server Components (RSC) renderizam no servidor e não possuem bundle JavaScript enviado ao cliente (zero hydration). Client Components (`"use client"`) são hidratados no navegador e habilitam interações (hooks, onClick, timers).
- **Regra de Ouro**: Todo componente é um Server Component por padrão. Crie Client Components apenas nas folhas da árvore visual (ex: um botão de login de clique ou um formulário reativo).

### Regras de implementação
- Mantenha a diretiva `"use client"` estritamente na primeira linha do arquivo do componente cliente.
- Passe dados brutos serializáveis (strings, números) de Server Components para Client Components.

### Boas práticas
- Encapsule componentes interativos de terceiros que exijam hooks locais em wrappers Client.
- Evite declarar `"use client"` em layouts principais globais.

### Anti padrões
- Importar lógicas ou arquivos contendo funções de conexão de banco (`pg`, `supabase-js` com chaves privadas) dentro de componentes que possuam a instrução `"use client"`.

### Exemplos práticos
```tsx
// Client Component atômico folha
"use client";
import React, { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Cliques: {count}</button>;
}
```

---

## 5 — Routing Strategy

### Objetivo
Padronizar o uso de rotas dinâmicas, interceptadores de caminhos e parametrizações de URLs no App Router.

---

## 6 — Layout System

### Objetivo
Padronizar layouts compartilhados aninhados que preservem o estado da barra lateral e cabeçalhos em navegações.

### Explicação técnica
Layouts no App Router wraps as sub-páginas de forma nativa. O arquivo `layout.tsx` é montado uma única vez, prevenindo re-renderizações desnecessárias de menus laterais em transições de abas.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Layout Root Wrapper layout.tsx] --> B[Sidebar Menu w-64]
    A --> C[Main Page Area page.tsx]
    C --> D[Sub-layout local layout.tsx]
    D --> E[Sub-página local page.tsx]
```

### Tabelas comparativas
| Elemento | Padrão Recomendado | Tipo de Arquivo |
|---|---|---|
| Root Layout | Envelopa HTML e body | `/app/layout.tsx` |
| Nested Layout | Envelopa módulo específico | `/app/dashboard/layout.tsx` |
| Page | Rota física renderizada | `/app/dashboard/page.tsx` |

### Checklists de validação
- [ ] O componente layout principal da pasta `/app` está limpo de hooks de estados de terceiros?
- [ ] O arquivo do menu mobile responsivo usa a instrução `"use client"` na primeira linha?
