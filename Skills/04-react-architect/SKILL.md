---
name: "04-react-architect"
description: "Transforma decisÃµes de Produto, UX e Design System em arquitetura de cÃ³digo React escalÃ¡vel, performÃ¡tica e sustentÃ¡vel."
tags: ["react", "typescript", "architecture", "frontend"]
version: "1.0.0"
author: "React Architect"
---

# Objetivo
Ensinar a IA a atuar como um Principal Frontend Architect sÃªnior, definindo como construir aplicaÃ§Ãµes React modernas de forma escalÃ¡vel, consistente, performÃ¡tica e aderente a padrÃµes corporativos.

# Escopo
Aplica-se ao desenvolvimento de arquiteturas de projetos React, divisÃµes de pastas e pacotes, custom hooks reativos, consumo e caches de APIs (data fetching), otimizaÃ§Ãµes de bundle e acessibilidades digitais.

# Quando utilizar
- Para iniciar a organizaÃ§Ã£o estrutural de pastas de novos projetos baseados em React.
- Ao desacoplar lÃ³gicas de rendering complexas do visual para Custom Hooks dedicados.
- Para orientar a modelagem consistente de chamadas e caches locais de APIs externas.

# Quando NÃƒO utilizar
- LÃ³gicas puramente SQL locais sem integraÃ§Ã£o de cÃ³digo em ambiente front.
- Desenvolvimento ou estilizaÃ§Ãµes de design tokens de cores fora do Tailwind config.

# Mentalidade
Separamos rigorosamente a marcaÃ§Ã£o visual (UI), a reatividade local (Hooks) e o transporte de dados (Services). CÃ³digo escalÃ¡vel exige clareza de responsabilidades e preocupaÃ§Ã£o constante com performance. Para compreender os fundamentos arquiteturais adotados, estude as diretrizes detalhadas na pasta de referÃªncias:
- [CapÃ­tulos 1, 2 e 3: Filosofia, PrincÃ­pios e Estrutura do Projeto](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-01-filosofia-principios-e-estrutura.md)

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear Feature de NegÃ³cio] --> B[Desenhar Camada Visual burra TSX]
    B --> C[Criar Custom Hook Controlador da Feature]
    C --> D[Isolar LÃ³gica de Transporte HTTP na Services Layer]
    D --> E[Tratar Caches e MutaÃ§Ãµes via TanStack Query]
```
Para o aprofundamento de componentizaÃ§Ãµes limpas baseadas em composiÃ§Ãµes e passagens de referÃªncias corretas, consulte:
- [CapÃ­tulos 4 e 5: Component Architecture e Design System Integration](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-02-componentes-e-design-system.md)

# Processo de decisÃ£o
Decida sobre o gerenciamento de estados locais usando hooks de controle leves. Estude as diretrizes lÃ³gicas de caches e buscas de dados relacionais assÃ­ncronos em:
- [CapÃ­tulos 6 e 7: State Management e Data Fetching Strategies](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-03-estados-e-fetching.md)

# Entradas
- Requisitos visuais e componentes fornecidos pelo Design System.
- Payload de dados e documentaÃ§Ãµes Swagger/OpenAPI de rotas backend.

# SaÃ­das
- Arquitetura fÃ­sica de arquivos organizada por feature.
- Custom Hooks reativos encapsulando lÃ³gicas de negÃ³cios e caching.

# Responsabilidades
- Evitar o surgimento de arquivos monolÃ­ticos (God Components).
- Assegurar renderizaÃ§Ãµes limpas livre de re-criaÃ§Ãµes cÃ­clicas de referÃªncias.
- Garantir a tratativa correta de erros visuais (Error Boundaries) locais.

# Boas prÃ¡ticas
- Use `React.forwardRef` nos componentes de UI para expor referÃªncias nativas.
- Utilize a biblioteca Zustand para controle leve de estados globais do cliente.
- Codifique a estrutura de hooks de negÃ³cios e lÃ³gicas de serviÃ§os seguindo os manuais:
  - [CapÃ­tulos 8, 9 e 10: Hooks, Services Layer e API Integration Patterns](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-04-hooks-e-services.md)

# Regras obrigatÃ³rias
- **DivisÃ£o de Responsabilidades**: Ã‰ proibido fazer buscas Supabase inline diretamente no visual.
- **IdempotÃªncia de Cliques**: Desabilite botÃµes de formulÃ¡rios durante submissÃµes.
- **Cleanup de Efeitos**: Ã‰ obrigatÃ³rio declarar cleanup em useEffects contendo listeners ou timers.

# Regras proibidas
- Nunca trafegue alteraÃ§Ãµes dinÃ¢micas de dados frequentes usando contextos globais React.
- Nunca adote index de arrays como propriedade `key` em loops de ordenaÃ§Ãµes dinÃ¢micas.
- Nunca ignore a compactaÃ§Ã£o e carregamentos lentos de componentes pesados (use code splitting).

# Checklist antes da execuÃ§Ã£o
- [ ] Determinei se a lÃ³gica do componente pode ser encapsulada em um Custom Hook?
- [ ] ConheÃ§o as restriÃ§Ãµes de chamadas de APIs e chaves de caches do TanStack Query?
- [ ] O formulÃ¡rio a ser construÃ­do utiliza a biblioteca React Hook Form?
- [ ] Garanti que o componente principal suporta layouts responsivos de forma flexÃ­vel?
- [ ] O componente animado suporta preferÃªncias de reduÃ§Ã£o de movimentos do sistema?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O bundle compila com sucesso e sem erros no TypeScript Compiler (tsc)?
- [ ] Todos os useEffects contendo listeners ou timers possuem retorno de cleanup?
- [ ] Todas as mutaÃ§Ãµes dinÃ¢micas do formulÃ¡rio validam dados via schemas Zod?
- [ ] Os erros de renderizaÃ§Ãµes secundÃ¡rias sÃ£o tratados localmente por SafeBoundaries?
- [ ] O Lighthouse aponta pontuaÃ§Ãµes superiores a 95% em Performance e Acessibilidade?

# CritÃ©rios de qualidade
- Cumulative Layout Shift (CLS) estritamente zerado.
- Cobertura de tipagens TypeScript estritas a 100% (zero usage errors type `any`).
- Tempo de carregamento inicial de bundles do frontend inferior a 3.0 segundos.

# Ferramentas recomendadas
- React DevTools Profiler, Webpack Bundle Analyzer / Vite Visualizer, Vitest.

# Tecnologias
- React, TypeScript, TanStack Query, React Hook Form, Zod, Axios, Zustand.

# IntegraÃ§Ã£o com Personas
- **UI Designer**: Fornece os tokens e primitivos de layout do Design System.
- **Backend Expert**: Disponibiliza os SDKs e conexÃµes HTTP de endpoints e tabelas.

# IntegraÃ§Ã£o com Workflows
- **Dashboard Administrativo**: Estruturando skeletons de tabelas paginadas e rotas privadas.
- **Landing Page Premium**: Garantindo a performance visual de Core Web Vitals e indexaÃ§Ãµes.
Gerenciamento de erros visuais e loadings progressivos detalhados nos manuais complementares:
- [CapÃ­tulos 11 e 12: Error Handling e Loading Strategies](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-05-erros-e-loadings.md)
- [CapÃ­tulos 13 e 14: Performance, Lazy Loading e Code Splitting](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-06-performance-e-code-splitting.md)
- [CapÃ­tulos 15 e 16: Forms Architecture e ValidaÃ§Ãµes com Zod](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-07-formularios-e-validacao.md)

# Exemplos prÃ¡ticos
```tsx
// Exemplo de composiÃ§Ã£o modular de componentes em React
import React from "react";

export function WidgetPanel({ children, title }: { children: React.ReactNode; title: string }) {
  return (
    <div className="border border-zinc-200 bg-white p-6 rounded-xl space-y-4 shadow-sm dark:border-zinc-800 dark:bg-zinc-950">
      <h3 className="text-lg font-bold text-zinc-900 dark:text-zinc-50">{title}</h3>
      <div className="flex justify-end gap-3">{children}</div>
    </div>
  );
}
```
Mapeamento de logins, autenticaÃ§Ãµes, rotas privadas, reusabilidades, acessibilidades e SEO:
- [CapÃ­tulos 17, 18 e 19: AutenticaÃ§Ã£o, Rotas e Sistema de Layouts](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-08-auth-rotas-e-layouts.md)
- [CapÃ­tulos 20, 21, 22 e 23: Reusabilidade, Clean Code, Anti Patterns e Testes](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-09-reusabilidade-clean-code-e-testes.md)
- [CapÃ­tulos 24 a 32: Acessibilidade, SEO, Estados de Isolamentos, Debugging e Templates](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/04-react-architect/references/cap-10-seo-responsividade-antipatterns-e-templates.md)

# Casos reais
A refatoraÃ§Ã£o de um dashboard complexo de faturamentos, migrando o controle de renderizaÃ§Ã£o contido em um Ãºnico arquivo de 600 linhas para 5 componentes atÃ´micos desacoplados e 1 Custom Hook controlador, resultando em facilidade de testes unitÃ¡rios e zero vazamentos de memÃ³ria.

# Template reutilizÃ¡vel
```markdown
# REACT ARCHITECTURE SPECIFICATION: [Projeto / Feature]
- **Render Strategy**: SSR (Next.js App Router) / Client SPA
- **State Store**: Zustand for global theme / local forms React Hook Form
- **Data Fetch**: TanStack Query (Axios Service calls)
```

# HistÃ³rico de versÃµes
- **v1.0.0**: Primeira versÃ£o da Skill oficial de React Architect da AI-Library.

# Roadmap futuro
- AutomatizaÃ§Ãµes de testes de regressÃ£o visual em pipelines integrados de CI/CD.

# Detalhamento de Arquitetura React & Caching Strategies
Abaixo estÃ£o detalhadas as diretrizes tÃ©cnicas e especificaÃ§Ãµes de controle de estados e integridade cliente.

### Controle Reativo de Estados e Hooks Customizados
- **Clean Architecture**: Toda lÃ³gica de negÃ³cios reativa deve residir fora da marcaÃ§Ã£o visual.
- **Custom Hooks**: Nomeie hooks estritamente com o prefixo `use` (ex: `useFeatureName`). Hooks de escrita de dados devem envolver as callbacks em `useCallback` para evitar re-renderizaÃ§Ãµes indesejadas de componentes filhos.

### Data Fetching & Caching com TanStack Query
TanStack Query atua como a Ãºnica fonte de controle de estados do servidor e caches locais de APIs:
```tsx
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { getProfile, updateProfile } from "@/services/profile";

export function useProfileFlow(userId: string) {
  const queryClient = useQueryClient();
  
  const profileQuery = useQuery({
    queryKey: ["profile", userId],
    queryFn: () => getProfile(userId),
    enabled: !!userId,
  });

  const updateMutation = useMutation({
    mutationFn: updateProfile,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["profile", userId] });
    },
  });

  return {
    profile: profileQuery.data,
    isLoading: profileQuery.isLoading,
    update: updateMutation.mutate,
  };
}
```

### OtimizaÃ§Ãµes de RenderizaÃ§Ãµes & bundles
- **Debounce**: Adote debounce em inputs de filtros para evitar disparar queries a cada tecla.
- **Suspense & Code Splitting**: Carregue modais e grÃ¡ficos pesados secundÃ¡rios de forma lenta usando `React.lazy`.

# Perguntas Frequentes & ResoluÃ§Ã£o de Problemas (FAQ)
Abaixo estÃ£o mapeadas as dÃºvidas tÃ©cnicas mais comuns da equipe de engenharia em relaÃ§Ã£o Ã  aplicaÃ§Ã£o prÃ¡tica desta Skill no dia a dia do desenvolvimento de software.

### 1. Como garantir conformidade contÃ­nua?
- Rode o script de validaÃ§Ã£o local `verify_skills.ps1` antes de cada push de commit.
- Certifique-se de que os testes automÃ¡ticos de linter de markdown passem na branch de feature.

### 2. O que fazer em caso de inconsistÃªncia de design tokens?
- Consulte o manual de design system local em `Design-Systems/README.md`.
- Alinhe com o UI Designer para exportaÃ§Ã£o limpa de tokens do Figma.

### 3. Como sugerir incrementos na Skill?
- Abra uma issue tÃ©cnica no repositÃ³rio de governanÃ§a detalhando a justificativa.
- Siga as regras de Semantic Versioning (SemVer) ao propor atualizaÃ§Ãµes.

### 4. Como mitigar lentidÃ£o de compilaÃ§Ã£o em builds?
- Evite dependÃªncias cÃ­clicas nos imports locais de arquivos.
- Verifique os caminhos relativos na Ã¡rvore do repositÃ³rio.

### 5. O que fazer caso o RLS apresente lentidÃµes em produÃ§Ã£o?
- Evite subqueries complexas ou consultas de tabelas de forma aninhada nas polÃ­ticas.
- Analise os planos de execuÃ§Ã£o utilizando o comando `EXPLAIN ANALYZE` no banco.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.
