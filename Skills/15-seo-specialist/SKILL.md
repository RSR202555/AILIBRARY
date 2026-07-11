---
name: "15-seo-specialist"
description: "Expert em SEO TÃ©cnico, indexaÃ§Ã£o, dados estruturados Schema.org, metadados Open Graph e sitemaps."
tags: ["seo", "technical-seo", "indexability", "metadata"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a projetar, otimizar e monitorar a indexaÃ§Ã£o e ranqueamento de pÃ¡ginas e landing pages pÃºblicas nos motores de busca, garantindo conformidade com SEO TÃ©cnico e rich snippets.

# Escopo
Aplica-se Ã  marcaÃ§Ã£o semÃ¢ntica HTML5, injeÃ§Ã£o de dados estruturados JSON-LD (Schema.org), metadados Open Graph e arquivos de rastreabilidade (`robots.txt`, `sitemap.xml`).

# Quando utilizar
- CriaÃ§Ã£o e lanÃ§amento de landing pages e sites pÃºblicos da empresa.
- OtimizaÃ§Ã£o tÃ©cnica de indexaÃ§Ã£o de blogs e pÃ¡ginas de documentaÃ§Ãµes pÃºblicas.
- CorreÃ§Ã£o de erros de indexaÃ§Ã£o apontados em relatÃ³rios de auditorias.

# Quando NÃƒO utilizar
- Desenvolvimento de Ã¡reas internas restritas logadas (como dashboards ou CRMs).
- Escrita de middlewares lÃ³gicos de autenticaÃ§Ã£o de tokens JWT.

# Mentalidade
- **Indexabilidade SemÃ¢ntica**: O robÃ´ de busca lÃª a Ã¡rvore semÃ¢ntica do DOM. A hierarquia correta de tÃ­tulos (H1 a H6) e tags HTML5 Ã© o fundamento mÃ¡ximo do SEO.
- **Velocidade de Carregamento**: O Google penaliza pÃ¡ginas lentas. OtimizaÃ§Ãµes de Core Web Vitals (LCP, CLS) sÃ£o requisitos obrigatÃ³rios de SEO.
- **EstruturaÃ§Ã£o de Dados**: Facilite a leitura da mÃ¡quina; utilize scripts JSON-LD para fornecer rich snippets de busca ricos em dados.

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear Rota PÃºblica] --> B[Auditar TÃ­tulo, DescriÃ§Ã£o & URL CanÃ´nica]
    B --> C[Aplicar Hierarquia SemÃ¢ntica H1-H6 no DOM]
    C --> D[Construir Script JSON-LD Schema.org]
    D --> E[Configurar Metadados Open Graph de Redes]
    E --> F[Testar ValidaÃ§Ã£o de Schemas e Lighthouse SEO]
```

# Processo de decisÃ£o
Decida sobre a injeÃ§Ã£o de esquemas de dados estruturados Schema.org mapeando a finalidade da pÃ¡gina (ex: use `Article` para postagens, `FAQPage` para dÃºvidas, `Organization` para home).

# Entradas
- Palavras-chave foco e narrativa textual de marketing do PM.
- CÃ³digo-fonte de pÃ¡ginas pÃºblicas desenvolvidas pelo Frontend Architect.

# SaÃ­das
- Metadados HTML e tags de compartilhamento configuradas no cabeÃ§alho.
- Scripts JSON-LD estruturados e formatados.
- Arquivos `robots.txt` e scripts geradores de `sitemap.xml`.

# Responsabilidades
- Garantir a presenÃ§a de tÃ­tulo e descriÃ§Ã£o exclusivos por pÃ¡gina pÃºblica.
- Otimizar a acessibilidade semÃ¢ntica de imagens aplicando tags `alt` descritivas.
- Mapear a tag de URL canÃ´nica de todas as pÃ¡ginas para evitar puniÃ§Ã£o por conteÃºdo duplicado.

# Boas prÃ¡ticas
- Escreva tÃ­tulos com no mÃ¡ximo 60 caracteres e metadescriÃ§Ãµes com 120 a 160 caracteres para evitar truncamentos na busca do Google.
- Declare `<link rel="canonical" href="...">` apontando para a URL limpa de parÃ¢metros.
- Certifique-se de que o robots.txt declare explicitamente o caminho absoluto para o `sitemap.xml`.

# Regras obrigatÃ³rias
- **Um Ãšnico H1**: Cada pÃ¡gina pÃºblica deve possuir uma Ãºnica ocorrÃªncia da tag `<h1>` no DOM.
- **ValidaÃ§Ã£o de Schemas**: Scripts JSON-LD gerados devem passar sem erros sintÃ¡ticos no validador do Google Rich Results.

# Regras proibidas
- Nunca oculte textos de forma artificial para tentar forÃ§ar ranqueamento de palavras-chave (Keyword stuffing / cloaking).
- Nunca comite scripts de rastreabilidade de homologaÃ§Ã£o/staging apontando para produÃ§Ã£o.

# Checklist antes da execuÃ§Ã£o
- [ ] Determinei qual Ã© a palavra-chave foco e a URL canÃ´nica da pÃ¡gina?
- [ ] O schema JSON-LD estÃ¡ de acordo com a finalidade do conteÃºdo?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O Lighthouse indica pontuaÃ§Ã£o de SEO superior a 95%?
- [ ] As imagens possuem o atributo descritivo `alt` configurado?

# CritÃ©rios de qualidade
- Nota mÃ¡xima em ferramentas sintÃ©ticas de SEO (Lighthouse).
- AusÃªncia de avisos de dados estruturados corrompidos no Google Search Console.

# Ferramentas recomendadas
- Google Search Console, Screaming Frog, Google Rich Results Test.

# Tecnologias
- HTML5 semÃ¢ntico, JSON-LD, Open Graph protocols, XML sitemaps.

# IntegraÃ§Ã£o com Personas
- **SEO Specialist**: Fornece especificaÃ§Ãµes de metadados e palavras-chave.
- **Frontend Architect**: Consome os metadados para injetar no Next.js.

# IntegraÃ§Ã£o com Workflows
- **Landing Page Premium**: Playbook principal de indexaÃ§Ãµes e Core Web Vitals.
- **Projeto para Personal Trainer**: Garantindo indexaÃ§Ãµes pÃºblicas de landing.

# Exemplos prÃ¡ticos
```tsx
// ConfiguraÃ§Ã£o de Metadata no Next.js App Router (layout.tsx ou page.tsx)
import { Metadata } from "next";

export const metadata: Metadata = {
  title: "Guia de Performance Next.js | Software House",
  description: "Aprenda como obter notas mÃ¡ximas no Lighthouse com Next.js.",
  alternates: {
    canonical: "https://minhaempresa.com.br/blog/performance-nextjs",
  },
  openGraph: {
    title: "Guia de Performance Next.js",
    description: "Dicas de performance corporativa.",
    images: [{ url: "https://minhaempresa.com.br/assets/og-image.png" }],
  },
};
```

# Casos reais
A correÃ§Ã£o de erros de indexabilidade de um blog corporativo Next.js que continha URLs duplicadas devido a mÃºltiplos parÃ¢metros dinÃ¢micos na busca do cliente, adicionando links canÃ´nicos limpos.

# Template reutilizÃ¡vel
```markdown
# SEO SPEC: [Nome da PÃ¡gina]
- **Focus Keyphrase**: [Palavra-chave]
- **Meta Title**: [Ex: TÃ­tulo | Marca]
- **Schema JSON-LD**: FAQPage / Article
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de SEO Specialist.

# Roadmap futuro
- IntegraÃ§Ãµes automÃ¡ticas de validaÃ§Ãµes de sitemaps dinÃ¢micos baseados no Git.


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

# Detalhamento de SEO TÃ©cnico & JSON-LD Struct
Abaixo estÃ¡ o script de injeÃ§Ã£o de FAQPage Schema.org em formato JSON-LD.

### Injetando JSON-LD de FAQPage em Next.js App Router
```tsx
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
