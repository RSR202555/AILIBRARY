# WORKFLOW: Dashboard Administrativo (03 — Dashboard Administrativo)

---

## Objetivo
Padronizar a estruturação, design visual, paginação de dados, filtros complexos e renderização de gráficos em painéis de controle e **Dashboards Administrativos**, otimizando a experiência do usuário e a performance de renderização no lado cliente.

## Escopo
Aplica-se ao desenvolvimento de painéis corporativos, consoles analíticos, telas de gestão interna de dados, relatórios e visualizações gerenciais com alto apelo visual (Stripe/Linear style).

## Quando utilizar
- Criação de módulos analíticos em plataformas SaaS ou ERPs.
- Painéis de monitoramento de faturamentos, tráfegos, vendas ou métricas.
- Consolidação visual de dados em formato de tabelas, cartões e gráficos.

## Quando NÃO utilizar
- Landing pages simples sem necessidade de interatividade ou consultas de dados.
- Aplicativos móveis puros com interfaces conversacionais.

## Pré-requisitos
- Mapeamento dos KPIs de negócios prioritários a serem plotados em tela.
- Contratos de endpoints e payloads de dados analíticos prontos no backend.
- Paleta de cores semântica (Zinc/Slate HSL) estendida com suporte a Dark Mode.

## Entradas
- Requisitos de relatórios e métricas de desempenho solicitados pelo PM.
- Protótipos de layouts do Figma detalhando o posicionamento dos gráficos.
- APIs locais de faturamento ou uso de dados.

## Saídas
- Painel analítico responsivo e rápido com gráficos interativos.
- Filtros dinâmicos persistentes via query parameters (URL).
- Rotinas de exportação de relatórios em formatos CSV ou XLS.

## Personas envolvidas
- **Product Designer**: Design de layout de grid de cartões e gráficos.
- **UI Designer**: Otimização estética e calibração de cores de gráficos.
- **Frontend Architect**: Implementação de gráficos com bibliotecas React.
- **Performance Engineer**: Otimização de re-renders e lazy loading de charts.

## Skills recomendadas
- `01-master-ui`: Para construção de grids e componentes atômicos.
- `08-dashboard`: Focado em layouts analíticos e cartões de KPIs.
- `15-performance`: Otimização de renders de componentes e tabelas longas.

## Ferramentas utilizadas
- Figma (UX/UI de alta fidelidade).
- Chrome DevTools Performance Profiler (Análise de INP de gráficos).
- Git/GitHub (Controle de versões).

## Tecnologias
- **Framework**: Next.js App Router, TypeScript.
- **Estilização**: Tailwind CSS com `shadcn/ui` primitives.
- **Gráficos**: Recharts / Tremor UI (React component-based charts).

## Fluxo completo
1. **Mapeamento de KPIs**: Definir quais são as 4 principais métricas que devem aparecer nos cartões superiores da primeira dobra.
2. **Definição de Grid**: Projetar um layout responsivo utilizando grades flexíveis (Tailwind grid) que se adaptem a múltiplos tamanhos de monitores.
3. **Desenvolvimento de Componentes**: Codificar cartões (Cards) com suporte a modo claro/escuro e esqueletos loaders (Skeletons) dinâmicos.
4. **Integração de Gráficos**: Implementar bibliotecas React (Recharts), configurando paletas HSL sintonizadas com o design tokens do Tailwind config.
5. **Filtros e Query Params**: Mapear os estados de filtros (data, status) diretamente na URL (Query Params) para permitir salvamento de estado de busca.
6. **Otimização de Render**: Aplicar carregamentos preguiçosos nos gráficos pesados e utilizar paginação no servidor (Server-side pagination) nas tabelas de dados.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Mapear KPIs & Métricas] --> B[Desenhar Layout de Grid no Figma]
    B --> C[Programar Cartões de KPIs com Skeletons]
    C --> D[Codificar Gráficos Recharts com Paleta HSL]
    D --> E[Integrar Filtros Sincronizados com URL]
    E --> F{INP de Gráficos < 100ms?}
    F -- Não --> G[Otimizar Memoização & Lazy Load]
    F -- Sim --> H[Implementar Exportação CSV/XLS & Deploy]
    G --> F
```

## Fases do projeto
1. **Fase 1: Layout & Wireframes**: Desenho do arranjo visual e hierarquia tipográfica de painéis.
2. **Fase 2: Componentização**: Criação de botões, cartões, skeletons e seletores atômicos.
3. **Fase 3: Gráficos & Integração**: Injeção de dados das APIs em gráficos interativos e dinâmicos.
4. **Fase 4: Otimização & Exportação**: Paginação de tabelas longas e rotinas de download de dados.

## Checklist por fase

### Fase 1: Layout & Wireframes
- [ ] Os 4 cartões de KPIs prioritários estão posicionados no topo da página?
- [ ] O layout adota grades responsivas flexíveis adaptadas para mobile e desktop?

### Fase 2: Componentização
- [ ] Os cartões de métricas possuem o estado de loading (Skeletons) correspondente?
- [ ] Os elementos interativos de seleção possuem foco visual visível?

### Fase 3: Gráficos & Integração
- [ ] As cores dos gráficos consomem as variáveis HSL do Tailwind config?
- [ ] Os gráficos interativos utilizam carregamento preguiçoso (`next/dynamic` no Next.js)?

### Fase 4: Otimização & Exportação
- [ ] O estado dos filtros de datas e buscas está sincronizado com os query params da URL?
- [ ] A tabela de dados implementa paginação e ordenação no servidor (Server-side)?

## Critérios de qualidade
- O tempo de interação de render de gráficos (INP) deve ser menor do que 100ms.
- O Cumulative Layout Shift (CLS) deve ser nulo no carregamento de tabelas e skeletons.
- Dados numéricos e financeiros em tabelas devem utilizar a classe `tabular-nums`.

## Critérios de aprovação
- O usuário consegue filtrar a tabela por período, ordenar colunas, folhear páginas e baixar o relatório correspondente em CSV.
- O painel exibe e atualiza as informações de forma correta ao alterar as datas de filtro.
- O modo claro e o modo escuro funcionam em 100% dos componentes e gráficos de forma harmoniosa.

## Entregáveis
- Repositório Git contendo o painel administrativo frontend.
- Ficha de profiling de performance da CPU do navegador.
- Documentação técnica detalhando a sincronização de query params e hooks de buscas.

## Riscos
- **Congelamento de Interface (Lag)**: Grande quantidade de dados renderizados síncronos em gráficos Recharts provocando quedas de frames e travamento do cursor.
- **Saltos de Layout (CLS)**: Skeletons com dimensões diferentes dos dados finais carregados provocando deslocamentos na tela do cliente.

## Mitigações
- Limite os dados plotados no gráfico de linhas a um período máximo razoável (ex: últimos 30 dias) e utilize paginação estrita.
- Force dimensões de altura e largura fixas e consistentes nos esqueletos de carregamento.

## Exemplos
### Exemplo de Configuração de Cores HSL para Gráficos Recharts

A tabela abaixo descreve as variáveis de cores semânticas de faturamentos:

| Métrica Visível | Tipo de Gráfico | Cor de Linha (Light) | Cor de Linha (Dark) |
|---|---|---|---|
| Faturamento Mensal | Gráfico de Área | `hsl(240 5.9% 10%)` | `hsl(0 0% 98%)` |
| Taxa de Conversão | Gráfico de Linha | `hsl(142.1 76.2% 36.3%)` | `hsl(142.1 70.6% 45.3%)` |
| Abandono de Checkout | Gráfico de Barras | `hsl(0 84.2% 60.2%)` | `hsl(0 62.8% 30.6%)` |

---

## Template reutilizável
```markdown
# ESPECIFICAÇÃO DE DASHBOARD: [Nome do Painel]

---

## 1. KPIs da Primeira Dobra (Cartões)
1. **MRR (Monthly Recurring Revenue)**: Valor total faturado no mês.
2. **Novos Clientes**: Quantidade absoluta de assinaturas ativas criadas.
3. **Churn Rate**: Porcentagem de cancelamentos no período.

## 2. Configurações de Gráficos (Recharts / Tremor)
- **Tipo de Gráfico Principal**: `AreaChart`
- **Biblioteca Utilizada**: `@tremor/react`
- **Resolução de Cores**: Consome `--primary` do CSS global.

## 3. Query Parameters de Filtros (URL Specs)
- `?from=YYYY-MM-DD`
- `?to=YYYY-MM-DD`
- `?status=[active|cancelled]`
```
