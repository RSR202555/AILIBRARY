# Lista de Checagem e Revisão Oficial (10-REVIEW-CHECKLIST)

---

## Objetivo
O objetivo deste documento é consolidar a lista de checagem (checklist) oficial que deve ser obrigatoriamente preenchida em Pull Requests de novos ativos da **AI-Library**. Este checklist garante que revisores técnicos humanos e corretores de IA tenham um roteiro rigoroso e objetivo para auditar a conformidade estrutural, nomenclatura, SemVer e segurança física de cada novo ativo proposto.

---

## Escopo
Este checklist deve ser copiado e preenchido na descrição de todos os Pull Requests direcionados para a branch `develop` ou `main` de nossa biblioteca global `AI-Library/`.

---

## Estrutura
O checklist é categorizado para cobrir todos os tipos de ativos operacionais de nossa biblioteca:

1. **Revisão Global (Repositório)**: Convenções de Git, commit, nomenclaturas de pastas e arquivos.
2. **Revisão de Skills (`Skills/`)**: Line-counts, 13 seções, frontmatter e ausência de placeholders.
3. **Revisão de Prompts (`Prompts/`)**: Variáveis dinâmicas `{{var}}`, few-shot prompts e escopo de atuação.
4. **Revisão de Personas (`Personas/`)**: Senioridade, tom de voz e diretrizes de comunicação.
5. **Revisão de Workflows (`Workflows/`)**: Diagrama Mermaid funcional e etapas.
6. **Revisão de Boilerplates (`Boilerplates/`)**: `.env.example`, npm ci clean e compilação do TypeScript.

---

## Convenções

### 1. Caixas de Marcação Ativas
- Toda caixa de verificação deve usar o formato markdown `- [ ]`.
- O revisor deve marcar com um "x" (`- [x]`) apenas as checagens que passaram com sucesso na auditoria.

### 2. Fluxo de Dupla Aprovação (Four-Eyes Principle)
Revisões críticas de infraestrutura e segurança exigem aprovação de pelo menos dois membros seniores da equipe.

---

## Regras

- **Proibido Auto-Aprovação**: Nenhum desenvolvedor está autorizado a aprovar seu próprio Pull Request. O PR deve ser revisado e assinado por outro membro da equipe de engenharia.
- **Rigor de Zero Erros de Validação**: O script de testes deve rodar no ambiente de Integração Contínua e retornar sucesso (exit code 0) antes que o revisor inicie a leitura humana do código.
- **Evite Aprovações Parciais**: Se qualquer item do checklist de auditoria falhar, o PR deve ser marcado como `Changes Requested` no Git e retornar ao desenvolvedor para correções.

```mermaid
flowchart TD
    A[Desenvolvedor submete PR] --> B[Roda CI de Validação]
    B --> C{CI Passou?}
    C -- Não --> D[Dev Corrige Código local]
    C -- Sim --> E[Revisor copia Checklist no PR]
    E --> F[Auditoria Linha por Linha]
    F --> G{Todos itens marcados com X?}
    G -- Não --> H[Bloqueia Merge / Solicita Ajustes]
    G -- Sim --> I[Merge Aprovado na main]
```

---

## Exemplos

### Tabela de Severidade de Itens de Checklist

| Categoria | Item Crítico de Checagem | Severidade | Ação se Falhar |
|---|---|---|---|
| Geral | Chaves de segurança expostas | Crítico (Bloqueante) | Bloqueia PR e expurga commit |
| Skills | Ausência das 13 seções Markdown | Moderado | Solicita refatoração de headers |
| Boilerplates | Erro de build no TypeScript | Crítico (Bloqueante) | Rejeita PR para correções locais |
| Geral | Nomenclatura fora do padrão kebab-case | Leve | Solicita renomear pastas |

---

## Checklist

- [ ] A descrição do Pull Request inclui a cópia do template oficial de checklist deste documento?
- [ ] O script automatizado de verificação rodou e passou sem emitir avisos na esteira de CI?
- [ ] Mapeei todas as dependências adicionais introduzidas pelos boilerplates?
- [ ] Os itens de segurança de banco (RLS) e pagamentos (idempotência) foram estritamente validados?
- [ ] A versão do CHANGELOG.md foi devidamente incrementada seguindo o padrão SemVer?

---

## Template

Abaixo está o template completo que deve ser colado em todas as descrições de Pull Requests de alteração do repositório:

```markdown
# PULL REQUEST: [Título Curto e Direto]

## Descrição do Ativo Adicionado/Modificado
[Descreva brevemente o escopo e o propósito técnico das mudanças propostas]

---

## 🛠️ Checklist de Auditoria Técnica de IA

### 1. Verificação Geral (Git & Repositório)
- [ ] Commits seguem as regras de Conventional Commits (`feat(scope): ...`)?
- [ ] Nomes de pastas e arquivos usam estritamente `kebab-case` sem espaços ou acentos?
- [ ] O arquivo `CHANGELOG.md` foi atualizado incrementando a versão via SemVer?
- [ ] Não há chaves privadas de API expostas em nenhum trecho do código?

### 2. Auditoria de Skills
- [ ] A Skill possui exatamente as 13 seções de cabeçalho Markdown obrigatórias?
- [ ] O arquivo está na pasta `Skills/` sob o nome `SKILL.md`?
- [ ] O tamanho do arquivo está contido entre 200 e 500 linhas?
- [ ] O Frontmatter YAML está preenchido e é sintaticamente válido?
- [ ] Os exemplos de código são funcionais e livres de placeholders genéricos?

### 3. Auditoria de Prompts & Personas
- [ ] Prompts utilizam delimitadores XML (ex: `<CODE_INPUT>`) e variáveis `{{var}}`?
- [ ] Prompts contêm exemplos reais de entrada/saída (Few-shot)?
- [ ] Personas definem senioridade, limites de escopo e diretrizes de comunicação?

### 4. Auditoria de Workflows & Boilerplates
- [ ] O workflow possui diagrama Mermaid válido e legível?
- [ ] O boilerplate compila com sucesso localmente executando `npm run build`?
- [ ] O boilerplate possui o arquivo `.env.example` completo?
```

---

## Referências
- **Google Engineering Practices: Pull Request Review Guides**: Manual de boas práticas de condução de revisões de pull requests.
- **GitHub Pull Request Templates documentation**: Diretrizes de organização e injeção automática de templates em repositórios.
- **OWASP Secure Code Review Guide**: Roteiros recomendados para checagem estática de falhas de segurança em revisões.
