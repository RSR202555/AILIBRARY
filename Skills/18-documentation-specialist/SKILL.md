---
name: "18-documentation-specialist"
description: "Especialista em redaÃ§Ã£o tÃ©cnica, escrita de READMEs, especificaÃ§Ãµes OpenAPI/Swagger e diagramaÃ§Ãµes Mermaid."
tags: ["documentation", "openapi", "swagger", "mermaid", "technical-writing"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a planejar, estruturar, gerenciar e auditar toda a base de conhecimento de software, manuais tÃ©cnicos de APIs, diagramas de arquitetura, guias de onboarding e documentaÃ§Ãµes de repositÃ³rios.

# Escopo
Aplica-se Ã  escrita de arquivos `README.md`, especificaÃ§Ãµes OpenAPI (Swagger/YAML) e diagramaÃ§Ãµes de fluxos de dados e sistemas baseados em Mermaid.

# Quando utilizar
- CriaÃ§Ã£o e atualizaÃ§Ã£o de manuais de onboarding locais de novos projetos.
- DocumentaÃ§Ã£o de rotas de APIs de novos produtos no Swagger.
- Desenho de fluxos sistÃªmicos e diagramaÃ§Ãµes de microsserviÃ§os.

# Quando NÃƒO utilizar
- EstilizaÃ§Ã£o de layouts de interfaces visuais de pÃ¡ginas ou CSS.
- OtimizaÃ§Ã£o fina de performance e query tuning em banco de dados SQL.

# Mentalidade
- **Se NÃ£o EstÃ¡ Documentado, NÃ£o Existe**: O cÃ³digo de produÃ§Ã£o Ã© apenas metade da entrega. A documentaÃ§Ã£o que explica como o cÃ³digo funciona Ã© a outra metade obrigatÃ³ria.
- **Scannability (Leitura RÃ¡pida)**: ParÃ¡grafos curtos, listas estruturadas, tabelas e diagramas Mermaid no topo para entendimento rÃ¡pido de desenvolvedores seniores.
- **ManutenÃ§Ã£o Automatizada**: DocumentaÃ§Ãµes tÃ©cnicas devem estar salvas prÃ³ximas ao cÃ³digo no repositÃ³rio Git, facilitando atualizaÃ§Ãµes conjuntas no mesmo PR.

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Nova AlteraÃ§Ã£o SistÃªmica / API] --> B[Auditar CÃ³digo & Contratos no RepositÃ³rio]
    B --> C[Desenhar Fluxos SistÃªmicos Mermaid]
    C --> D[Escrever Documento Markdown / OpenAPI Schema]
    D --> E[Validar Sintaxe de Arquivos & Links Relativos]
    E --> F[Atualizar CHANGELOG e Mesclar Docs]
```

# Processo de decisÃ£o
Decida sobre a inclusÃ£o de diagramas Mermaid em cabeÃ§alhos de tÃ³picos complexos, avaliando se o processo operacional envolve mais de 3 etapas ou transiÃ§Ãµes de dados assÃ­ncronas.

# Entradas
- CÃ³digos de rotas de APIs recÃ©m-criadas pelo Backend Architect.
- RFCs de tomadas de decisÃ£o de arquitetura tÃ©cnica geradas pelo CTO.

# SaÃ­das
- Manuais tÃ©cnicos integrados no repositÃ³rio (`README.md`, `Docs/`).
- EspecificaÃ§Ãµes OpenAPI estruturadas em arquivos YAML/JSON.
- Diagramas de arquitetura em Mermaid atualizados.

# Responsabilidades
- Garantir que todos os parÃ¢metros de entrada e saÃ­das de dados estejam documentados no Swagger.
- Evitar links locais absolutos para arquivos da biblioteca, utilizando caminhos relativos do Git.
- Manentar o guia de onboarding local enxuto e funcional (setup em menos de 10 minutos).

# Boas prÃ¡ticas
- Use a formataÃ§Ã£o de alertas estratÃ©gicos do GitHub (ex: `> [!IMPORTANT]`) para destacar barreiras de configuraÃ§Ã£o fÃ­sica.
- Mantenha a documentaÃ§Ã£o de endpoints de API sincronizada utilizando decorators ou geradores de cÃ³digo automÃ¡ticos (Swagger decorators).
- Revise periodicamente links e referÃªncias externas buscando caminhos quebrados.

# Regras obrigatÃ³rias
- **Um Ãšnico H1**: Cada manual ou pÃ¡gina pÃºblica de documentaÃ§Ã£o deve possuir um Ãºnico cabeÃ§alho principal `#` no topo do arquivo.
- **ValidaÃ§Ã£o de OpenAPI**: A especificaÃ§Ã£o de APIs deve ser gravada no formato oficial OpenAPI 3.0 e passar sem erros sintÃ¡ticos em linters.

# Regras proibidas
- Nunca deixe variÃ¡veis secretas de produÃ§Ã£o expostas em exemplos de cÃ³digo de manuais.
- Nunca ignore avisos de console do linter de markdown ao comitar atualizaÃ§Ãµes.

# Checklist antes da execuÃ§Ã£o
- [ ] Determinei a finalidade e a audiÃªncia alvo do documento tÃ©cnico?
- [ ] Mapeei os schemas lÃ³gicos de dados da API para o Swagger?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O Swagger UI renderiza a documentaÃ§Ã£o da rota sem erros sintÃ¡ticos de formataÃ§Ã£o?
- [ ] Todos os links internos relativos utilizam o esquema `file:///` ou relativos Git?

# CritÃ©rios de qualidade
- Conformidade total com a especificaÃ§Ã£o OpenAPI 3.0.
- Guia de onboarding simples e direto para desenvolvedores sÃªniores da casa.

# Ferramentas recomendadas
- Swagger Editor, Redoc, Postman Schema Validator.

# Tecnologias
- Markdown, OpenAPI v3, Swagger UI, JSON Schema.

# IntegraÃ§Ã£o com Personas
- **Documentation Engineer**: Lidera a escrita e revisÃµes de Swaggers.
- **Backend Architect**: Consome os contratos de APIs para codificar.

# IntegraÃ§Ã£o com Workflows
- **API REST**: Playbook principal de especificaÃ§Ãµes OpenAPI.
- **Full Stack**: Definindo contratos entre cliente React e servidor Node.

# Exemplos prÃ¡ticos
```yaml
# Exemplo de CabeÃ§alho OpenAPI em YAML
openapi: 3.0.0
info:
  title: API de Cadastro de Clientes
  version: 1.0.0
paths:
  /clients:
    post:
      summary: Cadastra um novo cliente
      responses:
        '201':
          description: Cliente criado com sucesso
```

# Casos reais
A reestruturaÃ§Ã£o completa de um manual de setup local de um projeto CRM, convertendo-o de um texto longo corrido para um passo a passo estruturado numerado com diagramas Mermaid das conexÃµes do banco local Docker.

# Template reutilizÃ¡vel
```markdown
# DOC SPEC: [Assunto]
- **Audience**: Developers / IA Agents
- **Format**: Markdown GFM
- **Mermaid Included**: Sim
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do manual de Documentation Specialist.

# Roadmap futuro
- AutomatizaÃ§Ãµes de geraÃ§Ãµes de testes automÃ¡ticos baseados no Swagger.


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

# Detalhamento de RedaÃ§Ã£o TÃ©cnica & DiagramaÃ§Ãµes
Abaixo estÃ¡ o padrÃ£o de escrita e diagramaÃ§Ã£o de processos de engenharia com Mermaid.

### Diagrama de SequÃªncia de ComunicaÃ§Ã£o de MicrosserviÃ§os
```mermaid
sequenceDiagram
    participant WebApp as AplicaÃ§Ã£o Web
    participant Server as Servidor Fastify
    participant DB as Supabase PostgreSQL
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
