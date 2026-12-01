<div align="center">
  <img src="assets/brand/README-banner.svg" alt="The Bullshit Bureau — A verdade acima da ideologia" width="100%">

  <br>

  <a href="https://kaykyferro.github.io/The-Bullshit-Bureau/"><img src="https://img.shields.io/badge/JORNAL-ONLINE-7d2522?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Jornal online"></a>
  <a href="https://github.com/KaykyFerro/TheBullshitBureau"><img src="https://img.shields.io/badge/REPOSITÓRIO-GITHUB-24201c?style=for-the-badge&logo=github&logoColor=white" alt="Repositório GitHub"></a>
  <img src="https://img.shields.io/badge/PORTAL-HTML%20%7C%20CSS%20%7C%20JS-355e55?style=for-the-badge" alt="Portal web">
  <img src="https://img.shields.io/badge/MOBILE-CAPACITOR%208-315b91?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor 8">

  <h1>The Bullshit Bureau</h1>
  <p><strong>A verdade acima da ideologia.</strong></p>
  <p>Jornalismo independente, fatos, análises e contexto.</p>

  <a href="https://kaykyferro.github.io/The-Bullshit-Bureau/"><strong>LER O JORNAL ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://app.pagescms.org/">ACESSAR REDAÇÃO</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KaykyFerro/TheBullshitBureau/actions">BUILDS MOBILE</a>
</div>

---

## Sobre o projeto

O **The Bullshit Bureau** é um jornal digital independente com identidade visual inspirada na imprensa tradicional. A proposta editorial é apresentar informação com contexto, identificar a diferença entre notícia, análise e opinião, indicar fontes e corrigir erros de forma transparente.

O repositório reúne três partes conectadas:

- **Portal web:** site estático em HTML, CSS e JavaScript, publicado pelo GitHub Pages.
- **Redação editorial:** Pages CMS integrado ao GitHub, que edita as publicações e as imagens diretamente no repositório.
- **Aplicativo mobile:** Android e iOS com Capacitor 8 e Vite, consumindo o mesmo conteúdo editorial do portal.

<blockquote>
  O slogan é um compromisso de método, não uma alegação de infalibilidade. A proposta é questionar todos os lados e deixar claro o que é fato, interpretação ou opinião.
</blockquote>

## Acessos

| Recurso | Endereço |
|---|---|
| Jornal publicado | [kaykyferro.github.io/The-Bullshit-Bureau](https://kaykyferro.github.io/The-Bullshit-Bureau/) |
| Repositório | [KaykyFerro/TheBullshitBureau](https://github.com/KaykyFerro/TheBullshitBureau) |
| CMS editorial | [Pages CMS](https://app.pagescms.org/) |
| Builds Android/iOS | [GitHub Actions](https://github.com/KaykyFerro/TheBullshitBureau/actions) |

## Conteúdo editorial

As matérias são armazenadas em `docs/data/posts.json`, e as informações gerais do jornal ficam em `docs/data/site.json`.

<sub>Estado do conteúdo no JSON da branch main: 6 publicações com status <code>published</code> e nenhum rascunho.</sub>

### Editorias

| Valor no JSON | Nome exibido |
|---|---|
| `noticias` | Notícias |
| `artigos` | Artigos & análises |
| `editoriais` | Editorial |
| `opiniao` | Opinião |

### Funcionalidades do portal

- Capa com manchete principal e chamadas secundárias.
- Listagem das últimas publicações e navegação por editoria.
- Categorias geradas a partir das matérias disponíveis.
- Busca por título, linha fina, resumo, categoria, autor e conteúdo.
- Página individual de matéria com autoria, data, capa, créditos e licença da imagem quando cadastrados.
- Sugestões de leitura relacionadas à categoria.
- Página institucional Sobre e página 404.
- Metadados para compartilhamento, sitemap, robots.txt e layout responsivo.
- Sanitização do HTML editorial antes de renderizar o conteúdo.

## Aplicativo Android e iOS

O app usa **Capacitor 8.6.0**, **Vite 8.3.5** e os plugins nativos do Capacitor. A versão declarada em `mobile/package.json` é **1.1.2**.

| Recurso | Implementação |
|---|---|
| Leitura conectada | Sincronização do JSON publicado no GitHub Pages |
| Favoritos | Preferences no armazenamento local |
| Leitura offline | Filesystem na área privada do aplicativo |
| Modo leitura | Preferência persistida |
| Compartilhamento | Folha nativa do sistema via Capacitor Share |
| Notificações locais | Local Notifications |
| Push remoto | Firebase Messaging, Cloudflare Worker, D1 e workflow GitHub Actions, quando configurados |
| Redação mobile | Editor que grava matérias e imagens no repositório GitHub |

O app não mantém uma segunda base editorial. Ele sincroniza o mesmo conteúdo que alimenta o portal. Favoritos, cache e matérias salvas offline ficam no aparelho e não são sincronizados entre dispositivos.

**Push remoto é opcional:** o cliente e o fluxo de envio estão preparados, mas exigem configuração de Firebase, APNs para iOS, Cloudflare Worker/D1 e secrets/variables no GitHub. Sem essa infraestrutura, a leitura, os favoritos, o compartilhamento e o modo offline continuam disponíveis.

Consulte o [README mobile](mobile/README.md), o guia [Android nativo](mobile/native/android/README.md) e o guia de [push](mobile/push/README.md).

## Arquitetura

```mermaid
flowchart TD
    CMS["Pages CMS"] -->|"Commit em main"| DATA["docs/data/posts.json<br/>docs/data/site.json"]
    DATA --> WEB["GitHub Pages<br/>Portal estático"]
    DATA --> SYNC["Script sync-content.mjs"]
    SYNC --> VITE["Vite + Capacitor"]
    VITE --> AND["Android"]
    VITE --> IOS["iOS"]
    AND --> LOCAL["Cache, favoritos e offline"]
    IOS --> LOCAL
    AND --> FCM["Firebase Messaging"]
    IOS --> FCM
    FCM -. "tokens / push opcional" .-> WORKER["Cloudflare Worker + D1"]
    GH["GitHub Actions"] -. "nova matéria publicada" .-> WORKER
```

O fluxo editorial permanece simples: o Pages CMS grava JSON e imagens no GitHub; o GitHub Pages publica o portal; o app sincroniza a mesma edição. O Worker/D1 são separados e guardam tokens técnicos de instalação, não o conteúdo jornalístico.

## Tecnologias

| Área | Tecnologias |
|---|---|
| Portal | HTML5, CSS3, JavaScript |
| Conteúdo | JSON |
| CMS | Pages CMS |
| Hospedagem | GitHub Pages |
| Mobile | Capacitor 8.6, Vite 8.3 |
| Plugins mobile | Preferences, Filesystem, Share, Local Notifications, Firebase Messaging, Secure Storage |
| Push opcional | Firebase Cloud Messaging, Cloudflare Workers, Cloudflare D1 |
| Automação | GitHub Actions |
| Versionamento | Git e GitHub |

## Estrutura do repositório

```text
TheBullshitBureau/
├── .github/workflows/
│   ├── build-mobile-android.yml
│   ├── build-mobile-ios-simulator.yml
│   └── notify-mobile-push.yml
├── assets/brand/
│   └── README-banner.svg
├── docs/
│   ├── assets/css/newspaper.css
│   ├── assets/js/newspaper.js
│   ├── assets/images/
│   ├── data/posts.json
│   ├── data/site.json
│   ├── index.html
│   └── 404.html
├── mobile/
│   ├── native/android/
│   ├── native/ios/
│   ├── push/
│   ├── scripts/
│   ├── src/
│   ├── package.json
│   └── capacitor.config.json
├── .pages.yml
├── index.html
├── README.md
└── robots.txt / sitemap.xml
```

### Arquivos importantes

| Arquivo | Responsabilidade |
|---|---|
| `.pages.yml` | Coleções, campos editoriais e upload de imagens do Pages CMS |
| `index.html` | Entrada do GitHub Pages, que carrega o portal em `docs/` |
| `docs/index.html` | Estrutura do jornal |
| `docs/assets/css/newspaper.css` | Visual de jornal impresso e responsividade |
| `docs/assets/js/newspaper.js` | Carregamento, navegação, busca e renderização |
| `docs/data/posts.json` | Publicações e metadados editoriais |
| `docs/data/site.json` | Nome, slogan e descrição |
| `mobile/src/main.js` | Interface mobile, leitura, cache e notificações |
| `mobile/src/editor.js` | Redação dentro do app |
| `mobile/scripts/sync-content.mjs` | Conteúdo do portal para o bundle mobile |
| `mobile/push/worker.js` | Registro de tokens e envio FCM |
| `mobile/push/schema.sql` | Estrutura da tabela técnica D1 |
| `.github/workflows/build-mobile-android.yml` | APK Android de depuração |
| `.github/workflows/build-mobile-ios-simulator.yml` | App para simulador iOS, sem assinatura |
| `.github/workflows/notify-mobile-push.yml` | Identifica novas matérias publicadas e aciona o Worker, se configurado |

As plataformas nativas `mobile/android/` e `mobile/ios/`, o bundle `mobile/www/` e `node_modules/` são gerados durante os builds e não são versionados.

## Fluxo editorial

1. A redação cria ou edita uma publicação no Pages CMS.
2. O CMS grava `docs/data/posts.json` e, quando necessário, as imagens em `docs/assets/images/uploads/`.
3. O GitHub Pages publica a alteração a partir da branch `main`.
4. O app busca a edição atualizada e salva cache local.
5. Se a infraestrutura de push estiver configurada, o workflow identifica slugs que passaram a publicados e solicita notificações remotas.

### Campos principais de uma matéria

| Campo | Finalidade |
|---|---|
| `title` / `slug` | Manchete e identificador da URL |
| `subtitle` / `excerpt` | Linha fina e resumo |
| `section` / `category` | Editoria e assunto |
| `author` / `publishedAt` | Autoria e data |
| `status` | `draft` ou `published` |
| `featured` | Define a manchete principal |
| `cover` / `coverAlt` | Imagem de capa e texto alternativo |
| `coverCredit`, `coverCreditUrl`, `coverLicenseUrl` | Crédito e atribuição da imagem |
| `body` | Corpo editorial em HTML |

Apenas matérias com `status: "published"` são exibidas no portal. Mantenha um único item com `featured: true` para evitar disputa pela manchete principal.

## Executar o portal localmente

O portal não precisa de Node.js, npm ou processo de build. Na raiz do repositório:

```bash
python -m http.server 8000
```

Abra [http://localhost:8000](http://localhost:8000). A página inicial na raiz carrega os arquivos de `docs/`.

## Editar conteúdo

1. Acesse [Pages CMS](https://app.pagescms.org/) com a conta GitHub autorizada.
2. Abra o repositório `KaykyFerro/TheBullshitBureau` na branch `main`.
3. Use a coleção **Publicações** para editar `docs/data/posts.json`.
4. Use **Identidade do jornal** para editar `docs/data/site.json`.
5. Salve o conteúdo; o GitHub Pages publica automaticamente.

O CMS depende das permissões do GitHub. Não compartilhe tokens pessoais ou credenciais editoriais.

## Builds mobile

Os workflows ficam na aba [GitHub Actions](https://github.com/KaykyFerro/TheBullshitBureau/actions) e também podem ser iniciados manualmente.

| Workflow | Artefato | Observação |
|---|---|---|
| Build Android APK | `the-bullshit-bureau-android-debug` | APK debug para testes, retenção de 14 dias |
| Build iOS Simulator | `the-bullshit-bureau-ios-simulator` | ZIP de app para simulador, sem assinatura; não é IPA para iPhone físico |
| Notify new stories | Sem artefato | Só envia push quando Worker e secrets estão configurados |

### Requisitos de desenvolvimento mobile

- Node.js 22 ou superior.
- Android: JDK 21 e Android Studio 2025.2.1 ou superior.
- iOS: macOS com Xcode 26 ou superior.
- Capacitor 8: Android 7/API 24 ou superior e iOS 15 ou superior.

No diretório `mobile/`:

```bash
npm install
npm run build
```

Para Android, use `npm run android:sync` e `npm run android:open`. Para iOS, em um Mac, use `npm run ios:add`, `npm run ios:sync` e `npm run ios:open`. Os guias específicos explicam assinatura, Firebase e builds.

## Privacidade e segurança

- O portal público é estático e não possui backend editorial próprio.
- O CMS grava no GitHub usando a autorização da conta conectada.
- O token editorial usado pelo app é armazenado em Secure Storage nativo e não deve ser embutido em builds ou commits.
- Favoritos, cache e matérias offline ficam no armazenamento privado do app.
- O D1 do push guarda somente token FCM, plataforma e datas técnicas.
- Chaves Firebase, chave APNs, conta de serviço e segredo do Worker devem permanecer em secrets/ambiente, nunca no repositório.
- O envio remoto exige autenticação Bearer no endpoint `/notify`.
- O conteúdo HTML editorial é sanitizado antes de ser inserido no portal.

## SEO, acessibilidade e compatibilidade

O portal inclui idioma `pt-BR`, metadados Open Graph, URL canônica, sitemap, robots.txt, links com proteção para novas abas, texto alternativo de imagens, link para pular ao conteúdo e layout responsivo. O HTML de matérias passa por uma lista permitida de tags e atributos antes de ser renderizado.

## Licença

Este repositório não contém um arquivo `LICENSE` no momento. Portanto, o código próprio não declara uma licença de uso, modificação ou redistribuição. Dependências, plugins, serviços e fontes mantêm seus próprios termos e licenças.

---

<div align="center">
  <p><strong>THE BULLSHIT BUREAU</strong></p>
  <sub>A verdade acima da ideologia. · Informação pede contexto.</sub>
</div>
