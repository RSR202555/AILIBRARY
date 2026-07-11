# 📚 Capítulo 17, 18, 19, 20 & 21: Formulários, Tabelas e Estados de Telas

---

## 17 — Formulários

### Objetivo
Construir formulários interativos que validem dados lógicos no front e evitem submissões duplicadas.

### Explicação
Formulários são a principal interface de entrada de dados de produtos. Lógicas de digitação lenta degradam a experiência. Usamos React Hook Form para formulários de alta performance e Zod para validações rígidas. Feedback de erros devem ser inline e aparecer após perda de foco.

### Exemplos
```tsx
// Formulário com feedback de erro inline e atributos ARIA
<div class="space-y-1">
  <label htmlFor="email" class="text-xs font-semibold">E-mail corporativo</label>
  <input 
    id="email" 
    type="email" 
    aria-invalid={errors.email ? "true" : "false"}
    className="w-full border rounded-lg p-2 focus:ring-2 focus:ring-black"
  />
  {errors.email && <p class="text-rose-600 text-xs mt-1">{errors.email.message}</p>}
</div>
```

---

## 18 — Tabelas

### Objetivo
Apresentar grandes volumes de dados de forma escaneável, limpa e responsiva.

### Explicação
Evitamos tabelas poluídas com grades pretas grossas. Adotamos designs limpos com divisores finos cinza, tipografia monoespaçada `tabular-nums` para valores numéricos alinhados e ordenações que atualizam os query params da URL.

### Exemplos
```html
<!-- Tabela limpa com alinhamento tabular-nums -->
<table class="w-full border-collapse">
  <thead>
    <tr class="border-b border-zinc-100 text-left text-zinc-400 text-xs">
      <th class="p-3">Cliente</th>
      <th class="p-3 text-right">Valor</th>
    </tr>
  </thead>
  <tbody class="divide-y divide-zinc-50 text-sm">
    <tr>
      <td class="p-3">Rian Dev</td>
      <td class="p-3 text-right font-mono tabular-nums">R$ 12.500,00</td>
    </tr>
  </tbody>
</table>
```

---

## 19 — Empty States

### Objetivo
Evitar frustrações ao renderizar telas sem registros, fornecendo CTAs amigáveis de ações rápidas.

### Explicação
Telas vazias (Empty States) devem orientar o usuário a preencher os dados. Evite telas brancas em branco. Apresente uma ilustração sutil, um título explicativo do que é a seção e um botão de ação imediata.

### Exemplos
```html
<!-- Empty state premium com botão de ação direta -->
<div class="flex flex-col items-center justify-center p-8 border border-dashed rounded-xl border-zinc-200 text-center">
  <h3 class="text-sm font-semibold">Nenhuma transação localizada</h3>
  <p class="text-xs text-zinc-500 mt-1">Seus pagamentos confirmados aparecerão aqui.</p>
  <button class="mt-4 px-4 py-2 bg-black text-white rounded-lg text-xs">Importar Transação</button>
</div>
```

---

## 20 — Loading States (Estados de Carregamento)

### Objetivo
Gerenciar a percepção de tempo de resposta da aplicação por meio de skeletons loaders dinâmicos.

### Explicação
Evitamos spinners de carregamento monolíticos centralizados que bloqueiem a tela toda. Adotamos skeletons loaders que replicam o formato e dimensões do componente de dados finais, reduzindo a sensação de tempo de carregamento.

---

## 21 — Error States (Estados de Erro)

### Objetivo
Notificar exceções de sistemas e rede de forma clara e amigável sem expor dados internos ou stack traces.

### Explicação
Mensagens de erros de APIs ou rede devem instruir o usuário sobre como proceder ou tentar novamente. Ocultamos stack traces de bancos de dados em produção por razões de segurança.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Gatilho de Requisição API] --> B{Conectividade de Rede OK?}
    B -- Não --> C[Exibir Error State de Rede + Retry Button]
    B -- Sim --> D{Retornou Erro Lógico 400/409?}
    D -- Sim --> E[Exibir Erro Inline no Campo Associado]
    D -- Não --> F[Processar Dados Sucesso]
```

### Checklists
- [ ] O formulário bloqueia submissões duplicadas no clique do botão?
- [ ] O estado de erro possui botão de ação para tentar novamente (retry)?

### Casos reais
A correção de uma tela de histórico de transferências de ERP que causava quebras de layout ao carregar registros nulos, substituindo a quebra por um empty state contendo chamada para primeira transferência.

### Referências
- *Designing for Emotion* por Aarron Walter.
