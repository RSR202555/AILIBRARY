# 📚 Capítulo 13 & 14: Tabelas, Modais e Diálogos

---

## 13 — Tabelas

### Objetivo
Padronizar a exibição estruturada e responsiva de grandes volumes de informações em listagens.

### Explicação técnica
Evitamos tabelas pesadas com linhas de divisores pretos grossos e poluições visuais desnecessárias. Adotamos layouts limpos com linhas de cabeçalhos sutis em tons de cinzas claros, tipografias monoespaçadas `font-mono tabular-nums` para valores numéricos e paginações integradas no servidor.

### Regras de implementação
- Mapeie dados de moedas e percentuais alinhados à direita e cabeçalhos correspondentes.
- Use skeletons loaders locais em vez de spinners bloqueantes centrais de telas durante requisições de buscas.

### Boas práticas
- Configure a instrução `divide-y divide-zinc-100` nas linhas de corpo da tabela.
- Forneça opções amigáveis de exportações de relatórios em CSV/XLS.

### Anti padrões
- Carregar milhares de registros de banco de dados em uma listagem de tela única sem paginação.

### Exemplos práticos
```html
<!-- Estrutura de tabela limpa com alinhamento tabular-nums -->
<div class="overflow-x-auto border rounded-xl border-zinc-200 dark:border-zinc-800">
  <table class="w-full border-collapse text-sm text-left">
    <thead>
      <tr class="border-b border-zinc-100 bg-zinc-50/50 text-zinc-500 dark:border-zinc-800 dark:bg-zinc-950/20">
        <th class="p-4 font-medium">Nome</th>
        <th class="p-4 font-medium text-right">Valor</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-zinc-50 dark:divide-zinc-900">
      <tr class="hover:bg-zinc-50/30 dark:hover:bg-zinc-900/10">
        <td class="p-4">Rian Dev</td>
        <td class="p-4 text-right font-mono tabular-nums">R$ 1.500,00</td>
      </tr>
    </tbody>
  </table>
</div>
```

---

## 14 — Modais e dialogs

### Objetivo
Padronizar o desenvolvimento de diálogos e popovers flutuantes que exijam focos de navegação acessíveis.

### Explicação técnica
Modais são interrupções críticas do fluxo de tarefas. Para assegurar acessibilidade, usamos primitivos do Radix UI (`Dialog`) que cuidam automaticamente do enclausuramento de foco de teclado (Focus Trap) e da restauração do foco do botão de origem após o fechamento.

### Diagramas Mermaid
```mermaid
sequenceDiagram
    participant User as Usuário
    participant Button as Botão de Origem
    participant Modal as Modal Flutuante
    User->>Button: Clique no botão (focus)
    Button->>Modal: Exibe Overlay + Content (Focus Trap ativo)
    Note over Modal: Foco inicial vai para o primeiro botão interno
    User->>Modal: Pressiona Esc ou fecha modal
    Modal-->>Button: Fecha modal e devolve o foco para o botão
```

### Checklists de validação
- [ ] A tabela de dados financeiros utiliza a classe `tabular-nums` nas colunas?
- [ ] O modal flutuante prende o foco do teclado internamente (focus trap)?
