# 📚 Capítulo 4, 5 & 6: Pesquisa, Personas e Jornada do Usuário

---

## 4 — Pesquisa com Usuários

### Objetivo
Conduzir auditorias de usabilidade por meio de metodologias qualitativas e quantitativas estruturadas.

### Conceitos
Pesquisa de UX transforma suposições e opiniões de design em certezas empíricas de dados. Adotamos pesquisas qualitativas (entrevistas em profundidade, testes de usabilidade monitorados) para compreender as motivações, e pesquisas quantitativas (análise de taxas de cliques, pesquisas NPS) para dimensionar os comportamentos em escala.

### Processo de decisão
Decida sobre o escopo de pesquisa focando no menor número de perguntas possíveis que extraiam o maior valor estatístico acionável, evitando questionários longos e cansativos.

### Boas práticas
- Crie roteiros de testes de usabilidade com tarefas objetivas (ex: "Tente cadastrar uma nova fatura com vencimento para amanhã").
- Evite induzir a resposta do usuário durante as entrevistas.

### Más práticas
- Tomar decisões baseando-se apenas na opinião do designer ou do PM (HiPPO - Highest Paid Person's Opinion).

### Exemplos
```markdown
# Roteiro de Teste de Usabilidade: CRM
- **Tarefa**: Cadastrar um novo lead com o nome "Rian Dev" e e-mail "rian@dev.com".
- **Critério de Sucesso**: Conclusão da tarefa em menos de 1 minuto sem auxílio do mediador.
```

---

## 5 — Personas

### Objetivo
Modelar perfis arquetípicos de usuários reais para guiar decisões de design centradas nas suas necessidades diárias.

### Conceitos
Personas são representações semificcionais de clientes ideais baseadas em pesquisas reais. Elas nos ajudam a empatizar com a rotina, restrições e objetivos do usuário final de cada produto da software house.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Perfil do Usuário / Pesquisa] --> B[Identificar Padrões Comportamentais]
    B --> C[Criar Persona Arquetípica ex: Personal Trainer]
    C --> D[Mapear Dores, Necessidades e Metas]
    D --> E[Guiar Decisões de Interfaces do Produto]
```

---

## 6 — Jornada do Usuário (User Journey)

### Objetivo
Mapear as etapas, pontos de contatos, sentimentos e fricções que o usuário vivencia ao interagir com o produto.

### Conceitos
A Jornada do Usuário descreve a história ponta a ponta da experiência. O mapeamento da jornada expõe as transições offline/online, permitindo identificar onde o usuário experimenta ansiedade ou confusão e onde ocorrem falhas de fluxos de dados lógicos.

### Tabelas
| Etapa da Jornada | Ação do Usuário | Dor Mapeada | Solução de UX |
|---|---|---|---|
| 1. Onboarding | Criar conta no SaaS | Email de confirmação demora | Login social sem senha temporário |
| 2. Configuração | Cadastrar primeiro lead | Formulário longo e intimidador | Importação rápida de lista CSV |
| 3. Uso Diário | Consultar KPIs de faturamentos | Gráfico complexo impossível de ler | Cartões gerenciais limpos destacados |

### Checklists
- [ ] Mapeei todas as transições de fluxos online e offline da jornada?
- [ ] As dores mais críticas identificadas possuem propostas diretas de melhorias na interface?

### Critérios de qualidade
- Jornadas documentadas e com caminhos lógicos simples e compartilhados com as equipes de engenharia.

### Casos reais
O mapeamento da jornada de contratação de um SaaS financeiro, onde identificamos que o usuário precisava imprimir o contrato em papel para assinar fisicamente, substituindo a barreira por assinaturas digitais integradas via API.
