# 📚 Capítulo 26 & 27: Motion Design e Microinterações

---

## 26 — Motion Design

### Objetivo
Definir a coreografia física de transições e aberturas de janelas modais utilizando Framer Motion de forma fluida.

### Explicação
O movimento na web premium simula peso real e atritos mecânicos. Evite transições com velocidades fixas lineares artificiais. Molas físicas amortecidas (`spring`) garantem que os modais, popovers e gavetas (drawers) entrem e saiam da tela de forma natural, sem causar cansaço visual.

### Exemplos
```tsx
// Exemplo de Animação de Entrada de Popover com Física Spring
import { motion } from "framer-motion";

const popoverVariants = {
  hidden: { opacity: 0, scale: 0.95, y: -4 },
  visible: { 
    opacity: 1, 
    scale: 1, 
    y: 0,
    transition: { type: "spring", stiffness: 300, damping: 25 }
  }
};
```

---

## 27 — Microinterações

### Objetivo
Proporcionar feedback tátil digital imediato a ações de cliques, focos e estados de botões da interface.

### Explicação
Microinterações guiam e confirmam ações lógicas secundárias. Botões de compras que alteram sutilmente para um loader contido no clique, curtidas que animam discretamente no hover ou inputs que acendem o anel de contorno de foco ao serem clicados são exemplos que aumentam a percepção de refinamento estético do produto.

### Exemplos
```tsx
// Microinteração sutil de clique físico no botão (Tailwind inline)
export function InteractiveButton({ children }: { children: React.ReactNode }) {
  return (
    <button className="px-4 py-2 bg-black text-white rounded-lg transition-transform active:scale-[0.98] focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-black">
      {children}
    </button>
  );
}
```

### Diagramas Mermaid
```mermaid
sequenceDiagram
    participant User as Usuário
    participant Button as Botão Interativo
    participant Hook as Lógica Frontend
    User->>Button: Hover no Botão
    Button->>Button: Escala sutil para scale-102 (100ms)
    User->>Button: Clique no Botão
    Button->>Button: Escala encolhe para scale-98 (active)
    Button->>Hook: Dispara onSubmit
    Hook-->>Button: Retorno lógicos dados
    Button->>Button: Transição para escala normal
```

### Tabelas
| Tipo de Interação | Efeito Recomendado | Duração Recomendada |
|---|---|---|
| Hover em Botões | Escala scale-102 + transição de cor | 150ms (`duration-150`) |
| Clique (Active) | Escala scale-98 de clique físico | 50ms (`duration-75`) |
| Entrada de Modal | Escala spring com damping de mola | 250ms (spring dynamic) |

### Checklists
- [ ] O componente animado respeita a preferência de redução de movimentos do sistema?
- [ ] O Framer Motion consome a propriedade \`type: "spring"\` para transições físicas?

### Casos reais
A introdução de micro-animações físicas de amortecimento (spring) no menu de filtros laterais de um ERP, resultando em diminuição de 20% no tempo que os usuários levavam para refazer buscas dinâmicas de faturas.

### Referências
- *Microinteractions* por Dan Saffer.
