# 🪪 Donner une identité à son app

Le projet de départ s'appelle « Starter » et a l'identifiant `ch.divtec.starter`. Avant de l'installer sur un téléphone, votre app doit avoir **son** identité : un identifiant unique, un nom, une icône, un écran de démarrage et un numéro de version.

::: tip **🧑‍💻 L'ordre compte**
Réglez l'**identifiant** et le **nom** **avant** `npx cap add android` et `npx cap add ios`. Après, il faut les changer à la main à plusieurs endroits.
:::

## 1. L'identifiant de l'app (`appId`)
C'est le nom **unique** de votre app dans le monde entier : sur le Play Store, sur l'App Store et sur le téléphone. Il s'écrit à l'envers d'un nom de domaine :

```text
ch.divtec.pointeversparis
│  │      └─ le nom de votre app (minuscules, sans espace ni tiret)
│  └─ l'organisation
└─ le pays
```

| Plateforme | Nom officiel | Où il se trouve |
| --- | --- | --- |
| Capacitor | `appId` | `capacitor.config.ts` |
| Android | `applicationId` | `android/app/build.gradle` |
| iOS | *Bundle Identifier* | Xcode : TARGETS > App > General |

Réglez-le dans `capacitor.config.ts`, **avant** d'ajouter les plateformes :

```typescript
const config: CapacitorConfig = {
  appId: 'ch.divtec.pointeversparis',
  appName: 'Pointe vers Paris',
  webDir: 'dist',
}
```

::: warning **⚠️ Pourquoi pas `io.ionic.starter` ?**
Les modèles d'Ionic utilisent tous `io.ionic.starter`. Chez Apple, cet identifiant est **déjà pris** : Xcode refuse de signer l'app avec une erreur sur le *bundle identifier*. Et sur Android, deux apps avec le même identifiant **s'écrasent** l'une l'autre sur le téléphone.
:::

::: details **🛟 J'ai déjà fait `cap add`. Comment changer l'identifiant ?**
Le plus simple, si vous n'avez **rien modifié à la main** dans les dossiers `android/` et `ios/` :

```bash
# 1. Corrigez appId dans capacitor.config.ts, puis :
rm -rf android ios          # Windows : supprimez les deux dossiers à la main
npm run build
npx cap add android
npx cap add ios             # sur le Mac uniquement
```

Si vous avez des réglages natifs à garder (permissions, icônes...) :
- **Android** : changez `applicationId` dans `android/app/build.gradle`, puis *Build > Clean Project* dans Android Studio.
- **iOS** : changez le *Bundle Identifier* dans Xcode (TARGETS > App > General).
:::

## 2. Le nom affiché
C'est le nom sous l'icône, sur l'écran d'accueil. Court : une douzaine de caractères au maximum, sinon il est coupé (« Pointe vers… »).

| Plateforme | Où le changer après `cap add` |
| --- | --- |
| Capacitor | `appName` dans `capacitor.config.ts` (lu seulement au `cap add`) |
| Android | `android/app/src/main/res/values/strings.xml` : `app_name` et `title_activity_main` |
| iOS | Xcode : TARGETS > App > General > *Display Name* |

Changez aussi le `<title>` dans `index.html` : c'est le nom affiché dans le navigateur.

## 3. L'icône et l'écran de démarrage
Il faut des dizaines de tailles différentes (chaque téléphone, chaque densité d'écran). On ne les fait pas à la main : l'outil **`@capacitor/assets`** les génère à partir de quelques images.

**1. Préparez vos images** dans un dossier `assets/` à la racine du projet :

```text
assets/
├── icon-only.png          # l'icône complète, 1024 × 1024 px minimum
├── icon-foreground.png    # Android : le dessin seul, sur fond transparent
├── icon-background.png    # Android : le fond (une couleur unie suffit)
├── splash.png             # écran de démarrage, 2732 × 2732 px minimum
└── splash-dark.png        # la même chose pour le mode sombre
```

**2. Installez l'outil et générez :**

```bash
npm install @capacitor/assets --save-dev
npx capacitor-assets generate              # ou --android, --ios, --pwa pour une seule plateforme
```

**3. Synchronisez et relancez l'app** (`npm run sync`).

::: tip **🎨 Une bonne icône**
- **Simple et lisible** en tout petit : un seul symbole, pas de texte.
- **Rien d'important près des bords** : Android découpe l'icône en cercle, en carré arrondi ou en goutte selon le téléphone. Gardez le dessin au centre (environ les deux tiers de l'image).
- Testez-la sur l'écran d'accueil, entre les autres apps : se distingue-t-elle ?
:::

> **💬 L'écran de démarrage sur Android 12 et plus**
>
> Depuis Android 12, le système n'affiche plus une image plein écran au démarrage, mais **l'icône au centre sur un fond de couleur**. Votre `splash.png` sert surtout aux anciens Android et à iOS.

## 4. Le numéro de version
Chaque version publiée a **deux** numéros :

| | Pour qui | Android (`android/app/build.gradle`) | iOS (Xcode : TARGETS > App > General) |
| --- | --- | --- | --- |
| **Version** | Les utilisateurs : `1.2.0` | `versionName "1.2.0"` | *Version* |
| **Numéro de build** | Les stores : un entier qui **augmente à chaque envoi** | `versionCode 3` | *Build* |

On ne peut **jamais** envoyer deux fois le même numéro de build sur un store. Le numéro de version, lui, suit en général la règle *majeur.mineur.correctif* : `1.2.0` puis `1.2.1` pour une correction, `1.3.0` pour une nouvelle fonctionnalité.

## 5. La signature
Un téléphone n'installe que des apps **signées** : la signature prouve qui a fait l'app, et qu'elle n'a pas été modifiée.

| | Pendant le développement | Pour publier |
| --- | --- | --- |
| **Android** | Android Studio signe tout seul avec une clé de **debug** | Une clé à vous (*keystore*, fichier `.jks`), créée dans *Build > Generate Signed App Bundle or APK* |
| **iOS** | Votre *Team* gratuite (Apple ID), dans Xcode | Le programme Apple Developer (99 USD par an) |

::: warning **⚠️ La clé de publication Android**
Le fichier `.jks` et ses mots de passe ne vont **jamais** dans Git (ajoutez `*.jks` au `.gitignore`), et il ne faut **pas les perdre** : sans eux, impossible de publier une mise à jour de la même app. Rangez-les dans un gestionnaire de mots de passe.
:::

Pour la suite : [Générer et installer une APK](./generate-install-apk) et [Tester son app sur iPhone](./tester-sur-iphone). La publication sur les stores est au chapitre 4.

## Récapitulatif

| Quoi | Où | Quand |
| --- | --- | --- |
| Identifiant | `capacitor.config.ts` → `appId` | **Avant** `cap add` |
| Nom affiché | `capacitor.config.ts` → `appName`, et `index.html` | **Avant** `cap add` |
| Icône et démarrage | `assets/` + `npx capacitor-assets generate` | Dès que vous avez une icône, puis à chaque changement |
| Version | `build.gradle` (Android), Xcode (iOS) | À chaque version installée chez quelqu'un d'autre |
| Signature | Android Studio, Xcode | Automatique en développement ; clé à vous pour publier |

## Références
- [Capacitor – Splash screens et icônes](https://capacitorjs.com/docs/guides/splash-screens-and-icons)
- [Android – Configurer l'identifiant de l'app](https://developer.android.com/build/configure-app-module)
- [Android – Écrans de démarrage (Android 12+)](https://developer.android.com/develop/ui/views/launch/splash-screen)
- [Android – Signer son app](https://developer.android.com/studio/publish/app-signing)
- [Apple – Configurer l'identité de l'app](https://developer.apple.com/documentation/xcode/preparing-your-app-for-distribution)
