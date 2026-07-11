# Padrão de Critérios de Qualidade (09-QUALITY-STANDARD)

---

## Objetivo
O objetivo deste documento é estabelecer os critérios mínimos de qualidade técnica, integridade estrutural, legibilidade de documentação e reusabilidade de ativos para todos os componentes do **AI-Library**. Este padrão define a régua de aceitação de pull requests de novos ativos da software house.

---

## Escopo
Este padrão aplica-se a todos os ativos lógicos, documentações, boilerplates e arquivos Markdown criados ou atualizados em qualquer pasta de nossa biblioteca global `AI-Library/`.

---

## Estrutura
A qualidade dos ativos da biblioteca é avaliada sob quatro pilares fundamentais de engenharia de software:

1. **Legibilidade e Clareza**: Documentos fáceis de ler por humanos, livres de termos subjetivos e ambiguidade.
2. **Reutilização e DRY (Don't Repeat Yourself)**: Evitar duplicação lógica de instruções ou códigos.
3. **Escalabilidade e Manutenibilidade**: Organização física modular que permita adições sem quebras estruturais.
4. **Execução Determinística**: Garantia de que boilerplates compilem de imediato e prompts retornem respostas válidas consistentes.

---

## Convenções

### 1. Princípios de Clean Documentation
Toda documentação técnica deve ser autoexplicativa. Se um manual de arquitetura exige longos comentários paralelos ou discussões no Slack para ser compreendido por desenvolvedores sêniores, a documentação está incompleta e viola as convenções.

### 2. Mapeamento de Pontuações de Qualidade
Ao auditar Pull Requests, avalie a integridade do código usando a tabela abaixo:

| Métrica | Meta / Padrão Aceito | Gravidade se Desviado |
|---|---|---|
| Cobertura de Linter (Boilerplates) | 100% de aprovação sem warnings globais | Impeditivo de Merge |
| Links Relativos Quebrados | Zero links quebrados | Impeditivo de Merge |
| Formatação Markdown (Headers) | Sem quebras ou saltos de níveis | Correção Obrigatória |
| Tamanho de Arquivos de Skills | Entre 200 e 500 linhas | Correção Obrigatória |

---

## Regras

- **Proibido Código Ad-hoc Acoplado**: É proibido incluir instruções de regras de banco de dados que dependam de chaves primárias fixas e estáticas (IDs) nos boilerplates e templates; use chaves dinâmicas parametrizadas.
- **Rigor de Validação com Script**: Nenhuma alteração de Skill ou documento de padrão deve ser aprovada sem passar de forma limpa pelo script automatizado correspondente de validação.
- **Princípio da Responsabilidade Única (SRP)**: Cada Skill ou Prompt deve fazer uma única coisa técnica muito bem. Evite misturar lógicas de autenticação com fluxos de e-commerce no mesmo manual de instruções.

```mermaid
flowchart TD
    A[PR Submetido] --> B[Roda Linter de Markdown & Código]
    B --> C[Executa Script de Validação]
    C --> D[Audita Contra Padrões da Constituição]
    D --> E{Tudo em Conformidade?}
    E -- Sim --> F[Aprovar Merge na main]
    E -- Não --> G[Solicitar Correções no PR]
```

---

## Exemplos

### Relatório de Qualidade de Ativo (Exemplo de Ficha de Auditoria)

| ID do Ativo | Nome do Ativo | Status do Linter | Status do Build | Score de Qualidade |
|---|---|---|---|---|
| `Skills/10-supabase` | Supabase Skill | `[PASS]` | Não aplicável | **9.8 / 10** |
| `Boilerplates/next-starter`| Next.js Starter Boilerplate| `[PASS]` | `[PASS]` | **10.0 / 10** |

---

## Checklist

- [ ] A alteração proposta respeita o princípio DRY (Don't Repeat Yourself), evitando duplicação lógica?
- [ ] O código-fonte dos boilerplates e componentes compila de forma limpa sem emitir avisos de linter?
- [ ] Todos os novos documentos Markdown foram validados contra quebras de formatação de títulos?
- [ ] Os assets inseridos (imagens/vetores) estão compactados de forma a não inflar o tamanho do Git?
- [ ] Testei e verifiquei o comportamento determinístico dos prompts criados?

---

## Template

Abaixo está o modelo padrão para o arquivo `QUALITY_REPORT.md` gerado em auditorias de qualidade de novos componentes:

```markdown
# RELATÓRIO DE AUDITORIA DE QUALIDADE (QUALITY REPORT)

---

## Dados do Ativo Auditado
- **Nome do Ativo**: [Nome Comercial]
- **ID / Caminho**: [Ex: Skills/01-master-ui]
- **Versão Proposta**: [Ex: 1.0.0]

## Tabela de Avaliação de Critérios

| Critério Evaluado | Status | Comentários do Revisor |
|---|---|---|
| Legibilidade do Markdown | `[PASS / FAIL]` | [Notas adicionais] |
| Ausência de Placeholders | `[PASS / FAIL]` | [Notas adicionais] |
| Coerência Arquitetural | `[PASS / FAIL]` | [Notas adicionais] |

## Conclusão e Recomendação
- **Status Final**: [Aprovado / Rejeitado para Merge]
- **Ações Corretivas Necessárias**: [Listar correções se houver]
```

---

## Referências
- **Clean Code: A Handbook of Agile Software Craftsmanship (Robert C. Martin)**: Princípios teóricos fundamentais de código limpo e SRP.
- **Microsoft Documentation Manual of Style**: Diretrizes de estilo e qualidade editorial corporativa.
- **SonarQube Quality Gates guidelines**: Padrões de definição de regras e limiares de aceitação de software.
