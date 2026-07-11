# 📚 Capítulo 1, 2 & 3: Filosofia, Importância e Estrutura de Tipagem Global com TypeScript

---

## 1 — Filosofia do TypeScript na arquitetura da software house

### Objetivo
Definir as regras intelectuais e de design de tipagens que garantam previsibilidade e robustez em todo código TypeScript da software house.

### Explicação técnica
Nossa filosofia adota o TypeScript não como um mero linter ou ferramenta de documentação, mas como uma linguagem de especificação matemática e integridade de tipos em tempo de compilação.
- **Tipagem Estrita Obrigatória**: Rejeitamos o tipo `any` de forma categórica em todo repositório da software house. A tipagem estrita atua como uma barreira que impede que payloads e dados nulos ou vazios cheguem às regras de negócios ou views.
- **Inferência Inteligente**: O compilador do TypeScript é maduro. Se uma função possui retorno óbvio (ex: retorna um booleano literal), evite declarar o tipo de retorno de forma redundante, permitindo a inferência inteligente nativa da linguagem.

### Regras de implementação
- Mantenha o arquivo `tsconfig.json` configurado com `strict: true` ativado.
- É proibido usar asserções duras de tipos (`as any` ou `as MyType` para silenciar erros de compilações) sem justificativa.

### Boas práticas
- Escreva tipos TypeScript utilizando a palavra-chave `type` para uniões e tipos complexos, e `interface` para estruturas de dados extensíveis de objetos de classes.
- Declare contratos de payloads de rotas APIs tipados TypeScript compartilhados entre frontend e backend.

### Anti padrões
- Silenciar avisos e mensagens de erros de lints ou compilador usando o comentário `// @ts-ignore`.

### Exemplos práticos
```typescript
// Tipagem estrita correta e previsível de resposta
export interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

export type OperationResult = "success" | "failure";
```

### Contraexemplos
```typescript
// INCORRETO: Tipo any que anula os benefícios de segurança do compilador
export function processPayload(data: any): any {
  return data.someValue;
}
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[tsconfig strict true] --> B[TypeScript Compiler]
    B --> C{Detectou tipo 'any'?}
    C -- Sim --> D[Erro no build de Integração Contínua CI/CD]
    C -- Não --> E[Build Aprovado Seguro]
```

### Tabelas comparativas
| Característica | Padrão Recomendado | Anti-padrão a Evitar |
|---|---|---|
| Tipagem Geral | Tipos estritos mapeados e inferidos | Uso indiscriminado de `any` |
| Conversão de Tipo | Type Guards seguros e narrows | Asserção de tipo cega (`as MyType`) |
| Configuração Compiler | `"strict": true` | `"noImplicitAny": false` |

### Checklists de validação
- [ ] O arquivo `tsconfig.json` possui a propriedade `"strict": true` ativada?
- [ ] O projeto compila com sucesso no terminal sem avisos de tipagens soltas?

### Critérios de qualidade
- Cobertura de tipagens TypeScript estritas a 100% (zero usage errors type `any` ou `as any` silenciados).

---

## 2 — Importância da tipagem em sistemas escaláveis

### Objetivo
Definir a relevância das tipagens estritas como mitigação de bugs e documentações dinâmicas vivas do sistema.

### Explicação técnica
Em sistemas gigantescos contendo centenas de arquivos TypeScript, alterações manuais lógicas em campos centrais de dados (como alterar `user_id` de número para string) geram quebras físicas em cascata. O compilador TypeScript localiza imediatamente todos os pontos afetados no repositório inteiro em tempo de desenvolvimento.

---

## 3 — Estrutura de tipos global

### Objetivo
Padronizar a organização física de arquivos de tipos (`.d.ts` e `.ts`) no repositório.

### Explicação técnica
Organizamos os arquivos de tipagens de forma separada por escopo de utilização:
- **Tipos de Features**: Salvos em arquivos locais locais sob a Feature correspondente (ex: `/features/checkout/types.ts`).
- **Tipos Globais e Contratos de APIs**: Salvos no diretório centralizado raiz `/types` da aplicação.
- **Esquemas de Validações**: Arquivos Zod salvos sob `/schemas`.
- **Modelos e Entidades do Banco**: Mapeamentos de banco e tabelas salvos sob `/models` ou `/entities`.
