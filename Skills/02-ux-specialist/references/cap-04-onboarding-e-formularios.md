# 📚 Capítulo 10 & 11: Onboarding e UX de Formulários

---

## 10 — Onboarding

### Objetivo
Acelerar o momento da percepção de valor do produto ("Aha! Moment") por novos usuários, reduzindo abandono nas primeiras telas.

### Conceitos
Onboarding não é apenas exibir tutoriais explicativos que o usuário clica em "pular". É a introdução progressiva interativa ao produto. O usuário deve criar valor na prática em menos de 2 minutos (ex: criar o primeiro treino ou enviar a primeira proposta financeira) antes de ser exigida a configuração de parametrizações secundárias pesadas.

### Processo de decisão
Decida sobre o fluxo de boas-vindas removendo qualquer campo de preenchimento que não seja necessário para a renderização da primeira tela pós-login.

### Boas práticas
- Permita logins rápidos sociais de 1 clique (OAuth) sem formulários longos.
- Ofereça dados de demonstração (mock data) na primeira tela caso a conta do usuário esteja em branco para evitar assustar com telas vazias.

### Más práticas
- Exigir cadastros de cartões de créditos ou configurações de DNS e domínios antes que o usuário consiga ver a interface do painel.

### Diagramas Mermaid
```mermaid
flowchart TD
    A[Usuário faz Cadastro Rápido] --> B[Apresentar Dashboard com Mock Data]
    B --> C[Gatilho Guia: Criar Primeiro Registro]
    C --> D[Confirmação e Celebração do Sucesso]
    D --> E[Configurações Secundárias Opcionais]
```

---

## 11 — UX de Formulários

### Objetivo
Otimizar o preenchimento de inputs de dados lógicos, reduzindo erros de validações e o tempo total de conclusão.

### Conceitos
Formulários são barreiras de fricção lógicas. Adotamos validações em tempo real inline e focos de teclado automáticos no primeiro campo. Erros devem explicar como corrigir a entrada e evitar jargões lógicos de desenvolvimento.

### Exemplos
```tsx
// Formulário com auto-foco e auto-completar semântico do HTML
export function BillingForm() {
  return (
    <form className="space-y-4">
      <div>
        <label htmlFor="card" className="text-xs font-semibold">Número do cartão</label>
        <input 
          id="card" 
          autoComplete="cc-number" 
          className="border p-2 rounded w-full mt-1" 
        />
      </div>
    </form>
  );
}
```

### Contraexemplos
```tsx
// INCORRETO: Desativar colar (paste) ou desativar o auto-completar padrão
<input type="text" onPaste={(e) => e.preventDefault()} />
```

### Tabelas
| Tipo de Input | Formatação Requerida | Comportamento Requerido |
|---|---|---|
| Cartão de Crédito | Espaçamento automático a cada 4 dígitos | Auto-completar `cc-number` |
| CPF / CNPJ | Limpeza de caracteres não numéricos | Máscara suave apenas visual |
| Telefone | Auto-formatação com DDD e hífen | keyboard `tel` no mobile |

### Checklists
- [ ] O primeiro campo de input recebe o foco de digitação (autofocus) automaticamente ao carregar?
- [ ] O teclado correto (e-mail, numérico, telefone) é aberto em celulares?

### Casos reais
A simplificação do cadastro de endereços em um SaaS de e-commerce, integrando busca de CEP automática que preenche os campos de rua, bairro, cidade e estado em 0.5 segundo.
