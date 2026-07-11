# 📚 Capítulo 20, 21, 22 & 23: Reusabilidade, Clean Code, Anti Patterns e Testes em React

---

## 20 — Reusability Principles

### Objetivo
Padronizar as práticas de desenvolvimento de componentes moleculares e atômicos altamente parametrizáveis e reutilizáveis.

### Explicação técnica
Para evitar redundâncias e duplicações de códigos visual, projetamos componentes atômicos desacoplados do contexto do negócio. Componentes reutilizáveis devem receber parâmetros estritamente via propriedades (props) e utilizar composições para flexibilizar variações de filhos.

### Regras de implementação
- Componentes reutilizáveis não devem acessar instâncias locais de caches ou fazer requisições HTTP a endpoints específicos de forma dura (hardcoded).
- Use `React.forwardRef` para expor referências.

### Boas práticas
- Configure variantes semânticas com auxílio do CVA (Class Variance Authority).
- Documente detalhadamente as interfaces de propriedades.

### Anti padrões
- Duplicar estilos de botões ou cards criando novos arquivos semelhantes em vez de estender componentes de UI já existentes.

### Exemplos práticos
```tsx
// Card genérico altamente reutilizável por meio de composição
import React from "react";

export function SectionCard({ children, header }: { children: React.ReactNode; header?: React.ReactNode }) {
  return (
    <div className="border border-zinc-200 bg-white rounded-xl shadow-sm dark:border-zinc-800 dark:bg-zinc-950">
      {header && <div className="border-b p-4 border-zinc-100 dark:border-zinc-800">{header}</div>}
      <div className="p-6">{children}</div>
    </div>
  );
}
```

---

## 21 — Anti Patterns em React (Vícios de Código)

### Objetivo
Mapear e banir vícios operacionais e lógicos em todo repositório cliente da software house.

### Explicação técnica
Banimos categoricamente os seguintes comportamentos lógicos e estruturais em nosso ecossistema:
- **God Components**: Componentes contendo mais de 250 linhas misturando chamadas de APIs, validações lógicas e marcações visuais.
- **Keys Instáveis em Loops**: Usar o índice do array (`index`) como propriedade `key` em loops dinâmicos que sofram mutações ou ordenações.
- **Contextos como Bancos Locais**: Utilizar contextos globais React (`useContext`) para trafegar alterações dinâmicas frequentes, provocando gargalos de re-renderizações globais.

---

## 22 — Clean Code em Frontend

### Objetivo
Padronizar a legibilidade, nomenclaturas, modularização e estruturas limpas de arquivos TypeScript.

---

## 23 — Testing Strategy (conceitual)

### Objetivo
Definir o modelo mental de testes unitários e de integração de componentes frontend.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Roteiro de Testes React] --> B[Testes Unitários: Funções puras / Utils / Services]
    A --> C[Testes de Integração: Componentes de UI + interações]
    A --> D[Testes E2E: Fluxos críticos completos checkouts]
```

### Tabelas comparativas
| Nível de Teste | Foco de Validação | Ferramenta Recomendada |
|---|---|---|
| Unitários | Serviços, helpers, formatters puramente TS | Vitest |
| Integração | Renderizações e cliques de componentes Radix | Testing Library |
| E2E (Fim a Fim) | Jornada do usuário completa e conexões Supabase | Playwright |

### Checklists de validação
- [ ] O componente de listagem dinâmica utiliza uma chave estável exclusiva (`id`) como key?
- [ ] A lógica de negócios complexa reside em hooks isolados fáceis de testar?
