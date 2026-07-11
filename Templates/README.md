# 📄 Diretório de Templates (Modelos de Documentos e Arquivos)

---

## 1. Objetivo
O objetivo deste diretório é centralizar os modelos (templates) de documentos técnicos, estruturais e de processo utilizados no ciclo de vida de desenvolvimento, garantindo uniformidade e profissionalismo na comunicação técnica da empresa.

## 2. Responsabilidades
- Fornecer esqueletos estruturados prontos para preenchimento.
- Padronizar planos de implementação, relatórios de alterações, logs de erros e revisões de pull requests.
- Facilitar a escrita técnica determinando quais seções são obrigatórias em cada tipo de documento.

## 3. Conteúdo esperado
- Modelos estruturados de arquivos em Markdown, JSON, YAML ou TypeScript contendo comentários e instruções de preenchimento.

## 4. Padrão dos arquivos
Os templates de documentação em Markdown devem utilizar comentários HTML (`<!-- preencha aqui -->`) para indicar ao desenvolvedor ou ao agente de IA as áreas que demandam preenchimento dinâmico.

## 5. Como organizar
- Armazenar os templates na raiz do diretório `Templates/`.
- Caso a biblioteca cresça, agrupar por categorias usando subdiretórios (ex: `Templates/git/`, `Templates/architecture/`).

## 6. Como nomear
- Letras minúsculas separadas por sublinhados (`snake_case`) ou hífens (`kebab-case`).
- *Exemplo*: `Templates/implementation_plan.md`, `Templates/pull_request_template.md`.

## 7. Boas práticas
- Mantenha instruções claras e concisas dentro dos comentários do template.
- Garanta que a formatação em Markdown utilize tabelas e listas para melhor visualização.
- Use os padrões recomendados pelas comunidades de open-source de ponta para formatos de PR e Bug reports.

## 8. Exemplos
Estrutura básica de um template de PR:
```markdown
# PULL REQUEST: [Título Curto]

## Descrição
<!-- Descreva o que esta alteração realiza e os objetivos de negócio atendidos -->

## Tipo de Alteração
- [ ] Bug fix (correção de comportamento inesperado)
- [ ] New feature (nova funcionalidade sem quebras)

## Checklist de Revisão
- [ ] Rodei os testes locais e todos passaram?
```

## 9. Checklist
- [ ] O arquivo do template possui extensão adequada (`.md`, `.json`, `.yaml`)?
- [ ] Foram adicionados comentários HTML explicativos indicando onde preencher as informações?
- [ ] O arquivo está localizado no diretório `Templates/`?
- [ ] O template adota formatação semântica consistente e visualmente limpa?
- [ ] Revisei as seções do template para garantir que são de fácil preenchimento?
