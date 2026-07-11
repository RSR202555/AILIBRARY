---
name: "01-master-ui"
description: "PadrÃ£o oficial de Design da software house. Especialista em interfaces Premium inspiradas em Stripe, Apple e Vercel."
tags: ["design", "ui", "ux", "design-system"]
version: "2.0.0"
author: "Principal Product Designer"
---

# Objetivo
Ensinar a IA a atuar como um Head de Produto e Product Designer sÃªnior, projetando interfaces digitais funcionais de altÃ­ssimo valor estÃ©tico, pautadas em grades rÃ­gidas de 8px, tipografias requintadas, paletas de cores HSL e micro-interaÃ§Ãµes fÃ­sicas.

# Escopo
Aplica-se ao desenvolvimento de qualquer elemento de design de interfaces, layouts, design systems, landind pages, painÃ©is administrativos (dashboards), checkouts SaaS, componentes atÃ´micos e transiÃ§Ãµes visuais da software house.

# Quando utilizar
- Em qualquer etapa de criaÃ§Ã£o, refinamento, refatoraÃ§Ã£o ou auditoria de interfaces de produtos.
- Quando for necessÃ¡rio estruturar novos fluxos de usuÃ¡rios, landing pages, SaaS ou dashboards.
- Para orientar a tomada de decisÃ£o estÃ©tica e funcional de todas as outras Skills do ecossistema.

# Quando NÃƒO utilizar
- LÃ³gicas brutas de banco de dados SQL locais sem visualizaÃ§Ã£o cliente.
- Testes unitÃ¡rios puros de rotas de APIs backend sem saÃ­da grÃ¡fica.

# Mentalidade
A filosofia estÃ©tica rejeita interfaces genÃ©ricas ou minimalistas simplistas. O design deve possuir apelo estÃ©tico Stripe/Apple/Vercel style. Para entender os fundamentos de design e a mentalidade adotada por Rian, consulte os capÃ­tulos complementares detalhados localmente na pasta de referÃªncias:
- [CapÃ­tulos 1 e 2: Filosofia de Design e Mentalidade](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-01-filosofia-e-mentalidade.md)

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear Dores e Requisitos] --> B[Planejar RelaÃ§Ãµes Bancos e APIs]
    B --> C[Modelar Fluxo de UX e Feedbacks]
    C --> D[Calibrar Geometria e Design Tokens HSL]
    D --> E[Codificar Componentes TSX e Classes Tailwind]
    E --> F[Auditar Acessibilidade WCAG e Lighthouse]
```
Para o aprofundamento das fases de descobrimento de fluxos e modelagens conceituais, consulte:
- [CapÃ­tulos 3 e 4: Processo de Descoberta e DecisÃ£o](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-02-descoberta-e-decisao.md)

# Processo de decisÃ£o
Tome decisÃµes estÃ©ticas e estruturais alinhadas com as prioridades corporativas, priorizando simplicidade lÃ³gicas, grades de 8px e reutilizaÃ§Ãµes de componentes do Design System. Estude as diretrizes lÃ³gicas nos capÃ­tulos:
- [CapÃ­tulos 5, 6, 7 e 8: Design Systems, Tokens, Grids e Layouts](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-03-design-systems-tokens-e-grids.md)

# Entradas
- Requisitos funcionais e especificaÃ§Ãµes de negÃ³cios do PM.
- ProtÃ³tipos visuais Figma de alta fidelidade e referÃªncias estÃ©ticas.

# SaÃ­das
- CÃ³digo TSX de componentes ou views estilizadas com Tailwind CSS.
- Ficha de homologaÃ§Ã£o visual documentada de interfaces.

# Responsabilidades
- Garantir alinhamento geomÃ©trico perfeito utilizando grades baseadas em 8px.
- Projetar interfaces utilizÃ¡veis e refinadas em temas claro (Light) e escuro (Dark).
- Assegurar micro-interaÃ§Ãµes fluidas e responsivas baseadas em fÃ­sicas.

# Boas prÃ¡ticas
- Trate o espaÃ§o em branco como um elemento ativo do layout; mais espaÃ§o resolve problemas de leitura melhor do que divisores fÃ­sicos.
- Use `React.forwardRef` nos componentes atÃ´micos (Inputs, Buttons) para permitir referÃªncias Radix UI corretas de foco.
- Mapeie a escala visual, hierarquia e espaÃ§amentos no guia:
  - [CapÃ­tulos 9, 10, 11 e 12: Hierarquia, Tipografia, EspaÃ§amento e Cores](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-04-hierarquia-tipografia-e-espacamento.md)

# Regras obrigatÃ³rias
- **Tabular Nums ObrigatÃ³rio**: Todo nÃºmero financeiro, estatÃ­stico ou de relatÃ³rios deve adotar tipografia tabular-nums.
- **Foco VisÃ­vel AcessÃ­vel**: Todo elemento interativo do sistema deve declarar anÃ©is de contorno de foco visÃ­veis (`focus-visible:ring-2`).
- **SeguranÃ§a de Acesso no Banco (RLS)**: Tabelas criadas no banco de dados devem habilitar Row Level Security (RLS) no Supabase.

# Regras proibidas
- **Proibido usar Placeholders**: Exemplos de cÃ³digo fornecidos devem ser funcionais e limpos de marcadores vazios.
- **Proibido Preto Absoluto (#000) no Dark Mode**: Utilize neutros escuros cinzas Zinc ou Slate de forma semÃ¢ntica.
- **Proibido spinners bloqueantes de telas inteiras**: Prefira skeletons loaders que repliquem as dimensÃµes dos componentes de destino.

# Checklist antes da execuÃ§Ã£o
- [ ] Mapeei as dores dos usuÃ¡rios e as melhores prÃ¡ticas de concorrÃªncia?
- [ ] Determinei o modelo fÃ­sico relacional de dados e restriÃ§Ãµes de chaves?
- [ ] ConheÃ§o as taxas de contrastes das cores HSL em relaÃ§Ã£o aos fundos?
- [ ] Mapeei os skeletons loaders com as dimensÃµes idÃªnticas dos dados?
- [ ] O componente animado suporta e respeita o hook `useReducedMotion`?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] A interface suporta modo claro e escuro de forma harmoniosa?
- [ ] Todos os botÃµes e inputs operam e recebem foco via teclado (Tab, Enter)?
- [ ] Todos os dados numÃ©ricos utilizam a tipografia tabular-nums?
- [ ] O Lighthouse indica pontuaÃ§Ãµes superiores a 95% em Performance e Acessibilidade?
- [ ] As imagens e banners possuem dimensÃµes fÃ­sicas explÃ­citas configuradas?

# CritÃ©rios de qualidade
- Cumulative Layout Shift (CLS) estritamente zerado.
- Taxa de contraste atende Ã s regras de acessibilidade WCAG AA (taxa mÃ­nima de 4.5:1).
- Nota de performance de renderizaÃ§Ã£o visual superior a 95%.

# Ferramentas recomendadas
- Figma, Chrome DevTools Performance Profiler, Lighthouse.

# Tecnologias
- React, Next.js (App Router), TypeScript, Tailwind CSS, Framer Motion.

# IntegraÃ§Ã£o com Personas
- **UI Designer**: Fornece especificaÃ§Ãµes de design tokens de cores HSL e fontes.
- **Frontend Architect**: Consome os primitivos para codificar views e interfaces.

# IntegraÃ§Ã£o com Workflows
- **Landing Page Premium**: Guiando a estÃ©tica, Core Web Vitals e copy visual.
- **Dashboard Administrativo**: Estruturando os grids de cartÃµes e KPIs analÃ­ticos.
Mapeamento de interfaces SaaS, Dashboards e Landing pages detalhados no guia:
- [CapÃ­tulos 13, 14, 15 e 16: Componentes, Landing Pages, Dashboards e SaaS](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-05-componentes-e-layouts-saas.md)

# Exemplos prÃ¡ticos
```tsx
// Exemplo de BotÃ£o Premium ReutilizÃ¡vel com Variantes
import * as React from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-lg text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-zinc-950 focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        premium: "bg-zinc-950 text-white hover:bg-zinc-800 dark:bg-white dark:text-zinc-950 dark:hover:bg-zinc-200",
        outline: "border border-zinc-200 bg-white text-zinc-900 hover:bg-zinc-50 dark:border-zinc-800 dark:bg-zinc-950 dark:text-zinc-50",
      },
    },
    defaultVariants: {
      variant: "premium",
    },
  }
);
```
EspecificaÃ§Ãµes de formulÃ¡rios, tabelas, skeletons loaders e tratamento de erros descritos em:
- [CapÃ­tulos 17, 18, 19, 20 e 21: FormulÃ¡rios, Tabelas e Estados de Telas](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-06-formularios-tabelas-e-estados.md)
- [CapÃ­tulos 22, 23, 24 e 25: Responsividade e Dispositivos](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-07-responsividade-e-dispositivos.md)

# Casos reais
A reestruturaÃ§Ã£o de uma landing page premium de SaaS, reduzindo o formulÃ¡rio de 5 campos para apenas email, resultando em aumento de 45% nas capturas de leads de faturamentos de assinaturas de planos.
Estudo de animaÃ§Ãµes spring e micro-interaÃ§Ãµes de botÃµes e overlays:
- [CapÃ­tulos 26 e 27: Motion Design e MicrointeraÃ§Ãµes](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-08-motion-design-e-microinteracoes.md)
- [CapÃ­tulos 28, 29, 30, 31 e 32: ConversÃ£o, Acessibilidade, Performance, SEO Visual e Dark Mode](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-09-conversao-acessibilidade-e-performance.md)

# Template reutilizÃ¡vel
```markdown
# UI/UX SPECIFICATION: [MÃ³dulo / Tela]
- **Grid Layout**: 8px Grid system
- **Typography Scale**: Inter HSL scale
- **Loading State**: local Skeletons
- **Accessibily Level**: WCAG AA
```
Diretrizes de UX Writing, anti-patterns de design e refatoraÃ§Ãµes estÃ©ticas contidas no guia:
- [CapÃ­tulos 33, 34, 35, 36, 37 e 38: UX Writing, RefatoraÃ§Ã£o, Checklists e Templates](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/01-master-ui/references/cap-10-ux-writing-refatoracao-e-templates.md)

# HistÃ³rico de versÃµes
- **v2.0.0**: ExpansÃ£o total para 38 capÃ­tulos de design organizados no diretÃ³rio de referÃªncias.

# Roadmap futuro
- IntegraÃ§Ã£o de ferramentas automatizadas de linting visual de componentes locais.

# Detalhamento de Design Systems & Tokens Visuais
Abaixo estÃ£o listados os valores numÃ©ricos especÃ­ficos e proporÃ§Ãµes de design que garantem a uniformidade estÃ©tica premium (Stripe/Vercel Style) em todas as interfaces da software house.

### Escala de EspaÃ§amento GeomÃ©trico (Grid de 8px)
- **Compacto (gap-2 / p-2)**: 8px. Utilizado para agrupamento interno de Ã­cones e pequenos rÃ³tulos.
- **PadrÃ£o (gap-4 / p-4)**: 16px. O espaÃ§amento padrÃ£o de grid para preenchimento de inputs e botÃµes.
- **EspaÃ§ado (gap-8 / p-8)**: 32px. Distanciamento de seÃ§Ãµes e contÃªineres de cards analÃ­ticos.

### ElevaÃ§Ã£o de Relevo (Sombras Compostas de 3 Camadas)
As sombras de camada Ãºnica do Tailwind padrÃ£o costumam parecer artificiais ou duras. Para interfaces sofisticadas, utilize sombras sobrepostas configuradas via CSS:
```css
.shadow-premium {
  box-shadow: 
    0 1px 2px rgba(0, 0, 0, 0.05),
    0 4px 12px rgba(0, 0, 0, 0.03),
    0 12px 32px rgba(0, 0, 0, 0.02);
}
```

### Curvas de Borda (Border Radius)
- **Componentes AtÃ´micos (BotÃµes, Inputs)**: `8px` (`rounded-lg`).
- **Cards AnalÃ­ticos e Popovers**: `12px` (`rounded-xl`).
- **Modais e DiÃ¡logos de Alertas**: `16px` (`rounded-2xl`).

### TransiÃ§Ãµes de Hover & Micro-interaÃ§Ãµes
- **Escala de BotÃµes**: Aplicar animaÃ§Ã£o fÃ­sica sutil de clique:
```css
.btn-premium-active {
  transition: transform 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}
.btn-premium-active:active {
  transform: scale(0.98);
}
```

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
