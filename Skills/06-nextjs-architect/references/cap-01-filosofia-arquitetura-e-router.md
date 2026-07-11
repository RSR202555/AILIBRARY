# 📚 Capítulo 1, 2 & 3: Filosofia, Arquitetura Server-first e App Router no Next.js

---

## 1 — Filosofia do Next.js na arquitetura da software house

### Objetivo
Definir a filosofia de arquitetura server-first, performance escalável e Core Web Vitals no desenvolvimento web com Next.js.

### Explicação técnica
Nossa filosofia adota o Next.js como um framework Full Stack unificado. Priorizamos a execução de lógicas críticas, conexões de banco de dados e serializações diretamente no lado do servidor (Server Side). Ao processar componentes no backend e enviar apenas marcação HTML limpa e CSS otimizado para o cliente, reduzimos drasticamente o bundle JavaScript inicial de navegação e zeramos gargalos de CPU no navegador de smartphones mais simples de usuários.

### Regras de implementação
- Mantenha todo o código de roteamento estruturado sob o diretório raiz `/app` (App Router).
- Todas as páginas devem ser estruturadas visando à renderização progressiva por streaming de dados (Suspense).

### Boas práticas
- Configure caches do servidor para evitar consultas redundantes de bancos de dados locais.
- Teste o tamanho de pacotes JavaScript enviados ao navegador usando ferramentas de profiling.

### Anti padrões
- Tratar o Next.js como uma Single Page Application (SPA) clássica, adicionando a diretiva `"use client"` no topo de todos os arquivos.

### Exemplos práticos
```tsx
// Página síncrona Server Component limpa de client hydration
import { fetchServerStats } from "@/services/stats";

export default async function DashboardPage() {
  const stats = await fetchServerStats();
  
  return (
    <div className="p-6">
      <h1 className="text-xl font-bold">Painel Geral</h1>
      <p className="text-sm mt-2">Volume: {stats.volume}</p>
    </div>
  );
}
```

### Contraexemplos
```tsx
// INCORRETO: use client e useEffect para buscar dados no carregamento
"use client";
import { useEffect, useState } from "react";

export default function BadPage() {
  const [data, setData] = useState<any>(null);
  useEffect(() => {
    fetch("/api/stats").then(res => res.json()).then(setData);
  }, []);
  return <div>{data?.volume}</div>;
}
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Usuário solicita Rota /dashboard] --> B[Next.js Server processa Server Components]
    B --> C[Executa queries no Supabase / APIs locais]
    C --> D[Gera marcação HTML estática leve]
    D --> E[Envia HTML + CSS de volta ao navegador do usuário]
```

### Tabelas comparativas
| Característica | Pages Router (Legado) | App Router (Padrão Oficial) |
|---|---|---|
| Pasta Raiz | `/pages` | `/app` |
| Renderização | `getServerSideProps` síncrono | React Server Components streaming |
| Layout Wrapper | customizado `_app.tsx` | Layouts aninhados nativos `layout.tsx` |

### Checklists de validação
- [ ] A aplicação utiliza estritamente a pasta raiz `/app` para roteamento?
- [ ] A diretiva `"use client"` foi declarada apenas em componentes que façam uso de interações ou estados do React?

### Critérios de qualidade
- Cumulative Layout Shift (CLS) estritamente zerado na primeira dobra.

---

## 2 — Server-first Architecture

### Objetivo
Definir como estruturar a aplicação priorizando processamentos de dados, caches e middlewares diretamente no servidor.

### Explicação técnica
Ao adotar server-first, evitamos vazamentos de credenciais críticas e tokens de banco (que costumavam ser enviados de forma insegura no bundle frontend). A persistência de estados é controlada por middlewares e cookies seguros HTTP-only.

---

## 3 — App Router vs Pages Router (decisão oficial)

### Objetivo
Confirmar e padronizar o uso absoluto do App Router em detrimento do Pages Router legado em todos os novos projetos.

### Explicação técnica
O App Router suporta layouts aninhados e streaming progressivo nativo de dados. Banimos o uso de Pages Router devido a dificuldades lógicas em encapsular layouts complexos sem recriar componentes de DOM na navegação.
