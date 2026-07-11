# 📚 Diretório de References (Referências Técnicas e Artigos)

---

## 1. Objetivo
O objetivo deste diretório é armazenar artigos de referência externa, resumos de livros, documentações técnicas salvas locais e papers de arquitetura que sirvam de embasamento técnico para as decisões de design de software da empresa.

## 2. Responsabilidades
- Evitar a perda de conhecimento técnico valioso disperso na internet.
- Servir de fundamentação teórica para escolhas de desenvolvimento (ex: modelagem de concorrência, boas práticas de APIs).
- Fornecer material de estudo de alta qualidade para onboarding de desenvolvedores.

## 3. Conteúdo esperado
- Arquivos markdown contendo resumos e links, arquivos PDF salvos locais (quando licenciados) e referências bibliográficas.

## 4. Padrão dos arquivos
Toda referência em Markdown deve listar claramente as Fontes Originais (com links ativos), Autores, Data de Acesso, e um resumo conciso com exemplos práticos aplicados ao nosso ecossistema de software.

## 5. Como organizar
- Manter as referências como arquivos estruturados markdown organizados por categorias.

## 6. Como nomear
- Nomenclatura em letras minúsculas separadas por hífens (`kebab-case`).
- *Exemplo*: `References/rest-api-best-practices.md`, `References/postgres-indexing-guide.md`.

## 7. Boas práticas
- Sempre cite a autoria original do material referenciado.
- Escreva resumos focados na aplicabilidade do conhecimento dentro da nossa stack tecnológica (React/TS/Supabase/Node).
- Remova referências a tecnologias obsoletas para evitar poluição visual de conhecimento.

## 8. Exemplos
Estrutura básica de arquivo de referência:
```markdown
# REFERÊNCIA: Estratégias de Indexação PostgreSQL

## Fonte Original
[PostgreSQL Indexing Docs](https://www.postgresql.org/docs/current/indexes.html)

## Resumo e Aplicabilidade
O uso de índices B-Tree é recomendado para operadores de igualdade e comparação de intervalos. Em nosso ecossistema Supabase, devemos mapear índices em todas as chaves estrangeiras.
```

## 9. Checklist
- [ ] O arquivo de referência possui extensão `.md` ou é um PDF estruturado?
- [ ] Adicionei os links originais e os devidos créditos de autoria?
- [ ] O conteúdo foi resumido focando na aplicabilidade dentro de nossos projetos?
- [ ] O arquivo está localizado sob a pasta `References/`?
- [ ] Validei a integridade de todos os links externos inseridos?
