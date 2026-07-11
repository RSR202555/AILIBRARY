# 📦 Diretório de Boilerplates (Estruturas e Esqueletos Base)

---

## 1. Objetivo
O objetivo deste diretório é manter esqueletos e bases de código limpos e pré-configurados para a inicialização ágil de diferentes tipos de projetos no ecossistema da nossa software house (ex: rotas Express, layouts Next.js base).

## 2. Responsabilidades
- Economizar tempo de setup inicial eliminando a necessidade de refazer configurações de linter, typescript e dependências.
- Garantir que todos os novos projetos iniciem com a estrutura de pastas e design patterns padrões aprovados pela empresa.
- Assegurar a integridade e uniformidade das dependências iniciais.

## 3. Conteúdo esperado
- Projetos base configurados contendo arquivos de build (`package.json`, `tsconfig.json`, `tailwind.config.ts`), configurações de lint/formatter e arquitetura limpa de diretórios.

## 4. Padrão dos arquivos
Cada boilerplate deve possuir obrigatoriamente um arquivo `README.md` na sua pasta raiz detalhando o setup de inicialização passo a passo e o mapa das tecnologias configuradas. O código contido deve ser funcional e livre de segredos de ambiente.

## 5. Como organizar
- Cada boilerplate deve residir em sua própria pasta dedicada dentro do diretório `Boilerplates/`.
- Todos os arquivos de cache de build e arquivos de dependência voláteis (`node_modules/`, `.next/`, `dist/`) devem ser omitidos usando regras do `.gitignore` local do boilerplate.

## 6. Como nomear
- Pastas em letras minúsculas separadas por hífens (`kebab-case`).
- *Exemplo*: `Boilerplates/nextjs-supabase-starter/`, `Boilerplates/express-prisma-api/`.

## 7. Boas práticas
- Mantenha as versões das dependências nos arquivos `package.json` atualizadas estritamente nas versões LTS recomendadas pelo time de arquitetura.
- Documente detalhadamente as variáveis de ambiente necessárias para rodar o projeto localmente em um arquivo `.env.example`.
- Não inclua lógica de negócios complexa; mantenha o código focado estritamente em infraestrutura limpa de início de projeto.

## 8. Exemplos
Árvore típica de um diretório de boilerplate:
```
Boilerplates/nextjs-starter/
├── .gitignore
├── .env.example
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── src/
│   ├── app/
│   └── components/
└── README.md (Manual do Boilerplate)
```

## 9. Checklist
- [ ] O boilerplate possui um arquivo `README.md` documentando o setup e comandos de execução?
- [ ] O arquivo `.env.example` lista todas as variáveis de ambiente necessárias?
- [ ] Removi todos os arquivos e diretórios voláteis (`node_modules`, `dist`, caches)?
- [ ] O código base compila sem erros adicionais de lint ou de tipos do TypeScript?
- [ ] O boilerplate utiliza apenas aliases de diretórios padrões da empresa (`@/...`)?
