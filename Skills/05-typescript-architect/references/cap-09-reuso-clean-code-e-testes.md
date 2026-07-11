# 📚 Capítulo 21, 22 & 23: Anti Patterns, Refatoração e Escalabilidade de Tipos com TypeScript

---

## 21 — Anti Patterns em TypeScript (Vícios de Tipagem)

### Objetivo
Identificar, mapear e banir vícios de tipagens e silenciamentos inadequados do compilador.

### Explicação técnica
Banimos categoricamente as seguintes práticas no repositório da software house:
- **Type Assertion Cego**: Usar casting agressivo (`as MyType`) para calar o compilador sem fazer validação real das propriedades.
- **Utilizar Non-Null Assertion**: Abusar do operador `!` para forçar variáveis nulas ou indefinidas a serem ignoradas (`user!.email`), provocando estouros em runtime.
- **Silenciamento com ts-ignore**: Usar `// @ts-ignore` em vez de resolver o problema estrutural de tipagem.

---

## 22 — Refatoração de tipos

### Objetivo
Padronizar a higienização de interfaces defasadas ou excessivamente complexas na base de código.

### Explicação técnica
Ao redefinir ou unificar contratos de tipos corporativos:
- Mantenha compatibilidade progressiva utilizando tipos de junções temporárias.
- Utilize o compilador para rastrear todas as instâncias afetadas imediatamente.

---

## 23 — Escalabilidade de tipos em grandes sistemas

### Objetivo
Padronizar a estruturação de monorepositórios e compartilhamentos de pacotes de tipos entre múltiplas equipes.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Monorepo / Shared Types Package] --> B[types/auth-contracts]
    A --> C[types/database-models]
    B --> D[Frontend React App imports]
    B --> E[Backend Node.js API imports]
```

### Tabelas comparativas
| Anti-padrão de Tipagem | Substituição Correta | Vantagem Principal |
|---|---|---|
| Non-null assertion (`!`) | Checagem lógica condicional (`if`) | Eliminação de erros runtime crash |
| Casting cego (`as MyType`) | Type Guard seguro ou Zod schema | Integridade de dados garantida |
| Redundâncias de tipos | Utility Types (`Pick`/`Omit`) | Código enxuto e de fácil manutenção |

### Checklists de validação
- [ ] O Pull Request eliminou qualquer ocorrência de non-null assertions (\`!\`)?
- [ ] Reaproveitamos tipos centralizados compartilhados sem redundâncias locais?
