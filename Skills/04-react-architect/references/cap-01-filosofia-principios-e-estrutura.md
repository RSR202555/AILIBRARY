# 📚 Capítulo 1, 2 & 3: Filosofia, Princípios e Estrutura do Projeto React

---

## 1 — Filosofia de Arquitetura React

### Objetivo
Definir as diretrizes conceituais de desacoplamento, responsabilidades isoladas e componentizações funcionais previsíveis.

### Explicação técnica
Nossa filosofia React rejeita a criação de componentes monolíticos gigantes (God Components) que concentrem visualizações, manipulações lógicas de estados e requisições físicas de APIs. Separamos o código em três camadas lógicas claras de responsabilidades (Clean Architecture no frontend):
1. **Camada de Apresentação (UI)**: Componentes burros que apenas recebem dados estruturados via props e invocam callbacks de interações do usuário.
2. **Camada de Controle (Hooks)**: Custom Hooks que orquestram a reatividade de estados locais, caches, roteamentos e side-effects.
3. **Camada de Transporte e Serviços (Services)**: Funções puras TypeScript que integram com SDKs (como Supabase) e APIs (Axios/Fetch), sem dependências de contextos ou renderizações do React.

### Regras de implementação
- Toda lógica complexa (efeitos, timers, concorrências de dados) deve residir em Custom Hooks dedicados.
- É proibido instanciar clientes de transporte de dados diretamente na árvore visual.

### Boas práticas
- Escreva tipos TypeScript estritos interfaces para documentar todas as Props de componentes do sistema.
- Favoreça a composição de componentes em relação ao aninhamento profundo de props (prop-drilling).

### Anti padrões
- Escrever funções de buscas no banco (ex: Supabase calls) inline dentro da função do componente React.

### Exemplos práticos
```tsx
// Lógica de dados puramente isolada em Custom Hook
import { useQuery } from "@tanstack/react-query";
import { fetchUsers } from "@/services/users";

export function useUsersList() {
  return useQuery({
    queryKey: ["users"],
    queryFn: fetchUsers,
  });
}
```

### Contraexemplos
```tsx
// INCORRETO: Busca inline no useEffect acoplada visualmente
export function BadComponent() {
  const [data, setData] = useState([]);
  useEffect(() => {
    fetch("/api/v1/users").then(res => res.json()).then(setData);
  }, []);
  return <div>{data.map(u => <span key={u.id}>{u.name}</span>)}</div>;
}
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Componente React UI] --> B[Custom Hook useMyFeature]
    B --> C[Service Layer API Calls]
    C --> D[Banco de Dados / Supabase]
```

### Tabelas comparativas
| Camada | Função Principal | Tipo de Arquivo |
|---|---|---|
| Presentation | Renderizar tags HTML e classes Tailwind | `.tsx` (burro) |
| Controller | Reatividade, estados locais e efeitos | `.ts` (Custom Hook) |
| Transport | Requisições físicas e serializações | `.ts` (Service puramente JS) |

### Checklists de validação
- [ ] O arquivo do componente de UI possui menos de 150 linhas de código?
- [ ] Lógicas de chamadas de APIs externas residem em Custom Hooks dedicados?

### Critérios de qualidade
- Código limpo sem dependências cíclicas ou vazamentos de referências em hooks.

---

## 2 — Princípios de Engenharia Frontend

### Objetivo
Definir as convenções de design patterns e padrões SOLID aplicados à engenharia web cliente.

### Explicação técnica
Adotamos os princípios de Responsabilidade Única (SRP) e Segregação de Interfaces no frontend. Cada componente ou utilitário deve realizar uma única tarefa lógica previsível.

---

## 3 — Estrutura de Projeto Escalável

### Objetivo
Padronizar a organização física de pastas e arquivos nos repositórios da software house.

### Explicação técnica
Estruturamos as pastas seguindo a modularização por features e divisões por responsabilidades:
```
/src
├── /components      # Componentes atômicos e moleculares globais (Buttons, Inputs)
├── /features        # Módulos isolados de negócios (Checkout, UserSettings)
│   ├── /components  # Componentes exclusivos da feature
│   ├── /hooks       # Custom Hooks da feature
│   └── /services    # Lógicas de conexões exclusivas
├── /hooks           # Custom Hooks utilitários globais
├── /services        # Serviços compartilhados de APIs
├── /lib             # Configurações de SDKs locais (supabaseClient, axios)
├── /utils           # Funções utilitárias puras (formatters)
└── /styles          # CSS global
```
