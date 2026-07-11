# 📚 Capítulo 28, 29, 30, 31 & 32: Heurísticas, Anti Patterns e Templates de UX

---

## 28 — Heurísticas de Nielsen

### Objetivo
Avaliar a usabilidade da aplicação contra as 10 regras fundamentais de IHC (Interação Homem-Computador).

### Conceitos
Pautamo-nos pelas Heurísticas de Nielsen para auditar a qualidade de usabilidade das telas da software house:
1. **Visibilidade do estado do sistema**: Mantenha o usuário informado sobre o que ocorre (ex: loaders inline).
2. **Compatibilidade do sistema com o mundo real**: Use linguagem e termos do negócio do usuário.
3. **Controle e liberdade do usuário**: Permita desfazer ações (Undo/Cancel).
4. **Consistência e padrões**: Mantenha as mesmas convenções e layouts no painel todo.
5. **Prevenção de erros**: Bloqueie botões de envios múltiplos para evitar cadastros duplicados.
6. **Reconhecimento em vez de recordação**: Facilite a busca exibindo dados recentes.
7. **Flexibilidade e eficiência de uso**: Adote atalhos de teclados para desenvolvedores ou profissionais seniores.
8. **Estética e design minimalista**: Remova poluições e divisores grossos pretos das tabelas.
9. **Ajude os usuários a reconhecer, diagnosticar e recuperar-se de erros**: Escreva mensagens de erros claras com ações de retry (tentar novamente).
10. **Ajuda e documentação**: Forneça links de referências complementares lógicos próximos ao campo complexo.

---

## 29 — Anti Patterns (Vícios de UX)

### Objetivo
Identificar e banir vícios conceituais e operacionais que degradam a experiência de uso.

### Conceitos
Banimos os seguintes comportamentos visuais de nossas aplicações:
- **Dark Patterns**: Forçar aceitações de termos ou ocultar cobranças adicionais até o checkout final.
- **Spinners Invasivos de Tela Cheia**: Bloquear a navegação do usuário inteira enquanto carrega um dado secundário.
- **Desativação de Navegações Nativas**: Bloquear comandos do navegador como "voltar" ou "abrir em nova aba".

---

## 30 — Checklist de Revisão (UX Review Checklist)

### Objetivo
Homologar a qualidade de usabilidade de novas funcionalidades antes de mesclar PRs.

### Checklists
- [ ] O fluxo principal de digitação bloqueia cliques repetidos (double clicks) no botão?
- [ ] O formulário valida dados inline e apresenta erros amigáveis de instrução de correção?
- [ ] Usuários que navegam estritamente por teclado conseguem concluir o fluxo?
- [ ] Telas vazias (empty states) fornecem botões de chamadas para ação (CTA)?

---

## 31 — Template Oficial

### Objetivo
Fornecer a estrutura crua em Markdown para especificações e validações de novos fluxos de usuários.

### Exemplos
```markdown
# UX SPECIFICATION: [Módulo / Fluxo]
- **Primary Goal**: Conclusão da tarefa com menor fricção
- **UX Heuristic Audit**: Nielsen Compliance checked
- **States Map**: Empty / Loading / Error / Success mapped
- **Accessibily Level**: WCAG AA focus trap verified
```

---

## 32 — Roadmap de Evolução

### Objetivo
Definir a esteira de melhorias e automações de testes de usabilidade.

### Explicação
Mapeamos melhorias futuras de UX:
- **Q3 2026**: Automatizações de testes de navegação de fluxos baseados em agentes.
- **Q4 2026**: Roteiros avançados de auditorias de usabilidade quantitativas.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Roadmap de UX System] --> B[Q3 2026: Auto-testing user flows agents]
    A --> C[Q4 2026: Quantitative Usability logs metrics]
```

### Tabelas
| Vício de UX | Substituição Correta | Vantagem Principal |
|---|---|---|
| Spinner bloqueante total | Skeletons loaders dinâmicos | Estabilidade CLS e menor tempo subjetivo |
| Rejeitar CPF digitado com traço | Limpeza automática no input front | Remoção de fricção no preenchimento |
| Exclusão sem aviso | Modal com digitação de confirmação | Prevenção absoluta de perdas de dados |

### Casos reais
A refatoração de um formulário de exclusão de cadastros de faturamentos de SaaS, removendo alertas clássicos javascript que travavam a tela por modais flutuantes Radix com digitação manual de confirmação, eliminando 100% de deleções acidentais.

### Referências
- *Usability Engineering* por Jakob Nielsen.
