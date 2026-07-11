# 📚 Capítulo 12 & 13: Utility Types e Generics Avançados em TypeScript

---

## 12 — Utility Types avançados

### Objetivo
Padronizar o uso de mapeadores de tipos nativos que reduzam duplicações lógicas no código.

### Explicação técnica
Para evitar redigir novamente interfaces parecidas que diferem em apenas algumas propriedades, usamos Utility Types nativos:
- `Omit<T, K>`: Remove propriedades de um tipo.
- `Pick<T, K>`: Seleciona propriedades específicas de um tipo.
- `Partial<T>`: Transforma propriedades em opcionais.
- `Required<T>`: Transforma propriedades em obrigatórias.
- `Record<K, T>`: Cria mapeamentos chave-valor com chaves fechadas.

### Regras de implementação
- Use `Pick` para interfaces de criação que precisem apenas de um subconjunto de chaves da entidade.
- Use `Record` para declarar dicionários baseados em enums ou literais.

### Boas práticas
- Evite aninhar múltiplos utility types complexos que degradem a legibilidade e dificultem a depuração do compilador.

### Anti padrões
- Duplicar interfaces de tabelas para cenários de cadastros e edições.

### Exemplos práticos
```typescript
// Reutilizando interface base de banco para criação com Omit
export interface User {
  id: string;
  name: string;
  email: string;
  createdAt: string;
}

// Criação não precisa de ID e createdAt (gerados pelo banco)
export type CreateUserPayload = Omit<User, "id" | "createdAt">;
```

---

## 13 — Generics avançados

### Objetivo
Padronizar a criação de componentes e funções tipados genéricos altamente parametrizáveis e dinâmicos.

### Explicação técnica
Generics `<T>` tornam funções e tipos reutilizáveis sem perder a segurança estrita do compilador. Eles atuam como parâmetros de tipos em tempo de compilação.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Chamada de Função Genérica] --> B[Passar Argumento Físico]
    B --> C[TypeScript infere o tipo genérico T automaticamente]
    C --> D[Garantir tipo de retorno idêntico ou mapeado de T]
```

### Tabelas comparativas
| Utility Type | Comportamento Requerido | Exemplo de Uso |
|---|---|---|
| Omit | Exclui chaves específicas de um tipo | Payloads de criação de banco |
| Pick | Inclui chaves específicas de um tipo | Listagem rápida simplificada |
| Partial | Transforma chaves em opcionais | Payloads de atualizações patch |

### Checklists de validação
- [ ] A função genérica estende restrições de tipos (`extends`) adequadas?
- [ ] Reaproveitamos interfaces centrais usando Omit ou Pick em vez de duplicá-las?
