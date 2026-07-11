# 📚 Capítulo 6 & 7: State Management e Data Fetching Strategies

---

## 6 — State Management Strategy

### Objetivo
Padronizar o controle e a sincronia de estados locais, globais, persistidos e de servidores na aplicação.

### Explicação técnica
Evitamos o uso indiscriminado de contextos globais React (`useContext`) para salvar dados locais dinâmicos. Classificamos os estados em 4 níveis de responsabilidade:
1. **Estado Local (Component Level)**: Dados de inputs ou abas abertas controlados via `useState` local.
2. **Estado Global do Cliente**: Dados compartilhados (ex: tema ativo, estado da sidebar) controlados via Zustand para leveza.
3. **Estado do Servidor (Cache)**: Sincronização e expirações de buscas no banco controladas pelo TanStack Query.
4. **Estado da URL (Query Params)**: Filtros e buscas de listagens sincronizados de forma padrão na URL.

### Regras de implementação
- Mantenha filtros de pesquisas e datas estritamente salvos na URL.
- Não duplique estados lógicos que podem ser calculados dinamicamente em runtime (ex: contagem de itens de um array).

### Boas práticas
- Utilize zustand para estados globais simples e evite Redux devido ao boilerplate pesado de arquivos.
- Memoize lógicas complexas de arrays utilizando `useMemo`.

### Anti padrões
- Sincronizar dados de bancos locais de forma manual duplicando-os em `useState` locais e efeitos `useEffect`.

### Exemplos práticos
```tsx
// Sincronização de estado global limpo com Zustand
import { create } from "zustand";

interface SidebarStore {
  isOpen: boolean;
  toggle: () => void;
}

export const useSidebarStore = create<SidebarStore>((set) => ({
  isOpen: false,
  toggle: () => set((state) => ({ isOpen: !state.isOpen })),
}));
```

---

## 7 — Data Fetching Strategy

### Objetivo
Padronizar buscas, atualizações, paginações e caches de dados relacionais por meio do TanStack Query.

### Explicação técnica
Buscas manuais com fetch/axios dentro de \`useEffect\` são perigosas (geram condições de corrida e consomem conexões duplicadas). Usamos TanStack Query para gerenciar caches, tentativas automáticas de reconexões (retries) e estados de carregamentos.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Componente solicita Dados] --> B{Possui Cache Válido no TanStack Query?}
    B -- Sim --> C[Retornar Dados Instantaneamente de Memória]
    B -- Não --> D[Disparar Requisição API via Axios / Fetch]
    D --> E[Salvar Dados no Cache e Renderizar Tela]
```

### Tabelas comparativas
| Estratégia | Cenário Recomendado | Vantagem Principal |
|---|---|---|
| TanStack Query | Dados dinâmicos relacionais mutáveis | Caching automático, re-fetching e debounce |
| URL Query Params | Filtros de tabelas, buscas e datas | Compartilhável e indexável |
| Zustand Store | Estados globais puros do cliente | Boilerplate reduzido e reatividade rápida |

### Checklists de validação
- [ ] O componente consome caches do TanStack Query em vez de useEffects para buscas?
- [ ] Os filtros lógicos da tabela atualizam e leem dados da URL?
