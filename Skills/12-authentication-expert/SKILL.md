---
name: "12-authentication-expert"
description: "Expert em seguranÃ§a de acessos, autenticaÃ§Ãµes JWT, OAuth, RBAC, Refresh Tokens e sessÃµes seguras."
tags: ["authentication", "jwt", "oauth", "security"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a projetar, codificar e gerenciar fluxos de autenticaÃ§Ã£o e autorizaÃ§Ã£o robustos e impenetrÃ¡veis, combinando criptografia forte, tokens de curta duraÃ§Ã£o, rotas seguras e controle de permissÃµes baseados em papÃ©is (RBAC).

# Escopo
Aplica-se Ã  criaÃ§Ã£o de middlewares de seguranÃ§a de APIs, gerenciamento de tokens JWT (assinatura e validaÃ§Ãµes), fluxos de Refresh Tokens, integraÃ§Ãµes OAuth e controles RBAC.

# Quando utilizar
- ProteÃ§Ã£o e controle de acessos em Ã¡reas logadas de plataformas e SaaS.
- IntegraÃ§Ã£o de logins rÃ¡pidos de redes sociais de terceiros (OAuth 2.0).
- ConfiguraÃ§Ã£o de nÃ­veis de privilÃ©gios (RBAC) de rotas administrativas e financeiras.

# Quando NÃƒO utilizar
- Landing pages promocionais ou sites estÃ¡ticos puramente pÃºblicos.
- ValidaÃ§Ãµes puras de layout CSS ou componentes visuais atÃ´micos.

# Mentalidade
- **Zero Trust (Bloqueie Tudo)**: Toda rota deve iniciar trancada por padrÃ£o, exigindo assinatura digital JWT vÃ¡lida, a menos que seja publicamente documentada.
- **Tokens Curtos & Refresh Seguros**: Access Tokens devem expirar rÃ¡pido (ex: 15 minutos). Refresh Tokens devem ser salvos em cookies HTTP-only seguros e rotacionados a cada renovaÃ§Ã£o.
- **Isolamento de privilÃ©gios**: Valide a permissÃ£o (RBAC) do usuÃ¡rio no servidor antes de ler ou mutar qualquer informaÃ§Ã£o de dados confidenciais do banco.

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Recebe RequisiÃ§Ã£o com Bearer Token] --> B{Assinatura JWT Ã© VÃ¡lida?}
    B -- NÃ£o --> C[Retornar HTTP 401 Unauthorized]
    B -- Sim --> D{Token Expirou?}
    D -- Sim --> E[Solicitar Silent Refresh Token]
    D -- NÃ£o --> F{UsuÃ¡rio Possui Role RBAC NecessÃ¡rio?}
    F -- NÃ£o --> G[Retornar HTTP 403 Forbidden]
    F -- Sim --> H[Aprovar Middleware e Processar Rota]
```

# Processo de decisÃ£o
Decida sobre o salvamento de tokens locais no navegador salvando o Access Token na memÃ³ria do estado JavaScript (para evitar ataques XSS) e o Refresh Token exclusivamente em cookie HttpOnly com as tags `Secure` e `SameSite=Strict`.

# Entradas
- Payloads de login, registros e tokens enviados em cabeÃ§alhos HTTP (`Authorization: Bearer <token>`).
- Matriz de cargos e permissÃµes do Product Manager.

# SaÃ­das
- Middlewares de autenticaÃ§Ã£o Fastify/Express tipados TypeScript.
- Rotas e lÃ³gicas lÃ³gicas de geraÃ§Ã£o e validaÃ§Ãµes de assinaturas de tokens JWT.

# Responsabilidades
- Garantir a expiraÃ§Ã£o e revogaÃ§Ã£o dinÃ¢mica de tokens de sessÃµes invÃ¡lidas.
- Evitar que dados sensÃ­veis de usuÃ¡rios (senhas, segredos) vazem em payloads de JSON.
- Proteger rotas contra sequestros de sessÃµes (Session Hijacking) e ataques XSS/CSRF.

# Boas prÃ¡ticas
- Hasheie senhas de usuÃ¡rios usando Argon2id ou bcrypt com fator de custo mÃ­nimo de 12 e salteamento (salt) dinÃ¢mico.
- Use bibliotecas criptogrÃ¡ficas recomendadas de mercado (ex: `jsonwebtoken`, `jose`).
- Limite as origens e destinos do CORS para impedir acessos de scripts maliciosos de terceiros.

# Regras obrigatÃ³rias
- **HttpOnly Cookies**: Refresh Tokens devem ser armazenados estritamente em cookies com as propriedades `HttpOnly`, `Secure` e `SameSite=Strict`.
- **Prepared Signatures**: A chave secreta de assinatura JWT deve ser mantida oculta em variÃ¡veis de ambiente confidenciais na nuvem (nunca no cÃ³digo).

# Regras proibidas
- Nunca salve dados altamente sensÃ­veis (como senhas brutas ou saldos contÃ¡beis) dentro da carga Ãºtil (payload) do token JWT.
- Nunca utilize algoritmos de criptografia obsoletos (ex: MD5, SHA-1) para validaÃ§Ãµes de seguranÃ§a.

# Checklist antes da execuÃ§Ã£o
- [ ] O banco de dados adota Argon2id ou bcrypt para senhas de clientes?
- [ ] As variÃ¡veis secretas de assinatura JWT estÃ£o configuradas no ambiente local?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O token JWT expira no tempo estipulado?
- [ ] O cookie de Refresh Token estÃ¡ configurado com a propriedade HttpOnly no navegador?

# CritÃ©rios de qualidade
- Conformidade total com a matriz de seguranÃ§a OWASP.
- Chaves de assinaturas JWT seguras geradas por geradores de alta entropia.

# Ferramentas recomendadas
- jose / jsonwebtoken, bcrypt, OWASP ZAP (scanner de seguranÃ§a).

# Tecnologias
- JSON Web Tokens (JWT), OAuth 2.0 specs, Node.js authentication protocols.

# IntegraÃ§Ã£o com Personas
- **Security Engineer**: Valida as lÃ³gicas de criptografias e acessos.
- **Backend Architect**: Consome os middlewares para trancar rotas.

# IntegraÃ§Ã£o com Workflows
- **Plataforma SaaS**: Estruturando cadastros e Ã¡reas logadas.
- **Sistema Financeiro**: Garantindo acessos restritos Serializable.

# Exemplos prÃ¡ticos
```typescript
// Middleware de AutenticaÃ§Ã£o Fastify JWT
import { FastifyRequest, FastifyReply } from "fastify";
import jwt from "jsonwebtoken";

export async function authMiddleware(request: FastifyRequest, reply: FastifyReply) {
  try {
    const authHeader = request.headers.authorization;
    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return reply.status(401).send({ error: "Token ausente." });
    }
    const token = authHeader.split(" ")[1];
    const decoded = jwt.verify(token, process.env.JWT_SECRET as string);
    request.user = decoded; // Injeta usuÃ¡rio autenticado no request
  } catch (err) {
    return reply.status(401).send({ error: "Token invÃ¡lido ou expirado." });
  }
}
```

# Casos reais
A refatoraÃ§Ã£o de uma aplicaÃ§Ã£o SaaS que guardava o Access Token no localStorage (exposta a ataques XSS de roubos de tokens), convertendo a arquitetura para o padrÃ£o de cookies HttpOnly rotacionados.

# Template reutilizÃ¡vel
```markdown
# AUTH SPEC: [Fluxo]
- **Access Token**: JWT, exp: 15m (InMemory)
- **Refresh Token**: Cookie HttpOnly, Secure, SameSite=Strict
- **Password Hash**: Argon2id
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de Authentication Expert.

# Roadmap futuro
- IntegraÃ§Ã£o nativa e suporte a logins sem senhas (Passkeys / WebAuthn).


# Detalhamento de Tokens JWT & Refresh Tokens
Abaixo estÃ¡ descrita a lÃ³gica de seguranÃ§a e criptografia de senhas no servidor.

### ConfiguraÃ§Ã£o de Cookies Seguros para Refresh Tokens
Ao renovar o token de sessÃ£o do usuÃ¡rio no controlador HTTP Fastify, devolva o cookie com os atributos recomendados de seguranÃ§a:
`	ypescript
reply.setCookie("refreshToken", token, {
  path: "/",
  secure: true,
  httpOnly: true,
  sameSite: "strict",
  maxAge: 60 * 60 * 24 * 7 // 7 dias
});
`

### ValidaÃ§Ã£o de Senha com Salt FÃ­sico (bcrypt)
`	ypescript
import bcrypt from "bcrypt";

export async function hashPassword(password: string): Promise<string> {
  const saltRounds = 12;
  return bcrypt.hash(password, saltRounds);
}
`
"@

  "13-dashboard-specialist" = @"

# Detalhamento de Componentes AnalÃ­ticos & GrÃ¡ficos
Abaixo estÃ¡ o modelo de carregamento dinÃ¢mico de grÃ¡ficos e sincronizaÃ§Ã£o de buscas na URL.

### Sincronizando Filtros de Dashboard na URL (Next.js)
`	ypescript
"use client"

import { useRouter, usePathname, useSearchParams } from "next/navigation";

export function DateFilter() {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();
}
`
"@

  "14-forms-specialist" = @"

# Detalhamento de ValidaÃ§Ãµes de FormulÃ¡rios com Zod
Abaixo estÃ¡ a configuraÃ§Ã£o de validaÃ§Ãµes complexas e condicionais de formulÃ¡rios.

### Schema Zod com ValidaÃ§Ã£o Condicional (superRefine)
`	ypescript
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
`
"@

  "15-seo-specialist" = @"

# Detalhamento de SEO TÃ©cnico & JSON-LD Struct
Abaixo estÃ¡ o script de injeÃ§Ã£o de FAQPage Schema.org em formato JSON-LD.

### Injetando JSON-LD de FAQPage em Next.js App Router
`	sx
export function FAQSchema() {
  const schema = {
    "@context": "https://schema.org",
    "@type": "FAQPage",
    "mainEntity": [
      {
        "@type": "Question",
        "name": "Como funciona a consultoria?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Nossa consultoria de treinos funciona de forma 100% online."
        }
      }
    ]
  };
}
`
"@

  "16-performance-specialist" = @"

# Detalhamento de MÃ©tricas Core Web Vitals & Caches
Abaixo estÃ¡ descrita a lÃ³gica de compressÃ£o e caching HTTP no servidor.

### CompactaÃ§Ã£o de Respostas com Brotli Compression (Fastify)
`	ypescript
import fastify from "fastify";
import compress from "@fastify/compress";

const app = fastify();
`

### Cache DistribuÃ­do com Redis
`	ypescript
import { createClient } from "redis";
const redis = createClient();
`
"@

  "17-accessibility-specialist" = @"

# Detalhamento de Acessibilidade Web & WAI-ARIA
Abaixo estÃ£o descritas as regras de controle de foco de teclado (Focus Trap) em modais.

### Implementando Focus Trap em Modais React
Certifique-se de que ao abrir um modal flutuante, o foco do teclado fique confinado dentro do contÃªiner, impedindo a navegaÃ§Ã£o de elementos ocultos de segundo plano (usando Radix Primitive):
`	sx
import * as DialogPrimitive from "@radix-ui/react-dialog";
`
"@

  "18-documentation-specialist" = @"

# Detalhamento de RedaÃ§Ã£o TÃ©cnica & DiagramaÃ§Ãµes
Abaixo estÃ¡ o padrÃ£o de escrita e diagramaÃ§Ã£o de processos de engenharia com Mermaid.

### Diagrama de SequÃªncia de ComunicaÃ§Ã£o de MicrosserviÃ§os
`mermaid
sequenceDiagram
    participant WebApp as AplicaÃ§Ã£o Web
    participant Server as Servidor Fastify
    participant DB as Supabase PostgreSQL
`
"@

  "19-code-review-specialist" = @"

# Detalhamento de PadrÃµes de RefatoraÃ§Ã£o & Clean Code
Abaixo estÃ£o descritas as regras de auditoria e refatoraÃ§Ã£o de condicionais encadeadas.

### Substituindo Ãrvores de if-else por Mapeamento (Strategy Pattern)
Evite aninhamento de condicionais complexas que prejudiquem a legibilidade e manutenibilidade do cÃ³digo:
`	ypescript
// Antes:
function getDiscount(userType: string) {
  if (userType === "premium") return 0.2;
  else if (userType === "vip") return 0.3;
  else return 0.0;
}
`
"@

  "20-rian-dev-workflow" = @"

# Detalhamento do Fluxo Operacional de Rian Dev
Abaixo estÃ¡ o padrÃ£o estrito de desenvolvimento de novas funcionalidades e marcos de entregas.

### Ordem de Prioridades de Rian em Sprints
1. **Arquitetura (Database & API Contracts)**: Modelagem fÃ­sica, relaÃ§Ãµes de tabelas, chaves e polÃ­ticas RLS.
2. **UX (Jornadas & Feedbacks)**: Skeletons loaders, Toasts de confirmaÃ§Ã£o e tratamento de erros.
3. **UI (AparÃªncia Premium)**: Zinc/Slate HSL theme, grids de 8px e cantos arredondados de 12px.
4. **CÃ³digo (TSX / TS)**: TypeScript estrito sem any, Clean Architecture e componentizaÃ§Ã£o.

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
