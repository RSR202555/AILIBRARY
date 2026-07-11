# 📚 Capítulo 15, 16, 17 & 18: Feedbacks de UI, Estados de Interfaces, Loadings e Tratamentos Visuais de Erros

---

## 15 — Feedback UI (toasts, alerts, badges)

### Objetivo
Padronizar a exibição de respostas rápidas de sucessos, avisos e tags informativas de status na interface.

### Explicação técnica
Feedbacks de UI confirmam a conclusão de tarefas ou alertam sobre desvios de fluxos de forma síncrona.
- **Toasts**: Mensagens temporárias não intrusivas (ex: "Configuração salva com sucesso").
- **Alerts**: Contêineres de alta visibilidade fixos para erros graves de rede ou faturamentos.
- **Badges**: Indicadores circulares atômicos de status semânticos (ex: "Pago" em verde, "Pendente" em amarelo).

### Exemplos práticos
```tsx
// Badge de status semântico estruturado com classes Tailwind
export function StatusBadge({ status }: { status: "paid" | "pending" }) {
  const styles = {
    paid: "bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-950/30 dark:text-emerald-400 dark:border-emerald-900/30",
    pending: "bg-amber-50 text-amber-700 border-amber-200 dark:bg-amber-950/30 dark:text-amber-400 dark:border-amber-900/30",
  };
  
  return (
    <span className={`inline-flex items-center rounded-full border px-2.5 py-0.5 text-xs font-semibold ${styles[status]}`}>
      {status === "paid" ? "Pago" : "Pendente"}
    </span>
  );
}
```

---

## 16 — Estados de interface

### Objetivo
Padronizar variações estéticas de componentes ativos, inativos ou focados.

### Explicação técnica
Todo componente atômico interativo deve ter seus estados mapeados no Tailwind config.
- **Hover**: Variação sutil de brilho/cor (`hover:bg-zinc-100`).
- **Active**: Escala física de clique sutil (`active:scale-[0.98]`).
- **Disabled**: Redução de opacidade e bloqueio de interações (`disabled:opacity-50 disabled:pointer-events-none`).
- **Focus**: Anel de foco visível (`focus-visible:ring-2`).

---

## 17 — Loading patterns

### Objetivo
Otimizar tempos de carregamentos perceptíveis por meio de skeletons loaders locais.

### Explicação técnica
Evitamos overlays bloqueantes de spinners em tela cheia. Adotamos skeletons loaders que mimetizam a grade e dimensões das colunas de dados finais.

---

## 18 — Error handling visual

### Objetivo
Notificar exceções de conexões e validações de dados de forma amigável, provendo ações corretivas claras.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Disparar Ação / Submit] --> B{Conexão e API OK?}
    B -- Não --> C[Exibir Alert de Erro de Conexão + Retry Button]
    B -- Sim --> D{Validação do payload Zod passou?}
    D -- Não --> E[Exibir mensagens de erros inline nos inputs]
    D -- Sim --> F[Processar dados e exibir Toast de Sucesso]
```

### Checklists de validação
- [ ] O componente de loading adota as mesmas dimensões físicas do dado final (evita CLS)?
- [ ] O estado de erro de conexões apresenta botão de retry (tentar novamente)?
