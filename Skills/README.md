# 🛠️ Playbook e Manual do Núcleo de Skills (Skills)

---

## Visão Geral
Este diretório centraliza as **Skills** (habilidades de IA) oficiais da software house. Elas funcionam como manuais lógicos cognitivos para ensinar as inteligências artificiais agenticas (como o Antigravity) **COMO PENSAR** e se comportar durante o desenvolvimento de software nos projetos da nossa software house.

---

## 🏛️ Arquitetura das Skills & Categorias
Para escalabilidade a longo prazo, as Skills são divididas em quatro categorias funcionais fundamentais:

| Categoria | Descrição do Escopo | Skills Incluídas (Exemplos) |
|---|---|---|
| **01. Design & UX** | Regras de estética premium, micro-interações, usabilidade e DS | `01-master-ui`, `02-ux-specialist`, `03-design-system-architect` |
| **02. Frontend** | Tecnologias clientes, frameworks e estilizações utility-first | `04-react-architect`, `05-typescript-architect`, `06-tailwind-expert` |
| **03. Backend & DB** | Estruturas de servidores, APIs e lógicas relacionais de dados | `09-supabase-expert`, `10-node-expert`, `11-api-architect` |
| **04. Qualidade & Processos**| Auditorias de segurança, revisões de código e fluxos de Rian | `17-accessibility`, `19-code-review`, `20-rian-dev-workflow` |

---

## 🔄 Fluxo de Carregamento & Contexto
Quando uma nova tarefa é inicializada pelo desenvolvedor, a IDE ou o agente de IA deve carregar as Skills no contexto seguindo a hierarquia lógica de dependências:

```mermaid
flowchart TD
    A[Gatilho de Nova Tarefa] --> B[Carregar 20-rian-dev-workflow - Governança Máxima]
    B --> C[Identificar Tecnologia do Escopo]
    C --> D[Carregar Skills Técnicas Necessárias ex: 04-nextjs-expert]
    D --> E[Injetar Personas Mapeadas no Contexto]
    E --> F[Iniciar Execução de Codificação Limpa]
```

### Exemplo
Se a tarefa for "Mapear tabelas de faturamentos de SaaS no Supabase":
1. O agente carrega a Skill de governança máxima: [20-rian-dev-workflow](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/20-rian-dev-workflow/SKILL.md) (para compreender as prioridades de Rian).
2. O agente carrega a Skill de banco: [09-supabase-expert](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/09-supabase-expert/SKILL.md) (para entender regras de RLS).
3. O agente carrega a Skill de design tokens: [06-tailwind-expert](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/Skills/06-tailwind-expert/SKILL.md) (se houver visualização de dados).

---

## ➕ Como Criar Novas Skills
Para estender nossa biblioteca adicionando uma nova Skill:
1. Crie uma subpasta com numeração de dois dígitos em ordem sequencial (ex: `Skills/21-new-skill-name/`).
2. Crie o arquivo `SKILL.md` dentro da pasta.
3. O arquivo deve começar com Frontmatter YAML e conter **exatamente as 25 seções obrigatórias** Markdown em português detalhadas no playbook `01-SKILL-STANDARD.md`.
4. Garanta que o line count do arquivo final esteja estritamente entre **200 e 500 linhas**.

---

## 🏷️ Convenções & Versionamento
- **Nomenclatura**: Nomes de pastas devem usar kebab-case (ex: `04-nextjs-expert`). Nomes de arquivos de Skill são estritamente `SKILL.md` em caixa alta.
- **Versionamento SemVer**: Atualizações secundárias de documentação incrementam a versão PATCH (ex: `1.0.1`). Modificações em regras estruturais críticas incrementam versões MINOR ou MAJOR.
- **Auditoria de PR**: Todo Pull Request que modifique uma Skill deve ser avaliado no linter automático de markdown antes de ser aprovado na branch principal.
