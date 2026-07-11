# 🧠 AI-Library: Acelerador de Engenharia de IA

Bem-vindo ao **AI-Library**, a central de conhecimento reutilizável e governança técnica de nossa *software house*. Este repositório foi projetado como um ativo permanente, independente de qualquer aplicação ou base de código específica, estruturado para orquestrar e otimizar interações de Engenharia de Inteligência Artificial em todos os nossos projetos presentes e futuros.

Esta documentação define o modelo operacional da biblioteca, fornecendo as convenções, os padrões de qualidade (inspirados em **Stripe, Vercel, Google e Linear**) e a governança de versão necessários para sustentar um crescimento de longo prazo escalável.

---

## 📖 Visão Geral & Objetivos

A Engenharia de Software Moderna exige mais do que a simples escrita de código; ela demanda a governança estrita de como as inteligências artificiais agenticas codificam, testam e revisam nossos sistemas. O **AI-Library** atua como essa camada de governança.

### Objetivos Principais
- **Aceleração de Onboarding**: Garantir que novos desenvolvedores e agentes autônomos compreendam instantaneamente os padrões estéticos e lógicos da empresa.
- **Independência de Projetos**: Manter os ativos de IA isolados de códigos específicos para permitir o compartilhamento universal.
- **Garantia de Qualidade Visual e Arquitetural**: Manter a uniformidade visual premium (Stripe/Linear style) e a integridade de banco de dados (RLS, integridade relacional).
- **Reprodutibilidade Estrita**: Fornecer boilerplates e templates determinísticos para evitar a duplicação lógica (DRY) e o retrabalho.

---

## 📂 Estrutura Completa das Pastas

A biblioteca é estruturada de forma modular, categorizando ativos cognitivos (Skills, Prompts, Personas, Workflows) de ativos operacionais (Boilerplates, Templates, Components, Design-Systems, Checklists, References, Docs, Assets):

```
AI-Library/
├── README.md               # Este documento (Manual de Governança)
├── CHANGELOG.md            # Histórico de alterações e auditoria de versões (SemVer)
├── LICENSE                 # Termos de licença de uso (MIT)
├── .gitignore              # Regras de exclusão de arquivos Git
│
├── Skills/                 # Diretrizes e regras de arquitetura para Agentes de IA
├── Prompts/                # Instruções e prompts de sistema estruturados
├── Personas/               # Perfis de comportamento e especialidades de agentes
├── Workflows/              # Processos sequenciais e fluxos lógicos operacionais
├── Boilerplates/           # Esqueletos e estruturas iniciais de projetos configurados
├── Templates/              # Modelos estruturados de arquivos (Markdown, YAML, JSON)
├── Components/             # Componentes de interface atômicos/moleculares premium
├── Design-Systems/         # Design tokens, temas Tailwind e padrões tipográficos
├── Checklists/             # Roteiros sistemáticos de checagem pré/pós desenvolvimento
├── References/             # Documentação técnica e artigos de referência externa
├── Docs/                   # Manuais internos, glossários e guias corporativos
└── Assets/                 # Imagens, logotipos, diagramas estáticos e mídias
```

---

## 🛠️ Como Utilizar: Fluxo Recomendado

Para obter o máximo rendimento da biblioteca, sugerimos o seguinte fluxo de trabalho durante o ciclo de desenvolvimento de uma nova funcionalidade:

```mermaid
flowchart TD
    A[Início da Tarefa] --> B[Consultar Docs & Checklists]
    B --> C[Instanciar Boilerplate / Template se necessário]
    C --> D[Ativar Personas & Prompts no Agente]
    D --> E[Executar Desenvolvimento guiado por Skills]
    E --> F[Revisar com Checklists de Entrega]
    F --> G[Fim da Tarefa / Deploy]
```

1. **Fase de Planejamento**: Consulte `Docs/` e `Checklists/` para compreender os limites arquiteturais do módulo a ser construído.
2. **Fase de Inicialização**: Se for um novo módulo ou arquivo, use as estruturas limpas disponíveis em `Boilerplates/` e `Templates/`.
3. **Fase de Engenharia de Prompt**: Alimente sua ferramenta/agente de IA com as `Personas/` e `Prompts/` adequados para aquela atividade.
4. **Fase de Execução**: Execute o desenvolvimento guiando-se estritamente pelas diretivas técnicas das `Skills/` aplicáveis (ex: React, Tailwind, Supabase).
5. **Fase de Validação**: Submeta o código gerado aos checklists de revisão final definidos em `Checklists/` e execute o script de testes.

---

## ➕ Como Evoluir & Adicionar Novos Ativos

### 1. Como adicionar novas Skills
- Crie um subdiretório em `Skills/` seguindo a ordenação sequencial de dois dígitos (ex: `Skills/21-new-skill-name/`).
- Crie o arquivo `SKILL.md` internamente.
- O arquivo deve possuir Frontmatter YAML válido com os campos obrigatórios (`name`, `description`, `tags`, `version`, `author`).
- O corpo deve conter exatamente as 13 seções em português estabelecidas no padrão de Skills, contendo entre **200 e 500 linhas** de conteúdo detalhado.

### 2. Como criar novos Prompts
- Crie um arquivo em `Prompts/` usando extensão `.md` e nomenclatura em kebab-case.
- Descreva no topo o objetivo do prompt e as variáveis dinâmicas aceitas (ex: `{{context}}`).
- Forneça blocos de código com exemplos claros do formato de resposta desejado.

### 3. Como criar novas Personas
- Crie um arquivo markdown em `Personas/` (ex: `personas/security_auditor.md`).
- Defina o comportamento do agente (Role, Context, Constraints, Tone, Target Audience).
- Inclua exemplos de interações de "antes/depois" para calibrar o modelo de linguagem (Few-shot learning).

### 4. Como criar novos Workflows
- Crie um subdiretório em `Workflows/` detalhando o processo operativo.
- Desenhe obrigatoriamente um fluxograma **Mermaid** dinâmico mapeando as tomadas de decisão.
- Descreva as entradas (Inputs), etapas de processamento e saídas (Outputs) esperadas.

### 5. Como criar novos Boilerplates
- Adicione uma versão limpa, sem dados confidenciais, do projeto inicial na pasta `Boilerplates/`.
- Remova todas as pastas de cache (`node_modules`, `.next`, dist).
- O boilerplate deve compilar e rodar localmente sem erros adicionais apenas executando os comandos descritos no seu README específico.

### 6. Como criar novos Templates
- Adicione o modelo em formato `.md`, `.json`, `.yaml` ou `.ts` sob o diretório `Templates/`.
- Insira comentários explicativos sobre onde o desenvolvedor deve preencher suas variáveis personalizadas.

---

## 🏷️ Convenções de Nomenclatura

Para garantir a integridade da árvore do repositório à medida que centenas de arquivos forem adicionados, as regras de nomenclatura abaixo devem ser seguidas de forma estrita:

| Categoria | Padrão de Pasta | Padrão de Arquivo | Extensão | Exemplo |
|---|---|---|---|---|
| **Skills** | `XX-kebab-case` | `SKILL` | `.md` | `Skills/10-supabase/SKILL.md` |
| **Prompts** | Não aplicável | `kebab-case` | `.md` | `Prompts/code-refactor.md` |
| **Personas** | Não aplicável | `snake_case` | `.md` | `Personas/frontend_architect.md` |
| **Workflows** | `kebab-case` | `kebab-case` | `.md` | `Workflows/ci-cd-flow/README.md` |
| **Boilerplates**| `kebab-case` | Variado (Projeto) | Variado | `Boilerplates/nextjs-starter/` |
| **Templates** | Não aplicável | `snake_case` | `.md` / `.json` | `Templates/implementation_plan.md` |
| **Components** | `PascalCase` | `PascalCase` | `.tsx` / `.css` | `Components/Dropdown/Dropdown.tsx` |
| **Checklists** | Não aplicável | `kebab-case` | `.md` | `Checklists/pr-review.md` |

---

## 🔄 Versionamento Semântico (SemVer)

O **AI-Library** adora o padrão **SemVer (2.0.0)** para controlar a evolução de seus ativos. Cada alteração relevante deve atualizar a versão global no `CHANGELOG.md` e a versão local de cabeçalho do arquivo correspondente:

- **PATCH (x.x.Y)**: Correção de bugs de sintaxe, pequenos ajustes de digitação nos READMEs, adição de itens menores a checklists ou updates secundários de dependências de boilerplates.
- **MINOR (x.Y.x)**: Criação de novas Skills, novos Prompts, novos Boilerplates ou novos componentes de UI que não forcem refatorações na estrutura atual.
- **MAJOR (Y.x.x)**: Alterações arquiteturais profundas (ex: mudança do Supabase para Firebase nas diretrizes corporativas, remoção de seções obrigatórias de documentação ou quebra de compatibilidade em fluxos).

---

## 🐙 Git: Governança, Branches e Commits

Esta biblioteca funciona como um repositório Git autônomo. Para manter o histórico limpo e auditável, siga as regras abaixo:

### Convenção de Commits
Adotamos o padrão **Conventional Commits**:
- `feat(skill)`: Adição de uma nova skill.
- `feat(prompt)`: Criação de novo prompt estruturado.
- `fix(docs)`: Correção de instruções, links ou regras nos manuais.
- `refactor(boilerplate)`: Atualização estrutural em boilerplates de código.
- `chore(git)`: Alterações em `.gitignore` ou configurações gerais de build.

*Exemplo*: `feat(skill): add 21-graph-ql expertise manual`

### Organização de Branches
- **`main`**: Ramo de produção estável. Todo merge em `main` deve corresponder a uma nova tag de versão no Git (ex: `v1.0.0`).
- **`develop`**: Ramo de integração de novos ativos.
- **`feature/*`**: Ramificações temporárias para o desenvolvimento de novas Skills, Prompts ou Templates (ex: `feature/add-supabase-realtime-skill`).

---

## 🔗 Como Compartilhar a Biblioteca Entre Projetos

Existem três formas recomendadas de reutilizar o **AI-Library** em diferentes projetos da software house sem duplicar fisicamente os arquivos:

### 1. Links Simbólicos (Symlinks) - Desenvolvimento Local
Crie um link de desenvolvimento local no seu projeto específico apontando para o diretório físico da biblioteca centralizada no seu computador.
- **Windows (PowerShell Administrador)**:
  ```powershell
  New-Item -ItemType SymbolicLink -Path "C:\Projetos\MeuProjetoSaaS\.agents\skills" -Target "C:\Users\rsrde\OneDrive\PROJETOS\AI LIBRARY\AI-Library\Skills"
  ```

### 2. Git Submodules - Controle de Versão Integrado
Adicione o repositório do **AI-Library** como um submódulo git no repositório do seu projeto específico:
```bash
git submodule add https://github.com/sua-empresa/ai-library.git .agents/skills
```

### 3. Compartilhamento em Nuvem e Mapeamento de IDE
Configure o arquivo global de customizações da sua IDE para ler diretamente a pasta `AI-Library/` localizada no seu diretório sincronizado (ex: OneDrive ou Google Drive corporativo).

---

## 📈 Roadmap Futuro

- [ ] Integração de validação estática automatizada de Markdown em pipelines de CI (Linter de Docs).
- [ ] Geração dinâmica de portal web de documentação (VitePress/Redoc) a partir do diretório `Docs/`.
- [ ] Adição de CLI proprietária para inicialização rápida de Boilerplates e injeção automática de Templates nos projetos locais.
- [ ] Expansão da biblioteca para cobrir modelos LLM locais auto-hospedados (Ollama/LlamaEdge).
