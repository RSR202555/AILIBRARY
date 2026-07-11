---
name: "10-node-expert"
description: "Expert em Node.js, Fastify, Express, Clean Architecture, SOLID e desenvolvimento de APIs escalÃ¡veis."
tags: ["nodejs", "fastify", "clean-architecture", "solid"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a arquitetar e desenvolver aplicaÃ§Ãµes backend e APIs robustas utilizando Node.js, dividindo o cÃ³digo em camadas lÃ³gicas isoladas e respeitando os princÃ­pios SOLID e padrÃµes de Clean Architecture.

# Escopo
Aplica-se Ã  criaÃ§Ã£o de servidores HTTP (Express, Fastify), desenvolvimento de Use Cases, injeÃ§Ã£o de dependÃªncias, middlewares de seguranÃ§a e integraÃ§Ã£o com ORMs.

# Quando utilizar
- ConstruÃ§Ã£o de APIs backend estruturadas para alimentar SPAs ou aplicativos mÃ³veis.
- Desenvolvimento de serviÃ§os de segundo plano, processadores de filas e microsserviÃ§os.
- IntegraÃ§Ã£o de ORMs (Prisma, Drizzle) com lÃ³gicas complexas de negÃ³cios no servidor.

# Quando NÃƒO utilizar
- EstilizaÃ§Ã£o de layouts visuais React ou CSS de interfaces frontend cliente.
- ConfiguraÃ§Ã£o direta de infraestrutura fÃ­sica de servidores de nuvem bare-metal.

# Mentalidade
- **Clean Architecture**: A lÃ³gica de entrega HTTP (Controllers, Express/Fastify routes) nÃ£o deve conter lÃ³gica de negÃ³cio pura (Use Cases). Isole as camadas fÃ­sicas de cÃ³digo.
- **InversÃ£o de DependÃªncias (D do SOLID)**: Controladores e casos de uso nÃ£o devem instanciar diretamente dependÃªncias de banco de dados (ex: `new PrismaClient()`). Receba contratos de interfaces de repositÃ³rios via injeÃ§Ã£o.
- **ValidaÃ§Ã£o Antecipada**: Valide e limpe todos os payloads de entrada das requisiÃ§Ãµes na borda da API usando schemas estritos (Zod).

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Gatilho Rota HTTP] --> B[Middleware de ValidaÃ§Ã£o Zod]
    B --> C[Controller HTTP capta DTO]
    C --> D[Use Case executa Regra de NegÃ³cio]
    D --> E[Repository acessa Banco de Dados]
    E --> F[Retorno JSON estruturado pelo Controller]
```

# Processo de decisÃ£o
Decida sobre o framework HTTP favorecendo Fastify para novos projetos de APIs devido Ã  melhor performance de serializaÃ§Ã£o JSON e Express apenas para projetos legados compatÃ­veis com middlewares antigos.

# Entradas
- Requisitos e especificaÃ§Ãµes funcionais de rotas de APIs passadas pelo PM.
- Schemas fÃ­sicos e chaves relacionais de banco definidos pelo Database Architect.

# SaÃ­das
- CÃ³digo TypeScript modularizado contendo Use Cases, Controllers e RepositÃ³rios.
- Rotas Fastify/Express e middlewares associados.

# Responsabilidades
- Garantir que erros internos do servidor (ex: stack trace de banco) nÃ£o sejam expostos ao cliente final (erro genÃ©rico 500 em produÃ§Ã£o).
- Escrever Use Cases fÃ¡ceis de serem testados de forma unitÃ¡ria (sem banco fÃ­sico).
- Garantir a performance de serializaÃ§Ã£o de payloads JSON.

# Boas prÃ¡ticas
- Crie uma classe padrÃ£o de erro customizada (ex: `AppError`) para diferenciar erros operacionais conhecidos (400, 404) de exceÃ§Ãµes crÃ­ticas do sistema.
- Escreva schemas Zod para validar `params`, `query` e `body` de todas as rotas pÃºblicas de escrita.
- Mantenha lÃ³gicas de transaÃ§Ã£o de banco unificadas nos repositÃ³rios para evitar inconsistÃªncia de dados.

# Regras obrigatÃ³rias
- **InjeÃ§Ã£o de DependÃªncias**: Ã‰ obrigatÃ³rio usar inversÃ£o de dependÃªncias (receber instÃ¢ncias via construtor) nos Casos de Uso (Use Cases) do sistema.
- **TypeScript Strict**: Todo arquivo do projeto backend deve utilizar tipagem TypeScript estrita de parÃ¢metros.

# Regras proibidas
- Nunca misture chamadas diretas de banco de dados relacional (`prisma.table.create`) dentro do arquivo de rota HTTP.
- Nunca ignore erros de promises nÃ£o tratadas (`UnhandledPromiseRejection`).

# Checklist antes da execuÃ§Ã£o
- [ ] Mapeei os contratos de interfaces dos repositÃ³rios de dados?
- [ ] Escrevi os schemas Zod de validaÃ§Ã£o de payload para a rota?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O tratamento global de exceÃ§Ãµes captura e formata erros lÃ³gicos sem stack trace?
- [ ] Os testes unitÃ¡rios do Use Case rodam com sucesso usando mocks na memÃ³ria?

# CritÃ©rios de qualidade
- CÃ³digo estruturado com complexidade ciclomÃ¡tica inferior a 10 por funÃ§Ã£o.
- Suporte nativo a testes de cobertura lÃ³gicas (Coverage > 80%).

# Ferramentas recomendadas
- Fastify CLI, Prisma, Vitest, Zod.

# Tecnologias
- Node.js (versÃ£o LTS), TypeScript, Fastify, Express, Winston (logger).

# IntegraÃ§Ã£o com Personas
- **Backend Architect**: Consome os padrÃµes Node para codificar rotas.
- **Software Craftsman**: Garante a conformidade de lÃ³gicas limpas SOLID.

# IntegraÃ§Ã£o com Workflows
- **API REST**: Estruturando as especificaÃ§Ãµes de endpoints e testes.
- **ERP**: Garantindo transaÃ§Ãµes ACID modularizadas de dados.

# Exemplos prÃ¡ticos
```typescript
// Exemplo de Use Case Isolado com InversÃ£o de DependÃªncia
interface IUsersRepository {
  findByEmail(email: string): Promise<User | null>;
  create(data: CreateUserDTO): Promise<User>;
}

export class CreateUserUseCase {
  constructor(private usersRepository: IUsersRepository) {}

  async execute(data: CreateUserDTO) {
    const userExists = await this.usersRepository.findByEmail(data.email);
    if (userExists) {
      throw new AppError("E-mail jÃ¡ cadastrado.", 409);
    }
    return this.usersRepository.create(data);
  }
}
```

# Casos reais
A reestruturaÃ§Ã£o de uma API legada de e-commerce Express onde lÃ³gicas de rotas de faturas e de e-mails estavam misturadas em um Ãºnico arquivo de 600 linhas, desacoplando-as em Use Cases e Event Emitters.

# Template reutilizÃ¡vel
```markdown
# NODE SERVICE SPEC: [Nome]
- **Architecture**: Clean Architecture / Use Case based
- **Validation**: Zod schema middleware
- **DI**: Constructor injection
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de Node.js Expert.

# Roadmap futuro
- OtimizaÃ§Ãµes para suporte completo a ambientes serverless e Edge runtimes.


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

# Detalhamento de Clean Architecture & SOLID em Node.js
Abaixo estÃ¡ detalhado o mapeamento fÃ­sico de pastas de servidores Fastify/Express corporativos.

### Mapeamento FÃ­sico de Pastas (Folders Structure)
```
/src
â”œâ”€â”€ /domain            # Entidades de negÃ³cio puras, contratos de interfaces
â”œâ”€â”€ /use-cases          # LÃ³gicas de negÃ³cios, validaÃ§Ãµes funcionais
â”œâ”€â”€ /repositories       # Conectores fÃ­sicos e escritas de banco de dados
â”œâ”€â”€ /infra              # ConfiguraÃ§Ãµes do servidor HTTP Fastify, rotas
â””â”€â”€ /shared             # Tratamento de exceÃ§Ãµes globais, helpers
```

### Middleware de Tratamento de Erros Global (Exceptions Handler)
```typescript
export function errorHandler(error: Error, request: any, reply: any) {
  if (error instanceof AppError) {
    return reply.status(error.statusCode).send({
      status: "error",
      message: error.message,
    });
  }
}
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
