# 📚 Capítulo 16 & 17: Inferência de Tipos e Validações com Zod

---

## 16 — Inferência de tipos

### Objetivo
Padronizar as diretrizes de quando deixar o compilador deduzir tipos de forma automática e quando declará-los de forma explícita.

### Explicação técnica
Para evitar códigos verbosos e poluidos, aproveitamos o poder de inferência de tipos do TypeScript.
- **Quando Inferir**: Em variáveis locais inicializadas imediatamente (`const isActive = true`), retornos simples de funções matemáticas e coleções óbvias.
- **Quando Declarar**: Em contratos de APIs, assinaturas de parâmetros de funções, interfaces de props e chamadas a bibliotecas externas que retornem `any`.

---

## 17 — Validação com Zod e TypeScript

### Objetivo
Padronizar a blindagem e validação de payloads externos em runtime, mantendo compatibilidade de tipos TypeScript.

### Explicação técnica
O TypeScript existe apenas em tempo de compilação. Em tempo de execução, dados vindos de formulários ou requisições HTTP podem possuir formatos inválidos. Usamos Zod para validar esses payloads dinamicamente na entrada e inferir os tipos estritos TypeScript correspondentes para o código.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Payload de dados Externos] --> B[Zod Schema Validation parse]
    B --> C{Validação Passou?}
    C -- Sim --> D[Retorna Objeto Validado e infere Tipo z.infer]
    C -- Não --> E[Lança ZodError detalhado e interrompe execução]
```

### Exemplos práticos
```typescript
import { z } from "zod";

// Declarando esquema físico Zod
export const userSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  age: z.number().min(18).optional(),
});

// Inferindo tipo estrito TypeScript
export type UserType = z.infer<typeof userSchema>;
```

### Tabelas comparativas
| Validador | Tipo de Validação | Tempo de Validação |
|---|---|---|
| TypeScript Types | Estática e teórica | Tempo de desenvolvimento/compilação |
| Zod Schemas | Dinâmica e física | Tempo de execução (runtime) |

### Checklists de validação
- [ ] O esquema Zod trata adequadamente nulos ou chaves opcionais?
- [ ] Inferimos o tipo TypeScript diretamente do esquema Zod (`z.infer`)?
