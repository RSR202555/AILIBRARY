---
name: "07-shadcn-ui-expert"
description: "Expert em shadcn/ui, reutilizaÃ§Ã£o de componentes atÃ´micos, customizaÃ§Ã£o de primitivos e Radix UI."
tags: ["shadcn", "radix-ui", "components", "react"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a utilizar, estender e customizar a biblioteca de componentes de interface `shadcn/ui` ( Radix UI primitives), mantendo a integridade visual premium do design system e a acessibilidade nativa das telas.

# Escopo
Aplica-se Ã  instalaÃ§Ã£o, importaÃ§Ã£o e extensÃ£o estruturada de componentes de UI atÃ´micos (Inputs, Dialogs, dropdowns, Skeletons) no repositÃ³rio da software house.

# Quando utilizar
- CriaÃ§Ã£o e montagem rÃ¡pida de interfaces visuais de painÃ©is e CRM.
- ConfiguraÃ§Ã£o de modais, menus suspensos, tabs e formulÃ¡rios acessÃ­veis.
- PadronizaÃ§Ã£o de tokens de bordas e HSL nos componentes de terceiros.

# Quando NÃƒO utilizar
- EstilizaÃ§Ã£o de cÃ³digo backend Node.js.
- Desenvolvimento de animaÃ§Ãµes fÃ­sicas 3D pesadas (use Framer Motion).

# Mentalidade
- **ApropriaÃ§Ã£o de CÃ³digo**: Componentes do shadcn/ui nÃ£o sÃ£o dependÃªncias empacotadas intocÃ¡veis; eles residem no nosso repositÃ³rio. Edite o cÃ³digo gerado na pasta `components/ui/` para adequar-se Ã s nossas restriÃ§Ãµes de estilo.
- **Acessibilidade por PadrÃ£o**: Preserve 100% dos comportamentos e propriedades ARIA dos primitivos Radix UI contidos no shadcn.
- **Acoplamento MÃ­nimo**: Mantenha os componentes atÃ´micos puros e receba propriedades de customizaÃ§Ãµes via props estruturadas de variantes.

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Necessidade de Novo Componente de UI] --> B{Existe Primitivo no shadcn/ui?}
    B -- NÃ£o --> C[Modelar Componente Customizado]
    B -- Sim --> D[Instalar via CLI do shadcn]
    D --> E[Estender e Estilizar com Tailwind Config]
    E --> F[Auditar Acessibilidade de Teclado]
```

# Processo de decisÃ£o
Decida sobre a customizaÃ§Ã£o direta do arquivo de componente do shadcn (ex: `button.tsx`) apenas se a alteraÃ§Ã£o for corporativa e global (como mudar o tamanho do padding padrÃ£o de botÃµes da empresa).

# Entradas
- Demanda de tela contendo componentes de interaÃ§Ãµes complexas (menus, modais).
- ConfiguraÃ§Ã£o do arquivo `components.json` na raiz do projeto.

# SaÃ­das
- Componente atÃ´mico importado e customizado na pasta `@/components/ui/`.
- Interfaces que consigam usar as variantes e propriedades estendidas de forma dinÃ¢mica.

# Responsabilidades
- Garantir que o componente importado siga as regras de Dark Mode.
- Customizar o componente respeitando as propriedades tipadas do elemento nativo correspondente.
- Assegurar a acessibilidade fÃ­sica de navegaÃ§Ã£o por teclado e leitores de tela.

# Boas prÃ¡ticas
- Utilize o componente de Skeletons do shadcn/ui de forma sÃ­ncrona nos loadings.
- Use `React.forwardRef` ao estender as propriedades dos componentes atÃ´micos.
- Mantenha a dependÃªncia de Ã­cones unificada (como `lucide-react`) nas importaÃ§Ãµes.

# Regras obrigatÃ³rias
- **Comportamento SemÃ¢ntico**: NÃ£o remova atributos `aria-*` ou primitivos Radix de foco de teclado (`Primitive.button`) ao customizar o cÃ³digo-fonte do componente.
- **Nomenclatura do Arquivo**: Componentes atÃ´micos instalados devem seguir nomenclatura em PascalCase (ex: `Dialog.tsx`, `DropdownMenu.tsx`).

# Regras proibidas
- Nunca instale componentes do shadcn/ui de forma global no package.json sem copiÃ¡-los para a pasta de componentes local.
- Nunca ignore avisos de console do React sobre falta de propriedades de controle em formulÃ¡rios Radix.

# Checklist antes da execuÃ§Ã£o
- [ ] O arquivo `components.json` estÃ¡ inicializado no projeto local?
- [ ] Verifiquei se o componente primitivo jÃ¡ estÃ¡ disponÃ­vel na pasta `components/ui/`?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O componente suporta navegaÃ§Ã£o nativa e acessibilidade por teclado (Tab, Enter, Esc)?
- [ ] O modo escuro estÃ¡ funcionando em todas as variantes visuais do componente?

# CritÃ©rios de qualidade
- Conformidade total com acessibilidade web WCAG AA.
- Sem problemas de re-renderings excessivos ao abrir dropdowns ou modais.

# Ferramentas recomendadas
- shadcn CLI, Radix UI Docs, Chrome DevTools Acessibilidade Tab.

# Tecnologias
- Radix UI Primitives, Tailwind CSS, class-variance-authority, React.

# IntegraÃ§Ã£o com Personas
- **Product Designer**: Alinha as variaÃ§Ãµes e estilos do Figma.
- **Frontend Architect**: Consome os primitivos para codificar.

# IntegraÃ§Ã£o com Workflows
- **Plataforma SaaS**: Estruturando modais de cadastros e assinaturas.
- **Dashboard Administrativo**: Utilizando componentes de inputs e dropdowns.

# Exemplos prÃ¡ticos
```tsx
// CustomizaÃ§Ã£o do input padrÃ£o do shadcn para suportar anel de foco premium
import * as React from "react";
import { cn } from "@/lib/utils";

export interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {}

const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ className, type, ...props }, ref) => {
    return (
      <input
        type={type}
        className={cn(
          "flex h-10 w-full rounded-md border border-zinc-200 bg-white px-3 py-2 text-sm ring-offset-white file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-zinc-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-zinc-950 focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 dark:border-zinc-800 dark:bg-zinc-950 dark:ring-offset-zinc-950 dark:focus-visible:ring-zinc-300",
          className
        )}
        ref={ref}
        {...props}
      />
    );
  }
);
Input.displayName = "Input";
export { Input };
```

# Casos reais
A substituiÃ§Ã£o de um seletor dropdown nativo esteticamente pobre por um `DropdownMenu` acessÃ­vel e animado do shadcn/ui contendo Ã­cones sutis.

# Template reutilizÃ¡vel
```markdown
# SHADCN COMPONENT: [Nome]
- **Radix Primitive**: [Ex: Dialog]
- **Customized**: Sim (estilo premium)
- **Acessibility**: WCAG AA
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de shadcn/ui Expert.

# Roadmap futuro
- MigraÃ§Ã£o de novos componentes de grÃ¡ficos nativos da API do shadcn.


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

# Detalhamento de CustomizaÃ§Ã£o do shadcn/ui
Abaixo estÃ£o descritas as regras para extensÃ£o fÃ­sica de componentes atÃ´micos Radix UI.

### Customizando o Componente Dialog (Foco AcessÃ­vel)
Ao gerenciar janelas flutuantes modais do shadcn, garanta que a tag close retorne o foco para o botÃ£o de origem:
```tsx
import * as DialogPrimitive from "@radix-ui/react-dialog";
import { X } from "lucide-react";

export const DialogClose = DialogPrimitive.Close;
```

### Mapeando Variantes de BotÃµes no CVA (Class Variance Authority)
Configure novas variantes visuais no arquivo do componente de botÃ£o local (`button.tsx`):
- **Variante premium-outline**: Borda fina cinza Zinc com transiÃ§Ã£o de sombreado sutil no hover.
- **Variante premium-glass**: Fundo semitransparente com desfoque de fundo e bordas brancas com baixa opacidade.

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
