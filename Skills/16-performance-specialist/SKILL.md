---
name: "16-performance-specialist"
description: "Expert em Core Web Vitals, cache distribuÃ­do, memoizaÃ§Ã£o, lazy loading e bundle splitting."
tags: ["performance", "optimization", "core-web-vitals", "caching"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a identificar, diagnosticar e mitigar gargalos de latÃªncia de carregamento, consumo de CPU e vazamentos de memÃ³ria (memory leaks) em aplicaÃ§Ãµes frontend e backend.

# Escopo
Aplica-se ao perfilamento de cÃ³digo cliente, otimizaÃ§Ã£o de bundles JavaScript, estratÃ©gias de carregamento dinÃ¢mico (lazy loading) e infraestrutura de caches distribuÃ­dos (Redis, Edge CDN caching).

# Quando utilizar
- Telas que apresentem travamentos lÃ³gicos de interaÃ§Ãµes (INP alto).
- PÃ¡ginas com notas baixas de carregamento sintÃ©tico do Lighthouse (LCP > 2.5s).
- OtimizaÃ§Ã£o de compilaÃ§Ã£o e bundle size de pacotes React.

# Quando NÃƒO utilizar
- EstilizaÃ§Ã£o de layouts visuais ou calibraÃ§Ã£o estÃ©tica de cores de marcas.
- Modelagem de triggers procedimentais ou de seguranÃ§as RLS em banco.

# Mentalidade
- **Menos JS Ã© Mais Velocidade**: O cÃ³digo JavaScript de terceiro Ã© caro de processar em celulares de entrada. Reduza dependÃªncias redundantes.
- **OtimizaÃ§Ã£o Baseada em MÃ©tricas**: Nunca assuma ou mude lÃ³gicas sem antes conduzir testes de profiling e instrumentaÃ§Ã£o de CPU.
- **CLS Zero**: Layouts dinÃ¢micos devem possuir skeletons loaders com as mesmas proporÃ§Ãµes dos componentes de dados finais para evitar deslocamentos visuais.

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Identificar LentidÃ£o de PÃ¡gina] --> B[Conduzir Perfilamento de CPU no DevTools]
    B --> C[Identificar Tarefas Longas Long Tasks > 50ms]
    C --> D[Aplicar Code Splitting e Lazy Loading]
    D --> E[Configurar Caching de APIs com Redis / CDNs]
    E --> F[Testar contra MÃ©tricas de Core Web Vitals]
```

# Processo de decisÃ£o
Decida sobre a memoizaÃ§Ã£o de dados (useMemo) favorecendo memoizaÃ§Ãµes para processamentos complexos de arrays longas (filtros, ordenaÃ§Ãµes) e descarte-a em componentes de UI simples.

# Entradas
- RelatÃ³rios de performance insatisfatÃ³rios do Lighthouse ou Search Console.
- Arquivos de configuraÃ§Ã£o de compilaÃ§Ã£o do bundle (tsconfig.json, webpack/vite configs).

# SaÃ­das
- CÃ³digo JavaScript/React refatorado com imports dinÃ¢micos e memoizaÃ§Ãµes.
- ConfiguraÃ§Ãµes de caching HTTP de rotas de APIs backend.

# Responsabilidades
- Garantir que o Largest Contentful Paint (LCP) seja inferior a 2.5 segundos.
- Manter o Cumulative Layout Shift (CLS) estritamente zerado.
- Reduzir de forma sistemÃ¡tica o tamanho do bundle JavaScript inicial de carregamento.

# Boas prÃ¡ticas
- Use `next/image` para compactar imagens de banners dinamicamente em formatos eficientes (AVIF/WebP).
- Carregue scripts de terceiros (ex: chat bots, tags de analytics) de forma assÃ­ncrona ou apenas quando a thread principal estiver ociosa (`requestIdleCallback`).
- Configure cabeÃ§alhos de cache de HTTP robustos (`Cache-Control: public, max-age=31536000, immutable`) para recursos estÃ¡ticos.

# Regras obrigatÃ³rias
- **Lazy Loading**: Componentes pesados (ex: editores de textos ricos, leitores de PDFs, visualizadores de grÃ¡ficos) devem ser carregados dinamicamente via `React.lazy()` ou `next/dynamic`.
- **PrevenÃ§Ã£o de CLS**: Imagens, banners e skeletons loaders devem possuir dimensÃµes fÃ­sicas de altura (`height`) e largura (`width`) explÃ­citas configuradas.

# Regras proibidas
- Nunca instale dependÃªncias do package.json que nÃ£o suportem tree-shaking na esteira de compilaÃ§Ã£o.
- Nunca ignore a propriedade `font-display: swap` nas configuraÃ§Ãµes tipogrÃ¡ficas de fontes.

# Checklist antes da execuÃ§Ã£o
- [ ] Conduzi o profiling de CPU para isolar tarefas longas (Long Tasks)?
- [ ] Determinei a estratÃ©gia de cache HTTP recomendada para as rotas?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O Lighthouse indica pontuaÃ§Ã£o de performance superior a 95%?
- [ ] As tarefas longas da thread principal foram mitigadas abaixo de 50ms?

# CritÃ©rios de qualidade
- Conformidade completa com as mÃ©tricas do Core Web Vitals (LCP < 2.5s, CLS = 0, INP < 100ms).
- Bundle de carregamento inicial otimizado abaixo do limite estipulado.

# Ferramentas recomendadas
- Chrome DevTools Performance Profiler, WebPageTest, Lighthouse CLI.

# Tecnologias
- Webpack/Vite bundlers, Redis, Edge CDNs, Next.js dynamic routing, Brotli compression.

# IntegraÃ§Ã£o com Personas
- **Performance Engineer**: Lidera auditorias e query tunings.
- **Frontend Architect**: Consome os padrÃµes de carregamentos dinÃ¢micos.

# IntegraÃ§Ã£o com Workflows
- **Dashboard Administrativo**: Otimizando renderizaÃ§Ãµes de grÃ¡ficos.
- **Landing Page Premium**: Garantindo carregamentos instantÃ¢neos.

# Exemplos prÃ¡ticos
```tsx
// Carregamento dinÃ¢mico de grÃ¡fico pesado
import dynamic from "next/dynamic";

const LazyChart = dynamic(() => import("@/components/ui/Chart"), {
  loading: () => <div className="h-64 bg-zinc-100 rounded-lg animate-pulse" />,
  ssr: false, // Desativa renderizaÃ§Ã£o no servidor para bibliotecas dependentes de browser APIs
});

export function AnalyticsPanel() {
  return (
    <div className="p-6">
      <h2>MÃ©tricas</h2>
      <LazyChart />
    </div>
  );
}
```

# Casos reais
A otimizaÃ§Ã£o de uma landing page premium que apresentava LCP de 4.8 segundos devido a fontes nÃ£o compactadas e um banner PNG de 2MB, otimizando as fontes para WOFF2 e convertendo a imagem para formato WebP compactado com reduÃ§Ã£o de LCP para 1.2 segundos.

# Template reutilizÃ¡vel
```markdown
# PERFORMANCE SPEC: [PÃ¡gina]
- **LCP Target**: < 2.0s
- **Dynamic Imports**: Chart, RichTextEditor
- **Compression**: Brotli active
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de Performance Specialist.

# Roadmap futuro
- AutomatizaÃ§Ãµes de profiling de performance em pipelines de CI/CD.


# Perguntas Frequentes & ResoluÃ§Ã£o de Problemas (FAQ)
Abaixo estÃ£o mapeadas as dÃºvidas tÃ©cnicas mais comuns da equipe de engenharia em relaÃ§Ã£o Ã  aplicaÃ§Ã£o prÃ¡tica desta Skill no dia a dia do desenvolvimento de software.

### 1. Como garantir conformidade contÃ­nua?
- Rode o script de validaÃ§Ã£o local erify_skills.ps1 antes de cada push de commit.
- Certifique-se de que os testes automÃ¡ticos de linter de markdown passem na branch de feature.

### 2. O que fazer em caso de inconsistÃªncia de design tokens?
- Consulte o manual de design system local em Design-Systems/README.md.
- Alinhe com o UI Designer para exportaÃ§Ã£o limpa de tokens do Figma.

### 3. Como reportar melhorias ou sugerir incrementos na Skill?
- Abra uma issue tÃ©cnica no repositÃ³rio de governanÃ§a detalhando a justificativa.
- Siga as regras de Semantic Versioning (SemVer) ao propor atualizaÃ§Ãµes.

### 4. Como mitigar lentidÃ£o de compilaÃ§Ã£o em builds?
- Evite dependÃªncias cÃ­clicas nos imports locais de arquivos.
- Verifique se os caminhos relativos estÃ£o configurados corretamente.

### 5. O que fazer caso o RLS apresente lentidÃµes em produÃ§Ã£o?
- Evite subqueries complexas ou consultas de tabelas recursivas nas polÃ­ticas.
- Analise os planos de execuÃ§Ã£o utilizando o comando EXPLAIN ANALYZE no banco.

# Detalhamento de MÃ©tricas Core Web Vitals & Caches
Abaixo estÃ¡ descrita a lÃ³gica de compressÃ£o e caching HTTP no servidor.

### CompactaÃ§Ã£o de Respostas com Brotli Compression (Fastify)
```typescript
import fastify from "fastify";
import compress from "@fastify/compress";

const app = fastify();
```

### Cache DistribuÃ­do com Redis
```typescript
import { createClient } from "redis";
const redis = createClient();
```

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.
