# Padrão de Versionamento (08-VERSIONING-STANDARD)

---

## Objetivo
O objetivo deste documento é estabelecer a política oficial de versionamento e controle de lançamentos (releases) da nossa software house. Esta normatização adota o padrão de Versionamento Semântico (**SemVer** 2.0.0) adaptado para ativos de conhecimento e documentações técnicas, garantindo rastreabilidade histórica completa de alterações.

---

## Escopo
Este padrão aplica-se obrigatoriamente a todos os ativos de Inteligência Artificial, Skills, Prompts, Templates e Boilerplates de código-fonte contidos na **AI-Library**.

---

## Estrutura
O controle de versões do repositório deve ser distribuído em dois níveis de integridade:

1. **Versionamento Global**: Declarado no arquivo central `CHANGELOG.md` e persistido em tags do Git.
2. **Versionamento Local**: Declarado no Frontmatter YAML ou cabeçalho de cada arquivo de ativo individual (ex: `version: "1.2.0"` na Skill).

---

## Convenções

### 1. Versionamento Semântico (SemVer 2.0.0)
As versões são compostas por três números inteiros: `MAJOR.MINOR.PATCH`.

A tabela abaixo descreve quando incrementar cada nível na biblioteca:

| Incremento | Natureza da Alteração | Exemplo de Ação na Biblioteca |
|---|---|---|
| **PATCH** (x.x.Y) | Correções que não alteram as regras de design | Pequenos ajustes textuais, correções de linter em boilerplates |
| **MINOR** (x.Y.x) | Novas regras recomendadas ou novas adições de arquivos | Criação de nova Skill, adição de nova checklist de acessibilidade |
| **MAJOR** (Y.x.x) | Mudanças profundas que quebram compatibilidade | Troca de banco recomendado, mudança de ORM, remoção de regras RLS |

### 2. Formato de Logs de Mudança (Keep a Changelog)
As atualizações devem ser agrupadas no `CHANGELOG.md` sob estas categorias oficiais:
- `Added`: Para novas funcionalidades ou arquivos adicionados.
- `Changed`: Para alterações em arquivos ou comportamentos existentes.
- `Deprecated`: Para recursos que serão removidos em versões futuras.
- `Removed`: Para arquivos ou regras removidas.
- `Fixed`: Para correções de erros ou bugs lógicos.

---

## Regras

- **Proibido Tag sem Changelog**: É proibido criar uma tag de versão Git (ex: `v1.1.0`) sem ter o bloco correspondente registrado no arquivo `CHANGELOG.md`.
- **Rigor de Merge na Branch Principal**: Alterações na branch `main` só devem ocorrer através de Pull Requests aprovados e revisados por pelo menos um arquiteto técnico da equipe.
- **Sincronia de Tags**: O nome da tag do Git deve ser precedido por um caractere "v" em letras minúsculas (ex: `v1.0.0`).

```mermaid
gitGraph
    commit id: "Initial foundation" tag: "v1.0.0"
    branch develop
    checkout develop
    commit id: "feat(skill): add nextjs guide"
    commit id: "fix(docs): path links"
    checkout main
    merge develop id: "Release 1.1.0" tag: "v1.1.0"
```

---

## Exemplos

### Antes / Depois: Mapeamento de Alteração para Incremento de Versão

A tabela abaixo simula o impacto de diferentes alterações na classificação SemVer:

| Alteração Técnica Realizada | Tipo de Incremento | Versão Anterior | Nova Versão |
|---|---|---|---|
| Correção de erro de digitação no `README.md` | PATCH | `1.0.0` | `1.0.1` |
| Adicionado prompt de geração de testes | MINOR | `1.0.1` | `1.1.0` |
| Remoção da recomendação de Express para API | MAJOR | `1.1.0` | `2.0.0` |

---

## Checklist

- [ ] O arquivo `CHANGELOG.md` na raiz foi atualizado com a descrição das alterações?
- [ ] A versão declarada na tag do Git corresponde exatamente à versão do Changelog?
- [ ] O incremento de versão respeita as regras de MAJOR, MINOR e PATCH?
- [ ] O cabeçalho Frontmatter dos ativos modificados foi atualizado com a nova versão local?
- [ ] A tag do Git foi criada com o prefixo "v" em minúscula (ex: `v2.0.0`)?

---

## Template

Abaixo está o modelo padrão para adicionar uma nova seção de alteração ao `CHANGELOG.md`:

```markdown
## [MAJOR.MINOR.PATCH] - YYYY-MM-DD

### Added
- [Breve descrição da nova funcionalidade ou ativo adicionado]

### Changed
- [Descrição de alterações em ativos existentes]

### Fixed
- [Correções de bugs ou links quebrados nos documentos]
```

---

## Referências
- **Semantic Versioning 2.0.0 Spec**: Especificação formal do padrão internacional de versionamento de software.
- **Keep a Changelog Guide**: Boas práticas de redação de históricos de modificação legíveis por humanos.
- **Git Version Tagging Guidelines**: Manual de boas práticas de criação de tags de lançamentos em controle de versão.
