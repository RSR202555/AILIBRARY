# WORKFLOW: Projeto para Personal Trainer (10 — Projeto para Personal Trainer)

---

## Objetivo
Guiar de ponta a ponta o desenvolvimento e integração do ecossistema completo de aplicações para Personal Trainers e Academias, contemplando landing pages públicas de captação de alunos, áreas restritas de clientes móveis, painéis administrativos de cadastros de treinos e planos e gateways de pagamentos.

## Escopo
Aplica-se à criação de portais web e aplicativos híbridos que gerenciem cadastros de alunos, montagens e periodizações de treinos, avaliações físicas corporais (anamnese), recebimentos recorrentes de mensalidades de consultorias e notificações de treinos.

## Quando utilizar
- Construção de plataformas SaaS de gestão de treinos e consultorias físicas.
- Desenvolvimento de aplicativos dedicados para personal trainers individuais ou redes de academias.
- Criação de sistemas de agendamento e faturamentos para profissionais do bem-estar.

## Quando NÃO utilizar
- Landing pages simples de produtos digitais isolados (como e-books de treinos rápidos) sem área administrativa.
- Sistemas industriais ou portais corporativos complexos de ERP metalúrgico.

## Pré-requisitos
- Definição da metodologia de periodização de treinos (ex: treinos A, B, C, divisões de grupos musculares).
- Conta de homologação ativa em gateway de pagamentos recorrentes (Stripe, Asaas).
- Mapeamento de métricas físicas para avaliações corporativas (anamnese padrão).

## Entradas
- Requisitos funcionais de agendamentos e cadastros do PM.
- Protótipos Figma da landing page e da área logada do aluno.
- Chaves privadas de APIs e tokens de notificações push.

## Saídas
- Landing page de captação e área logada do aluno e do personal trainer operacionais.
- Banco de dados PostgreSQL modelado com as tabelas de treinos, avaliações e assinaturas.
- Aplicativo híbrido (React Native Expo) instalado e validado para alunos.

## Personas envolvidas
- **Product Manager**: Detalhamento do fluxo de periodizações de treinos.
- **Product Designer**: Layouts responsivos de dashboards e telas de execuções de treinos.
- **Backend Architect**: Desenvolvimento das APIs de CRUDs de treinos e webhooks.
- **Database Architect**: Modelagem relacional e políticas RLS de alunos/treinadores.
- **Frontend Architect**: Desenvolvimento do aplicativo móvel React Native.

## Skills recomendadas
- `01-master-ui`: Design premium e acessível focado em dispositivos móveis.
- `08-dashboard`: Focado em painéis analíticos e relatórios de alunos.
- `10-supabase`: Governança de banco de dados relacional e políticas RLS.

## Ferramentas utilizadas
- Figma (UX/UI das telas de exercícios e dashboards).
- Expo CLI (Desenvolvimento do aplicativo React Native).
- Postman (Validação de chamadas de APIs de treinos).

## Tecnologias
- **Aplicativo Aluno**: React Native Expo com Tailwind CSS (NativeWind).
- **Painel Administrativo / Landing**: Next.js App Router (TypeScript).
- **Banco de Dados / API**: PostgreSQL com Prisma ORM.

## Fluxo completo
1. **Design & UX**: Projetar a jornada do aluno (visualização rápida de treinos do dia, cronômetro de descansos) e do personal (grade de montagem rápida de treinos) no Figma.
2. **Modelagem Relacional (SQL)**: Modelar entidades (`workouts`, `exercises`, `workout_plans`, `evaluations`, `subscriptions`) e ativar RLS separando visibilidades.
3. **APIs de Gestão de Treinos**: Programar endpoints de montagens de treinos, cadastros de exercícios e integrações de webhooks Stripe.
4. **Painel do Personal (Next.js)**: Desenvolver o dashboard administrativo de gestão de faturamentos e acompanhamento de treinos de alunos.
5. **App do Aluno (React Native)**: Codificar o aplicativo do aluno, integrando com recursos de cronômetros locais e armazenamento local offline.
6. **QA, Auditoria & Deploy**: Validar fluxos de marcações de treinos concluídos, testar transações recorrentes, linter e deploy de produção.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Mapear Fluxos de Treinos & Faturas] --> B[Modelar Postgres no Prisma com RLS]
    B --> C[Codificar APIs de CRUDs de Exercícios & Stripe]
    C --> D[Desenvolver Painel do Personal Next.js]
    D --> E[Codificar App do Aluno React Native Expo]
    E --> F[Testar Fluxos de Assinaturas & Treinos E2E]
    F --> G{Homologação Aprovada?}
    G -- Não --> E
    G -- Sim --> H[Deploy do App nas Lojas & Painéis na Nuvem]
```

## Fases do projeto
1. **Fase 1: UI/UX & Banco**: Mapeamento de fluxos, design Figma e tabelas relacionais do banco.
2. **Fase 2: APIs & Painel do Personal**: Autenticações, cadastros de treinos e assinaturas Stripe.
3. **Fase 3: Aplicativo do Aluno**: Interfaces mobile, listagem de treinos e cronômetros.
4. **Fase 4: Testes, Lojas & Deploy**: EAS Builds, submissões em lojas e deploy de produção web.

## Checklist por fase

### Fase 1: UI/UX & Banco
- [ ] A tabela `workouts` possui RLS ativado isolando treinos por treinador e aluno?
- [ ] O banco de dados PostgreSQL possui relacionamentos consistentes de chaves estrangeiras?

### Fase 2: APIs & Painel do Personal
- [ ] A rota de escrita de exercícios valida payloads de entrada com Zod schemas?
- [ ] O painel do personal Next.js possui suporte a modo escuro nativo?

### Fase 3: Aplicativo do Aluno
- [ ] O aplicativo móvel possui suporte a armazenamento local offline para visualização de treinos sem sinal?
- [ ] Os botões de conclusões de exercícios possuem zonas de toque mínimas de 44x44px?

### Fase 4: Testes, Lojas & Deploy
- [ ] Testei o fluxo completo de pagamento de mensalidade no Stripe Sandbox?
- [ ] As variáveis de ambiente do aplicativo móvel estão devidamente configuradas no EAS CLI?

## Critérios de qualidade
- O aplicativo do aluno deve carregar o treino do dia em menos de 1 segundo (uso de cache local offline).
- O Cumulative Layout Shift (CLS) do painel web do personal deve ser nulo no carregamento de listagens de alunos.
- A cobertura de testes unitários nas lógicas de cálculos de avaliações físicas (anamnese) deve ser de 90%.

## Critérios de aprovação
- O personal trainer consegue criar um treino de periodização, o aluno visualiza o treino em seu aplicativo móvel, marca como concluído e visualiza o histórico no dashboard.
- Pagamentos recorrentes de faturas Stripe Webhooks processando com sucesso sem perdas.
- Lançamentos iniciais nas lojas Apple TestFlight e Google Play Console aprovados.

## Entregáveis
- Repositório Git contendo o painel web Next.js e aplicativo React Native Expo.
- Migrations físicas do PostgreSQL integradas sob controle de versão.
- Documentação técnica das especificações das APIs de treinos.

## Riscos
- **Quedas de Sinal em Academias**: Alunos incapazes de carregar os treinos do dia devido a conexões 3G lentas ou bloqueios físicos nas salas de musculação.
- **Inconsistências de Avaliações**: Cálculos de taxas de gordura corporal ou anamnese incorretos por falhas matemáticas em código JavaScript local.

## Mitigações
- Implemente persistência local de dados (AsyncStorage ou SQLite local) no aplicativo do aluno para carregar o treino anteriormente sincronizado em modo offline.
- Escreva testes unitários rigorosos cobrindo todas as fórmulas matemáticas de anamnese e avaliações físicas.

## Exemplos
### Exemplo de Entidades de Banco de Dados de Treinos e Avaliações

A tabela abaixo descreve as tabelas relacionais de periodização de exercícios:

| Tabela | Chave Primária | Chaves Estrangeiras | Colunas de Controle |
|---|---|---|---|
| `workouts` | `id` (UUID) | `student_id`, `trainer_id` | `name`, `day_of_week`, `is_active` |
| `exercises` | `id` (UUID) | `workout_id` | `name`, `sets` (int), `reps` (int), `rest_seconds` |
| `evaluations` | `id` (UUID) | `student_id`, `trainer_id` | `weight`, `height`, `body_fat` (numeric) |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO: [Nome do Sistema de Personal Trainer]

---

## 1. Identificação Técnica (SaaS Specs)
- **Nome do SaaS**: [Nome Comercial]
- **Plataforma Web Personal**: [Link do Painel]
- **Aplicativo Aluno**: React Native Expo (Android/iOS)

## 2. Fórmulas de Avaliação Física Adotadas
- **Cálculo de IMC**: Peso / (Altura * Altura)
- **Fórmula de Percentual de Gordura**: [Jackson & Pollock 3 Dobras / 7 Dobras]

## 3. Status de Módulos e Aplicativos

| Recurso | Tipo | Responsável | Status |
|---|---|---|---|
| Landing Page | Web Next.js | [Frontend Architect] | `[Pendente / Done]` |
| API de Exercícios | Backend | [Backend Architect] | `[Pendente / Done]` |
| Aplicativo do Aluno | Mobile Expo | [Frontend Architect] | `[Pendente / Done]` |
| Configuração Stripe | Financeiro | [Backend Architect] | `[Pendente / Done]` |
```
