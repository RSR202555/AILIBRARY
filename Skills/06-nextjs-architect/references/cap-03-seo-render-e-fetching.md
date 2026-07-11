# 📚 Capítulo 7, 8 & 9: Metadados, Estratégias de Renderização e Data Fetching no Next.js

---

## 7 — Metadata & SEO Strategy

### Objetivo
Padronizar a injeção estática e dinâmica de tags de cabeçalhos HTML para indexação perfeita em buscadores.

### Explicação técnica
O Next.js provê a Metadata API nativa para declarar e gerenciar metadados (`title`, `description`, `openGraph`) no lado do servidor. Isso garante que indexadores de redes sociais acessem os dados reais da página de forma instantânea, sem a necessidade de processar scripts JavaScript cliente.

### Regras de implementação
- Declare o objeto `metadata` de forma estática em páginas estáticas.
- Use a função assíncrona `generateMetadata` para injetar dados de produtos ou posts dinâmicos buscados no banco de dados.

### Boas práticas
- Mantenha descrições curtas e relevantes de no máximo 160 caracteres.
- Configure banners de Open Graph de proporções 1200x630px.

### Anti padrões
- Utilizar a tag depreciada `<head>` manual dentro do corpo da página no App Router.

### Exemplos práticos
```tsx
// Metadados dinâmicos baseados em parâmetros de rotas
import { Metadata } from "next";
import { fetchProduct } from "@/services/products";

interface Props { params: { id: string } }

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const product = await fetchProduct(params.id);
  
  return {
    title: `${product.title} | Software House`,
    description: product.summary,
  };
}
```

---

## 8 — SSR, SSG e ISR

### Objetivo
Padronizar as escolhas de renderizações sob demanda (SSR), estáticas compiladas (SSG) ou híbridas revalidadas (ISR).

---

## 9 — Data Fetching Patterns

### Objetivo
Padronizar as buscas físicas de dados relacionais diretamente em Server Components, otimizando transações.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Server Component inicia busca] --> B[Invoca fetch nativo estendido do Next.js]
    B --> C{Possui cache válido no servidor?}
    C -- Sim --> D[Retorna resposta de memória cache do Next.js]
    C -- Não --> E[Disparar requisição de rede e salvar em cache no disco]
```

### Tabelas comparativas
| Estratégia de Render | Frequência de Atualização | Cenário de Uso Recomendado |
|---|---|---|
| SSG (Static) | Tempo de compilação (build) | Landing Pages públicas e Blogs |
| SSR (Dynamic) | A cada requisição de usuário | Painéis de faturamentos de dashboards |
| ISR (Revalidated) | Intervalo periódico configurado | Páginas de listagens de produtos |

### Checklists de validação
- [ ] A página estática declara o objeto de metadados de forma declarativa e síncrona?
- [ ] A busca de dados dinâmicos faz uso da função nativa `fetch` com configurações de revalidações lógicas?
