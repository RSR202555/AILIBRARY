# 📚 Capítulo 7, 8 & 9: Arquitetura da Informação, Navegação e Fluxos de Usuário

---

## 7 — Arquitetura da Informação

### Objetivo
Organizar e estruturar os dados do sistema em categorizações lógicas consistentes, facilitando buscas lógicas e navegações do usuário.

### Conceitos
Arquitetura da Informação (AI) é a estruturação estrutural de conteúdos e caminhos lógicos. Pautamo-nos pelo conceito de "Card Sorting" e mapeamentos mentais para agrupar módulos correlacionados. Uma boa AI permite que o usuário encontre qualquer informação técnica em menos de 10 segundos, sem a necessidade de leituras de FAQ ou suportes.

### Processo de decisão
Decida sobre o posicionamento de itens de menus agrupando-os de forma lógica e conceitual (ex: configure configurações de faturamento e planos dentro de "Configurações" e evite criar atalhos soltos no menu raiz lateral).

### Boas práticas
- Mantenha a nomenclatura de categorias simples, intuitiva e sem termos técnicos vagos ou abstratos.
- Use estruturas hierárquicas de árvores lógicas previsíveis.

### Más práticas
- Agrupar itens de uso frequente dentro de sub-menus de 3 níveis de profundidade invisíveis.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Root Menu Dashboard] --> B[Clientes / Leads]
    A --> C[Vendas / Cobranças]
    A --> D[Configurações]
    D --> E[Perfil]
    D --> F[Planos e Faturamento]
```

---

## 8 — Navegação

### Objetivo
Desenhar caminhos de locomoção pela aplicação que sejam previsíveis, consistentes e rápidos.

### Conceitos
A navegação orienta a locomoção do usuário. Adotamos padrões como barras laterais persistentes (Sidebar) para aplicações dinâmicas do painel (dashboards) e navegações por abas (Tabs) para divisões de seções no mesmo nível conceitual.

### Exemplos
```tsx
// Menu lateral com classes de foco Tailwind e consistência visual
export function NavigationMenu() {
  return (
    <nav className="flex flex-col gap-1 w-64 bg-zinc-900 text-zinc-100 p-4">
      <a href="/dashboard" className="px-3 py-2 rounded-lg hover:bg-zinc-800 focus-visible:ring-2 focus-visible:ring-white">Dashboard</a>
      <a href="/billing" className="px-3 py-2 rounded-lg hover:bg-zinc-800 focus-visible:ring-2 focus-visible:ring-white">Cobranças</a>
    </nav>
  );
}
```

---

## 9 — Fluxos de Usuário (User Flows)

### Objetivo
Modelar caminhos lógicos sequenciais de telas necessárias para concluir uma tarefa de negócio sem interrupções.

### Conceitos
O Fluxo do Usuário (User Flow) mapeia visualmente cada decisão lógica, input e clique necessário para navegar da tela inicial até o sucesso da tarefa.

### Tabelas
| Cenário de Fluxo | Telas Envolvidas | Foco de Usabilidade |
|---|---|---|
| Recuperar Senha | Login -> Solicitação -> Email -> Nova Senha | Velocidade de link síncrono e segurança |
| Cadastro de Lead | Dashboard -> Modal -> Preenchimento -> Confirmação | Auto-foco no input inicial e atalho Enter |
| Cancelar Plano | Perfil -> Confirmação -> Feedback -> Cancelamento | Transparência e pesquisa sutil de motivos |

### Checklists
- [ ] O fluxo possui um caminho direto de retorno caso o usuário desista no meio?
- [ ] A navegação por abas (Tabs) sincroniza com as rotas lógicas da URL?

### Casos reais
A reestruturação do fluxo de faturamentos de cobranças recorrentes Stripe, saindo de modais e redirecionamentos externos lentos para checkouts limpos de uma tela integrados por hooks locais.
