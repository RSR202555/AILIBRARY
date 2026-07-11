# 📚 Capítulo 7, 8 & 9: Tipagem em Services, APIs e Backend Node.js

---

## 7 — Tipagem em services

### Objetivo
Padronizar a tipagem de payloads, respostas, filtros e serializações na Services Layer.

### Explicação técnica
A Services Layer realiza chamadas externas de dados. Tipamos estritamente os argumentos de entrada e os retornos (Promises) de todas as funções de serviços, blindando a lógica contra alterações acidentais de formatos em runtime.

### Regras de implementação
- Toda função assíncrona de serviço deve retornar uma promessa explicitando o tipo genérico do dado retornado (`Promise<T>`).
- Use tipos utilitários como `Pick` ou `Omit` para reaproveitar contratos de banco de forma limpa.

### Boas práticas
- Declare tipos de filtros e buscas de forma centralizada.
- Trate serializações de moedas e datas na Services Layer.

### Anti padrões
- Retornar promessas sem tipo genérico correspondente de retorno (`Promise<any>`).

### Exemplos práticos
```typescript
// Serviço fortemente tipado com retornos explícitos
export interface UserDTO {
  id: string;
  email: string;
  createdAt: string;
}

export async function getUserProfile(userId: string): Promise<UserDTO> {
  const response = await fetch(`/api/v1/users/${userId}`);
  const data = await response.json();
  return data as UserDTO;
}
```

---

## 8 — Tipagem em APIs

### Objetivo
Padronizar a modelagem de contratos e respostas de APIs compartilhadas entre frontend e backend.

---

## 9 — Tipagem em backend Node.js

### Objetivo
Padronizar a tipagem de middlewares, controladores, requisições Express/Fastify e regras de negócios no servidor.

### Explicação técnica
No backend Node.js, tipamos estritamente os objetos de requisições (`Request`) e respostas (`Response`), garantindo que payloads e queries correspondam a esquemas válidos antes do processamento.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Requisição Node.js Controller] --> B[Middleware de Validação Zod / Express]
    B --> C{Payload corresponde ao schema tipado?}
    C -- Sim --> D[Mapear Request tipada TypeScript -> Executar Controladores]
    C -- Não --> E[Rejeitar com BadRequest 400]
```

### Tabelas comparativas
| Elemento Backend | Tipo TypeScript | Responsabilidade |
|---|---|---|
| Request Body | Zod inferred Type | Payload enviado pelo cliente |
| Service Layer | Pure Promise generic | Regras de negócios e processamento |
| Repository DB | Knex / Prisma Model | Integração e escrita física de dados |

### Checklists de validação
- [ ] A rota de API Node.js valida os dados de entrada usando middleware Zod antes do controller?
- [ ] As funções de serviços declaram retornos explícitos `Promise<T>`?
