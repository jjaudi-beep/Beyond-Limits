# Beyond Limits — Android
Projeto Android com o HTML original incorporado em WebView, sem necessidade de servidor e sem permissão de Internet. Registros locais permanecem no aparelho. A seleção de mídia usa o seletor do Android. Não inclui fotos ou vídeos privados.

## Android Studio (Windows, macOS ou Linux)
1. Extraia o ZIP e abra esta pasta em Android Studio (Open).
2. Use JDK 17 e instale Android SDK 35 quando solicitado. Sincronize o Gradle 8.9 (se necessário, configure a distribuição local).
3. Execute a tarefa Gradle `:app:assembleDebug` ou use Build > Generate App Bundles or APKs > Generate APKs (nomes podem variar por versão).
4. O APK de teste assinado automaticamente fica em `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions (alternativa)
Crie um repositório privado, envie os arquivos e pastas incluindo `.github/workflows/android.yml`. Na aba Actions, execute Build Android APK. Após sucesso, baixe o artefato Beyond-Limits-APK e extraia o APK. O APK de debug é para instalação/testes, não para distribuição na Play Store.

A compilação e os testes em dispositivo não foram executados no ambiente de criação deste projeto. O projeto não contém um APK compilado. Para a competição Handshake, preserve também a versão web publicada no Replit.
