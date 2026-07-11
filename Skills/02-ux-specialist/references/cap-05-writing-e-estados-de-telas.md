# 📚 Capítulo 12, 13, 14, 15 & 16: UX Writing e Estados de Telas (Empty, Loading, Error, Success)

---

## 12 — UX Writing

### Objetivo
Padronizar a escrita e o tom de voz técnico de rótulos, mensagens de erros e instruções da interface.

### Conceitos
A escrita de UX é um elemento de design invisível. Evitamos frases abstratas ou vagas. As mensagens devem ser concisas, ativas e orientadas à ação imediata do usuário. Mantenha os termos amigáveis e evite jargões técnicos de banco ou APIs.

### Exemplos
- **Antes**: "Erro 500: Database connection timeout."
- **Depois**: "Não conseguimos salvar suas informações devido a uma instabilidade temporária. Seus dados estão salvos localmente e tentaremos enviar novamente em instantes."

---

## 13 — Empty States

### Objetivo
Evitar a frustração de telas vazias, transformando-as em oportunidades lógicas de onboarding e cadastros.

### Conceitos
Telas sem dados não devem parecer abandonadas. Adotamos o padrão contendo: ilustração discreta, justificativa curta do porquê está vazia e botão CTA primário de ação rápida para preenchimento.

### Exemplos
```tsx
export function BillingEmptyState({ onAdd }: { onAdd: () => void }) {
  return (
    <div className="flex flex-col items-center justify-center p-8 border border-dashed rounded-xl border-zinc-200 text-center">
      <h3 className="text-sm font-semibold">Sem faturas cadastradas</h3>
      <p className="text-xs text-zinc-500 mt-1">Gere sua primeira cobrança do Stripe agora mesmo.</p>
      <button onClick={onAdd} className="mt-4 px-4 py-2 bg-black text-white rounded-lg text-xs hover:bg-zinc-800">
        Criar Fatura
      </button>
    </div>
  );
}
```

---

## 14 — Loading States

### Objetivo
Otimizar a sensação subjetiva de velocidade utilizando skeletons loaders que reduzam o CLS.

### Conceitos
Evitamos overlays bloqueantes de spinners em tela cheia que causem frustrações visuais. Adotamos skeletonsloaders dimensionados com as proporções exatas dos dados a serem carregados.

---

## 15 — Error States

### Objetivo
Gerenciar exceções lógicas de banco, rotas ou quedas de conexões, provendo botões de retry (tentar novamente).

### Conceitos
Mensagens de erros devem explicar de forma síncrona o que falhou, por que falhou e o que o usuário pode fazer para tentar reverter o problema.

---

## 16 — Success States

### Objetivo
Confirmar e celebrar ações bem-sucedidas do usuário, gerando sensação de conclusão de tarefas.

### Conceitos
Ações críticas concluídas com sucesso (como compras, cadastros ou envios de propostas) devem ser celebradas com feedbacks visuais claros (toasts discretos ou telas de sucessos completas).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Disparar Ação Crítica] --> B{Conectividade e API OK?}
    B -- Não --> C[Error State: Explicar Falha + Retry Button]
    B -- Sim --> D{Processamento Sucesso?}
    D -- Sim --> E[Success State: Feedback de Conclusão]
    D -- Não --> C
```

### Tabelas
| Estado de Tela | Objetivo de Design | Feedback Requerido |
|---|---|---|
| Empty State | Converter e iniciar fluxo | Botão de ação rápida (CTA) |
| Loading State | Diminuir CLS visual | Skeletons de dimensões fixas |
| Error State | Instruir e reverter falha | Explicação clara + Botão de tentar novamente |
| Success State | Confirmar e celebrar | Mensagem de sucesso discreta ou animação |

### Checklists
- [ ] O estado de erro de rede oferece botão para tentar novamente (retry)?
- [ ] As mensagens de erros evitam exibir stack traces do banco?

### Casos reais
A reestruturação de uma tela de checkouts de planos de faturamento, trocando o erro genérico "Payment Declined" por "Saldo insuficiente no cartão", com redução de contatos de suporte ao cliente em 30%.
