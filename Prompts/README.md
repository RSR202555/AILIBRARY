# 📝 Diretório de Prompts (Prompts Estruturados de IA)

---

## 1. Objetivo
O objetivo deste diretório é centralizar e catalogar os prompts de sistema (System Prompts) e scripts de instruções reutilizáveis, garantindo que interações complexas com modelos LLMs tenham comportamentos previsíveis e determinísticos.

## 2. Responsabilidades
- Fornecer instruções estruturadas para guiar a IA na geração de artefatos de qualidade.
- Parametrizar contextos de desenvolvimento comuns (ex: refatorações de código, traduções, revisões de segurança).
- Reduzir a variabilidade de respostas de modelos de IA de terceiros.

## 3. Conteúdo esperado
- Arquivos markdown contendo instruções de prompts de sistema com tags de marcação bem estruturadas e variáveis dinâmicas de input delimitadas.

## 4. Padrão dos arquivos
Os prompts devem ser documentados em Markdown, estruturados sob o padrão de injeção de variáveis dinâmicas (ex: `{{context}}`). Devem possuir seções claras definindo a Meta do prompt, Regras de Comportamento, Exemplos de Saída e Tratamento de Erros.

## 5. Como organizar
- Agrupar prompts por propósito de negócio ou camada tecnológica (ex: prompts de refatoração, prompts de geração de documentação, prompts de teste).
- Manter todos os prompts na raiz do diretório `Prompts/` ou agrupados em subpastas se exceder 20 arquivos.

## 6. Como nomear
- Nomes de arquivos em letras minúsculas separadas por hífens (kebab-case).
- *Exemplo*: `code-refactor.md`, `pr-description-generator.md`, `security-review.md`.

## 7. Boas práticas
- Use técnicas de poucas tentativas (Few-shot prompting) fornecendo exemplos de bons inputs e outputs.
- Defina explicitamente o que o prompt **não** deve retornar para evitar alucinações.
- Documente quais variáveis o desenvolvedor deve injetar ao rodar o prompt.

## 8. Exemplos
Modelo de estrutura interna do prompt:
```markdown
# PROMPT: Gerador de Testes Unitários

## Meta
Gerar suítes de testes unitários para funções TypeScript utilizando o framework Vitest.

## Variáveis
- `{{code}}`: Código-fonte da função a ser testada.

## Instruções
[Instruções de comportamento do agente...]

## Exemplos
[Entrada de exemplo / Saída de exemplo...]
```

## 9. Checklist
- [ ] O arquivo do prompt possui extensão `.md`?
- [ ] As variáveis dinâmicas estão claramente demarcadas com chaves duplas `{{var}}`?
- [ ] Incluí exemplos reais de entrada e saída (few-shot)?
- [ ] A linguagem adotada para a modelagem técnica do prompt é objetiva e clara?
- [ ] Mapeei as exceções onde a IA deve abortar ou pedir mais informações ao usuário?
