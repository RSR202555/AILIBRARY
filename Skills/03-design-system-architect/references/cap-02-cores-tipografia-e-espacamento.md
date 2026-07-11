# 📚 Capítulo 4, 5 & 6: Cores, Tipografia e Espaçamento

---

## 4 — Sistema de cores

### Objetivo
Padronizar a modelagem e aplicação de paletas cromáticas claras (Light) e escuras (Dark) em conformidade com contrastes de acessibilidade.

### Explicação técnica
Adotamos neutralidades sofisticadas baseadas em HSL (Zinc ou Slate). Cores de acentos (como azul ou verde) devem aparecer de forma estrita em CTAs e feedbacks de confirmações lógicas. Evitamos o uso de cores saturadas primárias de navegadores.

### Regras de implementação
- Mapeie as cores no Tailwind config estendendo as variáveis de cores semânticas com valores HSL.
- Todas as misturas dinâmicas de cores devem herdar a variável correspondente do tema.

### Boas práticas
- Calibre o modo escuro utilizando cinzas profundos e evite pretos absolutos (`#000`).
- Garanta contraste superior a 4.5:1 em todos os textos normais (WCAG AA).

### Anti padrões
- Mapear nomes de cores físicos nos contêineres principais (ex: `bg-blue-500` para fundo principal).

### Exemplos práticos
```tsx
// Card premium suportando temas light/dark automaticamente
export function ThemeCard({ children }: { children: React.ReactNode }) {
  return (
    <div className="bg-white border border-zinc-200 text-zinc-950 dark:bg-zinc-950 dark:border-zinc-800 dark:text-zinc-50 rounded-xl p-6">
      {children}
    </div>
  );
}
```

---

## 5 — Tipografia

### Objetivo
Padronizar escalas tipográficas, fontes e legibilidade em todas as listagens e relatórios do produto.

### Explicação técnica
Adotamos a fonte Inter ou Outfit para interfaces web corporativas. Números financeiros e estatísticas analíticas de dashboards ou ERPs devem usar estritamente a instrução `tabular-nums` para evitar desalinhamento visual horizontal de colunas.

### Exemplos práticos
```html
<!-- Perfeito alinhamento horizontal monetário com tabular-nums -->
<span class="font-mono tabular-nums text-sm">R$ 1.550,00</span>
<span class="font-mono tabular-nums text-sm">R$   320,50</span>
```

---

## 6 — Espaçamento

### Objetivo
Garantir previsibilidade geométrica em todos os paddings, margins e gaps do layout por meio do grid de 8px.

### Explicação técnica
Todos os valores de espaçamentos devem adotar a escala geométrica de múltiplos de 8px (ou 4px para elementos atômicos).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Escala de Espaçamento] --> B[4px: padding interno de tags/badges]
    A --> C[8px: gap interno de inputs/labels]
    A --> D[16px: padding padrão de botões e inputs]
    A --> E[24px: padding interno de contêineres de cards]
    A --> F[32px: distanciamento de blocos de layouts]
```

### Tabelas comparativas
| Escala Tailwind | Pixels Físicos | Cenário de Uso Recomendado |
|---|---|---|
| p-1 | 4px | Margem interna de badges |
| p-2 | 8px | Gap interno de labels/inputs |
| p-4 | 16px | Padding interno padrão de inputs e botões |
| p-6 | 24px | Padding interno de cartões e cards analíticos |
| p-8 | 32px | Distanciamento de seções de layouts de views |

### Checklists de validação
- [ ] Os paddings e margins de novos contêineres adotam estritamente múltiplos de 8px?
- [ ] A tipografia tabular-nums foi configurada em todas as exibições financeiras?
