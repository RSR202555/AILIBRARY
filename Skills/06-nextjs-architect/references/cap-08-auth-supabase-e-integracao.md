# 📚 Capítulo 20, 21, 22 & 23: Autenticação, Supabase, React Architect e Integrações de Design System

---

## 20 — Authentication Integration

### Objetivo
Padronizar logins baseados em cookies de segurança HTTP-only, integrados de forma transparente com middlewares e guardas de rotas do Next.js.

### Explicação técnica
Utilizamos cookies seguros gerenciados e assinados pelo servidor. A checagem da sessão e do token JWT é processada no middleware (Edge) de forma síncrona. Se o usuário estiver deslogado, redirecionamos para `/login` antes do carregamento inicial da página (zero flashes de layouts).

---

## 21 — Integration com Supabase

### Objetivo
Padronizar a conexão cliente/servidor com o Supabase utilizando autenticação ssr.

### Explicação técnica
Instanciamos o Supabase utilizando o pacote `@supabase/ssr` que gerencia a sessão tanto no cliente quanto em Server Components e Middlewares lendo e salvando cookies.

### Regras de implementação
- Mantenha habilitada a segurança Row Level Security (RLS) no Supabase.
- Gere tipos TypeScript database CLI de tabelas locais de forma automática.

### Boas práticas
- Importe o arquivo de criação do cliente do Supabase a partir de `/lib`.

### Anti padrões
- Instanciar conexões diretas de banco Supabase com chaves públicas ignorando middlewares de segurança.

### Exemplos práticos
```typescript
// Instanciação correta do Supabase SSR cliente
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";
import { Database } from "@/types/database.types";

export function createClient() {
  const cookieStore = cookies();

  return createServerClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // Silenciado no Edge
          }
        },
      },
    }
  );
}
```

---

## 22 — Integration com React Architect

### Objetivo
Definir a compatibilidade lógica, mappers e composições de componentes criados na Skill React Architect.

---

## 23 — Integration com Design System

### Objetivo
Definir as convenções de temas, cores claras/escuras HSL e layouts aninhados que suportem as classes Tailwind de forma semântica.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Mapear Rota Privada] --> B[Middleware de Edge verifica Session Cookies]
    B --> C{Sessão Válida?}
    C -- Sim --> D[Carregar createServerClient Supabase SSR -> Renderizar page.tsx]
    C -- Não --> E[Redirecionar para /login na borda Edge]
```

### Checklists de validação
- [ ] O cliente Supabase utiliza o pacote SSR que sincroniza cookies de forma síncrona?
- [ ] Os layouts de páginas consomem tokens HSL semânticos das variáveis Tailwind globais?
