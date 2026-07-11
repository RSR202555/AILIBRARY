# 📚 Capítulo 17, 18 & 19: Autenticação, Rotas e Sistema de Layouts em React

---

## 17 — Authentication Flow Integration

### Objetivo
Padronizar fluxos de logins, guardas de rotas privadas e renovações automáticas de tokens JWT na aplicação.

### Explicação técnica
Fluxos de autenticação gerenciam a segurança do cliente. Adotamos o uso de tokens JWT armazenados localmente e renovados por meio de interceptadores Axios em background. Rotas privadas devem ser protegidas por guardas de rotas lógicas que chequem a sessão antes de montar a árvore de renderização.

### Regras de implementação
- Redirecione usuários não autenticados de volta à tela de `/login` preservando o redirecionamento original (`redirectUrl`) nos parâmetros da URL.
- Habilite Row Level Security (RLS) no Supabase de forma padrão para todas as tabelas de banco criadas.

### Boas práticas
- Centralize o estado da sessão de autenticação em um hook global dedicado `useAuth`.
- Utilize autenticações OAuth rápidas de 1 clique (Google/GitHub).

### Anti padrões
- Deixar a sessão ativa de forma infinita sem checagem de expirações de JWT.

### Exemplos práticos
```tsx
// Exemplo de guarda de rota simples em React Router
import { Navigate, Outlet } from "react-router-dom";

export function PrivateRoute({ isAuthenticated }: { isAuthenticated: boolean }) {
  return isAuthenticated ? <Outlet /> : <Navigate to="/login" replace />;
}
```

---

## 18 — Routing Strategy

### Objetivo
Padronizar a configuração e divisão lógica de caminhos da aplicação (App Router Next.js ou React Router).

### Explicação técnica
Adotamos rotas declarativas baseadas em estruturas de pastas do Next.js (App Router) ou React Router declarativo.

---

## 19 — Layout System

### Objetivo
Padronizar molduras de layouts que agrupem componentes comuns (Sidebar, Header) de forma modular.

### Explicação técnica
O layout system envelopa a aplicação de forma aninhada. Utilizamos layouts compartilhados baseados na prop `children` ou `<Outlet />` para manter cabeçalhos e barras laterais persistentes durante as transições de rotas, reduzindo desperdícios de recriações de DOM.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Layout Root Wrapper] --> B[Sidebar Nav w-64]
    A --> C[Main Outlet Content Area]
    C --> D[Header Page status]
    C --> E[Dynamic Route Component Page]
```

### Tabelas comparativas
| Elemento | Padrão Recomendado | Comportamento Requirido |
|---|---|---|
| Private Route | Guarda de rotas lógica | Redirecionamento com callback de URL |
| App Layout | Wrapper de layouts com Outlet | Persistência de estado de abas e sidebar |
| Auth Token | Session HTTP headers JWT | Renovação silenciosa background |

### Checklists de validação
- [ ] A rota privada redireciona corretamente usuários anônimos para o login?
- [ ] O token JWT é renovado em background antes de expirar?
