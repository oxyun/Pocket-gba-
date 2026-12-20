POCKET GBA — projeto Android Studio

O que inclui:
- Aplicação Android chamada Pocket GBA.
- WebView em ecrã inteiro.
- Interface HTML existente em app/src/main/assets/index.html.
- Seletor Android de ficheiros para importar ROMs .gba.
- Núcleo EmulatorJS carregado a partir do CDN oficial configurado no HTML.

Como abrir:
1. Extrai o ZIP.
2. Abre a pasta PocketGBA_Android no Android Studio.
3. Deixa o Android Studio sincronizar o Gradle e instalar os componentes Android pedidos.
4. Liga um telemóvel Android ou cria um emulador.
5. Escolhe Run para instalar a aplicação.
6. No Pocket GBA, escolhe Adicionar ficheiros .gba e seleciona uma ROM que tenhas direito a utilizar.

Como gerar APK:
Android Studio > Build > Build Bundle(s) / APK(s) > Build APK(s).
O APK de depuração fica normalmente em app/build/outputs/apk/debug/app-debug.apk.

Notas importantes:
- Este é um projeto-fonte inicial; não é um APK já compilado nem testado num telemóvel.
- É uma aplicação Android com um emulador incorporado numa WebView, não uma recompilação nativa do jogo.
- O EmulatorJS é carregado online a partir de cdn.emulatorjs.org, por isso a primeira execução precisa de Internet.
- Nenhuma ROM comercial está incluída. Importa apenas jogos/ROMs que tenhas direito a usar.
- O projeto usa Android Gradle Plugin 8.6.1 e compileSdk 35; o Android Studio poderá pedir para instalar/atualizar componentes.
