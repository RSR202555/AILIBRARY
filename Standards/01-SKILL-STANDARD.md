# Padrão de Definição de Skills (01-SKILL-STANDARD)

---

## Objetivo
O objetivo deste documento é estabelecer a "Constituição" e a diretriz técnica máxima para a concepção, escrita, formatação e evolução das **Skills** de Inteligência Artificial dentro da biblioteca global. Este padrão assegura que qualquer manual de tecnologia ou conhecimento de framework adicionado siga a mesma lógica estrutural, linguagem profissional e rigor de qualidade exigidos por desenvolvedores sêniores da nossa *software house*.

---

## Escopo
Este padrão aplica-se obrigatoriamente a todos os arquivos de Skills (`SKILL.md`) criados ou modificados em nossa biblioteca global no diretório `AI-Library/Skills/`. Toda habilidade de IA mapeada (ex: React, Next.js, Supabase, APIs, Pagamentos) deve seguir estas regras sem exceções.

---

## Estrutura
Toda Skill é dividida em duas partes principais obrigatórias: o **Frontmatter YAML** e o **Corpo Markdown**.

### 1. Frontmatter YAML
Localizado no topo do arquivo, delimitado por três hífens (`---`). Contém as variáveis de metadados da Skill:
```yaml
---
name: "slug-da-skill"
description: "Resumo objetivo do escopo e propósito técnico da Skill."
tags: ["tag1", "tag2"]
version: "1.0.0"
author: "AI Knowledge Architect"
---
```

### 2. Corpo Markdown (As 13 Seções Obrigatórias)
O conteúdo técnico deve ser estruturado utilizando exatamente os seguintes 13 cabeçalhos Markdown de primeiro nível (`#`) em português:

1. `# Objetivo`: Meta da Skill e justificativa de sua existência.
2. `# Quando utilizar`: Cenários e momentos exatos de ativação.
3. `# Como pensar`: A filosofia técnica e mentalidade a ser adotada pelo agente.
4. `# Fluxo de trabalho`: Etapas de raciocínio sequenciais (com diagrama Mermaid).
5. `# Regras obrigatórias`: Restrições operacionais atômicas (o que **deve** fazer).
6. `# Regras proibidas`: Restrições estritas (o que **nunca** deve fazer).
7. `# Boas práticas`: Dicas de performance, UX e clean code aplicadas.
8. `# Componentes envolvidos`: Módulos de código, APIs e dependências afetadas.
9. `# Checklist antes de gerar código`: Lista de verificações prévias (10+ itens).
10. `# Checklist depois de gerar código`: Lista de auditoria pós-execução (10+ itens).
11. `# Exemplos de uso`: Casos práticos reais de código ou comandos.
12. `# Exemplo de resposta esperada`: Simulação de como o agente deve responder ao usuário.
13. `# Referências`: Links para documentações oficiais e livros de referência técnica.

---

## Convenções

### 1. Limites de Tamanho
Cada documento de Skill deve possuir **entre 200 e 500 linhas** de texto Markdown. Essa restrição garante que a documentação seja profunda o suficiente para guiar o agente de forma produtiva, mas compacta o bastante para caber na janela de contexto de modelos de linguagem modernos.

### 2. Linguagem e Tom
- **Idioma**: Português técnico de nível profissional.
- **Termos Técnicos**: Mantenha jargões consolidados da indústria em inglês quando padrão (ex: *code splitting*, *lazy loading*, *server components*, *prepared statements*, *hooks*).
- **Tom**: Diretivo, pragmático e focado na engenharia.

### 3. Tabelas de Versionamento e Metadados
Toda Skill deve usar tabelas estruturadas para documentar mudanças.

---

## Regras

- **Proibido Placeholders**: É terminantemente proibida a inclusão de trechos como `// adicione sua lógica aqui` ou `...` nos exemplos técnicos. Todo código deve ser funcional e demonstrativo.
- **Isolamento de Segredos**: Nunca comite chaves de API reais, logins ou tokens nos exemplos de uso. Utilize chaves de teste genéricas (ex: `stripe_sk_test_123`).
- **Validação de Tags**: As tags especificadas no Frontmatter devem ser registradas na planilha global de indexação para evitar duplicidade de tags.
- **Exclusividade de Objetivo**: Nenhuma Skill deve cobrir múltiplos tópicos concorrentes. Se uma Skill de banco de dados começar a detalhar animações visuais, essa seção deve ser movida para a respectiva Skill de interface.

```mermaid
flowchart TD
    A[Agente lê a Skill] --> B{Valida Frontmatter?}
    B -- Não --> C[Erro de Estrutura]
    B -- Sim --> D[Mapeia as 13 seções no contexto]
    D --> E{Executa tarefa}
    E --> F[Aplica checklists de QA]
```

---

## Exemplos

### Tabela de Metadados YAML
Abaixo está o mapeamento dos tipos aceitos e regras para preenchimento de metadados:

| Campo | Tipo | Obrigatoriedade | Regra |
|---|---|---|---|
| `name` | String | Obrigatório | Kebab-case, único na biblioteca |
| `description` | String | Obrigatório | Máximo de 160 caracteres |
| `tags` | Array | Obrigatório | Mapeadas na taxonomia oficial |
| `version` | String | Obrigatório | Padrão SemVer (ex: `1.0.0`) |
| `author` | String | Obrigatório | Nome ou cargo do arquiteto |

---

## Checklist

- [ ] A Skill possui exatamente as 13 seções Markdown de cabeçalho de primeiro nível (`#`) em português?
- [ ] O arquivo está salvo no diretório `Skills/` sob o nome `SKILL.md`?
- [ ] O Frontmatter YAML inicial está configurado corretamente sem omitir nenhuma propriedade?
- [ ] O line count da Skill está estritamente entre 200 e 500 linhas?
- [ ] Os exemplos de código fornecidos são funcionais e livres de placeholders genéricos?
- [ ] O arquivo foi revisado contra vazamento de variáveis locais confidenciais?

---

## Template

Abaixo está o template cru que deve ser copiado para novos arquivos `SKILL.md`:

```markdown
---
name: "nome-da-skill"
description: "Descrição curta"
tags: ["tag1"]
version: "1.0.0"
author: "AI Architect"
---

# Objetivo
<!-- Detalhe o objetivo desta skill -->

# Quando utilizar
<!-- Descreva os cenários de uso -->

# Como pensar
<!-- Detalhe a filosofia técnica e mentalidade -->

# Fluxo de trabalho
<!-- Insira etapas e um diagrama Mermaid de fluxo -->

# Regras obrigatórias
<!-- Mapeie o que o agente deve fazer -->

# Regras proibidas
<!-- Mapeie o que o agente nunca deve fazer -->

# Boas práticas
<!-- Detalhe técnicas de otimização e Clean Code -->

# Componentes envolvidos
<!-- Mapeie dependências e arquitetura -->

# Checklist antes de gerar código
<!-- Pelo menos 10 itens acionáveis de validação inicial -->

# Checklist depois de gerar código
<!-- Pelo menos 10 itens acionáveis de validação final -->

# Exemplos de uso
<!-- Códigos ou comandos reais completos -->

# Exemplo de resposta esperada
<!-- Simulação de resposta de alto padrão do agente -->

# Referências
<!-- Documentações oficiais de referência -->
```

---

## Referências
- **Vercel Documentation Standards**: Guia de estilo de escrita técnica focada no desenvolvedor.
- **Stripe API Reference Style**: Modelos de design de exemplos de códigos limpos.
- **Notion Design System Handbook**: Estruturas de organização de wikis de conhecimento.
