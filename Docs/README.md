# 📄 Diretório de Docs (Manuais Internos e Governança)

---

## 1. Objetivo
O objetivo deste diretório é centralizar os manuais internos de governança técnica da software house, guias de onboarding, normas de conduta de engenharia, arquiteturas macro de referência de sistemas da empresa.

## 2. Responsabilidades
- Servir como fonte central de regras administrativas e técnicas de engenharia de software da empresa.
- Guiar novos desenvolvedores nos processos operacionais da casa.
- Documentar decisões de arquitetura corporativas de longo prazo.

## 3. Conteúdo esperado
- Manuais técnicos abrangentes, guias passo a passo de onboarding, glossários de termos de negócios e diagramas macro de arquitetura de rede.

## 4. Padrão dos arquivos
Os manuais devem ser extensos, objetivos, escritos em Markdown e utilizar títulos e tabelas estruturadas para facilitar a leitura. Devem possuir diagramas Mermaid para ilustrar arquiteturas macro de sistemas.

## 5. Como organizar
- Manter os documentos centrais organizados por tópicos em subpastas caso a quantidade de manuais cresça.

## 6. Como nomear
- Letras minúsculas separadas por hífens (`kebab-case`).
- *Exemplo*: `Docs/onboarding-guide.md`, `Docs/glossary-business-terms.md`, `Docs/architecture-overview.md`.

## 7. Boas práticas
- Atualize os guias de onboarding sempre que as etapas de setup local mudarem.
- Evite redundâncias de explicações mantendo links internos entre os manuais.
- O tom de escrita técnica deve ser corporativo, direto ao ponto e formal.

## 8. Exemplos
Exemplo de página de documentação arquitetural:
```markdown
# DOC: Visão Geral de Arquitetura de Microsserviços

## Arquitetura Macro
[Diagrama Mermaid mostrando conexões da nuvem...]

## Integrações e CORS
[Explicações sobre controle de segurança de conexões...]
```

## 9. Checklist
- [ ] O manual técnico possui extensão `.md`?
- [ ] A linguagem adotada segue o padrão formal e corporativo?
- [ ] Adicionei diagramas Mermaid para ilustrar sistemas e fluxos complexos?
- [ ] O arquivo está localizado sob a pasta `Docs/`?
- [ ] O manual está devidamente indexado no README principal do diretório?
