# 📚 Capítulo 10 & 11: Tipagem em Supabase, DTOs e Models

---

## 10 — Tipagem em Supabase

### Objetivo
Padronizar a geração e consumo de tipagens estritas geradas automaticamente a partir do schema do Supabase.

### Explicação técnica
Para evitar duplicidade e manter sincronia imediata entre banco de dados e backend/frontend, usamos a CLI do Supabase para gerar tipos TypeScript a partir do schema de banco PostgreSQL real:
```bash
supabase gen types typescript --project-id my-project-id > src/types/database.types.ts
```
Importamos esses tipos na declaração do cliente Supabase para termos autocompletar estrito de colunas e tabelas nas chamadas de escrita e leitura de banco.

### Regras de implementação
- Mapeie as tabelas no Supabase cliente importando o tipo centralizado `Database` gerado da CLI.
- Todas as consultas que sofram join de tabelas devem ser tipadas baseando-se no utilitário de tipos correspondente do banco.

### Boas práticas
- Configure a injeção do token JWT do usuário nas requisições do Supabase para validações corretas de políticas RLS.
- Escreva testes de tipos locais integrados no pipeline.

### Anti padrões
- Escrever mapeamentos manuais de tabelas do Supabase que fiquem defasadas em relação ao schema real de tabelas do banco.

### Exemplos práticos
```typescript
// Cliente Supabase fortemente tipado
import { createClient } from "@supabase/supabase-js";
import { Database } from "@/types/database.types";

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey);
```

---

## 11 — DTOs (Data Transfer Objects) e Models

### Objetivo
Padronizar as camadas de representações de dados trafegados (DTOs) e entidades estruturadas persistidas (Models).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Database Row / Model] --> B[DTO Mapper Function]
    B --> C[Client DTO / formatters applied]
    C --> D[Render visual UI component]
```

### Tabelas comparativas
| Estrutura | Finalidade | Regra de Escrita |
|---|---|---|
| Model / Entity | Representação fiel da tabela física | TypeScript Interface importada do DB |
| DTO (Input) | Payload de dados enviado à API | Validado Zod schema |
| DTO (Output) | Formato customizado enviado ao cliente | Higienizado, sem dados confidenciais (ex: senhas) |

### Checklists de validação
- [ ] O cliente do Supabase consome o tipo de banco `Database` gerado por CLI?
- [ ] Os mappers de DTOs filtram informações e expõem tipos sanitizados?
