# 📚 Capítulo 7 & 8: Grid System e Layout System

---

## 7 — Grid System

### Objetivo
Padronizar a organização espacial bidimensional de elementos por meio de grades flexíveis e alinhadas.

### Explicação técnica
Evitamos larguras fixas duras de grids que quebrem em telas menores. Adotamos o modelo responsivo de colunas dinâmicas do Tailwind, garantindo flexibilidade a múltiplos breakpoints de telas.

### Regras de implementação
- Mantenha espaçamentos entre colunas (`gap-*`) alinhados com a escala de múltiplos de 8px.
- Use layouts flexíveis baseados em `grid-cols-1` para dispositivos móveis que se expandem progressivamente para `lg:grid-cols-4` em telas amplas.

### Boas práticas
- Configure a propriedade `min-h-0` em grades flexíveis para evitar estouro físico de conteúdos.
- Prefira flexbox para elementos unidimensionais e CSS grid apenas para arranjos bidimensionais.

### Anti padrões
- Mapear colunas absolutas com larguras fixas em pixels (ex: `w-[230px]`) que provoquem rolagem horizontal indesejada.

### Exemplos práticos
```html
<!-- Grid responsivo correto utilizando breakpoints de forma crescente -->
<div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 p-6">
  <div class="bg-white border rounded-xl p-4 dark:bg-zinc-900">Item 1</div>
  <div class="bg-white border rounded-xl p-4 dark:bg-zinc-900">Item 2</div>
</div>
```

### Contraexemplos
```html
<!-- INCORRETO: Flexbox desalinhado sem suporte a quebras responsivas -->
<div class="flex w-[1200px] gap-[15px]">
  <div class="w-[300px] bg-white border">Item 1</div>
  <div class="w-[300px] bg-white border">Item 2</div>
</div>
```

---

## 8 — Layout System

### Objetivo
Estruturar visões de telas que organizem barras laterais de navegação, cabeçalhos de status e áreas centrais de conteúdos de forma harmônica.

### Explicação técnica
O layout system define a moldura da aplicação. Toda view de painel (dashboard) deve possuir largura máxima contida de leitura (máximo de 1440px) para evitar estresse ocular em monitores ultra-wide de desktops.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Layout Root Container] --> B[Sidebar Navigation w-64]
    A --> C[Main Content max-w-7xl]
    C --> D[Header status / User profile]
    C --> E[Body Grid View / dynamic content]
```

### Tabelas comparativas
| Elemento de Layout | Largura Recomendada | Comportamento Mobile |
|---|---|---|
| Sidebar (lateral) | 256px (`w-64`) | Oculto, acessível por drawer flutuante |
| Main Content | max-w-7xl (1280px) | Largura total fluida (`w-full`) |
| Header (topo) | 100% de largura (`w-full`) | Fixo no topo com scroll do body |

### Checklists de validação
- [ ] O layout limita a área de conteúdo central a uma largura máxima legível (`max-w-7xl` ou similar)?
- [ ] O menu responsivo pode ser fechado utilizando a tecla \`Esc\` de forma padrão?
