# Tester son app sur iPhone

Pour installer votre application sur un iPhone, il faut un **Mac avec Xcode**. À l'atelier, utilisez le Mac de l'atelier. Un **compte Apple gratuit** suffit pour tester sur votre propre téléphone, le programme Apple Developer payant (99 USD par an) n'est nécessaire que pour publier sur l'App Store ou distribuer l'app à d'autres personnes.

## Prérequis

- Un Mac avec **Xcode 26** ou plus récent.
- Votre projet en **Capacitor 8.5 minimum**. Vérifiez avec `npx cap --version`.
- Un iPhone et son câble USB.
- Un compte Apple (gratuit).

::: danger Capacitor 8.5 minimum
Avec un projet en Capacitor 8.0 à 8.4, l'application se compile, mais reste sur un **écran noir** sur l'iPhone, ou se ferme dès qu'on l'ouvre. Explication en bas de page.
:::

## 1. Préparer le projet

Avant toute chose, choisissez l'identifiant de votre application (`appId`) dans `capacitor.config.ts`. Il doit être unique chez Apple : l'identifiant par défaut `io.ionic.starter` est déjà pris.

```ts
const config: CapacitorConfig = {
  appId: 'ch.divtec.monapp', // remplacez monapp par le nom de votre app
  appName: 'Mon App',
  webDir: 'dist',
};
```

Puis, dans le dossier du projet :

```bash
npm install @capacitor/ios@8
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
```

Xcode s'ouvre. Dans la liste des fichiers à gauche, vous devez voir `SceneDelegate.swift` à côté de `AppDelegate.swift`. S'il manque, votre version de Capacitor est trop ancienne.

::: tip Changer l'appId plus tard
Le dossier `ios/` est créé une seule fois, au `cap add ios`. Si vous changez l'`appId` après, supprimez le dossier `ios/` et refaites `npx cap add ios`.
:::

## 2. Brancher l'iPhone

1. Branchez l'iPhone au Mac avec le câble.
2. Sur l'iPhone, répondez **Se fier** à la question « Se fier à cet ordinateur ? » et entrez votre code.
3. Activez le **Mode développeur** : Réglages > Confidentialité et sécurité > Mode développeur. L'iPhone redémarre, puis confirmez à nouveau. Si l'option n'apparaît pas, elle s'affiche après avoir branché l'iPhone et ouvert Xcode une première fois.

## 3. Configurer la signature

Apple n'installe que des applications signées. Xcode s'en occupe pour vous :

1. Dans la colonne de gauche, cliquez sur le dossier bleu **App**, tout en haut.
2. Au centre, sous **TARGETS**, sélectionnez **App**.
3. Ouvrez l'onglet **Signing & Capabilities**.
4. Cochez **Automatically manage signing**.
5. Dans **Team**, choisissez votre équipe. Si la liste est vide, choisissez **Add an Account** et connectez-vous avec votre compte Apple : une équipe « Personal Team » est créée.

Si une erreur rouge apparaît sous **Bundle Identifier**, l'identifiant est déjà pris : changez l'`appId` (étape 1).

À refaire à chaque fois que le dossier `ios/` est régénéré.

## 4. Nettoyer et lancer

1. Attendez que Xcode ait fini de télécharger les paquets (barre de progression en haut de la fenêtre).
2. Menu **Product > Clean Build Folder** (Maj+Cmd+K). Xcode supprime les fichiers déjà compilés qu'il garde en cache et recompile tout à partir de vos sources. Faites-le après un `cap sync`, une mise à jour de version ou un nouveau dossier `ios/` : sinon Xcode peut réutiliser des restes de l'ancienne version.
3. Ouvrez la console : **Maj+Cmd+Y**. C'est là que s'affichent les erreurs.
4. En haut de la fenêtre, choisissez votre iPhone comme appareil cible.
5. Cliquez sur **Run** (le bouton triangle, ou Cmd+R).

## 5. Approuver le développeur

Au premier lancement, l'iPhone refuse d'ouvrir l'application : le développeur n'est pas encore approuvé.

1. Sur l'iPhone : Réglages > Général > **VPN et gestion de l'appareil**.
2. Touchez votre compte Apple, puis **Approuver**.
3. Relancez l'application, depuis Xcode ou depuis son icône.

## Les limites du compte gratuit

- L'application **expire au bout de 7 jours** : relancez-la depuis Xcode pour la réinstaller. Pensez-y avant une démo.
- **3 applications au maximum** installées de cette façon sur un même iPhone.
- Pas de TestFlight, pas de publication sur l'App Store, pas de notifications push.

## En cas de problème

| Symptôme | Cause habituelle |
| --- | --- |
| Écran noir, ou l'app se ferme dès l'ouverture | Capacitor plus ancien que 8.5 (voir ci-dessous) |
| Erreur rouge sous Bundle Identifier | `appId` déjà utilisé par quelqu'un d'autre |
| « Développeur non approuvé » | Étape 5 pas encore faite |
| L'iPhone n'apparaît pas dans Xcode | Câble, « Se fier » pas accepté ou Mode développeur désactivé |
| Écran blanc | `npm run build` oublié avant le `cap sync`, ou variables `.env` manquantes |

Pour comprendre un plantage, **lancez toujours l'app depuis Xcode** : si vous l'ouvrez depuis son icône, rien ne s'affiche dans la console.

## Pourquoi Capacitor 8.5 minimum ?

Une application iOS a deux parties :

- **l'AppDelegate** gère l'application dans son ensemble : démarrage, passage en arrière-plan, fermeture ;
- **la fenêtre** affiche le contenu. Chez Capacitor, c'est la WebView qui charge votre application Ionic.

Depuis iOS 13, une application peut ouvrir plusieurs fenêtres (deux fois la même app côte à côte sur iPad, par exemple). Apple a donc confié la gestion des fenêtres à une nouvelle classe, la **SceneDelegate**. Pendant des années, les anciennes applications sans SceneDelegate ont été tolérées. Avec Xcode 26 et le SDK iOS 26, c'est devenu **obligatoire** : une application compilée sans SceneDelegate est refusée au lancement. Dans la console, on voit :

```
Application failed to launch: UIScene life cycle is required for apps built with this SDK.
```

Capacitor n'a ajouté la SceneDelegate à son modèle de projet iOS qu'à partir de la **version 8.5**. Avec une version plus ancienne, l'application n'a pas de fenêtre : elle se ferme quand on l'ouvre depuis son icône, et reste sur un écran noir quand on la lance depuis Xcode.

Mettre Capacitor à jour ne suffit pas : le dossier `ios/` est créé **une seule fois**, au `cap add ios`, à partir du modèle de la version installée à ce moment-là. `cap sync` ne fait ensuite que copier votre application web et brancher les plugins, il ne touche pas au code natif. Il faut donc :

```bash
npm install @capacitor/core@8 @capacitor/ios@8 @capacitor/android@8
npm install -D @capacitor/cli@8
npx cap --version   # doit afficher 8.5 ou plus
rm -rf ios
npm run build
npx cap add ios
npx cap sync ios
```
