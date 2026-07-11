# 🧩 Diretório de Components (Biblioteca de UI Reutilizável)

---

## 1. Objetivo
O objetivo deste diretório é centralizar e organizar a coleção de componentes de interface de usuário (React/TypeScript/Tailwind CSS) atômicos e moleculares construídos sob o padrão estético premium (Apple/Linear/Stripe style) da empresa.

## 2. Responsabilidades
- Evitar o retrabalho de codificação de interfaces visuais comuns.
- Garantir que todos os componentes sigam rigorosamente as premissas de acessibilidade e responsividade.
- Fornecer código limpo e parametrizável para reutilização rápida (copiar e colar).

## 3. Conteúdo esperado
- Arquivos de componentes React (`.tsx`), folhas de estilo CSS complementares e definições de variantes visuais.

## 4. Padrão dos arquivos
Todos os componentes React devem ser descritos utilizando TypeScript estrito, exportando suas propriedades de tipagem (`Props`) explicitamente. Devem herdar as propriedades do elemento nativo HTML correspondente e utilizar o utilitário `cn` para fusão de classes Tailwind.

## 5. Como organizar
- Cada componente complexo deve residir em sua própria subpasta dedicada dentro de `Components/`.
- A pasta do componente deve conter o arquivo de visualização principal e arquivos auxiliares (como hooks específicos).

## 6. Como nomear
- **Pastas**: PascalCase (ex: `Components/Dropdown/`).
- **Arquivos**: PascalCase (ex: `Components/Dropdown/Dropdown.tsx`).

## 7. Boas práticas
- Use `React.forwardRef` em componentes de entrada (Inputs, Buttons) para permitir passagem de referências de formulários.
- Evite estilizações inline arbitrárias; consuma estritamente os tokens de design do Tailwind config.
- Divida componentes longos em partes atômicas reutilizáveis.

## 8. Exemplos
Árvore típica de componente de UI:
```
Components/
├── Button/
│   ├── Button.tsx
│   ├── Button.styles.ts
│   └── README.md (Documentação do Componente)
└── Input/
    └── Input.tsx
```

## 9. Checklist
- [ ] O componente está em TypeScript estrito com tipagem completa de props?
- [ ] Utilizei `React.forwardRef` para permitir passagem de referências?
- [ ] O componente herda o Dark Mode dinâmico através de classes Tailwind `dark:`?
- [ ] O arquivo do componente está estruturado com alias padrão do projeto?
- [ ] Testei a acessibilidade básica por navegação de teclado no componente?
