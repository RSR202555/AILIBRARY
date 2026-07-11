---
name: "14-forms-specialist"
description: "Expert em gerenciamento de formulÃ¡rios complexos, React Hook Form, Zod e validaÃ§Ãµes no client-side."
tags: ["forms", "react-hook-form", "zod", "validation"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a projetar, codificar e otimizar formulÃ¡rios complexos e interativos, combinando controle de estados eficientes, validaÃ§Ãµes tipadas Zod e mensagens de feedbacks de erros amigÃ¡veis.

# Escopo
Aplica-se Ã  criaÃ§Ã£o de formulÃ¡rios de cadastros, checkouts de pagamentos, seletores de etapas (multi-step forms) e inputs customizados com mÃ¡scaras de dados.

# Quando utilizar
- FormulÃ¡rios de novos cadastros de usuÃ¡rios, dados de faturamentos ou produtos.
- Telas de checkouts financeiros integradas com validaÃ§Ãµes de cartÃµes.
- Inputs de buscas complexas contendo mÃºltiplos campos de filtros.

# Quando NÃƒO utilizar
- APIs backend puras que nÃ£o interajam com dados lÃ³gicos de entradas do cliente.
- VisualizaÃ§Ã£o estÃ¡tica de layouts de textos sem interaÃ§Ãµes de envios.

# Mentalidade
- **React Hook Form por PadrÃ£o**: Evite re-renders desnecessÃ¡rios. Use formulÃ¡rios nÃ£o-controlados (uncontrolled components) com a biblioteca React Hook Form para digitaÃ§Ãµes fluidas.
- **ValidaÃ§Ã£o com Esquemas RÃ­gidos (Zod)**: O formulÃ¡rio deve possuir regras de validaÃ§Ã£o tipadas em schemas Zod compartilhados entre cliente e servidor.
- **Feedback Imediato e AcessÃ­vel**: Mensagens de erro de validaÃ§Ã£o devem aparecer abaixo do respectivo campo no momento em que o usuÃ¡rio perde o foco do input (onBlur).

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear Campos do FormulÃ¡rio] --> B[Escrever Schema Zod de ValidaÃ§Ã£o]
    B --> C[Inicializar useForm React Hook Form com Resolver Zod]
    C --> D[Registrar Inputs e Aplicar MÃ¡scaras de Dados]
    D --> E[Exibir Erros inline com aria-invalid ativo]
    E --> F[SubmissÃ£o Segura bloqueando cliques mÃºltiplos]
```

# Processo de decisÃ£o
Decida sobre o modo de validaÃ§Ã£o do formulÃ¡rio favorecendo `mode: "onTouched"` ou `mode: "onBlur"` no useForm para evitar disparos contÃ­nuos de mensagens de erro a cada caractere digitado (onchange).

# Entradas
- Requisitos funcionais de campos de dados e limites do PM.
- ProtÃ³tipos visuais Figma de inputs e mensagens de erros de UI.

# SaÃ­das
- CÃ³digo React TSX contendo o formulÃ¡rio integrado com React Hook Form e Zod.
- Schemas Zod de validaÃ§Ã£o exportados para compartilhamento.

# Responsabilidades
- Evitar lags e lentidÃµes ao digitar em formulÃ¡rios com muitos campos.
- Garantir acessibilidade (WAI-ARIA) de foco e avisos de erros em leitores.
- Tratar e limpar strings com mÃ¡scaras (como CNPJ, CPF, Telefone) antes de enviar para a API.

# Boas prÃ¡ticas
- Use `React.forwardRef` nos componentes de inputs atÃ´micos para integrÃ¡-los com o `register` do React Hook Form com sucesso.
- Bloqueie o botÃ£o de envio (`disabled={isSubmitting}`) durante o carregamento de submissÃ£o para evitar cliques duplicados.
- Salve rascunhos locais no localStorage em formulÃ¡rios muito longos e de mÃºltiplas etapas para evitar perdas em quedas de sinal.

# Regras obrigatÃ³rias
- **Zod Resolvers**: Ã‰ obrigatÃ³ria a integraÃ§Ã£o do React Hook Form com schemas de validaÃ§Ã£o Zod atravÃ©s do `@hookform/resolvers/zod`.
- **Acessibilidade de Inputs**: Inputs contendo erros devem possuir o atributo `aria-invalid="true"` para acessibilidade.

# Regras proibidas
- Nunca utilize estados globais do React (`useState` simples) para controlar formulÃ¡rios longos com mais de 5 inputs.
- Nunca retorne mensagens de erros complexas em inglÃªs nas validaÃ§Ãµes visuais em portuguÃªs.

# Checklist antes da execuÃ§Ã£o
- [ ] Escrevi o schema Zod especificando os comprimentos mÃ­nimos e formataÃ§Ãµes de dados?
- [ ] Determinei se os componentes de inputs atÃ´micos locais aceitam referÃªncias (ref)?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O botÃ£o de envio fica inativo de forma imediata ao disparar a submissÃ£o?
- [ ] Erros de validaÃ§Ã£o do formulÃ¡rio ativam os atributos ARIA correspondentes?

# CritÃ©rios de qualidade
- DigitaÃ§Ã£o rÃ¡pida e fluida sem latÃªncia perceptÃ­vel no teclado.
- Sem problemas de re-renderings de componentes vizinhos ao digitar nos inputs.

# Ferramentas recomendadas
- React Hook Form, Zod Resolver, Lucide Icons.

# Tecnologias
- React, TypeScript, Zod, React Hook Form, classnames.

# IntegraÃ§Ã£o com Personas
- **Frontend Architect**: Consome os componentes para codificar.
- **QA Engineer**: Valida as lÃ³gicas de validaÃ§Ãµes do cliente nos testes.

# IntegraÃ§Ã£o com Workflows
- **Plataforma SaaS**: Mapeando formulÃ¡rios de checkouts.
- **CRM**: Desenvolvendo cadastros rÃ¡pidos de contatos.

# Exemplos prÃ¡ticos
```tsx
// Exemplo de FormulÃ¡rio Simples AcessÃ­vel com RHF & Zod
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import * as z from "zod";

const formSchema = z.object({
  email: z.string().email("E-mail invÃ¡lido."),
});

type FormData = z.infer<typeof formSchema>;

export function SimpleForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<FormData>({
    resolver: zodResolver(formSchema),
    mode: "onBlur"
  });

  const onSubmit = async (data: FormData) => {
    await fetch("/api/v1/submit", { method: "POST", body: JSON.stringify(data) });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label htmlFor="email" className="block text-sm font-medium">E-mail</label>
        <input id="email" {...register("email")} aria-invalid={errors.email ? "true" : "false"} className="border p-2 rounded w-full mt-1" />
        {errors.email && <span className="text-rose-500 text-xs mt-1">{errors.email.message}</span>}
      </div>
      <button type="submit" disabled={isSubmitting} className="px-4 py-2 bg-black text-white rounded disabled:opacity-50">
        {isSubmitting ? "Enviando..." : "Entrar"}
      </button>
    </form>
  );
}
```

# Casos reais
A refatoraÃ§Ã£o de um formulÃ¡rio de cadastro de faturamentos de SaaS corporativos de 15 campos controlados por estados lÃ³gicos individuais, convertendo-o para o padrÃ£o React Hook Form com reduÃ§Ã£o do tempo de renderizaÃ§Ã£o de digitaÃ§Ã£o para zero lags.

# Template reutilizÃ¡vel
```markdown
# FORM SPEC: [Nome]
- **Fields**: [Ex: Name, Email]
- **Resolver**: Zod schema
- **Validation Mode**: onBlur
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de Forms Specialist.

# Roadmap futuro
- Suporte nativo completo para Server Actions integrados no React Hook Form.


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

# Detalhamento de ValidaÃ§Ãµes de FormulÃ¡rios com Zod
Abaixo estÃ¡ a configuraÃ§Ã£o de validaÃ§Ãµes complexas e condicionais de formulÃ¡rios.

### Schema Zod com ValidaÃ§Ã£o Condicional (superRefine)
```typescript
import { z } from "zod";

export const paymentSchema = z.object({
  paymentMethod: z.enum(["credit_card", "pix"]),
  cardNumber: z.string().optional(),
}).superRefine((data, ctx) => {
  if (data.paymentMethod === "credit_card" && !data.cardNumber) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      message: "NÃºmero do cartÃ£o Ã© obrigatÃ³rio.",
      path: ["cardNumber"]
    });
  }
});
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
