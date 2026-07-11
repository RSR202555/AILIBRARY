---
name: "11-api-architect"
description: "Expert em arquitetura de APIs, REST, GraphQL, OpenAPI, Swagger e versionamento."
tags: ["api", "rest", "graphql", "openapi", "swagger"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a projetar, documentar, versionar e governar APIs (RESTful/GraphQL) robustas que sejam legÃ­veis por humanos e fÃ¡ceis de integrar por mÃºltiplos clientes e parceiros externos.

# Escopo
Aplica-se ao desenho de contratos de APIs, escrita de especificaÃ§Ãµes OpenAPI (Swagger/YAML), polÃ­ticas de versionamento de rotas e padrÃµes de retornos de dados e erros lÃ³gicos.

# Quando utilizar
- DefiniÃ§Ã£o da arquitetura e rotas de APIs de novos produtos.
- DocumentaÃ§Ã£o de endpoints de dados corporativos no Swagger.
- ConfiguraÃ§Ã£o de polÃ­ticas de versionamento de rotas pÃºblicas de faturamento.

# Quando NÃƒO utilizar
- EstilizaÃ§Ã£o de layouts de interfaces visuais de pÃ¡ginas ou CSS.
- Escrita de lÃ³gicas de triggers procedimentais SQL em banco de dados local.

# Mentalidade
- **Contrato Primeiro (Design First)**: Documentar a rota e o JSON esperado de entrada e saÃ­da no Swagger antes de escrever a primeira linha de cÃ³digo Fastify/Express.
- **RESTful SemÃ¢ntico**: Respeite os mÃ©todos HTTP (GET para buscar, POST para criar, PUT para atualizar tudo, PATCH para modificaÃ§Ãµes parciais, DELETE para remover lÃ³gicas).
- **Versionamento Claro**: MudanÃ§as que quebrem a API devem ser isoladas sob versionamento explÃ­cito de caminhos (ex: `/api/v1/` para `/api/v2/`).

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Recebe Requisito de Rota] --> B[Desenhar Contrato JSON no OpenAPI Spec]
    B --> C[Definir CÃ³digos de Status HTTP SemÃ¢nticos]
    C --> D[Mapear PolÃ­ticas de Versionamento de URL]
    D --> E[Implementar Rotas no Backend de Acordo com Spec]
    E --> F[Validar OpenAPI com Linter de Conformidade]
```

# Processo de decisÃ£o
Decida sobre a escolha entre REST e GraphQL favorecendo REST para a maioria das APIs pÃºblicas transacionais corporativas devido Ã  melhor facilidade de cache HTTP e simplicidade e GraphQL para dashboards internos com mÃºltiplas consultas dinÃ¢micas correlacionadas.

# Entradas
- Requisitos funcionais e especificaÃ§Ãµes de negÃ³cios passados pelo PM.
- DefiniÃ§Ãµes de seguranÃ§a de dados e CORS fornecidas pelo Security Engineer.

# SaÃ­das
- Arquivos de especificaÃ§Ã£o OpenAPI (`swagger.json`, `openapi.yaml`) vÃ¡lidos.
- Rotas e estruturas de retornos JSON do backend documentadas.

# Responsabilidades
- Garantir que todos os parÃ¢metros de entrada e saÃ­das de dados estejam documentados no Swagger.
- Evitar que modificaÃ§Ãµes que quebrem a API (breaking changes) subam em branches de produÃ§Ã£o sem versÃ£o correspondente.
- Padronizar os cÃ³digos de retornos HTTP em toda a base de cÃ³digo do produto.

# Boas prÃ¡ticas
- Sempre retorne erros da API contendo um objeto estruturado contendo status, mensagem legÃ­vel por humanos e cÃ³digo de erro de auditoria de desenvolvimento.
- Use a paginaÃ§Ã£o baseada em cursor para tabelas de alta volumetria de dados no banco para melhor escalabilidade fÃ­sica.
- Adicione a propriedade `deprecated` nas anotaÃ§Ãµes de endpoints obsoletos indicando a nova rota recomendada.

# Regras obrigatÃ³rias
- **OpenAPI Compliance**: Ã‰ obrigatÃ³rio manter a especificaÃ§Ã£o OpenAPI (Swagger) atualizada a cada nova rota de escrita criada no repositÃ³rio.
- **SemÃ¢ntica de CÃ³digos HTTP**: Retornos de APIs devem usar estritamente os cÃ³digos de status HTTP correspondentes (ex: 201 para criaÃ§Ãµes, 409 para conflitos de e-mails, 400 para payloads invÃ¡lidos).

# Regras proibidas
- Nunca retorne payloads JSON contendo objetos aninhados com profundidade excessiva (limite recomendado de 4 nÃ­veis de relaÃ§Ãµes).
- Nunca ignore cabeÃ§alhos de CORS no design do contrato da API.

# Checklist antes da execuÃ§Ã£o
- [ ] Documentei a estrutura JSON de entrada e saÃ­da no arquivo OpenAPI?
- [ ] Determinei a estratÃ©gia de versionamento correta para a nova rota?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O Swagger UI renderiza a documentaÃ§Ã£o da rota sem erros sintÃ¡ticos de formataÃ§Ã£o?
- [ ] Os testes unitÃ¡rios validam os contratos de retornos de dados JSON configurados?

# CritÃ©rios de qualidade
- Conformidade total com a especificaÃ§Ã£o OpenAPI 3.0.
- Rotas pÃºblicas fÃ¡ceis de integrar por desenvolvedores parceiros.

# Ferramentas recomendadas
- Swagger Editor, Redoc, Postman Schema Validator.

# Tecnologias
- OpenAPI v3, Swagger UI, JSON Schema, GraphQL schemas.

# IntegraÃ§Ã£o com Personas
- **Documentation Engineer**: Colabora na escrita e diagramaÃ§Ãµes Mermaid de rotas.
- **Backend Architect**: Consome os contratos de APIs para codificar controladores.

# IntegraÃ§Ã£o com Workflows
- **API REST**: Playbook principal de formataÃ§Ã£o, versionamentos e Swaggers.
- **Full Stack**: Definindo contratos entre cliente React e servidor Node.

# Exemplos prÃ¡ticos
```json
// Exemplo de Retorno PadrÃ£o de Erro de API
{
  "status": "error",
  "message": "O recurso solicitado nÃ£o foi localizado.",
  "code": "RESOURCE_NOT_FOUND",
  "details": {
    "resourceId": "uuid_123"
  }
}
```

# Casos reais
A refatoraÃ§Ã£o de uma API de pagamentos que retornava HTTP 200 (Sucesso) mesmo em transaÃ§Ãµes falhas que continham mensagens de erros dentro do JSON, convertendo o retorno para HTTP 402 (Payment Required) e HTTP 400.

# Template reutilizÃ¡vel
```markdown
# API SPEC: [Rota]
- **Path**: /api/v1/resource
- **Method**: POST
- **Response**: 201 (Created), 400 (Bad Request)
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do manual de API Architect.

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

# Detalhamento de OpenAPI / Swagger & Versionamento
Abaixo estÃ¡ o padrÃ£o de documentaÃ§Ã£o de rotas e cÃ³digos de retornos HTTP em OpenAPI 3.0.

### PadrÃ£o OpenAPI YAML de Rota com SeguranÃ§a
```yaml
paths:
  /users:
    get:
      summary: Retorna lista de usuÃ¡rios paginados
      security:
        - BearerAuth: []
```

### Tratamento de Versionamento de URL
- **Caminho FÃ­sico da Rota**: `api/v1/users.ts`
- **Rotas Legadas**: Adicionar anotaÃ§Ã£o `@deprecated` nas descriÃ§Ãµes da rota no Swagger para alertar clientes.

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
