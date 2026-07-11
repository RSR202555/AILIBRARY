# 📚 Capítulo 8, 9 & 10: Hooks, Services Layer e API Integration Patterns

---

## 8 — Hooks Architecture

### Objetivo
Padronizar a modelagem de hooks customizados reativos que manipulem estados e side effects.

### Explicação técnica
Custom Hooks encapsulam regras de controle reativo. Componentes do visual apenas consomem os retornos expostos pelo Hook, sem conhecer os detalhes internos do gerenciamento de caches ou timers.

### Regras de implementação
- Prefira hooks que retornem objetos estruturados em vez de arrays para facilitar futuras extensões de retornos.
- Nomeie hooks estritamente com o prefixo `use` (ex: `useCheckoutFlow`).

### Boas práticas
- Separe hooks de negócios por features locais.
- Centralize hooks reutilizáveis utilitários (ex: `useDebounce`, `useLocalStorage`) na pasta global `/hooks`.

### Anti padrões
- Retornar funções de escrita sem envolvê-las em `useCallback`, provocando re-renderizações cíclicas de componentes filhos.

### Exemplos práticos
```tsx
// Hook customizado encapsulando dados do perfil
import { useQuery } from "@tanstack/react-query";
import { getProfile } from "@/services/profile";

export function useUserProfile(userId: string) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["profile", userId],
    queryFn: () => getProfile(userId),
    enabled: !!userId,
  });

  return { profile: data, isLoading, error };
}
```

---

## 9 — Services Layer

### Objetivo
Padronizar a criação de funções puras TypeScript que interajam com fontes externas de dados.

### Explicação técnica
A Services Layer isola a tecnologia de transporte (Axios, Fetch, SDK Supabase) do framework React. Funções de serviços não utilizam Hooks, estados ou contextos, recebendo parâmetros estritamente como argumentos e retornando promessas tipadas.

---

## 10 — API Integration Pattern

### Objetivo
Padronizar as configurações de instâncias clientes, interceptadores de requisições, injeções de tokens JWT e tratamento global de timeouts.

### Diagramas Mermaid
```mermaid
sequenceDiagram
    participant Component as Componente React UI
    participant Hook as Custom Hook Query
    participant Service as Service Function
    participant Client as Axios Instance
    Component->>Hook: useMyData()
    Hook->>Service: fetchMyData()
    Service->>Client: client.get("/my-endpoint")
    Note over Client: Interceptador insere JWT Token no Header
    Client-->>Service: Retorna JSON serializado
    Service-->>Hook: Retorna Promise tipada TypeScript
    Hook-->>Component: Retorna estado de sucesso reativo
```

### Tabelas comparativas
| Elemento | Tipo de Código | dependência do React |
|---|---|---|
| Hook | Reativo | Sim, consome ciclos e hooks do framework |
| Service | Pura lógica JS | Não, pode rodar no Node.js ou testes puros |
| Client | Instância física | Não, isolado na pasta `/lib` |

### Checklists de validação
- [ ] As funções de serviços são puras e não contêm hooks ou variáveis de estados React?
- [ ] As instâncias de chamadas externas de APIs utilizam interceptadores padrão de injeção de tokens JWT?
