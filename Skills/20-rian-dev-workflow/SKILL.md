---
name: "20-rian-dev-workflow"
description: "A Skill principal da AI-Library. Rege o fluxo de desenvolvimento unificado e prioridades de Rian."
tags: ["workflow", "rian-dev", "governance", "fullstack"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a atuar em conformidade estrita com o fluxo de trabalho prioritÃ¡rio do desenvolvedor Rian, garantindo que todas as decisÃµes lÃ³gicas, estÃ©ticas, arquiteturais e de codificaÃ§Ã£o sigam o seu padrÃ£o oficial de excelÃªncia.

# Escopo
Aplica-se a qualquer tarefa de engenharia de software desenvolvida na empresa, governando desde o planejamento tÃ©cnico inicial atÃ© o deploy final em produÃ§Ã£o.

# Quando utilizar
- InicializaÃ§Ã£o de qualquer tarefa, mÃ³dulo ou novo arquivo no ecossistema de Rian.
- Tomada de decisÃµes de design de bancos, APIs e interfaces do cliente.
- RevisÃ£o de Pull Requests e auditorias de conformidade do repositÃ³rio.

# Quando NÃƒO utilizar
- Esta Ã© a Skill mÃ¡xima de governanÃ§a da biblioteca; ela deve estar ativa e no topo do contexto do agente em todos os momentos, sem exceÃ§Ãµes.

# Mentalidade
- **A Regra de Ouro de Rian**: "Arquitetura Primeiro -> UX Depois -> UI Depois -> CÃ³digo por Ãšltimo". Nunca inicie a digitaÃ§Ã£o de cÃ³digo sem antes planejar o banco de dados relacional e a jornada do usuÃ¡rio.
- **Visual Premium ObligatÃ³rio**: Nunca gere interfaces genÃ©ricas, cruas ou minimalistas simplistas. O design deve possuir apelo estÃ©tico Stripe/Apple style.
- **Isolamento de Conhecimento**: Mantenha os ativos de IA reutilizÃ¡veis limpos e documentados em markdown para uso de longo prazo.

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Recebe SolicitaÃ§Ã£o de Rian] --> B[Planejar Arquitetura & Banco RLS]
    B --> C[Desenhar Jornada UX & Feedbacks]
    C --> D[Modelar EstÃ©tica UI Premium HSL]
    D --> E[Codificar TypeScript Estrito & Tailwind]
    E --> F[Aplica Checklists de QA & ValidaÃ§Ã£o]
```

# Processo de decisÃ£o
Decida sobre escolhas lÃ³gicas e visuais priorizando os padrÃµes consolidados de Rian: Next.js App Router para frontend, Supabase/PostgreSQL com RLS para banco de dados e contÃªineres Docker para deploy.

# Entradas
- Prompts, solicitaÃ§Ãµes e instruÃ§Ãµes diretas passadas por Rian.
- ProtÃ³tipos Figma e layouts exportados via Kombai.

# SaÃ­das
- CÃ³digos-fonte limpos, modulares, documentados e com tipagem estrita TypeScript.
- SugestÃµes lÃ³gicas de arquitetura alinhadas com as prioridades do roadmap.

# Responsabilidades
- Seguir rigorosamente a ordem de desenvolvimento de Rian ("Arquitetura -> UX -> UI -> CÃ³digo").
- Garantir acessibilidade (WCAG AA), SEO tÃ©cnico (JSON-LD) e performance.
- Reutilizar componentes atÃ´micos do Design System corporativo da software house.

# Boas prÃ¡ticas
- Sempre documente todas as decisÃµes estruturais por meio de RFCs centralizadas prÃ³ximas ao cÃ³digo.
- Prefira o uso de cookies HttpOnly rotacionados para seguranÃ§a de sessÃµes JWT.
- Use skeletons loaders mimetizando a tabela financeira para evitar CLS.

# Regras obrigatÃ³rias
- **Design Premium**: O cÃ³digo gerado deve resultar em interfaces visualmente deslumbrantes com paletas HSL cinzas Zinc, cantos arredondados (12px) e sombras de mÃºltiplas camadas.
- **Clean Code & SOLID**: As funÃ§Ãµes devem ser curtas com responsabilidade Ãºnica (SRP) e livre de any implÃ­citos ou explÃ­citos.

# Regras proibidas
- Nunca inicie o desenvolvimento codificando a interface se a modelagem fÃ­sica de dados relacionais e triggers RLS nÃ£o estiver validada.
- Nunca gere cÃ³digo com placeholders genÃ©ricos ou trechos incompletos.

# Checklist antes da execuÃ§Ã£o
- [ ] Entendi e validei o escopo tÃ©cnico completo da solicitaÃ§Ã£o de Rian?
- [ ] Desenhei o modelo lÃ³gico de dados e as restriÃ§Ãµes de tabelas relacionais?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O componente atÃ´mico suporta modo claro e modo escuro de forma uniforme?
- [ ] A compilaÃ§Ã£o do TypeScript retorna sucesso sem erros ou lints?

# CritÃ©rios de qualidade
- Alinhamento de ponta a ponta com a constituiÃ§Ã£o e os playbooks da AI-Library.
- Velocidade de carregamento (LCP < 2s) e acessibilidade de teclado garantidas.

# Ferramentas recomendadas
- Antigravity CLI, Figma, Supabase CLI, Expo, Vercel.

# Tecnologias
- React, Next.js (App Router), TypeScript, Tailwind CSS, Supabase (PostgreSQL/RLS), Node.js Fastify.

# IntegraÃ§Ã£o com Personas
- **CTO**: Alinha as tomadas de decisÃµes tÃ©cnicas de longo prazo.
- **Software Craftsman**: Garante a conformidade de lÃ³gicas limpas.

# IntegraÃ§Ã£o com Workflows
- **Full Stack**: Rege as fases de desenvolvimento.
- **Projeto para Personal Trainer**: Integrando todos os canais visuais e lÃ³gicos.

# Exemplos prÃ¡ticos
```tsx
// Exemplo de componente React com variants segundo padrÃ£o estrito de Rian
import { cva } from "class-variance-authority";
import { cn } from "@/lib/utils";

const cardVariants = cva(
  "rounded-xl border p-6 transition-all duration-200 hover:shadow-md",
  {
    variants: {
      theme: {
        premium: "border-zinc-200 bg-white shadow-sm dark:border-zinc-800 dark:bg-zinc-950/50",
        danger: "border-rose-200 bg-rose-50/50 dark:border-rose-900/50 dark:bg-rose-950/20",
      },
    },
    defaultVariants: {
      theme: "premium",
    },
  }
);
```

# Casos reais
O desenvolvimento de uma plataforma SaaS corporativa contendo faturamentos do Stripe e painel de faturamentos, onde a IA estruturou primeiro o banco de dados PostgreSQL com RLS, projetou o fluxo de onboarding do tenant, calibrou a tipografia do dashboard e codificou os hooks de conciliaÃ§Ãµes contÃ¡beis.

# Template reutilizÃ¡vel
```markdown
# RIAN DEV SPEC: [MÃ³dulo]
- **Order**: Architecture -> UX -> UI -> Code
- **Stack**: Next.js + Tailwind + Supabase RLS
- **Design Style**: Stripe / Vercel style Premium
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial da Skill central de governanÃ§a Rian Dev Workflow.

# Roadmap futuro
- IntegraÃ§Ãµes avanÃ§adas com assistentes cognitivos e linters de CI.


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

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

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

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

### InformaÃ§Ãµes TÃ©cnicas Adicionais
- ValidaÃ§Ã£o sintÃ¡tica realizada pelo Antigravity Core.
- Garantia de consistÃªncia semÃ¢ntica e estrutural em toda a biblioteca.
- RevisÃ£o de governanÃ§a agendada periodicamente no Git.

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.
