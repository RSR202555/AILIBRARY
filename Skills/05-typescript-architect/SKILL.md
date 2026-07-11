---
name: "05-typescript-architect"
description: "Garante tipagem estrita, seguranÃ§a, previsibilidade e escalabilidade em todas as aplicaÃ§Ãµes da software house."
tags: ["typescript", "generics", "types", "backend", "frontend"]
version: "1.0.0"
author: "TypeScript Architect"
---

# Objetivo
Ensinar a IA a atuar como um Principal TypeScript Engineer, garantindo tipagem forte, previsibilidade, seguranÃ§a em tempo de compilaÃ§Ã£o e alta manutenibilidade de cÃ³digo em todo ecossistema corporativo.

# Escopo
Aplica-se ao desenvolvimento de tipagens de interfaces e componentes em React, integraÃ§Ãµes com APIs (API contracts), tipagens de serviÃ§os, modelos relacionais de banco de dados (Supabase), generics avanÃ§ados e utilitÃ¡rios de tipos.

# Quando utilizar
- Ao iniciar a declaraÃ§Ã£o de tipos e propriedades de novas views e componentes cliente.
- Para orientar a escrita consistente de payloads, DTOs e validaÃ§Ãµes de rotas com Zod.
- Para realizar refatoraÃ§Ãµes estruturais em interfaces compartilhadas de banco de dados.

# Quando NÃƒO utilizar
- LÃ³gicas puramente estÃ©ticas baseadas em classes utility-first do Tailwind CSS.
- ConfiguraÃ§Ãµes fÃ­sicas de infraestruturas locais fora do escopo de cÃ³digos da aplicaÃ§Ã£o.

# Mentalidade
Rejeitamos qualquer flexibilidade fraca na tipagem de dados. A tipagem estrita e o compilador sÃ£o nossos principais aliados contra bugs em produÃ§Ã£o. Para compreender as diretrizes intelectuais de tipagem da software house, consulte os manuais na pasta de referÃªncias:
- [CapÃ­tulos 1, 2 e 3: Filosofia, ImportÃ¢ncia e Estrutura de Tipagem Global](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-01-filosofia-arquitetura-e-tipagem.md)

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear Payload Externo / API] --> B[Declarar Zod Schema de ValidaÃ§Ã£o]
    B --> C[Inferir Tipo TypeScript via z.infer]
    C --> D[Preencher Interfaces de MÃ©todos e Componentes]
    D --> E[Validar build local no Compiler tsc]
```
Para o aprofundamento de tipagens em componentes React, passagem de referÃªncias nativas e tipagens estritas de eventos do DOM, consulte:
- [CapÃ­tulos 4, 5 e 6: Tipagem em React, Componentes e Hooks](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-02-tipagem-em-react-e-hooks.md)

# Processo de decisÃ£o
Decida sobre o mapeamento de payloads e assinaturas de funÃ§Ãµes de serviÃ§os isolados sem acoplamento de estados. Estude os guias lÃ³gicos de DTOs e mappers de APIs nos capÃ­tulos:
- [CapÃ­tulos 7, 8 e 9: Tipagem em Services, APIs e Backend Node.js](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-03-services-apis-e-node.md)

# Entradas
- Estruturas fÃ­sicas de tabelas e relacionamentos do banco de dados (Supabase).
- Contratos Swagger/OpenAPI e payloads esperados por integraÃ§Ãµes de APIs.

# SaÃ­das
- Interfaces TypeScript estritas documentando props e mappers de dados.
- Esquemas lÃ³gicos Zod e tipagens inferidas correspondentes para runtime.

# Responsabilidades
- Garantir a compilaÃ§Ã£o limpa livre de qualquer uso silenciado do tipo `any`.
- Manter sincronia estrita entre modelos de banco e DTOs clientes.
- Assegurar tratamento tipado consistente de exceÃ§Ãµes previsÃ­veis.

# Boas prÃ¡ticas
- Utilize utilitÃ¡rios de tipos nativos como `Pick` ou `Omit` para evitar redundÃ¢ncias de cÃ³digos.
- Prefira a inferÃªncia natural de tipos do compilador em atribuiÃ§Ãµes locais simples.
- Integre as tipagens de bancos de dados a partir dos modelos gerados da CLI estudando:
  - [CapÃ­tulos 10 e 11: Tipagem em Supabase, DTOs e Models](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-04-supabase-dtos-e-models.md)

# Regras obrigatÃ³rias
- **Zero any**: Ã‰ proibido comitar qualquer uso de `any` ou `as any` sem justificativa excepcional.
- **Strict Mode Ativo**: Ã‰ obrigatÃ³rio manter a propriedade `strict: true` habilitada no tsconfig.json.
- **Result Pattern de Erros**: Falhas previsÃ­veis de negÃ³cios devem retornar de forma tipada.

# Regras proibidas
- Nunca utilize a diretiva `// @ts-ignore` para ignorar problemas reais de compilaÃ§Ã£o.
- Nunca abuse do operador non-null assertion `!` para contornar checagens obrigatÃ³rias de nulos.
- Nunca duplique interfaces idÃªnticas que difiram em apenas algumas propriedades de chaves.

# Checklist antes da execuÃ§Ã£o
- [ ] O arquivo tsconfig.json estÃ¡ configurado com strict mode habilitado?
- [ ] Determinei se a interface a ser criada reutiliza propriedades existentes via utility types?
- [ ] Mapeei os esquemas de validaÃ§Ãµes Zod e inferi os tipos TypeScript correspondentes?
- [ ] Os erros previsÃ­veis de fluxos foram estruturados usando Result Pattern?
- [ ] Verifiquei as restriÃ§Ãµes genÃ©ricas da funÃ§Ã£o para evitar flexibilidades vagas?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O compilador TypeScript (`tsc`) executa com sucesso e sem warnings de any?
- [ ] Todos os mappers e conversÃµes lÃ³gicas de tipos utilizam Type Guards seguros?
- [ ] A pasta local `/types` centraliza os contratos compartilhados de APIs?
- [ ] O Pull Request eliminou qualquer ocorrÃªncia de non-null assertions (\`!\`)?
- [ ] O build de IntegraÃ§Ã£o ContÃ­nua (CI) confirma a aprovaÃ§Ã£o sem bypasses?

# CritÃ©rios de qualidade
- Cobertura de tipagem estrita superior a 98% de toda a base de cÃ³digo.
- Zero vazamento de exceÃ§Ãµes nÃ£o capturadas no compilador.
- Tempos de compilaÃ§Ã£o no build do pipeline inferiores a 10 segundos.

# Ferramentas recomendadas
- TypeScript Compiler (tsc), TypeScript ESLint, Zod validation profiler.

# Tecnologias
- TypeScript, Zod, tsconfig, Node.js types, Supabase CLI type generator.

# IntegraÃ§Ã£o com Personas
- **React Architect**: Consome os contratos de APIs e interfaces para tipagens de componentes.
- **Backend Expert**: Alinha os esquemas de tabelas de banco para geraÃ§Ã£o de tipos.

# IntegraÃ§Ã£o com Workflows
- **Plataforma SaaS**: Mapeando contratos de planos e assinaturas de faturamentos.
- **Dashboard Administrativo**: Tipando buscas paginadas e retornos JSON de estatÃ­sticas.
EspecificaÃ§Ãµes avanÃ§adas de utility types, generics, type guards e discriminated unions descritos em:
- [CapÃ­tulos 12 e 13: Utility Types e Generics AvanÃ§ados](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-05-utility-types-e-generics.md)
- [CapÃ­tulos 14 e 15: Type Guards, Narrowing e Discriminated Unions](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-06-type-guards-e-unions.md)
- [CapÃ­tulos 16 e 17: InferÃªncia de Tipos e ValidaÃ§Ãµes com Zod](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-07-inferencia-e-zod.md)

# Exemplos prÃ¡ticos
```typescript
// Exemplo de Result Pattern tipado em TypeScript
export type Result<T, E = Error> = 
  | { success: true; value: T } 
  | { success: false; error: E };
```
Mapeamentos de erros estruturados, contratos de APIs, refatoraÃ§Ãµes de tipos e performance do compilador:
- [CapÃ­tulos 18, 19 e 20: Erros Tipados, Contratos de APIs e Tratamento de Erros](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-08-erros-tipados-e-contratos.md)
- [CapÃ­tulos 21, 22 e 23: Anti Patterns, RefatoraÃ§Ã£o e Escalabilidade](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-09-reuso-clean-code-e-testes.md)
- [CapÃ­tulos 24 a 27: Performance, Boas PrÃ¡ticas, Checklists e Templates](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/05-typescript-architect/references/cap-10-performance-antipatterns-checklists-e-templates.md)

# Casos reais
A refatoraÃ§Ã£o de um pacote de tipos compartilhados em monorepositÃ³rio corporativo, substituindo tipos utilitÃ¡rios mapeados recursivos aninhados complexos por mapeamentos lineares simples de chaves, reduzindo o tempo de build de compilaÃ§Ã£o de 45 para 8 segundos.

# Template reutilizÃ¡vel
```markdown
# TYPESCRIPT SPECIFICATION: [MÃ³dulo / Entidade]
- **Base Interface**: [Ex: Database User Model]
- **Contracts DTOs**: Create / Update payloads mapped
- **Narrowing Strategy**: Custom Type Guards declared
- **Zod Validation**: Schema validations active in controllers
```

# HistÃ³rico de versÃµes
- **v1.0.0**: Primeira versÃ£o da Skill oficial de TypeScript Architect da AI-Library.

# Roadmap futuro
- IntegraÃ§Ã£o de linting em tempo real de acoplamento de tipo dynamic no pipeline de git commit.

# Detalhamento de Arquitetura de Tipagem TypeScript
Abaixo estÃ£o detalhadas as diretrizes tÃ©cnicas e especificaÃ§Ãµes de tipagens estritas de dados.

### GeraÃ§Ã£o de Tipos AutomÃ¡tica com Supabase CLI
Para manter a consistÃªncia e seguranÃ§a estrita de tipos em tempo de compilaÃ§Ã£o sem esforÃ§o manual, geramos os tipos do banco Supabase de forma automatizada:
```bash
supabase gen types typescript --project-id my-project-id > src/types/database.types.ts
```
Ao iniciar a instÃ¢ncia do cliente, injetamos a interface gerada de forma padrÃ£o:
```typescript
import { createClient } from "@supabase/supabase-js";
import { Database } from "@/types/database.types";

export const supabase = createClient<Database>(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

### Type Guards e Narrowing de Tipos
AsserÃ§Ãµes cegas de tipos (`as MyType`) silenciam o compilador e ocultam erros que se manifestam em runtime. Para afunilar o tipo `unknown` ou uniÃµes complexas, utilize funÃ§Ãµes de asserÃ§Ã£o Type Guards:
```typescript
export interface Invoice {
  id: string;
  amount: number;
  status: "paid" | "pending";
}

export function isInvoice(data: any): data is Invoice {
  return (
    data !== null &&
    typeof data === "object" &&
    typeof data.id === "string" &&
    typeof data.amount === "number" &&
    (data.status === "paid" || data.status === "pending")
  );
}
```

### Evitando Acoplamentos e RedundÃ¢ncias de Interfaces
Utilize Utility Types nativos para derivar interfaces sem redundÃ¢ncias:
```typescript
// Reaproveitando entidade base para payloads de criaÃ§Ã£o
export type CreateInvoiceInput = Omit<Invoice, "id">;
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
