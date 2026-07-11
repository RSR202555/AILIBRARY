# 🎨 Diretório de Design Systems (Design Tokens e Estilo)

---

## 1. Objetivo
O objetivo deste diretório é centralizar os design tokens (paleta de cores HSL, sombras customizadas, raios de borda, tipografias e escalas de espaçamento) que definem a identidade visual premium de todos os produtos desenvolvidos pela software house.

## 2. Responsabilidades
- Garantir a consistência estética em múltiplos projetos.
- Centralizar alterações globais de marcas e identidades.
- Servir de referência de valores numéricos de UI para designers e desenvolvedores.

## 3. Conteúdo esperado
- Arquivos de configuração de tema (`tailwind.config.ts`, `theme.json`), variáveis CSS globais (`globals.css`) e documentação de tokens visuais.

## 4. Padrão dos arquivos
Os design tokens devem ser declarados preferencialmente em arquivos JSON de fácil leitura por máquinas ou arquivos de configuração TypeScript estruturados (Tailwind config).

## 5. Como organizar
- Agrupar arquivos por finalidade ou tecnologia (ex: configurações de Tailwind em subpasta, variáveis brutas CSS em outra).

## 6. Como nomear
- Nomenclatura em letras minúsculas separadas por hífens (`kebab-case`).
- *Exemplo*: `Design-Systems/tailwind-theme-extension.ts`, `Design-Systems/global-variables.css`.

## 7. Boas práticas
- Defina cores de forma semântica (ex: `bg-primary`, `text-secondary`, `border-input`) e nunca nomes de tons puros isolados (ex: `blue-500`), permitindo fácil suporte a temas claros e escuros.
- Utilize a escala HSL padrão para cores, pois facilita o controle dinâmico de opacidades via CSS.
- Documente os tamanhos recomendados de toque de interface para garantir conformidade móvel.

## 8. Exemplos
Exemplo de definição semântica de tokens de cor em CSS:
```css
:root {
  --background: 0 0% 100%;
  --foreground: 240 10% 3.9%;
  --primary: 240 5.9% 10%;
  --primary-foreground: 0 0% 98%;
  --border: 240 5.9% 90%;
}
```

## 9. Checklist
- [ ] Os tokens de cores estão definidos de forma semântica?
- [ ] As variáveis de cores do Tailwind config estão sincronizadas com as variáveis CSS globais?
- [ ] O arquivo do design system está livre de estilizações ad-hoc de pixels puros fora da escala?
- [ ] O tema estendido possui suporte total ao Dark Mode?
- [ ] As fontes e famílias tipográficas estão listadas com os respectivos fallbacks?
