# 📚 Capítulo 28, 29, 30, 31 & 32: Conversão, Acessibilidade, Performance, SEO Visual e Dark Mode

---

## 28 — Conversão

### Objetivo
Aumentar as taxas de cliques e preenchimentos de checkouts de faturamentos de SaaS por meio de interfaces focadas.

### Explicação
Conversão de vendas e cadastros é fortemente impactada pelo design de interface. Removemos elementos de distrações do fluxo principal de compras (como ocultar links de navegação adicionais de cabeçalhos no checkout). Formulários devem ser claros e guiar o usuário de forma contínua para a submissão.

---

## 29 — Acessibilidade (a11y)

### Objetivo
Projetar interfaces operáveis estritamente por teclados e leitores de tela em conformidade técnica com as diretrizes WCAG AA.

### Explicação
HTML semântico resolve grande parte dos problemas de acessibilidade de navegadores. Componentes interativos devem usar tags corretas (`<button>` ou `<a>`) e possuir anéis de foco bem visíveis (`focus-visible:ring-2`).

### Exemplos
```html
<!-- Input acessível com atributos ARIA e tags de focos explícitos -->
<label for="username" class="text-xs font-semibold">Nome de Usuário</label>
<input 
  id="username" 
  type="text" 
  class="border p-2 rounded-lg w-full focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-black"
/>
```

---

## 30 — Performance (Web Vitals)

### Objetivo
Otimizar o carregamento visual sintético por meio de code-splitting de pacotes e prevenção de saltos de layout (CLS).

### Explicação
A thread principal do navegador deve ser poupada de JavaScript pesado. Imagens pesadas de banners devem declarar dimensões físicas estáticas para evitar o CLS (Cumulative Layout Shift) e usar formatos compactados (AVIF/WebP).

---

## 31 — SEO Visual

### Objetivo
Melhorar o ranqueamento de páginas públicas no Google por meio de hierarquias corretas H1-H6 no DOM.

### Explicação
Indexabilidade de robôs depende da marcação estrutural semântica do código. Garantimos uma única tag `<h1>` por página, tags descritivas em imagens públicas (`alt="Descrição"`) e URLs amigáveis limpas de parâmetros.

---

## 32 — Dark Mode (Tema Escuro)

### Objetivo
Adaptar a visualização da tela para ambientes com pouca luz de forma harmônica utilizando neutros frios ou quentes.

### Explicação
Evitamos pretos absolutos (`#000`), pois causam contraste estressante aos olhos. Adotamos cores neutras escuras (Zinc/Slate) estendidas no Tailwind config por meio da diretiva `dark:`.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Tema Escuro Harmonioso] --> B[Fundo Principal: Zinc-950]
    A --> C[Fundo de Cards: Zinc-900 / Bg-Opacity-50]
    A --> D[Texto Principal: Zinc-50]
    A --> E[Bordas Finas: Border-White-5%]
```

### Tabelas
| Tipo de Métrica | Limiar Recomendado | Impacto no Usuário |
|---|---|---|
| LCP (Performance) | < 2.5 segundos | Velocidade de percepção inicial |
| CLS (Performance) | 0 (estritamente zero) | Estabilidade visual da tela |
| Contraste (a11y) | Mínimo 4.5:1 | Legibilidade em telas reflexivas |

### Checklists
- [ ] O Lighthouse indica pontuações superiores a 95% em SEO e Acessibilidade?
- [ ] O tema escuro está calibrado sem usar pretos absolutos (#000)?

### Casos reais
A correção de acessibilidade em um formulário financeiro de um SaaS corporativo, adicionando tags `<label>` associadas a inputs de cartões de créditos com salto na conversão de faturamentos de 5%.

### Referências
- *WCAG 2.1 Guidelines* (Documento oficial da W3C).
