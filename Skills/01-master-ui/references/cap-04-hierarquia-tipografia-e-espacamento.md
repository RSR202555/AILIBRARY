# 📚 Capítulo 9, 10, 11 & 12: Hierarquia, Tipografia, Espaçamento e Cores

---

## 9 — Hierarquia Visual

### Objetivo
Conduzir a leitura visual do usuário com destaque intuitivo, diferenciando informações principais de elementos secundários.

### Explicação
Hierarquia visual organiza a ordem de leitura. Uma tela sem hierarquia clara causa confusão mental. Mapeamos a atenção combinando escalas de tamanhos de fontes, pesos tipográficos (bold, medium, regular) e contrastes cromáticos de textos (ex: zinc-900 vs zinc-500). O título principal deve ser o ponto focal, seguido por agrupamentos de dados e ações.

### Boas práticas
- Use tamanhos maiores para títulos e contraste semântico de cinzas para textos de descrições secundárias.
- Evite destacar múltiplos elementos na mesma área da tela de forma concorrente.

### Exemplos
```html
<!-- Hierarquia correta: Título evidente, texto sutil e data secundária -->
<div class="space-y-1">
  <span class="text-xs text-zinc-400">11 de Julho de 2026</span>
  <h2 className="text-xl font-bold text-zinc-900 dark:text-zinc-100">Atualização de Cadastro</h2>
  <p className="text-sm text-zinc-500">Mantenha seus dados atualizados para faturamentos.</p>
</div>
```

---

## 10 — Tipografia

### Objetivo
Proporcionar legibilidade técnica e estética premium por meio da escolha correta de famílias de fontes e escalas geométricas.

### Explicação
Adotamos tipografias modernas geométricas sans-serif (como Inter, Outfit, Roboto ou as fontes nativas do sistema da Apple). Números monetários ou de relatórios devem sempre utilizar a instrução `tabular-nums` para que fiquem monoespaçados horizontalmente em listagens e colunas.

### Exemplos
```html
<!-- Tipografia tabular-nums para perfeito alinhamento em tabelas -->
<span class="font-mono tabular-nums text-sm">R$ 1.250,90</span>
<span class="font-mono tabular-nums text-sm">R$   450,00</span>
```

---

## 11 — Espaçamento

### Objetivo
Projetar respiros de tela equilibrados utilizando a escala baseada em múltiplos de 4px e 8px.

### Explicação
Espaçamentos definem a relação de agrupamentos lógicos (Leis de Gestalt de proximidade). Informações correlacionadas devem ficar próximas (ex: `space-y-1` para label e input), enquanto seções independentes devem afastar-se (ex: `gap-8`).

### Exemplos
```html
<!-- Espaçamentos de proximidade lógica em formulários -->
<div class="space-y-4">
  <div class="space-y-1">
    <label class="text-xs font-semibold">Nome</label>
    <input class="border p-2 rounded w-full" />
  </div>
</div>
```

---

## 12 — Cores

### Objetivo
Garantir legibilidade, acessibilidade e sofisticação cromática utilizando neutros HSL e contrastes semânticos.

### Explicação
A sofisticação cromática premium rejeita cores extremamente saturadas e berrantes. Adotamos neutros baseados em HSL (como cinzas frios ou quentes, ex: Zinc ou Slate), garantindo contraste de acessibilidade contra fundos em temas claro e escuro.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Cores HSL Semânticas] --> B[Neutros de Fundo Zinc-50/950]
    A --> C[Neutros de Texto Zinc-500/900]
    A --> D[Cores de Acentos Primary / Brand]
```

### Tabelas
| Tipo de Cor HSL | Uso Recomendado | Contraste Mínimo |
|---|---|---|
| Zinc-950/Background | Fundos principais escuros | N/A |
| Zinc-900 / Text | Títulos e parágrafos normais | 4.5:1 (WCAG AA) |
| Zinc-500 / Muted | Rótulos e textos descritivos | 4.5:1 (WCAG AA) |
| Emerald-600 / Accent | Sucesso e botões primários | 4.5:1 (WCAG AA) |

### Checklists
- [ ] A taxa de contraste dos textos atende às diretrizes WCAG AA (mínimo 4.5:1)?
- [ ] Mapeei e usei a tipografia `tabular-nums` nas listagens financeiras?

### Casos reais
A reestruturação visual de um extrato financeiro que utilizava fontes comuns e desalinhava a vírgula dos valores monetários, aplicando `font-mono tabular-nums` para alinhar as colunas.

### Referências
- *Butterick's Practical Typography* (Guia de Estilo Tipográfico).
