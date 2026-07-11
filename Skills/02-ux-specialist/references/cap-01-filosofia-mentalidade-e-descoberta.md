# 📚 Capítulo 1, 2 & 3: Filosofia, Mentalidade e Processo de Descoberta de UX

---

## 1 — Filosofia de UX

### Objetivo
Definir os valores intelectuais e de usabilidade que regem a experiência de uso de qualquer sistema construído na software house.

### Conceitos
A filosofia de UX da empresa baseia-se na eficiência pragmática (Design Centrado no Usuário). Entendemos que o usuário utiliza o software para resolver um problema real, e não para contemplar decorações visuais. Por isso, a facilidade de aprendizado (learnability), a taxa de sucesso de tarefas (Task Success Rate) e o tempo de conclusão da ação (Time on Task) são as nossas métricas centrais.

### Processo de decisão
Decida sobre caminhos ou fluxos priorizando a redução do número de cliques necessários para a conclusão de tarefas recorrentes, eliminando barreiras conceituais que exijam treinamentos longos dos usuários.

### Boas práticas
- Reduza a carga cognitiva do usuário exibindo apenas as informações estritamente necessárias para a etapa atual do processo.
- Respeite as convenções de navegação do sistema operacional e de navegadores.

### Más práticas
- Exigir múltiplos cliques em modais secundários para confirmar ações utilitárias recorrentes e simples (ex: salvar).

### Exemplos
```tsx
// Confirmação com auto-save silencioso (UX fluído)
const handleInputBlur = async (value: string) => {
  await updateFieldOnServer(value);
  showQuietToast("Salvo automaticamente.");
};
```

### Contraexemplos
```tsx
// INCORRETO: Travar o usuário com modal de confirmação síncrono a cada digitação
const handleInputChange = (value: string) => {
  openConfirmModal("Deseja mesmo salvar esse caractere?", () => updateField(value));
};
```

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Princípio de UX] --> B[Eficiência Pragmática]
    A --> C[Baixa Carga Cognitiva]
    A --> D[Feedback Silencioso / Rápido]
```

### Tabelas
| Princípio | Descrição | Métrica de Validação |
|---|---|---|
| Learnability | Facilidade de aprendizado inicial | Cliques de auxílio e tutoriais |
| Efficiency | Velocidade após aprendizado | Time on Task (tempo de tarefa) |
| Memorability | Retorno ao sistema após tempo | Taxa de erros em tarefas |

### Checklists
- [ ] O fluxo principal exige menos de 3 cliques para ser concluído?
- [ ] A tela oculta informações de menor importância até que sejam acionadas?

### Critérios de qualidade
- Nota superior a 80 na escala de avaliação de usabilidade System Usability Scale (SUS).

### Casos reais
A simplificação do fluxo de conciliação financeira de um ERP, alterando a confirmação individual de lançamentos para uma aprovação em lote de 1 clique, com redução do tempo diário de fechamento contábil de 45 para 5 minutos.

---

## 2 — Mentalidade do UX Designer

### Objetivo
Mudar a mentalidade da IA para analisar o sistema sob a ótica das dificuldades cognitivas, motoras e de contextos dos usuários finais.

### Conceitos
O UX Designer sênior entende que o usuário final opera o sistema sob cenários de estresse, conexões lentas de redes, barulho externo e cansaço mental. A usabilidade e a clareza lógica devem preceder a beleza estética. Modelamos o produto avaliando as limitações reais de acessibilidade, atenção e motricidade.

### Processo de decisão
Favoreça interfaces tolerantes a erros lógicos de preenchimento (ex: formatação flexível de dados) em relação a validações que rejeitem ou travem o formulário de forma abrupta.

### Boas práticas
- Permita que o usuário cometa erros sem perder o progresso das informações já digitadas.
- Mantenha a consistência lógica de caminhos e ícones em todas as telas.

### Más práticas
- Culpar o usuário pela falha com termos ríspidos (ex: "Entrada Inválida").

### Exemplos
```typescript
// Tratar CPF flexivelmente limpando caracteres indesejados
export function cleanDocumentNumber(raw: string): string {
  return raw.replace(/\D/g, ""); // Remove pontos, traços e espaços automaticamente
}
```

---

## 3 — Processo de Descoberta

### Objetivo
Estruturar a fase de investigação de dores, necessidades e problemas de usabilidade do público do produto.

### Conceitos
A descoberta de UX é a investigação científica das dores de negócios dos usuários. Coletamos evidências qualitativas e quantitativas antes de desenhar qualquer tela.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Problema Identificado] --> B[Auditar Logs de Cliques / Drop-offs]
    B --> C[Entrevistar Usuários Finais]
    C --> D[Mapear Dores em Painel de Insights]
    D --> E[Propor Hipóteses de Melhorias]
```

### Checklists
- [ ] Conduzi testes de usabilidade com protótipos lógicos antes de codificar?
- [ ] Mapeei os fluxos de desvios e erros de processos?

### Casos reais
A descoberta de que os personal trainers abandonavam o preenchimento de anamneses na academia porque o formulário era muito longo para o celular, dividindo o preenchimento em 3 etapas.
