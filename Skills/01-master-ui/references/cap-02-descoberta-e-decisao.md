# 📚 Capítulo 3 & 4: Processo de Descoberta e Processo de Decisão

---

## 3 — Processo de Descoberta

### Objetivo
Guiar a IA a pesquisar, auditar e mapear requisitos de produtos digitais antes de propor mudanças estruturais ou de layouts.

### Explicação
O processo de descoberta técnico envolve a imersão na dor real do usuário final do produto. Não projetamos interfaces no vácuo. Toda modificação de layout ou fluxo deve ser precedida por uma fase de mapeamento de cenários reais de uso, restrições tecnológicas de infraestrutura e referências de melhores práticas de mercado. Coletamos dados a partir de três frentes:
1. **Auditoria de Fricção**: Mapear onde os usuários abandonam o fluxo atual de tarefas.
2. **Benchmark Competitivo**: Analisar produtos líderes em mercados adjacentes (como Stripe para pagamentos ou Linear para gestão).
3. **Mapeamento de Restrições**: Verificar limites de performance do banco de dados relacional e APIs.

### Boas práticas
- Crie protótipos de baixa fidelidade rápidos (wireframes lógicos em Markdown) para alinhar fluxos de telas antes de avançar para a estilização final.
- Catalogue as principais dúvidas de negócios em documentos técnicos compartilhados.
- Teste a hipótese de problemas entrevistando ou observando tarefas de usuários reais.

### Exemplos
```markdown
# WIREFRAME LÓGICO: Checkout Premium
- [Passo 1] Dados Pessoais (email, name)
- [Passo 2] Endereço de Cobrança (cep, rua, numero)
- [Passo 3] Pagamento (CreditCard inputs)
```

### Contraexemplos
```markdown
# INCORRETO: Propor código direto sem mapear o fluxo de telas
- Começar codificando a API de pagamentos no Stripe sem saber quais campos serão preenchidos.
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Mapear Dor do Usuário] --> B[Auditar Fricções do Fluxo Atual]
    B --> C[Pesquisar Melhores Benchmarks Stripe/Linear]
    C --> D[Mapear Limites e Restrições de APIs]
    D --> E[Gerar Wireframe Lógico de Fluxos]
```

### Tabelas
| Frente de Descoberta | Ferramenta Utilizada | Principal Entregável |
|---|---|---|
| Auditoria de Fricção | Hotjar / Google Analytics | Mapa de drop-offs de funis |
| Benchmark Competitivo | Figma / Mobbin | Painel de referências premium |
| Mapeamento de Limites | Chrome Performance Tab | Ficha de latência técnica |

### Checklists
- [ ] Mapeei todas as origens de dores de tarefas de usuários?
- [ ] Coletei referências estéticas consolidadas de mercado?

### Casos reais
A descoberta de que 40% dos usuários abandonavam um formulário de cadastro de CRM porque o validador de CPF rejeitava números formatados com pontos e traços, simplificando a máscara de validação no front.

### Referências
- *Continuous Discovery Habits* por Teresa Torres.

---

## 4 — Processo de Decisão

### Objetivo
Instruir a IA a avaliar trade-offs lógicos e estéticos, priorizando simplicidade, escalabilidade e manutenibilidade nas decisões de design.

### Explicação
Todo detalhe em tela é uma decisão técnica que consome processamento e tempo. O designer sênior avalia o impacto de cada funcionalidade sob a ótica da complexidade de engenharia. Decisões de design devem balancear:
1. **Valor para o Usuário**: A funcionalidade resolve de fato uma dor real e frequente?
2. **Custo de Engenharia**: Quanto tempo leva para implementar e testar essa interface no banco e frontend?
3. **Escalabilidade**: Essa interface funciona com 10 ou 10.000 registros sem quebras?
4. **Legibilidade de Código**: A interface exige bibliotecas pesadas de terceiros ou classes Tailwind desorganizadas?

### Boas práticas
- Favoreça soluções de layout simples em relação a interfaces customizadas complexas e não padronizadas.
- Priorize a reutilização de componentes atômicos do Design System da empresa.
- Justifique todas as tomadas de decisões técnicas em comentários e changelogs.

### Exemplos
```typescript
// Escolha correta: Utilizar query params para filtros de dashboard
// Permite compartilhamento direto de buscas e fácil indexação.
const fromDate = searchParams.get("from");
```

### Contraexemplos
```typescript
// INCORRETO: Salvar estado temporário de filtros em contexto global React
// Impede o compartilhamento direto de links e limpa dados no F5.
const [filters, setFilters] = useState(initialFilters);
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Nova Proposta de Interface] --> B{Alto Valor para o Usuário?}
    B -- Não --> C[Descartar / Simplificar]
    B -- Sim --> D{Baixo Custo de Engenharia?}
    D -- Sim --> E[Aprovar & Codificar]
    D -- Não --> F{Exige Banco / API Complexa?}
    F -- Sim --> G[Reavaliar com Backend Architect]
    F -- Não --> E
```

### Tabelas
| Decisão de Interface | Complexidade | Vantagem Principal |
|---|---|---|
| Query Params na URL | Baixa | Compartilhável e indexável |
| Contexto Global React | Média | Estado reativo rápido |
| WebSocket Realtime | Alta | Dados síncronos imediatos |

### Checklists
- [ ] A solução adotada reutiliza os componentes existentes no Design System?
- [ ] Avaliei o impacto de performance no carregamento da thread do navegador?

### Casos reais
A decisão de um SaaS de RH de substituir um gráfico animado 3D pesado por uma listagem de dados limpa com cartões analíticos simples, reduzindo o tempo de carregamento da página em 60%.

### Referências
- *Thinking in Systems* por Donella Meadows.
