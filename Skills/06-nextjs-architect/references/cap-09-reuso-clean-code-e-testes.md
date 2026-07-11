# 📚 Capítulo 24, 25, 26 & 27: Anti Patterns, Escalabilidade e Boas Práticas em Produção no Next.js

---

## 24 — Anti Patterns em Next.js (Vícios de Código)

### Objetivo
Identificar, mapear e banir vícios conceituais e operacionais na construção de projetos Next.js.

### Explicação técnica
Banimos categoricamente as seguintes práticas no repositório da software house:
- **Client Side Fetching Desnecessário**: Fazer chamadas a APIs REST locais usando useEffect e hooks clientes para dados estáticos que poderiam ser resolvidos no servidor.
- **Toda Árvore com use client**: Adicionar a diretiva `"use client"` em layouts ou rotas primárias, anulando o poder de caches de Server Components.
- **Ignorar a Otimização de Imagens**: Usar a tag `<img>` nativa em logotipos ou banners, provocando Cumulative Layout Shift (CLS) e carregamentos sem minificação.

---

## 25 — Escalabilidade de aplicações

### Objetivo
Padronizar a governança de rotas dinâmicas amplas, monorepositórios e compilações de múltiplos sub-módulos.

### Explicação técnica
Monorepositórios robustos utilizam ferramentas como Turbo para caches de builds e builds incrementais. A modularização de features isola caminhos físicos lógicos de pastas de negócios.

---

## 26 — Estrutura de pastas padrão

### Objetivo
Padronizar a localização física de arquivos e extensões no repositório Next.js.

### Explicação técnica
Mapeamos a localização das pastas de feature e sub-rotas sob o diretório raiz `/src/app`:
```
/src
├── /app
│   ├── /api          # Route Handlers (API endpoints)
│   ├── /dashboard    # Pasta lógica de grupo de rotas (ex: /dashboard)
│   │   ├── page.tsx  # View principal da rota
│   │   ├── layout.tsx# Layout exclusivo do dashboard
│   │   ├── error.tsx # Tratamento local de erros
│   │   └── loading.tsx# Loader local da rota
│   ├── layout.tsx    # Layout global do topo
│   └── page.tsx      # Rota inicial index
├── /components       # Componentes globais do design system
└── /features         # Feature modules
```

---

## 27 — Boas práticas de produção

### Objetivo
Definir critérios para auditorias e deploy do produto em ambiente de produção (Vercel).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Mapear Roteiro de Build] --> B[next build]
    B --> C[Linter checks de HTML e acessibilidades]
    C --> D[Minificar bundle e gerar CSS Tailwind enxuto]
    D --> E[Exportar estatísticas de tamanhos de bundles no CLI]
    E --> F[Fazer Deploy síncrono na Vercel]
```

### Tabelas comparativas
| Elemento | Padrão Recomendado | Anti-padrão a Evitar |
|---|---|---|
| Pasta Rota | /src/app (App Router) | /pages (Pages Router depreciado) |
| Componentes | Server Components nativos | use client em toda a árvore visual |
| Variáveis | Privadas em cookies seguros | Exportações em localstorages expostos |

### Checklists de validação
- [ ] O Pull Request foi validado executando o comando `next build` local com sucesso?
- [ ] O bundle final de JavaScript está comprimido e sem excessos de imports globais?
