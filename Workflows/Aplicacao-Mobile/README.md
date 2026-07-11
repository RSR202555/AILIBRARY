# WORKFLOW: Aplicação Mobile (08 — Aplicação Mobile)

---

## Objetivo
Padronizar o desenvolvimento, prototipagem, design Mobile First, codificação híbrida (React Native / Expo), consumo de APIs e publicação nas lojas de aplicativos (Google Play Store, Apple App Store) de aplicativos móveis eficientes e rápidos.

## Escopo
Aplica-se à criação de aplicativos móveis híbridos responsivos integrados com recursos nativos do dispositivo (câmera, notificações push, geolocalização) consumindo APIs REST remotas.

## Quando utilizar
- Criação de aplicativos dedicados para smartphones e tablets.
- Projetos que demandem acesso a sensores locais (câmera, biometria nativa).
- Sistemas móveis que precisem de notificações push ativas do usuário.

## Quando NÃO utilizar
- Landing pages simples ou sites corporativos institucionais puros.
- Aplicações web de backoffice corporativos monolíticos.

## Pré-requisitos
- Contas de desenvolvedores ativas nas lojas correspondentes (Google Developer, Apple Developer).
- APIs backend documentadas e prontas para consumo remoto com suporte HTTPS.
- Design de interface projetado com foco estrito em Mobile First no Figma.

## Entradas
- Requisitos funcionais móveis detalhados no PRD pelo PM.
- Protótipos visuais do Figma otimizados para telas de toque móveis.
- Chaves de APIs e certificados de publicação móvel (.keystore, .provisionprofile).

## Saídas
- Arquivos instaláveis compilados para homologação e produção (.apk, .aab, .ipa).
- Repositório Git com a base de código do React Native com TypeScript.
- Canal de lançamentos de atualizações ativas (OTA updates).

## Personas envolvidas
- **Product Designer**: Design visual focado em interfaces móveis e toque físico.
- **UI Designer**: Calibração estética, cores HSL e tipografia legível em telas pequenas.
- **Frontend Architect**: Desenvolvimento do código híbrido no React Native / Expo.
- **QA Engineer**: Validação de fluxos visuais em emuladores móveis físicos.

## Skills recomendadas
- `01-master-ui`: Criação de interfaces flexíveis e acessíveis para celulares.
- `03-react-expert`: Para uso otimizado de estados de navegação de telas móveis.
- `17-testing`: Testes de integração de fluxos móveis no Playwright/Appium.

## Ferramentas utilizadas
- Figma (UI/UX design focado em mobile).
- Expo CLI / EAS CLI (Gerenciador local e compilador em nuvem de aplicativos).
- Android Studio / Xcode Simulator (Emuladores móveis locais).

## Tecnologias
- **Framework Principal**: React Native com Expo (TypeScript).
- **Navegação**: React Navigation / Expo Router.
- **Estilização**: Tailwind CSS (NativeWind) ou StyleSheet nativo.

## Fluxo completo
1. **Design Mobile First**: Projetar telas no Figma priorizando a área de toque do polegar (zona de calor) e navegações curtas por abas inferiores (Tab Bar).
2. **Setup do Projeto (Expo)**: Configurar o ambiente utilizando Expo SDK, TypeScript estrito, rotas estruturadas (Expo Router) e aliases de imports.
3. **Consumo de APIs**: Codificar conexões e requisições remotas seguras com tratamento de erros de perda de sinal de internet (Offline Support).
4. **Navegação & Gestos**: Implementar transições fluidas de telas, gestos físicos intuitivos (swipe to delete) e feedbacks vibratórios discretos.
5. **Integração Nativa**: Configurar acessos a notificações push, biometria nativa para login rápido e câmeras.
6. **Compilação & Lojas**: Executar builds em nuvem usando EAS Build, testar no TestFlight (iOS) e Google Play Console (Android) e submeter para publicação.

## Diagrama Mermaid
```mermaid
flowchart TD
    A[Design Mobile First Figma] --> B[Setup do Projeto React Native Expo]
    B --> C[Implementar Navegação de Telas Tab Bar]
    C --> D[Codificar Integrações de APIs & Sensores]
    D --> E[Configurar Notificações Push EAS]
    E --> F[Testar em Emuladores & Dispositivos Físicos]
    F --> G{Build EAS Aprovado?}
    G -- Não --> D
    G -- Sim --> H[Publicação TestFlight / Play Store Internal]
```

## Fases do projeto
1. **Fase 1: UI/UX Móvel & Protótipos**: Criação de telas mobile, fluxos de cliques e hand-off Figma.
2. **Fase 2: Estrutura & Navegação**: Setup Expo, rotas, abas inferiores e hooks básicos de estados.
3. **Fase 3: Recursos Nativos & APIs**: Integrações de câmeras, biometria e webhooks da API remota.
4. **Fase 4: Compilação & Publicação**: EAS Builds, canais de testes fechados de lojas e deploy.

## Checklist por fase

### Fase 1: UI/UX Móvel & Protótipos
- [ ] O layout proposto no Figma adota botões com zona de toque mínima de 44x44px?
- [ ] As fontes e metadados visuais estão calibrados para leitura em telas pequenas móveis?

### Fase 2: Estrutura & Navegação
- [ ] Configurei aliases de imports locais no arquivo `tsconfig.json`?
- [ ] A navegação de abas inferiores (Tab Bar) adota componentes nativos rápidos?

### Fase 3: Recursos Nativos & APIs
- [ ] O app trata de forma amigável cenários de perda total de conexão de internet do usuário?
- [ ] As chaves secretas de APIs remotas estão isoladas usando arquivos `.env` locais?

### Fase 4: Compilação & Publicação
- [ ] O arquivo `app.json` do Expo está configurado com as chaves corretas do Bundle Identifier?
- [ ] Executei o EAS Build gerando os arquivos compilados sem erros sintáticos de tipagem?

## Critérios de qualidade
- Zona de toque interativa mínima de 44x44px para botões e inputs para evitar erros de cliques do usuário.
- O tempo de renderização de transições de telas deve ser estável mantendo 60 FPS (quadros por segundo).
- O tamanho final do pacote de instalação móvel compilado deve ser inferior a 50MB.

## Critérios de aprovação
- O aplicativo executa emuladores locais de Android e iOS sem travamentos lógicos de runtime.
- Notificações push chegam de forma correta ao dispositivo de teste.
- Aprovação da submissão inicial nas plataformas do Google Play Console e Apple TestFlight.

## Entregáveis
- Repositório Git contendo o código React Native Expo.
- Arquivos de builds móveis gerados (.apk, .ipa, .aab).
- Credenciais e manuais de acessos configurados das contas das lojas de apps.

## Riscos
- **Rejeição nas Lojas**: O aplicativo violar alguma diretriz de segurança de privacidade de dados da Apple ou do Google (ex: solicitar dados pessoais sem justificativa clara no app).
- **Consumo de Bateria**: Loops infinitos de buscas de sensores locais (geolocalização atômica contínua) descarregando a bateria do celular do cliente.

## Mitigações
- Revise as políticas de privacidade e justifique detalhadamente no prompt de solicitação de permissões nativas o uso dos recursos (ex: câmera).
- Otimize buscas em sensores locais, definindo intervalos longos de leituras (polling lento) e parando execuções quando o aplicativo estiver em segundo plano.

## Exemplos
### Exemplo de Configuração de Permissões Nativas Móveis (app.json)

A tabela abaixo descreve as propriedades de uso de sensores no arquivo do Expo:

| Recurso Nativo | Chave do app.json (iOS) | Chave do app.json (Android) | Justificativa Obrigatória |
|---|---|---|---|
| Câmera Local | `NSCameraUsageDescription` | `CAMERA` | "Necessário para capturar a foto do treino do cliente." |
| Geolocalização | `NSLocationWhenInUseUsageDescription`| `ACCESS_COARSE_LOCATION`| "Necessário para localizar academias parceiras próximas." |
| Notificação Push | `expo.plugins.expo-notifications`| `expo.plugins.expo-notifications`| "Necessário para alertar sobre novos treinos cadastrados." |

---

## Template reutilizável
```markdown
# ROADMAP DE PROJETO MOBILE: [Nome do App]

---

## 1. Identificação do Aplicativo (App Specs)
- **Nome do App**: [Nome Comercial]
- **Bundle ID (iOS)**: `com.suaempresa.nomeapp`
- **Package Name (Android)**: `com.suaempresa.nomeapp`
- **Expo SDK Version**: `Expo SDK 51` (LTS)

## 2. Permissões Requeridas no Sistema
- [ ] Câmera do dispositivo.
- [ ] Notificações Push (EAS).
- [ ] Biometria Local (FaceID/Fingerprint).

## 3. Status de Builds Criados (EAS CLI)
- **Build Homologação (Android - APK)**: [Link do EAS]
- **Build Homologação (iOS - TestFlight)**: [Link do TestFlight]
```
