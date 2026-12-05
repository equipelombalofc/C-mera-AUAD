# 📷 Câmera AUAD

**Câmera Audiovisual de Alta Definição**: um app de câmera para Android que deixa você escolher como gravar.

> 🚧 Primeira versão (0.1), em desenvolvimento.

## Funções

- Preview da câmera traseira
- Gravação de vídeo, com áudio se o microfone for permitido
- Escolha de resolução, conforme o que o aparelho informa suportar
- Escolha de FPS, conforme o que o aparelho informa suportar
- Vídeos salvos em `Movies/CameraAUAD`

## Requisitos

- Android 10 ou mais novo
- Permissão de câmera (obrigatória) e de microfone (para o áudio)

## Como baixar e instalar

1. Abra a aba **Actions** deste repositório.
2. Entre na execução mais recente com ✅.
3. Em **Artifacts**, baixe **CameraAUAD-apk**.
4. Extraia o zip e toque em `app-debug.apk`.
5. Se o Android pedir, permita a instalação de apps dessa fonte.

Se a instalação de uma versão nova falhar, desinstale a anterior e tente de novo.

## Como compilar

O GitHub Actions gera o APK a partir do `CameraAUAD.zip`, usando o arquivo `.github/workflows/build.yml`. Para atualizar o app, envie um novo zip com o mesmo nome.

## Limitações

- Algumas combinações de resolução e FPS podem não funcionar ou não ser respeitadas
- 120 e 240 fps podem não aparecer, mesmo que a câmera nativa grave assim
- Somente câmera traseira
- Tela somente em modo retrato

## Próximas ideias

- [ ] Controle manual de ISO e obturador
- [ ] Foco manual e balanço de branco
- [ ] Câmera lenta em alta velocidade
- [ ] Presets salvos
- [ ] Visual personalizado

## Tecnologias

Kotlin e CameraX.

Site:
https://camera-auad.hatchable.site/?utm_source=chatgpt.com
