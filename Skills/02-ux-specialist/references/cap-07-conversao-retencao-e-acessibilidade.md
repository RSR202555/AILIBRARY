# 📚 Capítulo 19, 20 & 21: Conversão, Retenção e Acessibilidade (a11y) de UX

---

## 19 — Conversão

### Objetivo
Otimizar funis de cadastros e vendas de plataformas SaaS e e-commerce de forma ética e transparente.

### Conceitos
Conversão (CRO) é a facilitação do fluxo de compras e registros de usuários. Evitamos padrões escuros de design (dark patterns) que induzam o usuário ao erro. Reduzimos a fricção focando na remoção de cliques desnecessários do checkout e exibindo proposições claras de preços.

### Processo de decisão
Decida sobre a eliminação de passos no fluxo de compras favorecendo o preenchimento automático de bandeiras de cartões e unificação de informações cadastrais na mesma tela.

### Boas práticas
- Remova menus superiores de navegação redundantes na tela de checkout para evitar distrações.
- Ofereça selos visuais de garantias e segurança próximos ao botão de pagar.

### Más práticas
- Ocultar tarifas de serviços adicionais até a última etapa do carrinho de compras.

---

## 20 — Retenção

### Objetivo
Estimular o retorno diário e a recorrência de uso da plataforma por meio de interfaces úteis e engajadoras.

### Conceitos
A retenção depende do valor contínuo do software. Projetamos recursos que facilitem a rotina diária (como atalhos de teclados globais para buscas rápidas) e gatilhos de feedbacks interativos que celebrem marcos concluídos.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Gatilho de Retorno Notificação / Email] --> B[Entrada Rápida na Conta sem Senhas]
    B --> C[Painel apresenta Valor Instantâneo KPIs]
    C --> D[Uso Prático com Atalhos de Teclado]
    D --> E[Confirmação de Sucesso / Retenção Aprovada]
```

---

## 21 — Acessibilidade (a11y)

### Objetivo
Assegurar que toda interface visual seja operável por leitores de tela e navegações por teclado.

### Conceitos
A acessibilidade (a11y) garante a inclusão digital. Seguimos as especificações de acessibilidade da WCAG AA, priorizando HTML5 semântico, taxas de contrastes HSL adequadas e focos visuais claros de teclado.

### Exemplos
```html
<!-- Input acessível com labels vinculados e focos visuais explícitos -->
<label for="search" class="text-xs font-semibold">Pesquisar Leads</label>
<input 
  id="search" 
  type="search" 
  class="border rounded-lg p-2 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-black w-full"
  aria-required="true"
/>
```

### Tabelas
| Nível WCAG | Aplicação Prática | Validador |
|---|---|---|
| A (Mínimo) | Tags `alt` em imagens públicas e botões semânticos | Chrome accessibility tools |
| AA (Padrão) | Contraste mínimo de 4.5:1 e focus trap modais | Lighthouse A11y Auditor |
| AAA (Avançado) | Navegabilidade completa sem dependências visuais | Testes de conformidades físicos |

### Checklists
- [ ] O contraste visual de todos os textos atende às regras da WCAG AA (taxa mínima de 4.5:1)?
- [ ] O menu responsivo pode ser operado e fechado usando a tecla \`Esc\`?

### Casos reais
A correção de acessibilidade em um portal público Next.js, adicionando tags de atalhos rápidos de navegação pelo topo para leitores, resultando em diminuição de 10% nas reclamações de canais de atendimentos públicos.
