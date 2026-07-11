# 📚 Capítulo 17 & 18: Feedback ao Usuário e Micro-interações de UX

---

## 17 — Feedback ao Usuário

### Objetivo
Assegurar que toda ação física realizada pelo usuário receba uma resposta lógica e compreensível do sistema em menos de 100ms.

### Conceitos
A falta de feedback gera ansiedade e cliques repetidos (double clicks) que corrompem dados no banco. Adotamos padrões como alteração imediata de cursor para loading (`cursor-wait`), alteração do estado de botões para desabilitados, toasts informativos rápidos no canto da tela e mensagens explicativas em relatórios.

### Processo de decisão
Decida sobre o tipo de feedback avaliando a criticidade da ação: use toasts rápidos para sucessos de edições simples, modais ou overlays apenas para exclusões e erros lógicos graves de faturamentos.

### Boas práticas
- Desabilite botões de formulários assim que o usuário clicar no botão para prevenir cadastros duplicados.
- Utilize loaders inline integrados em botões em vez de barras de progresso que ocupem a tela inteira.

### Más práticas
- Deixar a tela sem nenhuma alteração visual por mais de 200ms após um clique de envio de dados.

### Exemplos
```tsx
// Botão que exibe loader inline e fica inativo durante submissões
export function SubmitButton({ isSubmitting, label }: { isSubmitting: boolean; label: string }) {
  return (
    <button 
      type="submit" 
      disabled={isSubmitting} 
      className="px-4 py-2 bg-black text-white rounded-lg disabled:opacity-50 flex items-center justify-center gap-2"
    >
      {isSubmitting && <span className="animate-spin rounded-full h-4 w-4 border-2 border-white/30 border-t-white" />}
      {isSubmitting ? "Processando..." : label}
    </button>
  );
}
```

---

## 18 — Microinterações

### Objetivo
Aumentar o engajamento e a sensação de refinamento técnico por meio de pequenas transições físicas responsivas.

### Conceitos
Microinterações ajudam a guiar o foco do usuário para as partes importantes da tela. Elas devem basear-se em físicas amortecidas reais e possuir durações extremamente rápidas (entre 100ms e 200ms) para não sobrecarregar a atenção.

### Diagramas Mermaid
```mermaid
sequenceDiagram
    participant User as Usuário
    participant Input as Input de Email
    participant Validation as Lógica Zod
    User->>Input: Digita caracter
    Validation->>Validation: Valida email silenciosamente
    Note over Input: Borda acende Zinc-400 no foco
    User->>Input: Perde foco (onBlur)
    Validation-->>Input: Email Inválido
    Input->>Input: Borda acende Rose-500 + erro inline
```

### Tabelas
| Interação Física | Efeito Visual | Duração Máxima |
|---|---|---|
| Foco em Inputs | Anel de contorno acende Zinc-950 | 150ms (`duration-150`) |
| Hover de Links | Sublinhado sutil fade-in | 200ms (`duration-200`) |
| Toasts informativos | Fade-in e translate vertical de entrada | 250ms (spring transition) |

### Checklists
- [ ] O botão de envio fica inativo de forma imediata ao disparar a submissão de dados?
- [ ] O loader inline do botão preserva as proporções e o alinhamento central?

### Casos reais
A introdução de loaders inline em botões de checkouts de um SaaS, reduzindo faturamentos duplicados acidentais no banco em 100% (eliminação de cliques repetitivos).

### Referências
- *Designing Systems for Responsiveness* (Stripe Engineering blog).
