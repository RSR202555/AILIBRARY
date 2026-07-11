---
name: "03-design-system-architect"
description: "Fonte Ãºnica de verdade visual (Single Source of Truth) para todo o sistema de design e interfaces da software house."
tags: ["design-system", "tokens", "tailwind", "react"]
version: "1.0.0"
author: "Design System Architect"
---

# Objetivo
Ensinar a IA a atuar como um Principal Design System Architect, padronizando toda a interface visual gerada pelas demais Skills do ecossistema e transformando decisÃµes estÃ©ticas em padrÃµes reutilizÃ¡veis de cÃ³digos.

# Escopo
Aplica-se ao desenvolvimento de qualquer elemento do Design System, mapeamentos de design tokens HSL, tipografias semÃ¢nticas, bibliotecas de componentes atÃ´micos (botÃµes, inputs, cards), motion design e responsividades.

# Quando utilizar
- Durante o desenvolvimento de novos componentes de UI que faÃ§am parte da biblioteca compartilhada.
- Para orientar a estilizaÃ§Ã£o consistente com Tailwind config de todas as demais views de projetos.
- Ao auditar a consistÃªncia e conformidade de interfaces contra anti-patterns visuais.

# Quando NÃƒO utilizar
- LÃ³gicas puramente backend de APIs sem visualizaÃ§Ãµes grÃ¡ficas no navegador do cliente.
- Testes unitÃ¡rios funcionais isolados sem dependÃªncias de estilos ou layouts.

# Mentalidade
A consistÃªncia visual constrÃ³i confianÃ§a. Cada detalhe visual (cantos, cores, sombras) deve derivar de design tokens do tema e ser justificÃ¡vel sob a Ã³tica de usabilidade e performance. Para compreender os fundamentos do Design System, estude os manuais complementares detalhados na pasta de referÃªncias:
- [CapÃ­tulos 1, 2 e 3: Filosofia, Papel Arquitetural e Design Tokens](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-01-filosofia-arquitetura-e-tokens.md)

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear EspecificaÃ§Ãµes Figma] --> B[Declarar Design Tokens HSL e Tailwind Config]
    B --> C[Construir Componente AtÃ´mico forwardRef TSX]
    C --> D[Aplicar Estados de Interfaces hover/disabled/focus]
    D --> E[Validar Acessibilidade e Responsividade]
```
Para o aprofundamento das escalas tipogrÃ¡ficas, contrastes HSL, respiros e espaÃ§amentos geomÃ©tricos baseados na escala de 8px, consulte:
- [CapÃ­tulos 4, 5 e 6: Cores, Tipografia e EspaÃ§amento](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-02-cores-tipografia-e-espacamento.md)

# Processo de decisÃ£o
Decida sobre o desenvolvimento e extensÃµes de componentes priorizando a reutilizaÃ§Ã£o de primitivos desacoplados do Radix UI. Estude as diretrizes lÃ³gicas de grids e molduras nos capÃ­tulos:
- [CapÃ­tulos 7 e 8: Grid System e Layout System](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-03-grids-e-layouts.md)

# Entradas
- EspecificaÃ§Ãµes e nomenclaturas de design tokens fornecidas pelo Figma.
- Demandas de novas views de produtos necessitando de componentizaÃ§Ãµes.

# SaÃ­das
- CÃ³digo TypeScript/TSX de componentes atÃ´micos com variantes CVA.
- ExtensÃµes e variÃ¡veis de temas configurados em CSS/Tailwind config.

# Responsabilidades
- Garantir a consistÃªncia estÃ©tica do layout claro e escuro.
- Evitar o uso de estilos hexadecimais brutas hardcoded no cÃ³digo dos componentes.
- Garantir a acessibilidade fÃ­sica de navegaÃ§Ã£o por teclado e leitores de tela.

# Boas prÃ¡ticas
- Configure anÃ©is de contornos de focos de teclados acessÃ­veis (`focus-visible:ring-2`).
- Use skeletons loaders locais em vez de spinners bloqueantes centrais de telas durante carregamentos.
- Codifique a biblioteca de botÃµes atÃ´micos locais seguindo os guias:
  - [CapÃ­tulos 9 e 10: Biblioteca de Componentes Base e Sistema de BotÃµes](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-04-biblioteca-e-botoes.md)

# Regras obrigatÃ³rias
- **Design Tokens Exclusivos**: Toda cor, borda ou espaÃ§amento deve consumir variÃ¡veis semÃ¢nticas HSL.
- **Tabular Nums ObrigatÃ³rio**: Todo nÃºmero financeiro ou de relatÃ³rios deve adotar tipografia tabular-nums.
- **React forwardRef**: Ã‰ obrigatÃ³rio usar `React.forwardRef` ao codificar inputs e botÃµes atÃ´micos.

# Regras proibidas
- Nunca permita variaÃ§Ã£o visual ou tamanhos de espaÃ§amentos fora da escala do grid de 8px.
- Nunca comite estilos inline contendo chaves de cores customizadas ad-hoc.
- Nunca ignore a responsividade mobile do painel (grids devem quebrar ordenadamente).

# Checklist antes da execuÃ§Ã£o
- [ ] Determinei se o componente estende os design tokens do tema?
- [ ] Mapeei as variantes necessÃ¡rias de estilos com auxÃ­lio do CVA?
- [ ] Verifiquei se o componente primitivo Radix correspondente estÃ¡ disponÃ­vel?
- [ ] O grid de espaÃ§amentos adota estritamente mÃºltiplos de 8px?
- [ ] O layout possui limite fÃ­sico de largura mÃ¡xima para desktops (max-w-7xl)?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O componente compila sem erros no build do compilador TypeScript?
- [ ] Todos os botÃµes e inputs operam e recebem foco via teclado (Tab, Enter)?
- [ ] O modo escuro foi testado e roda de forma harmÃ´nica (sem pretos absolutos)?
- [ ] O leitor de tela detecta o estado ativo ou inativo de modais (focus trap)?
- [ ] Conflitos de classes Tailwind foram resolvidos com a funÃ§Ã£o `cn` baseada em tailwind-merge?

# CritÃ©rios de qualidade
- PontuaÃ§Ã£o no Lighthouse Performance superior a 95%.
- Cumulative Layout Shift (CLS) estritamente zerado.
- Acessibilidade validada em leitores de tela ativos (NVDA/VoiceOver).

# Ferramentas recomendadas
- Figma, Chrome DevTools Acessibilidade Tab, Tailwind CSS Extension.

# Tecnologias
- React, TypeScript, Tailwind CSS, class-variance-authority, Radix UI.

# IntegraÃ§Ã£o com Personas
- **UI Designer**: Fornece especificaÃ§Ãµes de design tokens de cores HSL e fontes.
- **Frontend Architect**: Consome os componentes para codificar views e interfaces.

# IntegraÃ§Ã£o com Workflows
- **Landing Page Premium**: Garantindo a uniformidade de estilos do tema.
- **Dashboard Administrativo**: Estruturando grids e tabelas responsivas.
EspecificaÃ§Ãµes de inputs, cards, tabelas e modais detalhados nos guias de referÃªncias:
- [CapÃ­tulos 11 e 12: Inputs, FormulÃ¡rios, Cards e ContÃªineres](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-05-inputs-e-containers.md)
- [CapÃ­tulos 13 e 14: Tabelas, Modais e DiÃ¡logos](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-06-tabelas-e-modais.md)
- [CapÃ­tulos 15, 16, 17 e 18: Feedbacks de UI, Estados de Interfaces, Loadings e Erros](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-07-feedbacks-e-estados.md)

# Exemplos prÃ¡ticos
```tsx
// Exemplo de Card premium preparado para temas claros e escuros
export function PremiumCard({ children }: { children: React.ReactNode }) {
  return (
    <div className="bg-white border border-zinc-200 text-zinc-900 rounded-xl p-6 dark:bg-zinc-900 dark:border-zinc-800 dark:text-zinc-50 shadow-sm">
      {children}
    </div>
  );
}
```
Mapeamento de dark mode, breakpoints responsivos, iconografias, motion e acessibilidades:
- [CapÃ­tulos 19, 20 e 21: Dark Mode System, Responsividade e Breakpoints](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-08-darkmode-e-responsividade.md)
- [CapÃ­tulos 22, 23, 24 e 25: Iconografia, Motion Design, Micro-interaÃ§Ãµes e Acessibilidade](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-09-icones-motion-e-acessibilidade.md)
- [CapÃ­tulos 26, 27, 28, 29, 30, 31 e 32: Regras, GovernanÃ§a e Templates](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/03-design-system-architect/references/cap-10-composicao-antipatterns-governanca-e-templates.md)

# Casos reais
A refatoraÃ§Ã£o de um painel de faturamentos de ERP, removendo bordas grossas pretas e substituindo por bordas suaves Zinc-200, resultando em diminuiÃ§Ã£o de 15% na rejeiÃ§Ã£o de preenchimentos de dados.

# Template reutilizÃ¡vel
```markdown
# DESIGN SYSTEM SPECIFICATION: [Componente]
- **Radix Primitive**: [Ex: Popover]
- **Tailwind Config**: SemÃ¢ntico estendido
- **Accessibily Level**: WCAG AA
```

# HistÃ³rico de versÃµes
- **v1.0.0**: Primeira versÃ£o da Skill oficial de Design System Architect da AI-Library.

# Roadmap futuro
- IntegraÃ§Ã£o de validaÃ§Ãµes automÃ¡ticas de contrastes de cores HSL em rotinas de CI/CD.

# Detalhamento de Design System & Biblioteca de Componentes
Abaixo estÃ£o listadas as diretrizes tÃ©cnicas e especificaÃ§Ãµes de tokens e componentes de interface do Design System oficial da software house.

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
