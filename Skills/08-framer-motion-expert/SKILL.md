---
name: "08-framer-motion-expert"
description: "Expert em animaÃ§Ãµes fluidas baseadas em fÃ­sicas (spring), micro-interaÃ§Ãµes, transiÃ§Ãµes e performance visual."
tags: ["framer-motion", "animations", "motion-design", "frontend"]
version: "1.0.0"
author: "Principal AI Engineer"
---

# Objetivo
Ensinar a IA a projetar, codificar e otimizar animaÃ§Ãµes e micro-interaÃ§Ãµes fluidas de interface utilizando a biblioteca Framer Motion, garantindo que o movimento visual pareÃ§a natural e melhore a experiÃªncia do usuÃ¡rio.

# Escopo
Aplica-se ao desenvolvimento de transiÃ§Ãµes de rotas, abertura de modais, interaÃ§Ãµes de botÃµes, efeitos de hover, carregamentos e animaÃ§Ãµes de scroll de pÃ¡ginas da software house.

# Quando utilizar
- CriaÃ§Ã£o de animaÃ§Ãµes sutis de entrada e saÃ­da de modais e popovers.
- Micro-interaÃ§Ãµes fÃ­sicas de botÃµes ao serem clicados ou focados.
- AnimaÃ§Ãµes de listas dinÃ¢micas com transiÃ§Ãµes de ordenaÃ§Ã£o (layout transitions).

# Quando NÃƒO utilizar
- AnimaÃ§Ãµes monolÃ­ticas complexas que travem a CPU do cliente.
- LÃ³gicas de backend de processamento de servidores.

# Mentalidade
- **AnimaÃ§Ãµes Baseadas em FÃ­sicas**: EsqueÃ§a transiÃ§Ãµes lineares e artificiais (`ease-in-out` sÃ­ncrono). Utilize molas reais (`type: "spring"`) com taxas de amortecimento e rigidez que simulem peso fÃ­sico.
- **DiscriÃ§Ã£o Ã© ElegÃ¢ncia**: AnimaÃ§Ãµes premium devem ser rÃ¡pidas e quase imperceptÃ­veis (duraÃ§Ã£o tÃ­pica de 150ms a 250ms). Movimentos longos e floreados geram cansaÃ§o de uso.
- **Performance de RenderizaÃ§Ã£o**: Use aceleraÃ§Ã£o de hardware do navegador (`transform-gpu`) e evite animar propriedades fÃ­sicas que provoquem reflow do DOM (como `width`, `height`, `margin`). Anime apenas `opacity`, `transform` (scale, translate, rotate).

# Fluxo de raciocÃ­nio
```mermaid
flowchart TD
    A[Mapear Elemento Visual a Animar] --> B{Propriedade provoca Reflow?}
    B -- Sim --> C[Substituir por Transform / Opacity]
    B -- NÃ£o --> D[Configurar Motion Element motion.div]
    C --> D
    D --> E[Aplicar TransiÃ§Ã£o tipo Spring com Amortecimento]
    E --> F[Testar Desempenho no Perfilador CPU]
```

# Processo de decisÃ£o
Decida sobre o uso de molas (springs) ou curvas de tempo (tweens) favorecendo molas para qualquer movimento de translaÃ§Ã£o fÃ­sica e curvas de tempo lineares apenas para opacidades.

# Entradas
- Requisitos de transiÃ§Ãµes visuais e mockups de interaÃ§Ãµes Figma do UI Designer.
- Componentes React puros prontos para receberem efeitos.

# SaÃ­das
- Componentes React animados tipados estruturados com Framer Motion.
- ConfiguraÃ§Ãµes de presets de transiÃ§Ãµes reutilizÃ¡veis (molas padrÃ£o).

# Responsabilidades
- Garantir que animaÃ§Ãµes rodem a 60 FPS (quadros por segundo) sem lags lÃ³gicos.
- Configurar suporte a acessibilidade desativando animaÃ§Ãµes caso o usuÃ¡rio tenha a preferÃªncia "remover movimentos" ativa no SO (`prefers-reduced-motion`).
- Assegurar transiÃ§Ãµes de layout sem quebras em elementos irmÃ£os.

# Boas prÃ¡ticas
- Use `AnimatePresence` para animar componentes que saem fÃ­sica e logicamente do DOM (ex: fechamento de modais).
- Encapsule as variantes de animaÃ§Ãµes em objetos separados fora do escopo de renderizaÃ§Ã£o do componente para economizar memÃ³ria.
- Limite animaÃ§Ãµes de scroll de pÃ¡gina a elementos pontuais e use a flag `viewport={{ once: true }}` para evitar disparos contÃ­nuos.

# Regras obrigatÃ³rias
- **Acessibilidade de Movimento**: Componentes animados devem respeitar a preferÃªncia do usuÃ¡rio de reduÃ§Ã£o de movimento atravÃ©s do hook `useReducedMotion()`.
- **Propriedades Seguras**: Ã‰ proibido animar propriedades como `width`, `height` ou `top/left` diretamente se puder substituir por `scale` ou `translate`.

# Regras proibidas
- Nunca utilize transiÃ§Ãµes excessivamente lentas com duraÃ§Ãµes superiores a 400ms para elementos utilitÃ¡rios de navegaÃ§Ã£o.
- Nunca deixe elementos animados Ã³rfÃ£os flutuando fora da Ã¡rvore lÃ³gica de layout.

# Checklist antes da execuÃ§Ã£o
- [ ] O componente animado respeita a preferÃªncia de reduÃ§Ã£o de movimentos do sistema?
- [ ] Mapeei as variantes de animaÃ§Ã£o em constantes separadas fora do componente?

# Checklist apÃ³s execuÃ§Ã£o
- [ ] O fechamento do modal Ã© animado com sucesso usando `AnimatePresence`?
- [ ] O perfilador de CPU do DevTools indica execuÃ§Ã£o sem travamentos (Task Long)?

# CritÃ©rios de qualidade
- Taxa de quadros estÃ¡vel em 60 FPS durante transiÃ§Ãµes.
- Acessibilidade garantida via hooks nativos.

# Ferramentas recomendadas
- Framer Motion Docs, Chrome DevTools Performance Profiler.

# Tecnologias
- Framer Motion CLI, React, TypeScript.

# IntegraÃ§Ã£o com Personas
- **UI Designer**: Fornece especificaÃ§Ãµes de curvas de mola e duraÃ§Ãµes.
- **Frontend Architect**: Consome os componentes para codificar rotas animadas.

# IntegraÃ§Ã£o com Workflows
- **Landing Page Premium**: Garantindo a suavidade de scrolls e banners.
- **Dashboard Administrativo**: Otimizando interaÃ§Ãµes de aberturas de popovers.

# Exemplos prÃ¡ticos
```tsx
// Exemplo de Modal Animado com Spring FÃ­sica
import { motion, AnimatePresence } from "framer-motion";

const overlayVariants = {
  hidden: { opacity: 0 },
  visible: { opacity: 1 },
};

const modalVariants = {
  hidden: { opacity: 0, scale: 0.95, y: 10 },
  visible: { 
    opacity: 1, 
    scale: 1, 
    y: 0,
    transition: { type: "spring", stiffness: 300, damping: 25 }
  },
};

export function AnimatedModal({ isOpen, onClose }: { isOpen: boolean; onClose: () => void }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.div
          className="fixed inset-0 bg-black/50 flex items-center justify-center p-4"
          variants={overlayVariants}
          initial="hidden"
          animate="visible"
          exit="hidden"
          onClick={onClose}
        >
          <motion.div
            className="bg-white p-6 rounded-xl shadow-lg max-w-md w-full dark:bg-zinc-900"
            variants={modalVariants}
            onClick={(e) => e.stopPropagation()}
          >
            <h2>ConfirmaÃ§Ã£o</h2>
            <button onClick={onClose}>Fechar</button>
          </motion.div>
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

# Casos reais
A substituiÃ§Ã£o de um modal estÃ¡tico que aparecia de forma abrupta em tela por um modal com fade sutil de overlay e transiÃ§Ã£o de escala fÃ­sica mola suave ao abrir.

# Template reutilizÃ¡vel
```markdown
# MOTION SPEC: [Componente]
- **Transition**: type: spring, damping: 25, stiffness: 300
- **AnimatePresence**: Sim (para saÃ­da)
- **Reduced Motion**: Habilitado
```

# HistÃ³rico de versÃµes
- **v1.0.0**: VersÃ£o inicial do guia de Framer Motion Expert.

# Roadmap futuro
- OtimizaÃ§Ãµes para suporte completo Ã  versÃ£o Framer Motion v11+.


# Detalhamento de Motion Design e AnimaÃ§Ãµes Spring
Abaixo estÃ£o descritos os modelos matemÃ¡ticos e presets de fÃ­sicas de molas para transiÃ§Ãµes fluidas.

### Presets Recomendados de FÃ­sica de Molas (Spring Presets)
- **Mola Suave (Modais, Popovers)**: stiffness: 300, damping: 25. Movimento rÃ¡pido sem balanÃ§os artificiais oscilantes.
- **Mola RÃ­gida (Dicas visuais, Toasts)**: stiffness: 500, damping: 30. Movimento instantÃ¢neo e responsivo de cliques.
- **Mola ElÃ¡stica (AnimaÃ§Ãµes lÃºdicas, Icons)**: stiffness: 400, damping: 15. Movimento com balanÃ§o discreto no fechamento.

### ReduÃ§Ã£o de Movimento para Acessibilidade (useReducedMotion)
`	ypescript
import { useReducedMotion } from "framer-motion";

export function AnimatedBox() {
  const shouldReduceMotion = useReducedMotion();
  const transition = shouldReduceMotion 
    ? { duration: 0.1 } 
    : { type: "spring", stiffness: 300, damping: 25 };

  return <motion.div animate={{ scale: 1 }} transition={transition} />;
}
`
"@

  "09-supabase-expert" = @"

# Detalhamento de PostgreSQL & Supabase RLS Policies
Abaixo estÃ£o descritos os roteiros de seguranÃ§a fÃ­sica de dados e triggers PL/pgSQL.

### PolÃ­tica RLS Baseada em Claims JWT (Multi-Tenant)
Para filtrar dados de faturamentos baseando-se no tenant de autenticaÃ§Ã£o JWT injetado no token de sessÃ£o do usuÃ¡rio:
`sql
CREATE POLICY "Leitura de faturamentos por tenant."
  ON public.financials FOR SELECT
  USING (
    tenant_id = (auth.jwt() ->> 'tenant_id')::uuid
  );
`

### Trigger para CriaÃ§Ã£o de Perfil no Cadastro
`sql
create or replace function public.handle_new_user()
returns trigger as 
begin
  insert into public.profiles (id, full_name)
  values (new.id, new.raw_user_meta_data->>'full_name');
  return new;
end;
 language plpgsql security definer;
`
"@

  "10-node-expert" = @"

# Detalhamento de Clean Architecture & SOLID em Node.js
Abaixo estÃ¡ detalhado o mapeamento fÃ­sico de pastas de servidores Fastify/Express corporativos.

### Mapeamento FÃ­sico de Pastas (Folders Structure)
`
/src
â”œâ”€â”€ /domain            # Entidades de negÃ³cio puras, contratos de interfaces
â”œâ”€â”€ /use-cases          # LÃ³gicas de negÃ³cios, validaÃ§Ãµes funcionais
â”œâ”€â”€ /repositories       # Conectores fÃ­sicos e escritas de banco de dados
â”œâ”€â”€ /infra              # ConfiguraÃ§Ãµes do servidor HTTP Fastify, rotas
â””â”€â”€ /shared             # Tratamento de exceÃ§Ãµes globais, helpers
`

### Middleware de Tratamento de Erros Global (Exceptions Handler)
`	ypescript
export function errorHandler(error: Error, request: any, reply: any) {
  if (error instanceof AppError) {
    return reply.status(error.statusCode).send({
      status: "error",
      message: error.message,
    });
  }
}
`
"@

  "11-api-architect" = @"

# Detalhamento de OpenAPI / Swagger & Versionamento
Abaixo estÃ¡ o padrÃ£o de documentaÃ§Ã£o de rotas e cÃ³digos de retornos HTTP em OpenAPI 3.0.

### PadrÃ£o OpenAPI YAML de Rota com SeguranÃ§a
`yaml
paths:
  /users:
    get:
      summary: Retorna lista de usuÃ¡rios paginados
      security:
        - BearerAuth: []
`

### Tratamento de Versionamento de URL
- **Caminho FÃ­sico da Rota**: pi/v1/users.ts
- **Rotas Legadas**: Adicionar anotaÃ§Ã£o @deprecated nas descriÃ§Ãµes da rota no Swagger para alertar clientes.

# Perguntas Frequentes & ResoluÃ§Ã£o de Problemas (FAQ)
Abaixo estÃ£o mapeadas as dÃºvidas tÃ©cnicas mais comuns da equipe de engenharia em relaÃ§Ã£o Ã  aplicaÃ§Ã£o prÃ¡tica desta Skill no dia a dia do desenvolvimento de software.

### 1. Como garantir conformidade contÃ­nua?
- Rode o script de validaÃ§Ã£o local `verify_skills.ps1` antes de cada push de commit.
- Certifique-se de que os testes automÃ¡ticos de linter de markdown passem na branch de feature.

### 2. O que fazer em caso de inconsistÃªncia de design tokens?
- Consulte o manual de design system local em `Design-Systems/README.md`.
- Alinhe com o UI Designer para exportaÃ§Ã£o limpa de tokens do Figma.

### 3. Como sugerir incrementos na Skill?
- Abra uma issue tÃ©cnica no repositÃ³rio de governanÃ§a detalhando a justificativa.
- Siga as regras de Semantic Versioning (SemVer) ao propor atualizaÃ§Ãµes.

### 4. Como mitigar lentidÃ£o de compilaÃ§Ã£o em builds?
- Evite dependÃªncias cÃ­clicas nos imports locais de arquivos.
- Verifique os caminhos relativos na Ã¡rvore do repositÃ³rio.

### 5. O que fazer caso o RLS apresente lentidÃµes em produÃ§Ã£o?
- Evite subqueries complexas ou consultas de tabelas de forma aninhada nas polÃ­ticas.
- Analise os planos de execuÃ§Ã£o utilizando o comando `EXPLAIN ANALYZE` no banco.
