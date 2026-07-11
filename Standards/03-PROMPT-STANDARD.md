# Padrão de Definição de Prompts (03-PROMPT-STANDARD)

---

## Objetivo
O objetivo deste documento é normatizar a engenharia de prompts, estrutura lógica e formatação de todos os **Prompts** reutilizáveis dentro da biblioteca global. Este padrão garante que os modelos LLMs recebam instruções sem ambiguidades, com contextos delimitados e variáveis explícitas, gerando respostas previsíveis e de alta qualidade técnica.

---

## Escopo
Este padrão aplica-se a todos os arquivos de prompts criados no diretório `AI-Library/Prompts/`. Todos os arquivos markdown de prompt devem respeitar estas diretrizes de engenharia de prompt corporativa.

---

## Estrutura
Todo prompt estruturado na biblioteca deve possuir a seguinte estrutura de cabeçalhos Markdown:

1. `# Objetivo`: A meta principal e resultado esperado do processamento do prompt.
2. `# Variáveis Dinâmicas`: Mapeamento de todas as variáveis de entrada que devem ser substituídas no momento de execução.
3. `# Contexto e Persona`: Definição de qual perfil técnico o modelo deve assumir e a base de conhecimento de apoio.
4. `# Instruções Operacionais`: Regras sequenciais de processamento passo a passo.
5. `# Restrições de Saída`: O que o modelo está proibido de fazer ou incluir na resposta final.
6. `# Exemplos (Few-shot)`: Exemplos reais de entradas preenchidas e saídas esperadas.

---

## Convenções

### 1. Delimitação de Variáveis Dinâmicas
- Toda variável de substituição no prompt deve estar delimitada por chaves duplas e escritas em letras minúsculas: `{{nome_da_variavel}}`.
- Forneça uma tabela explicativa detalhando o tipo e finalidade de cada variável no início do arquivo.

### 2. Uso de Delimitadores de XML para Contextos
Ao alimentar a IA com códigos ou textos longos dentro do prompt, utilize tags XML em maiúsculas (ex: `<CODE_INPUT>`, `</CODE_INPUT>`) para isolar os dados brutos das instruções operacionais.

---

## Regras

- **Proibido Instruções Ambíguas**: Evite termos vagos como "faça um bom código" ou "escreva de forma curta". Utilize métricas e limites precisos (ex: "o código final deve conter no máximo 50 linhas", "use apenas imports atômicos").
- **Exemplo de Poucas Tentativas (Few-shot)**: É obrigatório incluir pelo menos um exemplo real e completo de entrada e saída no corpo do prompt para direcionar o aprendizado do modelo de linguagem.
- **Tratamento de Abortagem**: O prompt deve instruir o modelo a parar e solicitar esclarecimentos caso as variáveis dinâmicas obrigatórias fornecidas estejam em branco ou corrompidas.

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant Engine as Prompt Engine
    participant LLM as Modelo de IA
    
    Dev->>Engine: Injeta Variáveis {{context}}
    Engine->>LLM: Envia Prompt Consolidado (System + User)
    Note over LLM: Processa regras e restrições
    LLM-->>Dev: Retorna Código/Texto Formatado
```

---

## Exemplos

### Tabela de Mapeamento de Variáveis

| Variável | Tipo | Descrição | Exemplo de Conteúdo |
|---|---|---|---|
| `{{code_input}}` | String (Código) | O código fonte que passará por refatoração | `function test() { ... }` |
| `{{framework}}` | String | A tecnologia específica desejada | `Next.js App Router` |
| `{{strict_level}}` | Enum | Nível de rigor das checagens (high, low)| `high` |

---

## Checklist

- [ ] O arquivo do prompt possui extensão `.md` e está salvo na pasta `Prompts/`?
- [ ] As variáveis de substituição utilizam o formato obrigatório `{{variavel}}`?
- [ ] O prompt possui a seção de exemplos Few-shot (entrada/saída simuladas)?
- [ ] O prompt usa delimitadores XML (ex: `<CONTEXT>`) para isolar blocos de dados de entrada?
- [ ] O prompt instrui o modelo sobre como lidar com variáveis incompletas ou ausentes?

---

## Template

Abaixo está o modelo markdown para criação de novos prompts:

```markdown
# PROMPT: [Título Descritivo do Prompt]

---

## Objetivo
[Descreva a meta final do processamento deste prompt]

## Variáveis Dinâmicas
Mapeamento de parâmetros de entrada:

| Variável | Tipo | Obrigatoriedade | Descrição |
|---|---|---|---|
| `{{variavel_1}}` | String | Obrigatório | [Finalidade do parâmetro] |

## Contexto e Persona
Assuma a persona de um [Cargo/Especialidade] Sênior. Seu objetivo é [Escopo de atuação].

## Instruções Operacionais
1. Analise os dados fornecidos na tag `<INPUT_DATA>`.
2. Processar a lógica de acordo com as seguintes etapas:
   - [Etapa 1]
   - [Etapa 2]

## Restrições de Saída
- Não inclua explicações textuais longas fora dos blocos de código.
- Retorne apenas o objeto JSON limpo e sanitizado.

## Exemplos
### Entrada de Exemplo
<INPUT_DATA>
[Dados de exemplo preenchidos]
</INPUT_DATA>

### Saída de Exemplo
```json
{
  "status": "success"
}
```
```

---

## Referências
- **OpenAI Prompt Engineering Guide**: Melhores práticas oficiais para escrita de instruções estruturadas em modelos GPT.
- **Anthropic Prompting Library Guidelines**: Técnicas de contextualização de cenários XML e few-shot learning em modelos Claude.
- **DeepLearning.AI Prompt Engineering Course**: Conceitos teóricos de parametrização e controle de alucinações.
