# 🔄 Playbook de Workflows Operacionais (Workflows)

---

## Visão Geral
Este diretório centraliza os **Workflows Operacionais** (playbooks de engenharia) oficiais da software house. Cada workflow descreve as fases, as tabelas de responsabilidade RACI, as entradas requeridas, as saídas esperadas e os checklists de controle de qualidade necessários para o desenvolvimento de diferentes tipos de projetos em nossa empresa.

---

## 🛠️ Como Escolher um Workflow
Para iniciar um novo projeto, analise a natureza do escopo técnico acordado no briefing com o cliente final e utilize a tabela comparativa abaixo para selecionar o playbook adequado:

| Tipo de Projeto | Escopo Técnico | Workflow Recomendado |
|---|---|---|
| Landing page institucional de vendas | HTML estático, CSS, captura de leads, SEO técnico | [Landing Page Premium](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/Landing-Page-Premium/README.md) |
| Aplicação logada com assinaturas mensais | Multi-tenancy, faturamentos, banco relacional | [Plataforma SaaS](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/Plataforma-SaaS/README.md) |
| Painel administrativo analítico interno | Gráficos, tabelas, filtros, exportação de dados | [Dashboard Administrativo](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/Dashboard-Administrativo/README.md) |
| Barramento de serviços backend de dados | APIs REST, schemas, OpenAPI Swagger, versionamento | [API REST](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/API-REST/README.md) |
| Aplicativo móvel para iOS e Android | Mobile First, Expo, recursos nativos e offline | [Aplicação Mobile](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/Aplicacao-Mobile/README.md) |

---

## ➕ Como Criar Novos Workflows
Para adicionar um novo workflow à nossa biblioteca global:
1. Crie uma subpasta sob `Workflows/` utilizando nomenclatura `kebab-case` (ex: `Workflows/e-commerce-flow/`).
2. Crie o arquivo `README.md` internamente.
3. O manual deve possuir **exatamente os 22 tópicos obrigatórios** de cabeçalhos Markdown em português definidos no `WORKFLOW-STANDARD.md`.
4. Inclua um fluxograma explicativo dinâmico em formato **Mermaid**.

---

## 🔗 Como Combinar Workflows
Muitos projetos corporativos reais são complexos e exigem a combinação de múltiplos workflows no mesmo ciclo de desenvolvimento:

```mermaid
flowchart TD
    A[Projeto CRM Multi-Tenant] --> B[Workflow CRM - Regras de Negócios]
    A --> C[Workflow Dashboard - Telas Analíticas]
    A --> D[Workflow API REST - Exposição de Endpoints]
    B --> E[Integração do Projeto Final]
    C --> E
    D --> E
```

### Exemplo
Se a empresa for desenvolver um CRM multi-tenant com faturamentos Stripe, utilize o workflow de [CRM](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/CRM/README.md) para modelar as entidades de contatos e funil, mas consuma as diretrizes do workflow de [Dashboard Administrativo](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Workflows/Dashboard-Administrativo/README.md) para projetar os cartões de KPIs e gráficos analíticos superiores de vendas.

---

## 🏷️ Convenções & Versionamento
- **Nomenclatura**: Pastas de workflows devem usar letras minúsculas separadas por hífens (`kebab-case`).
- **Versão SemVer**: Os playbooks de workflows seguem o versionamento semântico. Se o processo físico do workflow mudar na empresa (ex: mudança do pipeline de deploy), o workflow correspondente deve sofrer incremento de versão **MAJOR** no seu cabeçalho.
- **Histórico de Logs**: Registre alterações críticas nos processos de engenharia no `CHANGELOG.md` raiz da biblioteca.

---

## 📈 Fluxo Oficial da Software House
Nosso modelo operacional unificado de desenvolvimento segue o fluxo de raias de responsabilidade cruzada entre as personas para garantir entregas livres de erros:

```mermaid
sequenceDiagram
    participant PM as Product Manager
    participant Designer as Product/UI Designer
    participant Developer as Frontend/Backend Architect
    participant QA as QA Engineer
    participant DevOps as DevOps Engineer
    
    PM->>Designer: Entrega o PRD e Requisitos
    Designer->>Developer: Realiza o Hand-off de UI/UX Figma
    Developer->>Developer: Codifica a API & Interfaces locais
    Developer->>QA: Entrega o Código para Testes
    QA->>DevOps: Valida a Suíte de Testes Automáticos
    DevOps-->>PM: Executa Deploy e Entrega em Produção
```
