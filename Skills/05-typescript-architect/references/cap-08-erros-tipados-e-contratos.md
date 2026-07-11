# 📚 Capítulo 18, 19 & 20: Erros Tipados, Contratos de APIs e Tratamento de Erros em TypeScript

---

## 18 — Erros tipados

### Objetivo
Padronizar a modelagem e controle de fluxos de falhas previsíveis de negócios de forma tipada.

### Explicação técnica
Em JavaScript/TypeScript clássico, blocos `catch (error)` tipam o erro capturado como `any` ou `unknown`. Isso inviabiliza a segurança estrita. Adotamos o padrão Result Pattern (utilizando discriminated unions ou classes especializadas) para retornar falhas de negócios como dados comuns, forçando o desenvolvedor a tratá-las explicitamente.

### Regras de implementação
- Evite lançar erros estruturais (`throw new Error`) para desvios de regras de negócios previsíveis.
- Retorne objetos do tipo `{ success: true; data: T } | { success: false; error: E }` para fluxos de falhas controlados.

### Boas práticas
- Declare erros customizados tipados em TypeScript.

### Anti padrões
- Tratar dados capturados em catch diretamente como instâncias de classes específicas sem validações Type Guards.

### Exemplos práticos
```typescript
// Result Pattern para tratamento de erro tipado
export type Result<T, E = Error> = 
  | { success: true; value: T } 
  | { success: false; error: E };

export function parseAge(raw: string): Result<number, string> {
  const parsed = parseInt(raw, 10);
  if (isNaN(parsed)) return { success: false, error: "Não é um número válido." };
  return { success: true, value: parsed };
}
```

---

## 19 — API contracts

### Objetivo
Padronizar a declaração de tipos compartilhados (contratos de APIs) entre frontend e backend para segurança total de transporte.

---

## 20 — Error handling tipado

### Objetivo
Tratar exceções de rede e instabilidades físicas de APIs usando asserções robustas e tipadas.

### Diagramas Mermaid
```mermaid
sequenceDiagram
    participant Frontend as Cliente React
    participant API as Rota Node.js / Express
    Frontend->>API: Envia Requisição DTO
    Note over API: Valida Payload e gera erro 400 se incorreto
    API-->>Frontend: Retorna JSON de Erro Estruturado
    Note over Frontend: Catch (unknown) -> Type Guard de Erro de API -> Toast Formatado
```

### Checklists de validação
- [ ] O tratamento de erros de rede faz uso de Type Guards seguros para afunilar o tipo `unknown`?
- [ ] As assinaturas de chamadas de APIs herdam os tipos de contratos centralizados?
