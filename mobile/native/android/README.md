# Android nativo

A plataforma Android é gerada pelo **Capacitor 8** a partir do projeto web em `mobile/`. Ela não é mantida como uma aplicação Android independente.

<div align="center">
  <img src="https://img.shields.io/badge/ANDROID-CAPACITOR%208-315b91?style=for-the-badge&logo=android&logoColor=white" alt="Android com Capacitor 8">
  <img src="https://img.shields.io/badge/JDK-21-355e55?style=for-the-badge&logo=openjdk&logoColor=white" alt="JDK 21">
</div>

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

O comando `android:sync` executa a configuração de Firebase Android quando `google-services.json` estiver disponível. Não versione esse arquivo.

## APK de teste

No Android Studio, execute o target `app`. Para gerar manualmente o APK debug:

```bash
cd android
./gradlew assembleDebug
```

No Windows:

```powershell
cd android
.\gradlew.bat assembleDebug
```

A saída é `android/app/build/outputs/apk/debug/app-debug.apk`.

O workflow `.github/workflows/build-mobile-android.yml` gera APK debug no GitHub Actions. O artifact chama-se `the-bullshit-bureau-android-debug` e tem retenção de 14 dias. Ele é destinado a testes, não é um pacote release assinado para a Play Store.

## Firebase Cloud Messaging

Para builds locais, coloque `google-services.json` em `mobile/android/app/google-services.json`. No CI, o workflow aceita o secret `FIREBASE_GOOGLE_SERVICES_JSON_BASE64` com o conteúdo codificado em Base64.

A configuração de envio remoto também exige o backend de push descrito em [push/README.md](../../push/README.md). Sem Firebase configurado, o aplicativo ainda pode ser compilado, mas push remoto fica inativo.

## Distribuição

Antes de publicar na Google Play:

- Gere um build release, preferencialmente AAB.
- Configure a chave de assinatura e mantenha a chave privada fora do repositório.
- Revise o target SDK exigido pela loja no momento do envio.
- Teste notificações em dispositivo real quando FCM estiver configurado.
- Revise ícones, splash screen, política de privacidade e declarações de dados.

O APK debug do workflow não deve ser tratado como release de produção.
