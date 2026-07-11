# 📚 Capítulo 22, 23 & 24: Mobile UX, Dashboard UX e Landing Page UX

---

## 22 — Mobile UX

### Objetivo
Adaptar e otimizar a usabilidade de interfaces lógicas a restrições de telas verticais de smartphones.

### Conceitos
Dispositivos móveis exigem designs operáveis com uma mão só (Thumb Zone). Botões críticos e navegações principais devem residir no terço inferior da tela, e formulários de cadastros longos devem ser encurtados ou divididos em etapas lógicas lineares claras.

### Processo de decisão
Decida sobre o layout ocultando barras laterais pesadas em gavetas flutuantes (drawers) e priorizando listagens de dados em blocos simples verticais (cards) no lugar de tabelas horizontais largas.

### Boas práticas
- Use inputs nativos de seletores de datas e teclados corretos para evitar digitações manuais difíceis.
- Garanta que a zona física de toque de botões tenha no mínimo 44x44px.

### Más práticas
- Exigir pinças manuais para aproximar telas (zoom) devido a layouts que não se adaptem de forma harmônica a resoluções de 320px.

---

## 23 — Dashboard UX

### Objetivo
Estruturar consoles gerenciais que organizem dados analíticos complexos de forma limpa e compreensível.

### Conceitos
Dashboards analíticos devem atuar como painéis executivos rápidos. Evitamos expor dados de menor valor na página inicial. Apresente no máximo 4 KPIs destacados no topo com variações de tendências em relação ao mês anterior, e garanta que buscas dinâmicas salvem o estado na URL.

### Exemplos
```tsx
// Exemplo de Grid analítico com KPIs destacados e respiros visuais
export function AnalyticsGrid({ children }: { children: React.ReactNode }) {
  return (
    <div className="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4 p-6">
      {children}
    </div>
  );
}
```

---

## 24 — Landing Page UX

### Objetivo
Construir páginas públicas que expliquem de forma direta a proposta de valor do produto e gerem cadastros de leads.

### Conceitos
A Hero Section do topo deve esclarecer em 3 segundos: o que é o produto, quem se beneficia dele e o que fazer para contratá-lo. O botão CTA primário de cadastro ou compra deve possuir alto contraste cromático e aparecer na primeira dobra.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Hero: Proposta de Valor + CTA Primário] --> B[Dores do Público e Solução]
    B --> C[Demonstrações / Capturas de Telas reais]
    C --> D[Prova Social / Depoimentos]
    D --> E[Tabela de Planos Simples]
    E --> F[FAQ e CTA Final de Fechamento]
```

### Tabelas
| Tipo de Layout | Dispositivo Recomendado | Elemento Crítico de UX |
|---|---|---|
| Mobile UX | Touch Screen (móvel) | Thumb Zone (área de toque fácil) |
| Dashboard UX | Desktop (telas amplas) | Densidade organizada de dados e KPIs |
| Landing Page UX | Responsivo (múltiplos) | CTA de alto contraste na primeira dobra |

### Checklists
- [ ] O menu mobile hambúrguer possui zona de clique física maior do que 44px?
- [ ] A landing page exibe pelo menos um depoimento real de cliente (prova social)?

### Casos reais
A reestruturação do dashboard de métricas de um SaaS corporativo, movendo gráficos confusos de tortas para gráficos simples de linhas com resumos percentuais destacados no topo.
