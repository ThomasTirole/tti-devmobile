# 🛠️ 3.1 Mise en place de l'environnement de développement

<iframe src="/slides/3-1-environnement/" title="3.1 Mise en place de l'environnement" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/3-1-environnement/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Installer et vérifier les outils du module : **Node.js**, un **IDE**, **Git**, **Android Studio** (et **Xcode** sur Mac).
- Connaître les **versions** utilisées cette année, et pourquoi on n'installe pas toujours la dernière.
- Lancer le **projet de départ** dans le navigateur et le voir comme sur un téléphone.
- Comprendre la **structure** d'un projet Ionic Vue + Capacitor.
- Savoir quel outil sert à quoi : le **navigateur**, l'**émulateur**, le **vrai téléphone**.

## 🧰 3.1.1 Les outils
| Outil | À quoi il sert | Obligatoire ? |
| --- | --- | --- |
| **Node.js** (avec npm) | Installer les dépendances, lancer le serveur de développement, compiler | Oui |
| **Un IDE** (WebStorm ou VS Code) | Écrire le code, avec l'aide de TypeScript (3.2) | Oui |
| **Git** | Versionner, travailler à deux (Git flow de l'atelier) | Oui |
| **Android Studio** | Compiler l'app Android, émulateur, installer sur un téléphone Android | Oui, dès qu'on passe au téléphone |
| **Xcode** (Mac uniquement) | Compiler l'app iOS, simulateur, installer sur un iPhone | Sur le Mac de l'atelier |
| **Ionic CLI** | Outil en ligne de commande d'Ionic | Facultatif cette année (voir 3.1.2) |

> **💬 Pas de Mac ?**
>
> Une app iOS ne se compile que sur un Mac, avec Xcode. Ce n'est pas un problème pour apprendre : on travaille dans le navigateur et sur Android, et on passe par le Mac de l'atelier pour l'iPhone (Trucs et astuces : [Tester son app sur iPhone](/tips-and-tricks/tester-sur-iphone)).

## 📌 3.1.2 Les versions de cette année
Le monde mobile bouge vite : en 2026, **Ionic 9** (août) et **Capacitor 9** (fin novembre) sont sortis. Pourtant, cette année, on reste sur la **version 8** :

| Outil | Version du module 26-27 | Pourquoi |
| --- | --- | --- |
| **Node.js** | 22 ou plus récent (24 LTS recommandée) | Capacitor 8 demande Node 22 minimum |
| **Ionic** | 8.x | Stable, toute la documentation du module est écrite pour lui |
| **Capacitor** | 8.x, **8.5 minimum** | Les plugins de la communauté sont prêts pour la 8 ; avant 8.5, l'app iOS reste sur un écran noir avec Xcode 26 |
| **Vue** | 3.5 (avec Pinia 3 et Vue Router 4) | |
| **Android Studio** | Otter (2025.2.1) ou plus récent | Minimum demandé par Capacitor 8 |
| **Xcode** | 26 ou plus récent | Minimum demandé par Capacitor 8, et par l'App Store |

::: warning **⚠️ Toujours préciser la version d'un plugin**
`npm install @capacitor/camera` installe la **dernière** version, donc la 9, qui refuse de fonctionner avec un projet en Capacitor 8. On précise toujours la version 8 :

```bash
npm install @capacitor/camera@latest-8
npx cap sync
```
:::

::: tip **🧑‍💻 Pourquoi ne pas prendre la dernière version ?**
Une nouvelle version majeure casse souvent des choses : il faut attendre que les plugins, la documentation et les tutoriels suivent. En entreprise aussi, on choisit une version **stable**, on la **fige**, et on la met à jour à un moment prévu. C'est exactement ce que fait le module.
:::

Pour la même raison, on n'utilise pas `ionic start` cette année : il crée maintenant un projet **Ionic 9**. On part du **projet de départ** du module (3.1.4).

## 🔧 3.1.3 Installer et vérifier
1. Installez **Node.js** en version **LTS** depuis [nodejs.org](https://nodejs.org/).
2. Installez **Git** (déjà présent sur les postes de l'école) et votre **IDE**.
3. Vérifiez dans un terminal :

::: code-group
```bash [Terminal]
node -v
npm -v
git --version
```

```bash [Exemple de résultat]
v24.12.0
11.6.2
git version 2.52.0
```
:::

> Si `node -v` affiche une version **inférieure à 22**, mettez Node à jour avant de continuer : sinon, les commandes Capacitor échoueront avec une erreur de version.

4. **Android Studio** : installez-le depuis [developer.android.com/studio](https://developer.android.com/studio), ouvrez-le une première fois et laissez-le télécharger le SDK Android. On s'en servira au chapitre 3.7 et dans l'atelier.

## 📦 3.1.4 Le projet de départ
Le module et l'atelier partent du même projet, déjà configuré en Ionic 8, Capacitor 8.7, Pinia et Supabase :

<a href="/atelier/devmobile-2627-starter.zip" download style="display:inline-block;padding:12px 22px;background:linear-gradient(90deg,#4f46e5,#4f46f9);color:#ffffff;text-decoration:none;border-radius:12px;border:0;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger le projet de départ (ZIP)</a>

```bash
cd devmobile-2627-starter
npm install            # installe les dépendances (dossier node_modules)
cp .env.example .env   # sous Windows : copy .env.example .env
npm run dev            # lance le serveur de développement
```

Le terminal affiche une adresse comme `http://localhost:5173` : ouvrez-la dans le navigateur. L'app s'affiche avec trois onglets, et elle se **recharge toute seule** à chaque fois que vous enregistrez un fichier.

::: details **🤔 Et le fichier `.env` ?**
Il contient l'adresse de votre projet Supabase et la clé **publishable** (2.3). Pour l'instant, vous pouvez le laisser tel quel : l'app démarre quand même, et l'écran d'accueil indique que Supabase n'est pas configuré. Il ne doit **jamais** être commité (il est dans `.gitignore`).
:::

### Voir l'app comme sur un téléphone
Dans le navigateur, ouvrez les outils de développement (**F12**), puis le **mode appareil** (icône téléphone / tablette, ou **Ctrl+Maj+M**). Choisissez un modèle (iPhone, Pixel...) et **rechargez la page** : Ionic adapte son style à iOS ou à Android selon l'appareil simulé.

## 🗂️ 3.1.5 Anatomie du projet
```text
devmobile-2627-starter/
├─ src/
│  ├─ views/               # les pages (une par écran)
│  ├─ components/          # composants réutilisables
│  ├─ stores/              # état partagé (Pinia)
│  ├─ composables/         # logique réutilisable (useXxx)
│  ├─ services/            # accès aux données
│  ├─ lib/supabase.ts      # le client Supabase unique
│  ├─ types/               # types TypeScript des tables
│  ├─ router/index.ts      # les routes et les onglets
│  ├─ theme/variables.css  # le thème (couleurs Ionic)
│  ├─ App.vue              # le composant racine
│  └─ main.ts              # le point d'entrée : Vue, Ionic, Pinia, router
├─ capacitor.config.ts     # appId et nom de l'app (avant d'ajouter Android et iOS !)
├─ .env.example            # modèle du fichier .env
├─ package.json            # dépendances et scripts (dev, build, sync)
└─ vite.config.ts          # configuration de Vite (le serveur de développement)
```

C'est la structure en trois couches du chapitre 2.3 : **ce qui affiche** (`views`, `components`), **ce qui décide** (`stores`, `composables`), **ce qui stocke** (`services`, `lib`).

Les dossiers `android/` et `ios/` n'existent pas encore : ils sont créés par `npx cap add android` et `npx cap add ios` (chapitre 3.7).

| Script | Ce qu'il fait |
| --- | --- |
| `npm run dev` | Serveur de développement dans le navigateur, avec rechargement automatique |
| `npm run build` | Vérifie le TypeScript et compile l'app dans `dist/` |
| `npm run sync` | `build` puis copie l'app dans les projets Android et iOS (`npx cap sync`) |

## 📱 3.1.6 Navigateur, émulateur ou vrai téléphone ?
| Où tester | Pour quoi | Limites |
| --- | --- | --- |
| **Navigateur** (`npm run dev`) | 90 % du développement : écrans, navigation, données | Pas de vrais capteurs, la plupart des plugins Capacitor ne font rien |
| **Émulateur** Android / **simulateur** iOS | Tester l'app native, différentes tailles d'écran | Lent, capteurs simulés, pas de NFC ni de vraie caméra |
| **Vrai téléphone** | Capteurs, caméra, performances, gestes, l'app « pour de vrai » | Il faut compiler et installer (3.7) |

> **💬 La bonne habitude**
>
> On développe dans le navigateur, et on teste **régulièrement** sur un vrai téléphone : une fois par fonctionnalité terminée, pas seulement la veille du rendu.

## 🧩 3.1.7 Activité : valider votre environnement
**Objectif :** chacun a un environnement qui fonctionne avant la fin de la leçon.

1. Vérifiez `node -v` (22 ou plus) et `git --version`.
2. Téléchargez le projet de départ, `npm install`, `npm run dev`.
3. Ouvrez `src/views/AccueilPage.vue` et changez le titre de la page.
4. Vérifiez que le navigateur se met à jour tout seul.
5. Passez en mode appareil (F12), choisissez un iPhone puis un Pixel : qu'est-ce qui change dans le style ?
6. Lancez `npm run build` : il doit se terminer **sans erreur**.

> ✅ Si les six étapes passent, votre environnement est prêt pour la suite du module et pour le J3 de l'atelier.

::: details **🛟 Les erreurs les plus fréquentes**
| Message | Cause | Solution |
| --- | --- | --- |
| `npm : commande introuvable` | Node.js pas installé, ou terminal ouvert avant l'installation | Installer Node, puis rouvrir le terminal |
| `EBADENGINE` ou `Unsupported engine` | Node trop ancien | Installer Node 22 ou plus récent |
| `ERESOLVE could not resolve` en ajoutant un plugin | Plugin en version 9 dans un projet en 8 | Ajouter `@latest-8` à la commande |
| `Port 5173 is already in use` | Un autre `npm run dev` tourne déjà | Fermer l'autre terminal, ou utiliser l'adresse proposée |
:::

## 🔗 3.1.8 Références
- [Capacitor – Environment Setup (v8)](https://capacitorjs.com/docs/v8/getting-started/environment-setup)
- [Capacitor – Mise à jour vers Capacitor 8](https://capacitorjs.com/docs/v8/updating/8-0)
- [Ionic Vue – Vue d'ensemble](https://ionicframework.com/docs/vue/overview)
- [Node.js – Téléchargement](https://nodejs.org/)
- [Android Studio](https://developer.android.com/studio)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Il faut Node.js (22 ou plus), un IDE, Git, Android Studio, et Xcode sur Mac pour l'iPhone. Cette année, on reste en **Ionic 8** et **Capacitor 8** (8.5 minimum), même si la version 9 est sortie : on fige une version stable, et on installe toujours les plugins avec `@latest-8`. On part du **projet de départ** (`npm install`, `npm run dev`) plutôt que d'`ionic start`, qui crée un projet Ionic 9. On développe dans le navigateur en mode appareil, et on teste régulièrement sur un vrai téléphone.
:::
