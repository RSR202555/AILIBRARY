# Padrão de Documentação Técnica (06-DOCUMENTATION-STANDARD)

---

## Objetivo
O objetivo deste documento é normatizar a escrita técnica, a formatação de arquivos Markdown, a estrutura de cabeçalhos e a diagramação visual de todos os documentos da biblioteca global. Este padrão garante que os manuais técnicos, guias e referências sejam claros, scannáveis e visualmente impecáveis, refletindo o padrão estético de documentações de empresas de tecnologia de elite (como Vercel, Microsoft e Stripe).

---

## Escopo
Este padrão aplica-se a todos os arquivos de documentação Markdown (`.md`) criados, modificados ou mantidos em qualquer diretório da biblioteca global `AI-Library/`.

---

## Estrutura
Toda documentação técnica deve respeitar uma hierarquia estrutural estrita:

1. **Título Principal (H1 - `#`)**: Um único H1 por página no topo do arquivo.
2. **Subtítulos Secundários (H2 - `##`)**: Para divisões principais de conteúdo.
3. **Subseções Terceiras (H3 - `###`)**: Para detalhamentos específicos de itens H2.
4. **Alertas de Destaque (Callouts)**: Uso estratégico de avisos estruturados do GitHub (Note, Tip, Important, Warning, Caution).
5. **Diagramas Visuais (Mermaid)**: Renderização dinâmica baseada em texto.
6. **Tabelas e Listas**: Para scannabilidade de dados e checklists de verificação.

---

## Convenções

### 1. Links Relativos no Git
- Nunca utilize caminhos absolutos locais (`C:/...`) ou links de localhost para arquivos internos da biblioteca.
- Utilize links relativos válidos do Git para conectar arquivos.
- *Correto*: `[README](file:///c:/Users/rsrde/OneDrive/PROJETOS/AI%20LIBRARY/AI-Library/README.md)` ou caminhos relativos de navegação de pastas.

### 2. Uso de Alertas do GitHub (Callouts)
Use a sintaxe oficial de blocos de alertas estratégicos para guiar a leitura:
```markdown
> [!IMPORTANT]
> Informações cruciais que afetam a execução.
```

---

## Regras

- **Proibido usar HTML bruto**: Evite o uso de tags HTML complexas (como `<div>` ou `<p>`) para estilização ou alinhamento nos arquivos Markdown. Mantenha o Markdown puro.
- **Rigor de Hierarquia de Títulos**: Não pule níveis de cabeçalhos (ex: usar um H3 diretamente abaixo de um H1 sem um H2 intermediário) para garantir a integridade dos leitores de tela e acessibilidade.
- **Tabelas com Alinhamento Correto**: Tabelas Markdown devem ter seus delimitadores pipe (`|`) alinhados corretamente para manter a legibilidade em modo de edição de texto limpo.

```mermaid
flowchart TD
    A[Rascunho do Documento] --> B[Aplicar Hierarquia H1-H3]
    B --> C[Inserir Diagramas Mermaid]
    C --> D[Validar Links Relativos]
    D --> E{Links Funcionam?}
    E -- Não --> F[Corrigir Caminho Relativo]
    E -- Sim --> G[Mesclar Documento no Repositório]
```

---

## Exemplos

### Hierarquia de Níveis de Callouts do GitHub

A tabela abaixo descreve o uso recomendado de cada tipo de alerta na biblioteca:

| Tipo | Uso Recomendado | Gravidade / Tom |
|---|---|---|
| `> [!NOTE]` | Contextualização de fundo e explicações adicionais | Informativo |
| `> [!TIP]` | Otimizações de performance, atalhos e boas práticas | Recomendação |
| `> [!IMPORTANT]` | Requisitos obrigatórios, passos essenciais do fluxo | Crítico |
| `> [!WARNING]` | Riscos de quebra de compatibilidade ou builds lentos | Alerta |
| `> [!CAUTION]` | Riscos de vazamento de dados, falhas de banco ou segurança | Perigo |

---

## Checklist

- [ ] O documento possui um único título principal `<h1>` (#) no topo do arquivo?
- [ ] A hierarquia de cabeçalhos (h2, h3) segue uma ordem linear correta?
- [ ] Todos os links internos utilizam caminhos relativos funcionais?
- [ ] As tabelas em Markdown possuem os pipes alinhados para facilitar a leitura no editor de texto?
- [ ] O arquivo está livre de estilizações de tags HTML brutas incompatíveis com leitores nativos?

---

## Template

Abaixo está o modelo padrão para criação de novos arquivos de documentação técnica:

```markdown
# TÍTULO PRINCIPAL DO DOCUMENTO (H1)

---

## Visão Geral (H2)
[Breve parágrafo introduzindo o assunto]

> [!NOTE]
> Nota de rodapé ou contexto adicional importante sobre o documento.

## Seção Secundária (H2)
[Explicações detalhadas do conteúdo]

### Subseção de Detalhamento (H3)
[Detalhes atômicos]

- Item de lista 1
- Item de lista 2

| Coluna A | Coluna B |
|---|---|
| Dado 1 | Dado 2 |

## Fluxograma Visível
```mermaid
flowchart LR
    A[Ação] --> B[Resultado]
```
```

---

## Referências
- **GitHub Flavored Markdown (GFM) Spec**: Especificação oficial do Markdown utilizado no ecossistema GitHub.
- **Vercel Documentation Writing Guidelines**: Boas práticas de redação de manuais técnicos limpos e funcionais.
- **W3C Accessibility Standards for Documentation**: Requisitos de acessibilidade para documentações e leitores de tela.
