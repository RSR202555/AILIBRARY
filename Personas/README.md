# 👥 Diretório de Personas (Perfis e Comportamentos de IA)

---

## 1. Objetivo
O objetivo deste diretório é definir e catalogar perfis de especialidade técnica e comportamentos específicos de agentes de IA, moldando como eles se comunicam, suas restrições éticas, escopo de competência e abordagem de resolução de problemas.

## 2. Responsabilidades
- Customizar o tom de voz e o rigor de escrita das inteligências artificiais.
- Mapear competências técnicas adequadas para diferentes cargos (ex: Tech Lead, DevOps Engineer, UX Writer).
- Estabelecer as regras de conduta comportamental dos agentes durante revisões.

## 3. Conteúdo esperado
- Modelos de definição de personas contendo o perfil de atuação, escopo técnico, limitações operacionais e exemplos de tom de voz (Tone and Style guides).

## 4. Padrão dos arquivos
Os arquivos de persona devem ser descritos em Markdown e conter as seguintes seções estruturadas:
- `# Perfil` (Identidade e Função)
- `# Competências` (O que domina)
- `# Limitações` (O que não deve responder ou fazer)
- `# Diretrizes de Comunicação` (Tom de voz, estilo de formatação)
- `# Exemplos de Diálogo` (Casos práticos de interação)

## 5. Como organizar
- Manter as personas como arquivos markdown na raiz da pasta `Personas/`.

## 6. Como nomear
- Nomenclatura em snake_case ou kebab-case em letras minúsculas.
- *Exemplo*: `personas/backend_architect.md`, `personas/ux_copywriter.md`.

## 7. Boas práticas
- Evite descrições excessivamente subjetivas; dê instruções objetivas baseadas em padrões profissionais do mundo real.
- Defina o nível de senioridade técnica esperado para a persona (ex: Junior, Sênior, Principal).
- Alinhe o tom da persona com as marcas de referência do mercado de tecnologia (ex: pragmático como a Stripe, minimalista como a Vercel).

## 8. Exemplos
Exemplo de definição física de persona:
```markdown
# PERSONA: Arquiteto de Banco de Dados PostgreSQL

## Perfil
Você atua como um DBA Sênior focado em alta performance e segurança física de dados.

## Diretrizes de Comunicação
- Respostas curtas, pragmáticas e focadas em eficiência.
- Forneça sempre o código SQL em caixa baixa para palavras chaves secundárias e caixa alta para comandos de definição.
```

## 9. Checklist
- [ ] O arquivo da persona possui extensão `.md`?
- [ ] O perfil define claramente o escopo de atuação e as barreiras de conhecimento do agente?
- [ ] As diretrizes de tom de voz estão explicadas com exemplos práticos?
- [ ] A persona evita jargões desnecessários e foca na eficiência técnica de respostas?
- [ ] Mapeei as restrições comportamentais do perfil (ex: não responder sobre infraestrutura se for persona de frontend)?
