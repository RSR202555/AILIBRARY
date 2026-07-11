# ✅ Diretório de Checklists (Listas de Verificação e Qualidade)

---

## 1. Objetivo
O objetivo deste diretório é centralizar as listas de checagem e verificação sistemáticas de qualidade (QA) executadas em diferentes fases do desenvolvimento (ex: pré-commit, pós-build, deploy de produção, acessibilidade).

## 2. Responsabilidades
- Estabelecer uma barreira contra bugs recorrentes de produção.
- Padronizar o processo de aprovação de pull requests com verificações objetivas.
- Garantir que todos os requisitos não-funcionais (segurança, performance, acessibilidade) sejam avaliados antes da entrega final.

## 3. Conteúdo esperado
- Arquivos markdown contendo checklists estruturados com caixas de marcação (`- [ ]`) fáceis de ler e preencher pelo desenvolvedor ou agente de IA.

## 4. Padrão dos arquivos
Os arquivos devem ser escritos em Markdown, contendo agrupamentos claros de itens por gravidade ou área (ex: "Validações de Segurança", "Validações de UX", "Verificações de Código").

## 5. Como organizar
- Manter as listas de verificação na raiz do diretório `Checklists/`.

## 6. Como nomear
- Nomenclatura em letras minúsculas separadas por hífens (`kebab-case`).
- *Exemplo*: `Checklists/pr-review.md`, `Checklists/deploy-production.md`, `Checklists/accessibility-wcag.md`.

## 7. Boas práticas
- Mantenha cada item do checklist curto e autoexplicativo.
- Atualize os checklists após incidentes pós-mortem de produção para evitar que o mesmo erro ocorra no futuro.
- Integre os checklists críticos nas descrições de Pull Requests de forma padrão.

## 8. Exemplos
Exemplo de checklist estruturado:
```markdown
# CHECKLIST: Revisão de Segurança Pré-Commit

## Autenticação e Permissão
- [ ] RLS (Row Level Security) está habilitado no Supabase para todas as novas tabelas?
- [ ] Não há chaves privadas de API expostas em texto limpo no commit?
- [ ] As rotas de escrita do backend validam as permissões e papéis do usuário?
```

## 9. Checklist
- [ ] O arquivo do checklist possui extensão `.md`?
- [ ] As marcações utilizam a sintaxe markdown padrão `- [ ]`?
- [ ] Os itens de verificação estão categorizados logicamente?
- [ ] O tom do checklist é imperativo e direto ao ponto?
- [ ] Adicionei instruções sobre a frequência e o momento de aplicação do checklist?
