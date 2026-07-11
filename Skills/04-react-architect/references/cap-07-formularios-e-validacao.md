# 📚 Capítulo 15 & 16: Forms Architecture e Validações com Zod

---

## 15 — Forms Architecture

### Objetivo
Padronizar a estruturação de formulários, controle de estados de inputs, submissões e flags de carregamento.

### Explicação técnica
Para formulários robustos e livres de lags de renderização de telas, adotamos o React Hook Form. Ele utiliza referências (uncontrolled inputs) para atualizar a tela apenas quando necessário, garantindo alta performance mesmo em formulários gigantescos de dezenas de campos.

### Regras de implementação
- Integre os inputs atômicos com o React Hook Form utilizando a propriedade `register` e referências.
- Bloqueie cliques duplicados no botão de submissão desabilitando o botão baseado no estado `isSubmitting`.

### Boas práticas
- Configure validações lógicas em tempo real ao perder o foco (mode: "onBlur").
- Use componentes de formulários encapsulados e tipados em TypeScript.

### Anti padrões
- Armazenar individualmente em múltiplos `useState` locais a string de texto de cada input de formulário.

### Exemplos práticos
```tsx
// Formulário completo integrado com React Hook Form e tipado
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import * as z from "zod";

const formSchema = z.object({
  email: z.string().email("Endereço de e-mail inválido"),
});

type FormData = z.infer<typeof formSchema>;

export function SimpleForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<FormData>({
    resolver: zodResolver(formSchema),
  });

  const onSubmit = async (data: FormData) => {
    await saveToServer(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label className="text-xs font-semibold">Email</label>
        <input 
          {...register("email")} 
          className="border p-2 rounded-lg w-full mt-1 focus:ring-2" 
        />
        {errors.email && <span className="text-xs text-rose-500">{errors.email.message}</span>}
      </div>
      <button type="submit" disabled={isSubmitting} className="px-4 py-2 bg-black text-white rounded">
        {isSubmitting ? "Enviando..." : "Enviar"}
      </button>
    </form>
  );
}
```

---

## 16 — Validation Strategy (Zod)

### Objetivo
Padronizar a declaração de esquemas de validação de dados de formulários e payloads de chamadas de APIs.

### Explicação técnica
O Zod atua como a única fonte de tipagem e validação em runtime. Declaramos os esquemas lógicos e inferimos os tipos TypeScript estritos correspondentes, garantindo blindagem contra payloads incorretos.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Usuário digita dados] --> B[Submeter Formulário]
    B --> C{Validação Zod Resolver OK?}
    C -- Não --> D[Exibir erros inline e travar envio]
    C -- Sim --> E[Inferir tipo TypeScript e enviar payload à API]
```

### Checklists de validação
- [ ] O esquema Zod prevê cenários de dados nulos ou vazios?
- [ ] O botão de submissão do formulário fica inativo durante carregamentos?
