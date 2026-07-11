# 📚 Capítulo 18 & 19: Code Splitting e Security Patterns no Next.js

---

## 18 — Code Splitting

### Objetivo
Minimizar o tamanho de bundles JavaScript carregados inicialmente pelo navegador cliente.

### Explicação técnica
O App Router realiza divisões físicas automáticas de bundles com base em rotas. Para componentes secundários pesados (como editores de textos ricos, widgets gráficos complexos ou modais de configurações), utilizamos imports dinâmicos (`next/dynamic`), instruindo a carregar as dependências JavaScript correspondentes apenas quando o componente for renderizado em tela de forma síncrona.

### Regras de implementação
- Use a importação dinâmica `next/dynamic` para envelopar componentes Clients pesados de terceiros.
- Forneça loaders skeletons leves como fallback durante carregamentos assíncronos.

### Boas práticas
- Analise periodicamente a composição de bundles usando a extensão `@next/bundle-analyzer`.

### Anti padrões
- Importar bibliotecas gigantescas (como lodash inteiro) em componentes de Server Components globais sem filtros adequados.

### Exemplos práticos
```tsx
// Carregamento dinâmico preguiçoso de editor rico
import dynamic from "next/dynamic";

const RichEditor = dynamic(() => import("@/components/RichEditor"), {
  loading: () => <p className="h-40 bg-zinc-100 animate-pulse rounded-xl" />,
  ssr: false, // Desativa SSR se o componente depender de APIs de window
});

export function EditorPanel() {
  return (
    <div className="space-y-4">
      <h3>Crie sua proposta</h3>
      <RichEditor />
    </div>
  );
}
```

---

## 19 — Security Patterns

### Objetivo
Padronizar a segurança cliente e servidor da aplicação, prevenindo vulnerabilidades de injeções de scripts e vazamento de dados confidenciais.

### Explicação técnica
Next.js atua como servidor. Blindamos o produto aplicando políticas rígidas de segurança:
1. **Pacote de Segurança server-only**: Importamos a biblioteca `server-only` em arquivos de conexões e serviços privados para proibir que o compilador monte esses códigos em bundles clientes de navegadores.
2. **Content Security Policy (CSP)**: Configure cabeçalhos CSP rígidos nas respostas HTTP para proibir carregamento de scripts externos maliciosos não autorizados.
3. **Variáveis de Ambiente**: Mapeie senhas e chaves privadas do banco Supabase sem o prefixo `NEXT_PUBLIC_` (o que impede que o Next.js as envie de forma insegura no bundle JavaScript cliente).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Service Privado de Conexão de Banco] --> B[import server-only no topo]
    B --> C[Compilador verifica importações]
    C --> D{Tentativa de import no Client component?}
    D -- Sim --> E[Erro de compilação físico build travado]
    D -- Não --> F[Build aprovado seguro]
```

### Tabelas comparativas
| Vulnerabilidade Comum | Proteção Next.js Recomendada | Local de Configuração |
|---|---|---|
| XSS (Script Injection) | Cabeçalhos CSP e sanitizações | `next.config.js` / Middleware |
| Vazamento de chaves privadas | Proibição de NEXT_PUBLIC_ em variáveis | Arquivo `.env` local |
| Bypass de dados no cliente | import `server-only` no topo de arquivos | Services e Libs privadas |

### Checklists de validação
- [ ] As variáveis de ambientes contendo credenciais sensíveis omitem o prefixo NEXT_PUBLIC_?
- [ ] A biblioteca `server-only` foi importada nas folhas privadas de conexões de banco de dados?
