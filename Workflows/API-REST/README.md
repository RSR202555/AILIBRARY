# WORKFLOW: API REST (06 — API REST)

---

## Objetivo
Padronizar a modelagem, desenvolvimento, versionamento, segurança de endpoints, documentação Swagger/OpenAPI e deploy de APIs RESTful robustas, rápidas e seguras.

## Escopo
Aplica-se ao desenvolvimento de APIs backend baseadas em Node.js (Express, Fastify) integradas com bancos de dados relacionais e consumidas por múltiplos clientes frontend, mobile ou parceiros comerciais externos.

## Quando utilizar
- Construção de barramentos de serviços backend para alimentar aplicações SPA/Mobile.
- Desenvolvimento de APIs de integração de dados com parceiros de negócios.
- Criação de microsserviços integrados no ecossistema da software house.

## Quando NÃO utilizar
- Sites institucionais estáticos que não necessitem de processamento lógico no servidor.
- Integrações baseadas puramente em barramentos GraphQL ou conexões WebSockets persistentes de tempo real (sem restrições REST).

## Pré-requisitos
- Mapeamento das regras de negócios, rotas e payloads de tráfego de dados.
- Configuração de banco de dados relacional e ORM integrados.
- Definição do escopo de segurança e escopo de autenticação (JWT/RBAC).

## Entradas
- Requisitos funcionais e especificações de endpoints passadas pelo PM.
- Schemas relacionais de tabelas de banco fornecidas pelo Database Architect.
- Logs e relatórios de vulnerabilidades do Security Engineer.

## Saídas
- API RESTful funcional exposta com suporte total a HTTPS.
- Documentação dinâmica interativa Swagger (OpenAPI 3.0).
- Suíte de testes unitários e de integração de endpoints operacional.

## Personas envolvidas
- **Backend Architect**: Lógicas de controladores, casos de uso e rotas Express/Fastify.
- **Security Engineer**: Auditorias de chaves, tokens e mitigações OWASP.
- **Documentation Engineer**: Escrita de especificações Swagger e documentações.
- **QA Engineer**: Codificação de testes automáticos de APIs com Vitest/Supertest.

## Skills recomendadas
- `11-node-api`: Arquitetura de APIs baseadas em Node.js e TypeScript.
- `12-authentication`: Integração de fluxos de segurança JWT.
- `18-documentation`: Geração e manutenção de documentações OpenAPI.

## Ferramentas utilizadas
- VS Code (Desenvolvimento de código TypeScript).
- Postman / Insomnia (Testes e auditorias de chamadas de APIs).
- Swagger UI / Redoc (Visualizadores interativos de documentações).

## Tecnologias
- **Framework Principal**: Fastify ou Express com TypeScript.
- **Validação de Payload**: Zod.
- **Segurança**: jsonwebtoken, cors, helmet, fastify-rate-limit.

## Fluxo completo
1. **Modelagem de Rotas & DTOs**: Definir as rotas, métodos HTTP (GET, POST, PUT, DELETE), cabeçalhos e DTOs de entrada e saída.
2. **Esquema de Validação (Zod)**: Escrever os esquemas Zod correspondentes às entradas de parâmetros, corpos (body) e query params das rotas.
3. **Casos de Uso (Business Logic)**: Codificar a lógica de negócios isolada da camada de transporte HTTP (Clean Architecture).
4. **Middlewares de Segurança**: Configurar middlewares de autenticação baseados em JWT, checagem de cargos (RBAC) e limites de requisições (Rate Limiting).
5. **Documentação OpenAPI**: Gerar as anotações ou arquivos YAML/JSON especificando endpoints para renderização no Swagger UI.
6. **QA & Deploy**: Codificar testes de integração usando Supertest, validar schemas de respostas e deploy na VPS Dockerizada.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Mapear Rotas & Métodos HTTP] --> B[Criar Schemas Zod de Validação de Payload]
    B --> C[Implementar Casos de Uso Business Logic]
    C --> D[Aplicar Middlewares JWT & Rate Limiting]
    D --> E[Gerar Especificações OpenAPI / Swagger]
    E --> F[Escrever Testes de Integração Supertest]
    F --> G{Suíte de Testes Passou?}
    G -- Não --> C
    G -- Sim --> H[Deploy de Produção via Pipeline CI/CD]
```

## Fases do projeto
1. **Fase 1: Mapeamento & Schemas**: Configurações de rotas, DTOs e esquemas Zod de segurança.
2. **Fase 2: Regras de Negócios & Controllers**: Codificação dos controladores HTTP e lógica.
3. **Fase 3: Segurança & Documentação**: Integração de autenticações, limites e escrita OpenAPI.
4. **Fase 4: QA, Deploy & Testes**: Escrita de suítes de testes de integração e deploy em produção.

## Checklist por fase

### Fase 1: Mapeamento & Schemas
- [ ] O padrão de rotas adota letras minúsculas em kebab-case no plural (ex: `/api/v1/user-profiles`)?
- [ ] Escrevi os esquemas Zod de validação estritos para todas as rotas de escrita?

### Fase 2: Regras de Negócios & Controllers
- [ ] O controlador HTTP está isolado das dependências do banco de dados relacional?
- [ ] Erros lógicos retornam os respectivos códigos HTTP correspondentes (ex: 400, 404, 409)?

### Fase 3: Segurança & Documentação
- [ ] O cabeçalho de CORS limita os acessos apenas a origens de domínios autorizados?
- [ ] O Swagger UI renderiza dinamicamente as novas rotas configuradas?

### Fase 4: QA, Deploy & Testes
- [ ] Os testes de integração (Supertest) cobrem cenários de sucesso e erros da rota?
- [ ] O compilador de produção retorna zero avisos ou warnings lógicos?

## Critérios de qualidade
- As rotas da API devem responder a requisições de status em menos de 100ms sob cargas normais.
- A API deve ocultar stack traces detalhados em ambiente de produção (logs capturados no servidor).
- Toda rota de escrita deve ser idempotente ou tratar duplicidades físicas de registros.

## Critérios de aprovação
- O desenvolvedor consegue registrar rotas de sucesso e erros retornando payloads JSON limpos.
- A cobertura de testes automatizados de endpoints críticos do sistema atinge pelo menos 85%.
- A especificação OpenAPI valida sem erros sintáticos no Swagger Editor.

## Entregáveis
- Repositório Git documentado com o código da API Fastify/Express.
- Arquivo `swagger.json` ou arquivo YAML contendo as especificações da API.
- Relatório de testes de cobertura de código do Vitest.

## Riscos
- **Injeção de Código (SQL Injection)**: Consultas diretas via concatenação expondo o banco a invasões.
- **Ataques de Negação de Serviço (DoS)**: Endpoints de APIs sem limites de requisições permitindo travamento do servidor por loops infinitos de acessos.

## Mitigações
- Utilize query builders (Prisma/Drizzle) que usem internamente prepared statements parametrizadas de forma padrão.
- Configure middlewares de limite de tráfego de requisições (`fastify-rate-limit`) por IP de origem no servidor de borda.

## Exemplos
### Exemplo de Códigos de Status HTTP Padrões de Retornos de APIs

A tabela abaixo define os retornos de APIs REST da software house:

| Código HTTP | Significado | Exemplo de Aplicação no Backend |
|---|---|---|
| **200 OK** | Sucesso de leitura ou atualização | Retorno de JSON de dados de busca |
| **201 Created** | Sucesso de escrita de novo recurso | Registro de novo usuário criado no banco |
| **400 Bad Request**| Erro de validação de payload | Corpo da requisição com dados ausentes ou inválidos |
| **401 Unauthorized**| Falha de autenticação | Token de sessão JWT ausente ou expirado |
| **403 Forbidden** | Permissão de acesso negada | Usuário comum tentando acessar rotas administrativas |

---

## Template reutilizável
```markdown
# ESPECIFICAÇÃO DE API: [Nome do Serviço]

---

## 1. Definições Gerais
- **Base Path**: `/api/v1`
- **Porta Local**: `3001`
- **Rate Limit**: Max 100 requisições / 1 minuto por IP.

## 2. Endpoints Mapeados (Tabela de Rotas)

| Método | Caminho | Autenticação | Descrição |
|---|---|---|---|
| `GET` | `/users` | `Sim (Bearer JWT)` | Retorna a lista de usuários paginados |
| `POST` | `/users` | `Não` | Cadastra um novo usuário no banco |
| `DELETE`| `/users/:id` | `Sim (Admin Role)`| Remove um usuário de forma lógica |

## 3. Schemas de Erros JSON Retornados
```json
{
  "status": "error",
  "message": "Mensagem descritiva de validação do Zod.",
  "code": "BAD_REQUEST"
}
```
```
