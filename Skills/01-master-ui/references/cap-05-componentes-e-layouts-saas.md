# 📚 Capítulo 13, 14, 15 & 16: Componentes, Landing Pages, Dashboards e SaaS

---

## 13 — Componentes

### Objetivo
Padronizar o desenvolvimento estético e lógico de componentes moleculares interativos.

### Explicação
Componentes moleculares (como modais, popovers e cards) estendem os design tokens do Design System. Eles devem possuir estados previsíveis de carregamentos (skeletons), interações táteis físicas e escopos bem isolados de dependências de transporte.

### Exemplos
```tsx
// Exemplo de Popover Premium com anel de foco e sombras compostas
import * as Popover from "@radix-ui/react-popover";

export function PremiumPopover({ children, trigger }: { children: React.ReactNode; trigger: React.ReactNode }) {
  return (
    <Popover.Root>
      <Popover.Trigger className="px-4 py-2 border rounded-lg focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-black">
        {trigger}
      </Popover.Trigger>
      <Popover.Content className="p-4 bg-white border rounded-xl shadow-lg max-w-xs dark:bg-zinc-900">
        {children}
      </Popover.Content>
    </Popover.Root>
  );
}
```

---

## 14 — Landing Pages

### Objetivo
Projetar páginas de alta conversão de leads por meio de layouts limpos, copy focada (AIDA) e performance instantânea.

### Explicação
Landing pages devem capturar a atenção em menos de 3 segundos (Hero Section). Adotamos layouts limpos contendo títulos evidentes, proposições claras de valores, chamadas de ações (CTAs) destacadas, depoimentos de clientes e tabelas de planos limpas.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Hero Section Title + CTA] --> B[Dores do Cliente / Solução]
    B --> C[Funcionalidades / Benefícios]
    C --> D[Prova Social / Depoimentos]
    D --> E[Planos de Preços / FAQ]
    E --> F[Footer / CTA Final]
```

---

## 15 — Dashboards

### Objetivo
Estruturar consoles gerenciais que facilitem o monitoramento rápido de KPIs de negócios e buscas avançadas de dados relacionais.

### Explicação
Dashboards analíticos devem apresentar os dados mais importantes na primeira dobra sem que o usuário precise rolar a tela. Usamos grades flexíveis contendo 4 cartões de KPIs principais, filtros sincronizados nos query params da URL e tabelas paginadas no servidor.

### Exemplos
```tsx
// Cartão de KPI de Dashboard com sinalizador de tendências
export function MetricCard({ title, value, status }: { title: string; value: string; status: "up" | "down" }) {
  return (
    <div className="p-6 bg-white border border-zinc-200 rounded-xl dark:bg-zinc-950 dark:border-zinc-800">
      <span className="text-sm font-medium text-zinc-500">{title}</span>
      <div className="flex items-baseline gap-2 mt-1">
        <h3 className="text-2xl font-bold tabular-nums">{value}</h3>
        <span className={status === "up" ? "text-emerald-600 text-xs font-semibold" : "text-rose-600 text-xs font-semibold"}>
          {status === "up" ? "↑" : "↓"} 12%
        </span>
      </div>
    </div>
  );
}
```

---

## 16 — Produtos SaaS

### Objetivo
Modelar fluxos e checkouts multi-tenant que reduzam o abandono de assinaturas de planos.

### Explicação
Produtos SaaS exigem isolamento lógico rígido (multi-tenancy) e caminhos de assinaturas integrados sem barreiras. Telas de checkouts de faturamentos devem validar dados em tempo real (onBlur) e exibir informações de bandeiras de cartões automaticamente.

### Tabelas
| Tipo de Tela SaaS | Foco de Usabilidade | Métrica de Sucesso (KPI) |
|---|---|---|
| Checkout de Planos | Um clique, sem distrações | Taxa de conversão de compras |
| Gestão de Organização | Trocas de perfis sem F5 | Tempo de transição de perfis |
| Histórico de Faturas | Downloads simples em CSV | Cliques de chamadas de suportes |

### Checklists
- [ ] O dashboard apresenta os 4 KPIs de maior valor na primeira dobra?
- [ ] As tabelas de relatórios implementam skeletons com as mesmas proporções?

### Casos reais
A refatoração de uma landing page premium de SaaS, simplificando os campos de capturas de formulários de 5 para apenas 1 (email), resultando em aumento de 45% nos cadastros de leads.

### Referências
- *Refactoring UI* por Adam Wathan e Steve Schoger.
