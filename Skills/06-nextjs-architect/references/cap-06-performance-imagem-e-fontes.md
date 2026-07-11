# 📚 Capítulo 15, 16 & 17: Performance, Otimização de Imagens e Otimização de Fontes no Next.js

---

## 15 — Performance Optimization

### Objetivo
Padronizar a performance visual das páginas por meio de mitigações de CLS, minificações de bundles e tempos de carregamento Core Web Vitals inferiores a 2.5 segundos.

### Explicação técnica
Monitoramos e mantemos pontuações superiores a 95% no Lighthouse auditando:
1. **Largest Contentful Paint (LCP)**: Tempo para renderizar o maior bloco visível na viewport (ex: banner principal).
2. **First Input Delay (FID)**: Tempo até a página responder ao primeiro clique físico.
3. **Cumulative Layout Shift (CLS)**: Prevenção de saltos desorganizados de elementos de layouts durante carregamentos assíncronos.

---

## 16 — Image Optimization

### Objetivo
Padronizar o carregamento e dimensionamento automático de imagens corporativas e banners de alta definição.

### Explicação técnica
Utilizamos o componente nativo `Image` do Next.js (`next/image`). Ele intercepta e processa as imagens diretamente no servidor, entregando-as no formato moderno WebP com dimensões adequadas baseadas no dispositivo de exibição (responsividade móvel).

### Regras de implementação
- Mapeie as dimensões físicas de largura (`width`) e altura (`height`) explicitamente no componente Image para precaver CLS.
- Ative a propriedade `priority` em banners ou logotipos que apareçam na primeira dobra de leitura da tela.

### Boas práticas
- Configure domínios externos permitidos para downloads de imagens no arquivo central `next.config.js`.

### Anti padrões
- Utilizar a tag HTML nativa `<img>` diretamente sem otimizações de servidores, forçando downloads desnecessários de imagens gigantescas sem minificação.

### Exemplos práticos
```tsx
// Imagem de alta performance otimizada
import Image from "next/image";

export function HeroBanner() {
  return (
    <div className="relative w-full h-96">
      <Image
        src="/banner-premium.jpg"
        alt="Solução da software house"
        width={1200}
        height={630}
        priority // Carrega de imediato para otimizar LCP
        className="object-cover rounded-xl"
      />
    </div>
  );
}
```

---

## 17 — Font Optimization

### Objetivo
Padronizar a injeção e o carregamento de fontes personalizadas livres de flashes de layouts.

### Explicação técnica
Utilizamos o pacote nativo `next/font/google`. Ele faz o download dos arquivos de fontes em tempo de compilação, salvando-os de forma estática no repositório. O navegador carrega a fonte diretamente do servidor local do produto de forma imediata (sem dependências de redes externas do Google Fonts na renderização), eliminando flashes visuais desagradáveis de substituições de fontes (FOUT).

### Diagramas Mermaid
```mermaid
flowchart TD
    A[next/font/google importa a fonte Inter] --> B[Next.js baixa arquivos de fontes no build]
    B --> C[Salva fontes localmente e gera classes CSS autônomas]
    C --> D[HTML é renderizado com fontes embutidas de imediato]
    D --> E[Flashes de layouts FOUT eliminados com sucesso]
```

### Checklists de validação
- [ ] O banner ou logotipo do topo da página utiliza o atributo \`priority\` ativo?
- [ ] As fontes do sistema são importadas estritamente usando o utilitário \`next/font\`?
