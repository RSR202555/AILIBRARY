# WORKFLOW: Landing Page Premium (01 — Landing Page Premium)

---

## Objetivo
Mapear e guiar o processo ponta a ponta para a concepção, design, redação (copywriting), desenvolvimento frontend e deploy de Landing Pages de conversão premium. O objetivo é alcançar notas máximas de performance visual e taxas ideais de conversão de leads.

## Escopo
Aplica-se à criação de landing pages institucionais de vendas, páginas de lançamento de produtos SaaS, portfólios de alta fidelidade e páginas promocionais públicas integradas com serviços externos de captura de e-mails.

## Quando utilizar
- Lançamento de novos produtos ou testes rápidos de MVPs.
- Campanhas de marketing e aquisição de leads pagas.
- Páginas institucionais de empresas com foco estrito em conversão e apelo estético (Stripe/Apple style).

## Quando NÃO utilizar
- Portais complexos de comércio eletrônico multi-vendor.
- Aplicações SaaS privadas de painéis de controle administrativos com áreas logadas.

## Pré-requisitos
- Manual de identidade visual (design tokens, cores, tipografia).
- Proposta de valor de negócio e palavras-chave para SEO técnico.
- Acesso à infraestrutura de deploy do cliente (Vercel, Netlify, Coolify).

## Entradas
- Resumo do Briefing do cliente final.
- Lista de concorrentes de referência para benchmarking estético.
- Dados e textos brutos de negócios para a redação.

## Saídas
- Landing Page responsiva com Lighthouse SEO/Performance score > 95%.
- Repositório Git com código limpo, semântico e com design tokens.
- Formulários de captura integrados com webhooks locais ou serviços externos.

## Personas envolvidas
- **Product Designer**: Concepção do layout e fluxos no Figma.
- **UI Designer**: Otimização estética e calibração de cores e tipografia Geist.
- **SEO Specialist**: Ajustes de metadados, canônicas e JSON-LD.
- **Frontend Architect**: Codificação semântica em React/Next.js/Tailwind CSS.

## Skills recomendadas
- `01-master-ui`: Para construção de interfaces acessíveis e fluidas.
- `05-tailwind-expert`: Otimizações de espaçamento e flexibilidade de grade.
- `14-seo`: Injeção de metadados estruturados Schema.org.

## Ferramentas utilizadas
- Figma (UI/UX design de alta fidelidade).
- Chrome DevTools (Auditorias de Core Web Vitals e Lighthouse).
- Git/GitHub (Controle de versões e CI/CD).

## Tecnologias
- **Framework**: Next.js App Router (Static Site Generation - SSG).
- **Estilização**: Tailwind CSS com `class-variance-authority` (CVA).
- **Animações**: Framer Motion (micro-interações baseadas em físicas).

## Fluxo completo
1. **Briefing & UX Research**: Coletar dados da marca e realizar pesquisa de concorrentes. Mapear o público-alvo.
2. **Copywriting & Wireframing**: Escrever a copy utilizando técnicas de conversão (AIDA - Attention, Interest, Desire, Action) e desenhar o wireframe em escala de cinza.
3. **Refinamento de UI**: Aplicar design tokens, paleta HSL, tipografia Geist, sombras sutis e imagens premium sem placeholders.
4. **Codificação Frontend**: Programar componentes semânticos, estilizar com Tailwind, configurar imports e criar hooks de formulários.
5. **SEO & Performance Tuning**: Injetar Schema JSON-LD, otimizar tags alt de mídias, reduzir bundle JS e compactar imagens.
6. **QA & Deploy**: Testar responsividade móvel e velocidade no Lighthouse. Executar deploy na Vercel via CI/CD Git.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Briefing & Pesquisa] --> B[Escrita da Copy & Wireframe]
    B --> C[Design de UI de Alta Fidelidade no Figma]
    C --> D[Desenvolvimento React / Next.js / Tailwind]
    D --> E[Otimização de SEO Técnico & Core Web Vitals]
    E --> F{Lighthouse Performance > 95?}
    F -- Não --> E
    F -- Sim --> G[Deploy Contínuo via Git na Vercel]
```

## Fases do projeto
1. **Fase 1: Concepção & Copy**: Definição da estrutura lógica do conteúdo e narrativa comercial de vendas.
2. **Fase 2: Design Visual**: Produção das telas móveis e desktop de alta fidelidade com auto-layout Figma.
3. **Fase 3: Codificação**: Desenvolvimento estrito em TypeScript/React, modularizando seções da página.
4. **Fase 4: Otimização & Entrega**: Validações Finais de SEO, Core Web Vitals, testes de e-mails e deploy de produção.

## Checklist por fase

### Fase 1: Concepção & Copy
- [ ] Conduzi o benchmarking estético mapeando referências visuais globais?
- [ ] A copy da página adota a estrutura lógica de conversão (AIDA)?

### Fase 2: Design Visual
- [ ] O layout proposto no Figma respeita a grade de 8px?
- [ ] Desenhei as versões responsivas específicas para dispositivos móveis?

### Fase 3: Codificação
- [ ] A estrutura adota tags semânticas HTML5 (header, section, footer)?
- [ ] O formulário de captura valida as entradas no client-side com Zod schemas?

### Fase 4: Otimização & Entrega
- [ ] Compactei todas as imagens públicas em formato otimizado WebP/AVIF?
- [ ] As fontes do sistema utilizam a propriedade `font-display: swap`?

## Critérios de qualidade
- Pontuação mínima do Lighthouse em 95% para Performance, Acessibilidade, Boas Práticas e SEO.
- Cumulative Layout Shift (CLS) estritamente zerado para evitar instabilidade visual.
- Layout responsivo adaptado para resoluções de 320px a 1920px.

## Critérios de aprovação
- O deploy de produção na Vercel/Coolify roda sob HTTPS com certificados válidos.
- Os leads cadastrados no formulário de captura disparam webhooks e persistem no banco sem perdas.
- Aprovação visual do Product Designer com base no design de alta fidelidade do Figma.

## Entregáveis
- Repositório privado Git documentado com o código da aplicação.
- Landing Page rodando ativamente sob o domínio oficial do cliente.
- Ficha de auditoria e métricas do Lighthouse em PDF.

## Riscos
- **Lentidão de Carregamento**: Imagens pesadas de banners ou scripts de terceiros (ex: Pixel do Facebook) degradando a nota de performance do Lighthouse.
- **Incompatibilidade Mobile**: Formulários e menus inacessíveis em telas estreitas de smartphones de entrada (320px).

## Mitigações
- Utilize lazy loading para imagens fora da primeira dobra e carregue os scripts de terceiros de forma assíncrona com atrasos dinâmicos (`next/script` lazyOnload).
- Valide os designs usando emuladores reais de navegadores móveis integrados no Chrome DevTools.

## Exemplos
### Exemplo de Estrutura de Seções de Landing Page Premium

A tabela abaixo descreve o arranjo padrão de seções de alta conversão:

| Seção | Finalidade Principal | Conteúdo Requerido |
|---|---|---|
| **Hero Section** | Capturar atenção imediata em 3 segundos | Título forte (H1), CTA principal visual, imagem flutuante |
| **Social Proof** | Gerar autoridade e confiança | Logos de clientes de referência ou avaliações |
| **Features Grid** | Demonstrar os benefícios da solução | Grade de cartões de 3 colunas detalhando os recursos |
| **Pricing / Planos** | Converter leads e demonstrar planos | Tabela comparativa com CTAs e preços explícitos |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO: [Nome da Landing Page]

---

## 1. Escopo Técnico & Links
- **Design Figma**: [Link do Arquivo]
- **Repositório Git**: [Link do Git]
- **Homologação**: [Link da URL]

## 2. Palavras-Chave Foco (SEO)
- `[Palavra-chave 1]`
- `[Palavra-chave 2]`

## 3. Status de Entregáveis das Fases

| Fase | Responsável | Status | Data de Entrega |
|---|---|---|---|
| Design UI/UX | [Designer] | `[Pendente / Done]` | YYYY-MM-DD |
| Desenvolvimento | [Developer] | `[Pendente / Done]` | YYYY-MM-DD |
| Validações de SEO | [Specialist] | `[Pendente / Done]` | YYYY-MM-DD |
```
