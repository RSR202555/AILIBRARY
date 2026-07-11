# Padrão de Definição de Boilerplates (05-BOILERPLATE-STANDARD)

---

## Objetivo
O objetivo deste documento é normatizar a criação, estruturação física de pastas, definição de dependências e governança de compilação dos **Boilerplates** (esqueletos base de projetos) de nossa software house. Este padrão garante que qualquer novo esqueleto inicial de aplicação (ex: Next.js + Supabase, Express + Prisma) seja criado de forma limpa, segura e 100% pronta para escala.

---

## Escopo
Este padrão aplica-se a todos os subdiretórios de projetos base criados ou atualizados sob a pasta global `AI-Library/Boilerplates/`.

---

## Estrutura
Todo boilerplate da biblioteca deve conter a seguinte estrutura mínima de arquivos e configurações obrigatória:

1. **Configuração de Dependências (`package.json`)**: Listando apenas os pacotes cruciais em versões LTS.
2. **Controle de Compilação (`tsconfig.json` / Build Config)**: TypeScript configurado em modo estrito.
3. **Padrão de Qualidade de Código (`.eslintrc`, `.prettierrc`)**: Regras globais de formatação.
4. **Variáveis de Ambiente (`.env.example`)**: Declaração limpa de variáveis de runtime sem valores confidenciais.
5. ** README de Inicialização (`README.md`)**: Contendo guia de instalação e setup.
6. **Controle de Ignorados (`.gitignore`)**: Exclusão estrita de caches e pastas voláteis.

---

## Convenções

### 1. Aliases de Diretórios Padrões
- Todo boilerplate deve utilizar aliases de caminho para evitar imports relativos longos (ex: `import { cn } from "@/lib/utils"` em vez de `import { cn } from "../../../lib/utils"`).
- O caractere de alias padrão obrigatório é `@/*` mapeando a pasta `/src` ou `/app` do projeto.

### 2. Versionamento de Dependências
- Evite o uso de caracteres flexíveis como `^` ou `~` nas dependências críticas do `package.json` para evitar que atualizações automáticas de terceiros quebrem o boilerplate em builds futuros. Fixe as versões exatas.

---

## Regras

- **Proibido Código Volátil no Git**: É expressamente proibido comitar diretórios como `node_modules`, `.next`, `dist`, `.env` ou caches de IDEs. Configure o `.gitignore` local de cada boilerplate de forma rigorosa.
- **Validação de Build Obrigatória**: O boilerplate deve compilar sem erros de linter ou compilador (`npm run build` deve retornar sucesso) antes de ser aceito na biblioteca.
- **Isolamento Total de Segredos**: Nunca inclua chaves privadas reais de bancos de dados ou segredos de APIs de teste nos arquivos do boilerplate.

```mermaid
graph TD
    A[Checkout Boilerplate] --> B[Instalar Dependências npm ci]
    B --> C[Copiar .env.example para .env]
    C --> D[Rodar Compilação npm run build]
    D --> E{Compilou sem Erros?}
    E -- Sim --> F[Boilerplate Validado]
    E -- Não --> G[Corrigir Configurações]
```

---

## Exemplos

### Modelo de Estrutura de Diretórios Recomendada

A tabela abaixo define os diretórios de topo para projetos backend e frontend:

| Diretório | Finalidade | Regra de Organização |
|---|---|---|
| `/src` | Código-fonte principal da aplicação | Obrigatório em projetos estruturados |
| `/src/components` | Componentes de UI reutilizáveis locais | Separar atômicos de moleculares |
| `/src/lib` | Hooks, utilitários e instâncias de clientes | Singleton design patterns |
| `/src/services` | Lógica de integração de dados e APIs | Isolado das views de renderização |

---

## Checklist

- [ ] Removi todos os diretórios voláteis (`node_modules`, `.next`, `dist`) do boilerplate?
- [ ] O arquivo `README.md` explica de forma clara os comandos de instalação e inicialização?
- [ ] Criei o arquivo `.env.example` contendo todas as variáveis que a aplicação utiliza?
- [ ] A compilação do TypeScript está configurada no modo estrito (`strict: true`) no `tsconfig.json`?
- [ ] O boilerplate possui arquivos de configuração para ESLint e Prettier unificados?

---

## Template

Abaixo está o modelo para o arquivo `README.md` que deve acompanhar cada pasta de boilerplate:

```markdown
# BOILERPLATE: [Nome da Tecnologia/Framework]

---

## Visão Geral
[Descreva qual a finalidade deste boilerplate e as principais tecnologias incluídas]

## Tecnologias Utilizadas
- **Framework**: Next.js (App Router)
- **Database**: Supabase JS Client
- **Estilização**: Tailwind CSS

## Estrutura de Pastas
```
├── src/
│   ├── app/          # Rotas e Páginas
│   ├── components/   # Componentes Locais
│   └── lib/          # Utilitários e Clientes
├── .env.example      # Exemplo de Variáveis
├── tsconfig.json     # Configuração TS
└── package.json      # Dependências
```

## Como Iniciar Localmente

1. Clone o repositório e navegue até a pasta:
   ```bash
   cd boilerplates/nextjs-starter
   ```

2. Instale as dependências:
   ```bash
   npm ci
   ```

3. Configure o arquivo de variáveis de ambiente:
   ```bash
   cp .env.example .env
   ```

4. Execute em ambiente de desenvolvimento:
   ```bash
   npm run dev
   ```

5. Execute o build para produção:
   ```bash
   npm run build
   ```
```

---

## Referências
- **TypeScript tsconfig Reference Guides**: Padrões de configurações de compilação TS para projetos modernos.
- **npm CLI documentation**: Manual de uso seguro do comando `npm ci` para instalações reproduzíveis.
- **ESLint Shareable Configurations**: Diretrizes de organização de regras estáticas de qualidade de código.
