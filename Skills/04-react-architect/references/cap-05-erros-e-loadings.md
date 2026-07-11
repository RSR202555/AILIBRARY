# 📚 Capítulo 11 & 12: Error Handling e Loading Strategies em React

---

## 11 — Error Handling Strategy

### Objetivo
Padronizar a captura de exceções e quebras físicas de renderização em React utilizando Error Boundaries.

### Explicação técnica
Quando um componente React quebra (lança um erro em runtime) sem tratamento, o React desmonta a árvore inteira de componentes, deixando o usuário com uma tela branca vazia. Usamos `Error Boundary` para capturar exceções em ramos específicos da árvore, renderizando componentes de fallback e enviando logs para serviços de monitoramento.

### Regras de implementação
- Use componentes de Error Boundary para isolar componentes complexos instáveis (ex: widgets de gráficos integrados de terceiros).
- Forneça botões amigáveis para redefinir o estado e tentar renderizar novamente (retry reset).

### Boas práticas
- Centralize a captura e envio de logs de erros em um serviço dedicado.
- Evite expor detalhes técnicos de stack traces ou chaves internas de bancos na interface pública.

### Anti padrões
- Deixar de encapsular listagens ou views sujeitas a dados corrompidos externos, provocando quebras globais do painel.

### Exemplos práticos
```tsx
// Error Boundary com fallback amigável
import React, { Component, ErrorInfo, ReactNode } from "react";

interface Props { children: ReactNode; fallback: ReactNode }
interface State { hasError: boolean }

export class SafeBoundary extends Component<Props, State> {
  public state: State = { hasError: false };

  public static getDerivedStateFromError(_: Error): State {
    return { hasError: true };
  }

  public componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error("Uncaught error:", error, errorInfo);
  }

  public render() {
    if (this.state.hasError) return this.fallback;
    return this.props.children;
  }
}
```

---

## 12 — Loading & Skeleton Strategy

### Objetivo
Otimizar a percepção subjetiva de velocidade de carregamentos e mitigar problemas de CLS.

### Explicação técnica
Spinners bloqueantes centrais de telas provocam frustrações e dão a sensação de lentidão no carregamento. Adotamos o carregamento progressivo utilizando skeletons loaders que simulem o layout e a geometria dos dados finais.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Gatilho de Renderização / Loading ativo] --> B[Exibir Skeleton com dimensões idênticas]
    B --> C[Dados chegam da API / Servidor]
    C --> D[Ocultar Skeleton e Renderizar Visual de forma suave]
```

### Checklists de validação
- [ ] A tela de listagem de tabelas de dados utiliza skeletons loaders progressivos?
- [ ] O componente SafeBoundary captura e isola potenciais falhas de renderização de widgets secundários?
