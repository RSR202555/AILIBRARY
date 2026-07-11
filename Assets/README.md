# 🖼️ Diretório de Assets (Mídias, Imagens e Recursos Visuais)

---

## 1. Objetivo
O objetivo deste diretório é centralizar e armazenar os recursos visuais físicos, mídias estáticas, logotipos de marca, imagens de demonstração e diagramas exportados utilizados na documentação geral da biblioteca.

## 2. Responsabilidades
- Evitar o uso de links para mídias externas voláteis que possam quebrar no futuro.
- Fornecer um local seguro para armazenamento persistente de assets gráficos.
- Garantir que todos os diagramas estáticos necessários estejam contidos localmente no repositório.

## 3. Conteúdo esperado
- Imagens em formatos modernos compactados (SVG, PNG, WebP), diagramas visuais e recursos de mídia associados aos READMEs.

## 4. Padrão dos arquivos
As imagens destinadas a visualizadores markdown devem ser compactadas e salvas em formatos de alta resolução com tamanho de arquivo otimizado (ex: formato WebP ou SVG para vetores).

## 5. Como organizar
- Agrupar assets por documento ou área em subpastas caso o repositório cresça (ex: `Assets/readme/`, `Assets/docs/`).

## 6. Como nomear
- Letras minúsculas separadas por hífens (`kebab-case`).
- *Exemplo*: `Assets/architecture-diagram.png`, `Assets/logo-light.svg`.

## 7. Boas práticas
- Sempre prefira usar formatos vetoriais (SVG) para logotipos e ícones simples para garantir definição perfeita em múltiplos níveis de zoom de tela.
- Compacte arquivos PNG e JPEG antes de salvá-los no Git para evitar inflar o tamanho do histórico do repositório.
- Documente os direitos de uso de mídias de terceiros quando aplicável.

## 8. Exemplos
Árvore típica do diretório de assets:
```
Assets/
├── readme/
│   ├── hero-banner.webp
│   └── folder-structure.svg
└── docs/
    └── onboarding-workflow.png
```

## 9. Checklist
- [ ] As mídias e imagens salvas estão localizadas sob a pasta `Assets/`?
- [ ] Compactei todas as imagens de bitmap (PNG, JPEG) para reduzir o consumo de banda de download?
- [ ] Utilizei formato SVG para ícones e vetores simples?
- [ ] O nome do arquivo segue o padrão de nomenclatura `kebab-case` em minúsculas?
- [ ] Validei se a imagem renderiza perfeitamente no visualizador Markdown do GitHub/GitLab?
