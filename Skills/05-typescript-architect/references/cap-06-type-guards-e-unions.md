# 📚 Capítulo 14 & 15: Type Guards, Narrowing e Discriminated Unions em TypeScript

---

## 14 — Type Guards

### Objetivo
Padronizar a checagem segura de tipos em runtime por meio de asserções lógicas previsíveis.

### Explicação técnica
Narrowing é o processo de afunilar um tipo mais genérico (como `unknown` ou uniões) para um tipo mais estrito. Para fazer isso de forma segura, usamos funções Type Guards customizadas que confirmam o tipo do dado e silenciam o compilador sem o uso de `as MyType`.

### Regras de implementação
- Use o operador `parameter is Type` na declaração de retorno da função Type Guard.
- Evite checagens fracas que gerem falsos positivos lógicos em runtime.

### Boas práticas
- Escreva type guards para tratar payloads e dados externos de rotas.
- Prefira Type Guards em vez de coerções cegas de tipos.

### Anti padrões
- Assumir tipos externos de forma direta sem checagens e validações de chaves internas.

### Exemplos práticos
```typescript
// Type Guard customizado seguro
export interface AdminUser {
  id: string;
  role: "admin";
  permissions: string[];
}

export function isAdminUser(user: any): user is AdminUser {
  return (
    user !== null &&
    typeof user === "object" &&
    user.role === "admin" &&
    Array.isArray(user.permissions)
  );
}
```

---

## 15 — Discriminated Unions

### Objetivo
Padronizar a modelagem de uniões de tipos que possuam uma chave literal discriminadora comum.

### Explicação técnica
Discriminated Unions (Uniões Discriminadas) ajudam a estruturar fluxos lógicos e states de forma blindada contra erros. Toda variação da união possui uma chave comum com valor literal idêntico (ex: `type: "success"` vs `type: "error"`), permitindo que o bloco `switch/case` afunile o tipo de forma imediata.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[União Discriminada: Success | Error] --> B{Switch no campo discriminador 'status'?}
    B -- status success --> C[Compilador garante dados de Success e oculta Error]
    B -- status error --> D[Compilador garante dados de Error e oculta Success]
```

### Tabelas comparativas
| Padrão de Modelagem | Chave Discriminadora | Benefício Principal |
|---|---|---|
| Discriminated Unions | Campo literal idêntico (ex: `type`) | Autocompletar estrito em switch/case |
| Type Guards | Função de asserção (`is`) | Narrowing dinâmico para tipos complexos |
| Type assertions | Casting cego (`as`) | Risco de quebras lógicas em runtime (evitar) |

### Checklists de validação
- [ ] A união discriminadora possui uma propriedade comum contendo valores literais discretos?
- [ ] Escrevemos blocos de tratamento exaustivo em uniões para precaver casos órfãos?
