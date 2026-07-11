# 📚 Capítulo 13 & 14: Error Handling, Loading States e Streaming no Next.js

---

## 13 — Error Handling Strategy

### Objetivo
Padronizar o isolamento e a exibição de falhas de carregamento em páginas do Next.js.

### Explicação técnica
O App Router possui tratamento nativo de exceções e erros de renderizações de Server Components por meio da convenção de nomes de arquivos especiais. Quando ocorre um erro dentro de um diretório de rota, o Next.js monta automaticamente o componente especial `error.tsx` local no lugar da página afetada, preservando os componentes layouts comuns superiores e evitando a pane global do sistema.

### Regras de implementação
- Mantenha o arquivo `error.tsx` contendo a diretiva `"use client"` na primeira linha (pois o tratamento de erros deve ocorrer no lado do cliente).
- Forneça a callback `reset` no componente de erro para permitir a tentativa de nova renderização silenciosa da rota pelo usuário.

### Boas práticas
- Escreva componentes de erros amigáveis que expliquem de forma síncrona o desvio e forneçam ações de re-tentativas (retry).
- Crie um arquivo `global-error.tsx` na raiz da pasta `/app` para capturar exceções que ocorram no layout principal do topo.

### Anti padrões
- Deixar a rota quebrar exibindo stack traces de códigos internos do servidor.

### Exemplos práticos
```tsx
// Roteiro básico de erro reativo de rota no Next.js
"use client";
import { useEffect } from "react";

export default function ErrorBoundary({ error, reset }: { error: Error; reset: () => void }) {
  useEffect(() => {
    console.error("Route crash detected:", error);
  }, [error]);

  return (
    <div className="flex flex-col items-center justify-center p-8 text-center border rounded-xl">
      <h3 className="text-sm font-semibold">Algo deu errado na listagem</h3>
      <p className="text-xs text-zinc-500 mt-1">Seus dados não puderam ser carregados.</p>
      <button onClick={() => reset()} className="mt-4 px-4 py-2 bg-black text-white rounded text-xs">
        Tentar Novamente
      </button>
    </div>
  );
}
```

---

## 14 — Loading States e Streaming

### Objetivo
Padronizar a exibição de componentes skeletons de carregamentos dinâmicos progressivos (Streaming HTML).

### Explicação técnica
Utilizamos o streaming nativo do React Server Components. O Next.js envia o cabeçalho e layout compartilhados imediatamente para o cliente, exibindo o componente especial `loading.tsx` local de forma síncrona enquanto as queries no banco de dados e APIs do servidor são processadas em background. À medida que os dados chegam, o HTML renderizado é injetado no DOM de forma progressiva.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Usuário abre rota /dashboard] --> B[Next.js envia layout.tsx + HTML Header de imediato]
    B --> C[Exibe loading.tsx Skeletons locais no conteúdo]
    C --> D[queries de banco de dados são finalizadas no Server Component]
    D --> E[Substitui skeletons pelos dados do page.tsx renderizado]
```

### Checklists de validação
- [ ] O arquivo `error.tsx` possui a declaração `"use client"` ativa?
- [ ] O arquivo `loading.tsx` renderiza skeletons loaders com dimensões correspondentes aos componentes de destino?
