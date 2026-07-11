# 📚 Capítulo 1, 2 & 3: Filosofia, Papel Arquitetural e Design Tokens

---

## 1 — Filosofia do Design System

### Objetivo
Definir a filosofia de padronização, consistência e eliminação de desperdício visual na software house.

### Explicação técnica
Nossa filosofia adota o minimalismo funcional rigoroso de Dieter Rams integrado à modularidade e escalabilidade exigida pela Stripe e Vercel. Entendemos que o Design System não é uma restrição criativa, mas a libertação de decisões de baixo nível. Ao unificar as bases de estilos (Single Source of Truth), a equipe de engenharia foca na resolução lógicas de negócios complexas.

### Regras de implementação
- Todo componente de interface deve declarar e herdar estilos a partir de design tokens do tema, sem valores de estilos hexadecimais ou pixels acoplados diretamente no código do componente.
- Componentes atômicos devem ser construídos em arquivos TypeScript TSX independentes.

### Boas práticas
- Trate o Design System como um produto vivo que recebe manutenção contínua e versionamento SemVer.
- Escreva componentes limpos de complexidades visuais desnecessárias.

### Anti padrões
- Escrever estilos CSS customizados soltos fora do Tailwind config.

### Exemplos práticos
```tsx
// Componente de contêiner premium utilizando tokens estritos
export function Box({ children }: { children: React.ReactNode }) {
  return (
    <div className="bg-background text-foreground border border-border rounded-xl p-6 shadow-sm">
      {children}
    </div>
  );
}
```

### Contraexemplos
```tsx
// INCORRETO: Estilos hexadecimais brutas hardcoded
export function BadBox({ children }: { children: React.ReactNode }) {
  return (
    <div style={{ backgroundColor: "#FFFFFF", border: "1px solid #E2E8F0", borderRadius: "10px", padding: "20px" }}>
      {children}
    </div>
  );
}
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Design System Core] --> B[Tokens de Estilo HSL]
    A --> C[Biblioteca de Componentes Atômicos]
    A --> D[Layouts e Templates]
```

### Tabelas comparativas
| Característica | Padrão Recomendado | Anti-padrão a Evitar |
|---|---|---|
| Cores | Variáveis semânticas HSL | Hexadecimais brutas (#FFF) |
| Espaçamento | Grid de 8px (múltiplos de 4px) | Espaçamentos aleatórios (13px, 21px) |
| Radius | rounded-xl (12px) | rounded-md desproporcional |

### Checklists de validação
- [ ] O componente consome estritamente as classes Tailwind semânticas do tema?
- [ ] O arquivo está tipado de forma estrita TypeScript?

### Critérios de qualidade
- Nota máxima em performance visual (Cumulative Layout Shift = 0).

---

## 2 — Papel do Design System na arquitetura da software house

### Objetivo
Definir como o Design System atua como a única fonte de verdade visual (Single Source of Truth) integrada entre designers e engenheiros.

### Explicação técnica
O Design System conecta o Figma (designers) ao repositório Git (desenvolvedores). Mapeamos nomenclaturas idênticas de tokens e regras de alinhamentos lógicos, garantindo que atualizações globais de marcas exijam apenas a edição do arquivo de configuração central do Tailwind.

---

## 3 — Design Tokens

### Objetivo
Gerenciar e categorizar as variáveis estéticas atômicas de cores, espaçamentos, cantos e sombras.

### Explicação técnica
Design Tokens são representados como variáveis de tema CSS mapeadas no arquivo de configurações de estilos globais.

### Exemplos práticos
```css
/* Configuração de design tokens semânticos no CSS global */
:root {
  --background: 0 0% 100%;
  --foreground: 240 10% 3.9%;
  --primary: 240 5.9% 10%;
  --border: 240 5.9% 90%;
}
```
