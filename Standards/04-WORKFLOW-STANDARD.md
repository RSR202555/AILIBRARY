# Padrão de Definição de Workflows (04-WORKFLOW-STANDARD)

---

## Objetivo
O objetivo deste documento é padronizar a modelagem, a documentação e a representação visual dos **Workflows** operacionais e processos de engenharia da nossa software house. Este padrão garante que sequências complexas de atividades (como subida de novos ambientes, auditoria de PRs ou deploy de produção) sejam fáceis de ler, deterministicas e fáceis de reproduzir tanto por programadores humanos quanto por agentes de IA.

---

## Escopo
Este padrão aplica-se a todos os subdiretórios e arquivos criados dentro da pasta global `AI-Library/Workflows/`. Todo fluxo de processo modelado deve seguir estritamente as regras de diagramação e escrita definidas aqui.

---

## Estrutura
Todo workflow documentado deve seguir a seguinte estrutura de seções obrigatória:

1. `# Objetivo`: Justificativa do processo e resultados esperados ao fim da execução.
2. `# Matriz de Responsabilidade (RACI)`: Tabela definindo quem Executa (R), quem é Responsável final (A), quem é Consultado (C) e quem é Informado (I) em cada etapa.
3. `# Entradas Requeridas (Inputs)`: Variáveis, chaves, arquivos e acessos necessários antes de iniciar o fluxo.
4. `# Diagrama do Fluxo (Mermaid)`: Renderização visual dinâmica do processo.
5. `# Detalhamento das Etapas`: Explicação passo a passo numerada de cada bloco do diagrama.
6. `# Fluxos de Exceção (Tratamento de Erros)`: O que fazer caso alguma validação falhe.
7. `# Saídas Esperadas (Outputs)`: Entregáveis e estados físicos resultantes do fluxo (ex: contêiner rodando, banco migrado).

---

## Convenções

### 1. Diagramas Mermaid
- Todo workflow deve possuir um diagrama Mermaid (` ```mermaid `) declarativo no corpo da documentação.
- Use a orientação vertical (`flowchart TD`) para processos lineares ou raias horizontais (`graph LR`) para integrações de múltiplos sistemas.
- As tomadas de decisão devem usar a sintaxe de losangos (`{pergunta?}`).

### 2. Matriz RACI Padrão
Toda atividade do workflow deve ser mapeada na tabela RACI para clareza operacional do time.

---

## Regras

- **Proibido Fluxos Sem Saída**: Todo caminho no diagrama Mermaid deve possuir um nó terminal claro de sucesso (`Fim`) ou falha (`Erro`). Não deixe fluxos em aberto.
- **Isolamento de Credenciais**: Não inclua tokens de acesso reais ou senhas de servidores nos exemplos de entrada de workflows.
- **Versionamento de Processo**: Se o fluxo mudar fisicamente na infraestrutura (ex: migração de GitHub Actions para GitLab CI), o workflow deve sofrer incremento de versão MAJOR no seu changelog.

```mermaid
flowchart TD
    A[Mapeamento do Processo] --> B[Criar Matriz RACI]
    B --> C[Desenhar Diagrama Mermaid]
    C --> D[Escrever Etapas e Exceções]
    D --> E{Valida Build?}
    E -- Sim --> F[Workflow Aprovado]
    E -- Não --> G[Corrigir Diagrama]
```

---

## Exemplos

### Exemplo de Matriz RACI de Deploy

| Etapa do Processo | Executa (R) | Responsável (A) | Consultado (C) | Informado (I) |
|---|---|---|---|---|
| Executar Testes Unitários | Agente de IA | Tech Lead | QA Analyst | Dev Team |
| Validar Migrations SQL | DBA | Tech Lead | Security Lead| Product Manager |
| Disparar Deploy VPS | DevOps | Tech Lead | Cloud Provider| Dev Team |

---

## Checklist

- [ ] O workflow possui um diagrama Mermaid funcional que renderiza sem erros sintáticos?
- [ ] Mapeei a Matriz RACI para todas as fases críticas do processo?
- [ ] As etapas do fluxo estão detalhadas de forma sequencial e numerada?
- [ ] O workflow mapeia caminhos de erro e ações corretivas em caso de falhas nas validações?
- [ ] O arquivo está salvo no respectivo subdiretório em `Workflows/`?

---

## Template

Abaixo está o modelo para criação de novos workflows:

```markdown
# WORKFLOW: [Nome do Processo]

---

## Objetivo
[Descreva o objetivo geral do processo e a justificativa técnica de sua existência]

## Matriz de Responsabilidade (RACI)

| Etapa | Executa (R) | Responsável (A) | Consultado (C) | Informado (I) |
|---|---|---|---|---|
| [Etapa 1] | [Papel] | [Papel] | [Papel] | [Papel] |

## Entradas Requeridas (Inputs)
- Acesso ao repositório Git com permissão de escrita.
- Variável de ambiente `DB_CONNECTION_STRING` configurada localmente.

## Diagrama do Fluxo (Mermaid)
```mermaid
flowchart TD
    Start([Início]) --> Step1[Etapa 1]
    Step1 --> Decision{Aprovado?}
    Decision -- Não --> Error[Fim com Erro]
    Decision -- Sim --> Success([Fim com Sucesso])
```

## Detalhamento das Etapas
1. **Etapa 1**: Descreva a ação exata e os comandos associados a serem rodados.

## Fluxos de Exceção
- **Falha na Etapa 1**: Caso a validação de tipos falhe, limpe o cache do TypeScript (`npm run clean`) e retente o build local.

## Saídas Esperadas (Outputs)
- Artefatos compilados na pasta `/dist`.
- Logs de sucesso persistidos no servidor.
```

---

## Referências
- **Mermaid JS Live Editor Guidelines**: Padrões de sintaxe e estilização de diagramas declarativos baseados em texto.
- **RACI Matrix Project Management Standards**: Boas práticas de delegação de responsabilidades em processos de engenharia.
- **ITIL Service Transition Workflows**: Padrões de governança de entrega de serviços de tecnologia.
