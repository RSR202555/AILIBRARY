# 📚 Capítulo 10, 11 & 12: Caching, Middlewares e API Routes no Next.js

---

## 10 — Caching Strategy

### Objetivo
Padronizar caches no servidor, minimizando consultas de bancos locais e aumentando a velocidade de respostas de APIs.

### Explicação técnica
O Next.js possui 4 níveis de caches integrados no servidor:
1. **Request Memoization**: Evita disparar chamadas de dados idênticas repetidas na mesma renderização (automático em `fetch`).
2. **Data Cache**: Caches de disco que persistem entre requisições de usuários.
3. **Full Route Cache**: Páginas estáticas compiladas pré-renderizadas gravadas em HTML.
4. **Router Cache (Client)**: Caches na memória do navegador do cliente para transições instantâneas de rotas.

### Regras de implementação
- Mantenha buscas de dados dinâmicos não cacheadas declarando `{ cache: "no-store" }` no fetch ou a diretiva `export const revalidate = 0`.
- Use a revalidação manual baseada em tags (`revalidateTag`) para expirar caches assim que mutações no banco ocorrerem.

### Boas práticas
- Use `revalidatePath` nos Server Actions de gravação de dados para invalidar layouts e forçar a atualização em tela dos novos registros.

### Anti padrões
- Deixar dados confidenciais financeiros cacheados no servidor público acessíveis a múltiplos inquilinos (multi-tenancy error).

### Exemplos práticos
```typescript
// Busca de dados com cache revalidado em background
export async function getBlogPosts() {
  const res = await fetch("https://api.example.com/posts", {
    next: { revalidate: 3600, tags: ["posts"] }, // Revalida a cada 1 hora
  });
  return res.json();
}
```

---

## 11 — Middleware e Edge Runtime

### Objetivo
Padronizar a interceptação global de requisições, guardas de sessões seguras e redirecionamentos no Edge.

### Explicação técnica
Middlewares rodam antes de qualquer página ou rota de API ser renderizada, sendo executados de forma extremamente rápida em ambientes distribuídos globalmente (Edge Runtime).

---

## 12 — API Routes Architecture

### Objetivo
Padronizar a criação de rotas HTTP e endpoints do servidor sob a pasta raiz `/app/api`.

### Diagramas Mermaid
```mermaid
sequenceDiagram
    participant Client as Cliente Navegador
    participant Middleware as Middleware (Edge)
    participant API as Route Handler /app/api/
    participant DB as Supabase / Database
    Client->>Middleware: Solicita Rota Privada
    Note over Middleware: Verifica Cookies HTTP-only JWT
    Middleware-->>Client: Redireciona para /login se inválido
    Middleware->>API: Permite tráfego e propaga headers
    API->>DB: Executa escrita ou leitura segura
    DB-->>API: Retorna dados
    API-->>Client: Retorna JSON final serializado
```

### Checklists de validação
- [ ] O arquivo `middleware.ts` reside na pasta raiz `/src` ou `/` do projeto?
- [ ] Os Route Handlers utilizam as estruturas tipadas nativas `NextRequest` e `NextResponse`?
