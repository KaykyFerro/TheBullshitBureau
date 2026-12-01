# The Bullshit Bureau Mobile

Aplicativo Android e iOS do The Bullshit Bureau, versão **1.1.2**, construído com **Capacitor 8.6.0**, Vite 8.3.5 e plugins nativos. O app consome as mesmas matérias que o portal e o Pages CMS publicam no GitHub.

<div align="center">
  <a href="https://kaykyferro.github.io/The-Bullshit-Bureau/"><img src="https://img.shields.io/badge/PORTAL-ONLINE-7d2522?style=for-the-badge" alt="Portal online"></a>
  <img src="https://img.shields.io/badge/CAPACITOR-8.6.0-315b91?style=for-the-badge&logo=capacitor" alt="Capacitor 8.6">
  <img src="https://img.shields.io/badge/VERSION-1.1.2-355e55?style=for-the-badge" alt="Versão 1.1.2">
</div>

**Site:** https://kaykyferro.github.io/The-Bullshit-Bureau/  
**Repositório:** https://github.com/KaykyFerro/TheBullshitBureau  
**Bundle ID:** `br.com.thebullshitbureau.app`

## Recursos

| Recurso | Como funciona |
|---|---|
| Interface mobile | WebView local com masthead, editorias e navegação inferior |
| Conteúdo conectado | Busca a edição publicada pelo Pages CMS/GitHub Pages |
| Compartilhamento | Folha nativa de compartilhamento Android/iOS |
| Favoritos | Slugs guardados localmente via Preferences |
| Leitura offline | Salva corpo da matéria e tenta armazenar a capa na área privada do app |
| Modo leitura | Fonte maior, coluna de leitura e menos distrações |
| Notificações locais | Pode avisar sobre novas matérias detectadas durante sincronização |
| Push remoto | Firebase Messaging, Cloudflare Worker e GitHub Actions, se configurados |
| Redação mobile | Criação/edição de matérias com gravação no repositório GitHub |

As matérias continuam em `docs/data/posts.json`. A redação não mantém um segundo conjunto de notícias, e o app não altera o conteúdo editorial fora do fluxo GitHub.

## Arquitetura

```text
Pages CMS
   |
   v
docs/data/posts.json + docs/data/site.json
   |
   v
GitHub Pages
   |
   +-------------------------+
   |                         |
   v                         v
Portal web              App mobile
                           |
                     Capacitor 8
                       /       \
                  Android      iOS
                  WebView     WKWebView
                       \       /
                      Recursos nativos
                 Share · Preferences · Filesystem
                 Local Notifications · Firebase Messaging · Secure Storage
```

O script `scripts/sync-content.mjs` copia o conteúdo e as imagens de `docs/` para o bundle local do app. Em execução, o app busca a edição publicada. Sem rede, usa o cache persistente; para leitura offline garantida, salve a matéria desejada dentro do aplicativo.

## Estrutura

```text
mobile/
├── .gitignore
├── capacitor.config.json
├── package.json
├── vite.config.js
├── scripts/
│   ├── sync-content.mjs
│   ├── configure-android-fcm.mjs
│   ├── patch-ios-push.mjs
│   └── configure-ios-project.mjs
├── src/
│   ├── index.html
│   ├── main.js
│   ├── editor.js
│   ├── styles.css
│   └── public/assets/images/app-mark.svg
├── native/
│   ├── android/ic_bureau_launcher.xml
│   ├── android/ic_stat_bureau.xml
│   ├── android/README.md
│   └── ios/PrivacyInfo.xcprivacy
└── push/
    ├── README.md
    ├── schema.sql
    ├── worker.js
    └── wrangler.toml
```

As plataformas `android/`, `ios/` e `www/` são geradas por Capacitor/Vite e não são versionadas. Os workflows preparam as plataformas em seus próprios ambientes.

## Requisitos

- Node.js 22 ou superior.
- Android: Android Studio 2025.2.1+ e JDK 21.
- iOS: macOS com Xcode 26+.
- Capacitor 8: Android 7/API 24+ e iOS 15+.

## Instalação local

Na pasta `mobile/`:

```bash
npm install
npm run build
```

### Android

```bash
npx cap add android
npm run android:sync
npm run android:open
```

Para gerar APK debug manualmente:

```bash
cd android
./gradlew assembleDebug
```

Saída: `android/app/build/outputs/apk/debug/app-debug.apk`.

No Windows, use `gradlew.bat assembleDebug`. O APK debug é destinado a testes. Uma versão de loja exige build release, chave de assinatura e revisão dos requisitos da plataforma.

### iOS

Em macOS com Xcode:

```bash
npm run ios:add
npm run ios:sync
npm run ios:open
```

O workflow atual gera um pacote para **iOS Simulator**, sem assinatura. Isso não é um IPA para iPhone físico nem um pacote pronto para App Store. Para distribuição real é necessário configurar assinatura Apple, provisioning profile e certificados.

## Builds automatizados

Os workflows ficam em `.github/workflows/`:

| Workflow | Saída |
|---|---|
| `build-mobile-android.yml` | APK debug para teste, artifact com retenção de 14 dias |
| `build-mobile-ios-simulator.yml` | App para iOS Simulator em ZIP, sem assinatura |
| `notify-mobile-push.yml` | Envio de alertas para novas matérias, se o backend estiver configurado |

Os builds Android/iOS são disparados manualmente ou por mudanças em `mobile/**`, `docs/data/posts.json` e imagens de conteúdo. Para baixar os artefatos, abra [GitHub Actions](https://github.com/KaykyFerro/TheBullshitBureau/actions), selecione o workflow e baixe o artifact da execução concluída.

## Conteúdo, favoritos e offline

- `news-cache`: última lista de matérias recebida.
- `favorites`: slugs favoritos.
- `offline-slugs`: matérias guardadas no aparelho.
- Arquivos de matéria e capas: espaço privado do aplicativo.
- `reader-mode`: preferência de leitura.
- `notifications-enabled`: preferência de notificações.

Favoritos e matérias offline não exigem conta e não são sincronizados entre dispositivos.

## Notificações push

O cliente usa `@capacitor-firebase/messaging 8.6.0`. Para push remoto com o app fechado, é necessário configurar Firebase Cloud Messaging, chave APNs para iOS, Cloudflare D1/Worker e os secrets/variables descritos em [push/README.md](push/README.md).

Sem essa configuração, o push remoto fica inativo. Os demais recursos mobile continuam disponíveis. Notificações locais podem avisar sobre novas matérias detectadas durante uma sincronização, mas não substituem um push remoto em segundo plano.

## Redação diretamente no aplicativo

A aba **Redação** pode gravar matérias no repositório usando um fine-grained personal access token do GitHub:

1. Crie um token limitado ao repositório `KaykyFerro/TheBullshitBureau`.
2. Conceda `Contents: Read and write`; mantenha Metadata em Read-only.
3. Configure o token na tela de acesso editorial do app.
4. O token é guardado no Android Keystore ou iOS Keychain, via Secure Storage.
5. Crie/edite matérias e envie imagens para `docs/assets/images/uploads/`.

O token não deve ser commitado, enviado ao Worker ou incorporado ao bundle web. Revogue tokens antigos diretamente no GitHub.

## Privacidade e permissões

- Favoritos, cache e arquivos offline ficam no armazenamento privado do app.
- A permissão de notificações é solicitada quando o usuário escolhe ativar o recurso.
- O seletor de imagens acessa somente os arquivos selecionados.
- Localização, contatos e microfone não são solicitados.
- A credencial editorial utiliza armazenamento seguro do sistema operacional.

## Referências

- [Guia de push](push/README.md)
- [Guia Android nativo](native/android/README.md)
- [Capacitor Android](https://capacitorjs.com/docs/android)
- [Capacitor iOS](https://capacitorjs.com/docs/ios)
- [GitHub Actions](https://github.com/KaykyFerro/TheBullshitBureau/actions)
