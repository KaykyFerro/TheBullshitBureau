# Android nativo

A plataforma Android é gerada pelo **Capacitor** a partir do projeto web em `mobile/`. Ela não é mantida como uma aplicação Android independente.

## Requisitos

- Node.js 22 ou superior.
- JDK 21.
- Android Studio 2025.2.1 ou superior, com Android SDK e ferramentas de build.
- Dependências npm instaladas a partir de `mobile/package.json`.

## Gerar e sincronizar

Na pasta `mobile/`:

```bash
npm install
npm run build
npx cap add android
npm run android:sync
npm run android:open
```

O comando `android:sync` também executa a configuração do Firebase Android quando o arquivo `google-services.json` estiver disponível. Não versione esse arquivo.

## APK de teste

No Android Studio, execute o target `app`. Para gerar manualmente o APK debug:

```bash
cd android
./gradlew assembleDebug
```

A saída é `android/app/build/outputs/apk/debug/app-debug.apk`.

O workflow `.github/workflows/build-mobile-android.yml` faz a geração do APK debug no GitHub Actions. O artefato chama-se `the-bullshit-bureau-android-debug` e tem retenção de 14 dias. Ele é destinado a testes, não é um pacote release assinado para a Play Store.

## Firebase Cloud Messaging

Para builds com configuração local, coloque `google-services.json` em `mobile/android/app/google-services.json`. No CI, o workflow aceita o secret `FIREBASE_GOOGLE_SERVICES_JSON_BASE64` com o conteúdo codificado em Base64.

A configuração de envio remoto também exige o backend de push descrito em [mobile/push/README.md](../../push/README.md). Sem Firebase configurado, o aplicativo ainda pode ser compilado, mas push remoto fica inativo.
