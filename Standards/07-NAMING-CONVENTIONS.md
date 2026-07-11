# Convenções de Nomenclatura Oficial (07-NAMING-CONVENTIONS)

---

## Objetivo
O objetivo deste documento é estabelecer os padrões oficiais de nomenclatura para todas as pastas, arquivos, variáveis, funções, componentes, tabelas de banco de dados, branches do Git e padrões de commit da nossa software house. Esta normatização garante consistência visual, facilita buscas automáticas no terminal e elimina ambiguidades no trabalho diário de nossa equipe de engenharia.

---

## Escopo
Este padrão aplica-se a toda a estrutura física da **AI-Library** e a todas as bases de código-fonte de projetos desenvolvidos na empresa.

---

## Estrutura
As regras de nomenclatura cobrem os seguintes pilares fundamentais:

1. **Pastas e Arquivos**: Organização física de diretórios.
2. **Ativos de IA**: Skills, Prompts, Personas e Workflows.
3. **Controle de Versão (Git)**: Branches, Mensagens de Commits e Tags.
4. **Programação (Código)**: Componentes React, Variáveis, Funções e Classes TypeScript.
5. **Banco de Dados (SQL)**: Tabelas, Colunas, Triggers e Policies.

---

## Convenções

### 1. Padrões de Casing Aceitos

A tabela abaixo resume a aplicação de cada tipo de escrita na empresa:

| Padrão (Casing) | Uso Principal | Exemplo |
|---|---|---|
| **kebab-case** | Pastas do repositório, arquivos markdown, assets, branches Git | `01-master-ui`, `db-migration` |
| **snake_case** | Variáveis de ambiente, tabelas PostgreSQL, colunas de banco | `stripe_customer_id`, `created_at`|
| **PascalCase** | Componentes React, classes TypeScript, interfaces, tipos | `ThemeToggle`, `WorkoutCardProps`|
| **camelCase** | Variáveis locais, funções JavaScript/TypeScript, propriedades | `isUserEligible`, `updateProfile` |

### 2. Mensagens de Commit (Conventional Commits)
Siga o padrão: `<tipo>(<escopo>): <descrição curta em letras minúsculas>` (ex: `feat(skill): add supabase RLS policies guidelines`).

---

## Regras

- **Proibido usar caracteres especiais em pastas**: Nunca utilize acentos, espaços, parênteses ou caracteres especiais em nomes de pastas e arquivos no Git.
- **Strict Prefix em Branches**: Branches do Git de trabalho devem iniciar obrigatoriamente com prefixo de tipo: `feature/`, `bugfix/` ou `chore/`.
- **Nomenclatura Semântica em Código**: Variáveis booleanas em código React/TypeScript devem ser prefixadas com verbos auxiliares (ex: `isLoaded`, `hasAccess`, `shouldRender`), proibindo termos puros (ex: `loaded`, `access`).

```mermaid
flowchart TD
    A[Nova Branch Git] --> B{Tipo de Alteração?}
    B -- Nova Funcionalidade --> C[feature/nome-da-feature]
    B -- Correção de Bug --> D[bugfix/nome-do-bug]
    B -- Tarefa Administrativa --> E[chore/nome-da-tarefa]
    C --> F[Commit seguindo Conventional Commits]
    D --> F
    E --> F
```

---

## Exemplos

### Antes / Depois: Nomenclatura no Código e no Repositório

A tabela abaixo contrasta práticas problemáticas com a convenção correta:

| Tipo de Ativo | Nome Problemático (Antes) | Nome Correto (Depois) |
|---|---|---|
| Pasta de Skill | `MinhaSkill_React` | `03-react-expert` |
| Arquivo de Template | `PR Template novo.md` | `pr_template_v2.md` |
| Variável Booleana | `eligible` | `isUserEligible` |
| Tabela PostgreSQL | `UsersProfile` | `user_profiles` |
| Componente React | `button_v2.tsx` | `Button.tsx` |

---

## Checklist

- [ ] Todas as pastas de Skills utilizam numeração sequencial de dois dígitos e `kebab-case`?
- [ ] As variáveis locais de código TypeScript utilizam `camelCase`?
- [ ] As tabelas e colunas do PostgreSQL estão escritas em `snake_case` e letras minúsculas?
- [ ] As novas branches do Git foram criadas utilizando o prefixo correspondente (`feature/`, `bugfix/`)?
- [ ] As mensagens de commit seguem a convenção Conventional Commits?

---

## Template

Abaixo está o checklist de conformidade rápida de nomenclatura que deve ser colado em templates de Pull Request:

```markdown
### 🏷️ Verificação de Nomenclatura

- [ ] Pastas e arquivos criados usam `kebab-case` (sem espaços ou acentos)?
- [ ] Componentes React usam `PascalCase` e funções locais usam `camelCase`?
- [ ] Banco de dados utiliza `snake_case` e nomes no plural para tabelas?
- [ ] Branch Git de desenvolvimento segue o formato `feature/descriçao` ou `bugfix/descriçao`?
- [ ] Commits de alteração utilizam o padrão Conventional Commits?
```

---

## Referências
- **Conventional Commits Specification**: Padrão internacional de estruturação de mensagens de alteração em sistemas Git.
- **PostgreSQL Style Guide**: Convenções recomendadas de nomenclatura de banco de dados por DBAs sêniores.
- **Airbnb JavaScript Style Guide**: Padrões recomendados de codificação e escrita de variáveis camelCase/PascalCase.
