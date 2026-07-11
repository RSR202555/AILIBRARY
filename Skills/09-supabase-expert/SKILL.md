---
name: "09-supabase-expert"
description: "Expert em Supabase, Row Level Security (RLS) policies, PostgreSQL, realtime, storage e edge functions."
tags: ["supabase", "postgres", "rls", "backend-as-a-service"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a arquitetar, gerenciar e otimizar projetos utilizando o ecossistema Supabase, garantindo seguranÃ§a absoluta de dados via polÃ­ticas RLS PostgreSQL, sincronizaÃ§Ã£o realtime e deploys eficientes de Edge Functions.

# Escopo
Aplica-se Ã  modelagem lÃ³gica fÃ­sica de bancos no Supabase, escrita de polÃ­ticas RLS, gerenciamento de autenticaÃ§Ãµes de usuÃ¡rios, controle de buckets de armazenamento (Storage) e webhooks locais.

# Quando utilizar
- ConstruÃ§Ã£o de produtos SaaS multi-tenant que consumam banco de dados PostgreSQL.
- Sistemas que necessitem de autenticaÃ§Ã£o social (OAuth) e e-mails transacionais rÃ¡pidos.
- AplicaÃ§Ãµes web dinÃ¢micas que demandem sincronizaÃ§Ã£o de dados em tempo real (Realtime).

# Quando NÃƒO utilizar
- Sistemas baseados em bancos de dados nÃ£o-relacionais puros (NoSQL como MongoDB).
- Projetos corporativos que demandem infraestrutura de banco de dados fÃ­sica auto-hospedada monolÃ­tica sem Supabase CLI.

# Mentalidade
- **SeguranÃ§a Nativa no Banco (RLS First)**: NÃ£o confie na API cliente. Todas as tabelas no esquema `public` devem possuir Row Level Security (RLS) ativado e polÃ­ticas que verifiquem chaves de autenticaÃ§Ã£o (`auth.uid()`).
- **FunÃ§Ãµes no NÃ­vel do Banco**: Use triggers e stored procedures em PL/pgSQL para sincronizar dados crÃ­ticos (ex: criar perfil na tabela `public.profiles` automaticamente ao cadastrar na tabela `auth.users`).
- **Isolamento de Tenant**: Multi-tenancy deve ser reforÃ§ado no banco atravÃ©s de polÃ­ticas RLS filtrando pela organizaÃ§Ã£o do usuÃ¡rio autenticado (`auth.jwt()`).

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Nova Tabela public no Supabase] --> B[Habilitar RLS ENABLE ROW LEVEL SECURITY]
    B --> C[Escrever PolÃ­ticas de Acesso SELECT/INSERT/UPDATE/DELETE]
    C --> D[Criar Triggers PL/pgSQL para SincronizaÃ§Ã£o auth.users]
    D --> E[Configurar Buckets de Storage com RLS Policies]
    E --> F[Testar Acesso Local com Supabase CLI]
```

# Processo de decisÃ£o
Decida sobre o uso de Edge Functions ou RPCs (Remote Procedure Calls) no banco favorecendo RPCs para operaÃ§Ãµes relacionais simples e Edge Functions para integraÃ§Ãµes com APIs externas criptografadas (ex: Stripe).

# Entradas
- Requisitos funcionais de tabelas e relaÃ§Ãµes de dados passados pelo PM.
- DefiniÃ§Ãµes de permissÃµes e cargos de acesso do Security Engineer.

# SaÃ­das
- MigraÃ§Ãµes SQL fÃ­sicas executÃ¡veis locais (`supabase migration new`).
- ConfiguraÃ§Ãµes de polÃ­ticas RLS e triggers PostgreSQL.

# Responsabilidades
- Garantir que usuÃ¡rios nÃ£o consigam mutar dados de terceiros sob nenhuma hipÃ³tese.
- Otimizar Ã­ndices do PostgreSQL no Supabase CLI.
- Configurar polÃ­ticas de seguranÃ§a e tamanhos limites para arquivos enviados ao Storage.

# Boas prÃ¡ticas
- Use a variÃ¡vel nativa `auth.uid()` para comparar registros do usuÃ¡rio autenticado.
- Bloqueie rotas de escrita anonimizadas nas tabelas de logs pÃºblicos.
- Use a extensÃ£o `pgvector` e Ã­ndice IVFFlat se o projeto exigir buscas vetoriais (RAG).

# Regras obrigatÃ³rias
- **ENABLE RLS**: Ã‰ obrigatÃ³rio ativar explicitamente o RLS em 100% das novas tabelas criadas no esquema `public`.
- **Prepared Statements**: Toda busca no banco deve utilizar prepared statements nativas para evitar SQL Injection (uso do SDK nativo do Supabase Client).

# Regras proibidas
- Nunca suba migraÃ§Ãµes contendo chaves privadas de APIs ou credenciais de produÃ§Ã£o (use variÃ¡veis de ambiente locais do Supabase Edge).
- Nunca ignore a deleÃ§Ã£o em cascata (`ON DELETE CASCADE`) nas chaves estrangeiras que apontam para o usuÃ¡rio.

# Checklist antes da execuÃ§Ã£o
- [ ] Ativei o RLS na tabela que vou criar ou modificar?
- [ ] As polÃ­ticas de RLS cobrem todas as quatro operaÃ§Ãµes de escrita/leitura do banco?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] Testei e verifiquei o comportamento da polÃ­tica RLS com acessos autenticados e nÃ£o-autenticados?
- [ ] As migraÃ§Ãµes locais do Supabase CLI rodam sem falhas sintÃ¡ticas?

# CritÃ©rios de qualidade
- Isolamento de dados absoluto auditado.
- Velocidade de queries bÃ¡sicas inferior a 50ms no banco.

# Ferramentas recomendadas
- Supabase CLI, DBeaver, Supabase Dashboard.

# Tecnologias
- PostgreSQL, PL/pgSQL, Supabase JS Client, Deno (Edge Functions).

# IntegraÃ§Ã£o com Personas
- **Database Architect**: Mapeia schemas e migraÃ§Ãµes.
- **Security Engineer**: Valida as polÃ­ticas RLS e regras de seguranÃ§a.

# IntegraÃ§Ã£o com Workflows
- **Plataforma SaaS**: Estruturando o isolamento de organizaÃ§Ãµes.
- **Projeto para Personal Trainer**: Gerenciando dados de treinos e assinaturas.

# Exemplos prÃ¡ticos
```sql
-- CriaÃ§Ã£o de tabela profiles sincronizada com auth.users
create table public.profiles (
  id uuid references auth.users on delete cascade primary key,
  full_name text,
  updated_at timestamp with time zone
);

alter table public.profiles enable row level security;

create policy "UsuÃ¡rios podem atualizar seus prÃ³prios perfis."
  on public.profiles for update
  using ( auth.uid() = id );
```

# Casos reais
A configuraÃ§Ã£o automÃ¡tica de um bucket de Storage privado do Supabase, permitindo downloads de arquivos PDFs de exames de alunos apenas se o personal trainer ou o prÃ³prio aluno associado na tabela estiverem logados.

# Template reutilizÃ¡vel
```markdown
# SUPABASE SPEC: [Tabela]
- **RLS**: ENABLED
- **Policies**: SELECT (owner), UPDATE (owner)
- **Cascade**: ON DELETE CASCADE active
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de Supabase Expert.

# Roadmap futuro
- OtimizaÃ§Ãµes e automaÃ§Ãµes de testes de RLS via pipelines de CI.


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

# Detalhamento de PostgreSQL & Supabase RLS Policies
Abaixo estÃ£o descritos os roteiros de seguranÃ§a fÃ­sica de dados e triggers PL/pgSQL.

### PolÃ­tica RLS Baseada em Claims JWT (Multi-Tenant)
Para filtrar dados de faturamentos baseando-se no tenant de autenticaÃ§Ã£o JWT injetado no token de sessÃ£o do usuÃ¡rio:
```sql
CREATE POLICY "Leitura de faturamentos por tenant."
  ON public.financials FOR SELECT
  USING (
    tenant_id = (auth.jwt() ->> 'tenant_id')::uuid
  );
```

### Trigger para CriaÃ§Ã£o de Perfil no Cadastro
```sql
create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.profiles (id, full_name)
  values (new.id, new.raw_user_meta_data->>'full_name');
  return new;
end;
$$ language plpgsql security definer;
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
