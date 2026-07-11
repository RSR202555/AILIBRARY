# 📚 Capítulo 22, 23, 24 & 25: Iconografia, Motion Design, Micro-interações e Acessibilidade Visual

---

## 22 — Iconografia

### Objetivo
Padronizar a escolha e aplicação de ícones consistentes unificados em todo o ecossistema da software house.

### Explicação técnica
Evitamos misturar diferentes pacotes de ícones desorganizados. Adotamos o uso unificado de uma única biblioteca de vetorização (como Lucide Icons ou Radix Icons), garantindo espessuras de traços consistentes (`stroke-width: 1.5px` ou `2px`) e tamanhos delimitados (`w-4 h-4` para pequenos botões e `w-6 h-6` para cabeçalhos).

---

## 23 — Motion system

### Objetivo
Padronizar transições de telas e aberturas de janelas modais por meio de físicas de molas reais.

### Explicação técnica
Adotamos transições baseadas em físicas amortecidas (`type: "spring"`) do Framer Motion, evitando animações lineares artificiais. O movimento deve ser rápido e imperceptível (150ms a 250ms).

---

## 24 — Microinterações

### Objetivo
Proporcionar feedback físico digital imediato no clique, hover ou ativações de botões da interface.

### Exemplos práticos
```tsx
// Microinteração sutil de clique físico no botão (Tailwind inline)
export function AnimatedButton({ children }: { children: React.ReactNode }) {
  return (
    <button className="px-4 py-2 bg-black text-white rounded-lg transition-transform active:scale-[0.98] focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-black">
      {children}
    </button>
  );
}
```

---

## 25 — Acessibilidade visual

### Objetivo
Garantir legibilidade, foco de teclados e contrastes adequados em conformidade com as diretrizes da WCAG AA.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Componente de UI] --> B{Contraste HSL > 4.5:1?}
    B -- Não --> C[Erro de Acessibilidade: Ajustar Contraste HSL]
    B -- Sim --> D{Operável via Teclado Tab / Enter?}
    D -- Não --> E[Adicionar focus-visible e keypress events]
    D -- Sim --> F[Aprovar Componente Acessível]
```

### Tabelas comparativas
| Característica de Acessibilidade | Padrão Recomendado | Anti-padrão a Evitar |
|---|---|---|
| Contraste de Texto | Mínimo 4.5:1 (WCAG AA) | Textos cinza claro sobre fundo branco |
| Foco de Teclado | focus-visible ring explícito | `outline: none` sem anel alternativo |
| Elemento Acionável | button / a | div / span com onClick e sem keypress |

### Checklists de validação
- [ ] O componente animado respeita a preferência de redução de movimentos do sistema?
- [ ] Todos os ícones pertencem à biblioteca unificada Lucide Icons?
- [ ] O contraste visual de todos os textos atende às regras da WCAG AA?
