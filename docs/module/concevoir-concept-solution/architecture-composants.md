# 🗃️ 2.3 Architecture et composants d'une application mobile

<iframe src="/slides/2-3-architecture-composants/" title="2.3 Architecture et composants" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/2-3-architecture-composants/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Expliquer **pourquoi** on organise le code d'une app en couches.
- Décrire ce qui tourne **sur le téléphone** et ce qui tourne **dans le cloud** dans une app Ionic Vue avec Supabase.
- Placer un morceau de code dans la bonne **couche** et le bon **dossier** (pages, composants, stores, composables, services).
- Dire quand utiliser un **store Pinia** et quand utiliser un **composable**.
- Identifier ce que l'architecture doit prendre en compte : **hors ligne**, **sécurité**, **limites du mobile**.

## 🧱 2.3.1 Pourquoi une architecture ?
Imaginez une app où tout le code est dans un seul fichier `HomePage.vue` : l'affichage, les clics, les appels à Supabase, le calcul des points, la gestion du réseau... Au début, ça marche. Puis :
- vous voulez corriger un bug : il faut relire 800 lignes pour le trouver ;
- vous voulez afficher les mêmes données sur un deuxième écran : vous copiez-collez le code, et vous avez maintenant deux bugs ;
- vous travaillez à deux : vous modifiez le même fichier en même temps, et Git vous montre des conflits partout.

**L'architecture**, c'est la façon d'organiser le code pour que chaque partie ait **un rôle clair**. Une app bien organisée est :
- **plus lisible** : on sait où chercher ;
- **plus facile à faire évoluer** : changer une partie ne casse pas tout le reste ;
- **plus facile à tester** : on peut vérifier une partie seule ;
- **plus facile à partager** : dans votre binôme de l'atelier, chacun peut travailler sur sa partie.

## 🌐 2.3.2 De l'écran au serveur
Une app mobile moderne n'est presque jamais seule : elle tourne **sur le téléphone**, mais elle échange avec un **backend** dans le cloud. Dans vos projets, ce backend, c'est **Supabase**.

![De l'écran au serveur](/2.3/ecran-serveur.svg)

| Où ? | Quoi | Exemples |
| --- | --- | --- |
| **Sur le téléphone** | L'interface, la logique de l'app, les données gardées en local, l'accès au matériel | Les écrans Ionic, les stores Pinia, Preferences ou SQLite (2.4), les plugins Capacitor (2.2) |
| **Dans le cloud** | Les comptes, les données partagées, les fichiers, les règles d'accès | Supabase Auth (2.5), la base PostgreSQL, Supabase Storage, les règles RLS |

L'app parle à Supabase par Internet, avec la **clé publique** du projet (la clé *publishable*). Cette clé peut être dans l'app : elle ne donne que les droits que les règles RLS autorisent. La **clé secrète**, elle, donne un accès complet à toutes les données : elle ne doit **jamais** se trouver dans l'app.

> **💬 Lien avec le 2.1**
>
> Le schéma est celui d'une app **hybride** : tout ce qui est « sur le téléphone » est du code web (Vue, Ionic) qui tourne dans une WebView, avec Capacitor pour accéder au matériel. Le côté cloud serait le même pour une app native ou cross-plateforme.

## 🧱 2.3.3 Les 3 couches d'une app
Sur le téléphone, le code s'organise presque toujours en **3 couches** :

| Couche | Son rôle | La question à se poser |
| --- | --- | --- |
| **Interface** | Afficher et réagir aux clics | Est-ce que ça affiche quelque chose ou réagit à une action de l'utilisateur ? |
| **Logique et état** | Décider quoi faire, garder l'état de l'app | Est-ce que ça décide (validation, règle, calcul) ou garde une information pour plusieurs écrans ? |
| **Données** | Lire et écrire les données | Est-ce que ça va chercher ou enregistre des données (Supabase, stockage local, fichier) ? |

La règle d'or : **ce qui affiche ≠ ce qui décide ≠ ce qui stocke**. Chaque couche ne parle qu'à sa voisine : l'interface ne parle jamais directement à Supabase.

::: details **💡 Exemple : mettre une carte en favori** {open}
Dans l'app de cartes des [exercices Supabase](/exercices/apprendre-supabase/setup-supabase) :
1. **Interface** : l'utilisateur touche l'étoile d'une carte dans la page. La page appelle `cardsStore.toggleFavorite(card.id)`.
2. **Logique et état** : le store Pinia inverse `is_favorite` et demande au service d'enregistrer le changement.
3. **Données** : le service envoie la mise à jour à Supabase.
4. Retour à l'**interface** : comme l'état du store a changé, Vue met l'étoile à jour tout seul, sur tous les écrans qui affichent cette carte.

La page ne sait pas **où** sont stockées les cartes. Si demain on garde aussi les cartes en local pour le hors ligne (2.4), seul le service change.
:::

## 📁 2.3.4 Dans un projet Ionic Vue
Dans vos projets, chaque couche a ses dossiers. C'est la structure utilisée dans les exercices du support :

| Dossier | Couche | Ce qu'on y met | Exemples des exercices |
| --- | --- | --- | --- |
| `views/` | Interface | Les pages (une par écran) | `HomePage.vue`, `Tab1Page.vue` |
| `components/` | Interface | Les morceaux d'interface réutilisables | Une carte, un bouton personnalisé |
| `stores/` | Logique et état | L'état partagé dans toute l'app (Pinia) | `authStore.ts`, `networkStore.ts`, `cardsStore.ts` |
| `composables/` | Logique | La logique réutilisable, souvent autour d'un plugin | `useHapticFeedback.ts`, `useMotionDetector.ts` |
| `services/` | Données | Les accès aux données : Supabase, SQLite, synchronisation | `cardsService.ts`, `sqliteService.ts`, `syncService.ts` |
| `lib/` | Données | Les outils créés une seule fois | `supabase.ts` (le client Supabase) |
| `types/` | Modèle | La forme des données en TypeScript | `Card.ts`, `OfflineAction.ts` |

::: tip **🧭 Où mettre ce code ?**
- Ça affiche ou ça réagit à un clic → `views/` ou `components/`
- Ça doit être connu de plusieurs écrans (l'utilisateur connecté, l'état du réseau) → `stores/`
- C'est une logique réutilisable, par exemple autour d'un capteur → `composables/`
- Ça parle à Supabase ou au stockage local → `services/`
:::

## 🔄 2.3.5 L'état de l'app : stores Pinia et composables
L'**état**, c'est tout ce qui peut changer pendant que l'app tourne : l'utilisateur connecté, la liste des cartes, le réseau disponible ou non, l'onglet actif...

Une partie de l'état ne concerne qu'**un seul écran** (le texte tapé dans un champ, une liste ouverte ou fermée) : une variable locale (`ref`) dans le composant suffit. D'autres informations doivent être **partagées** entre plusieurs écrans : c'est le rôle d'un **store**.

### 🍍 Pinia : l'état partagé
**Pinia** est la bibliothèque officielle de Vue pour l'état partagé, maintenue par l'équipe de Vue (l'ancienne, Vuex, ne reçoit plus de nouveautés). Un store Pinia contient :
- un **état** (`state`) : les données ;
- des **getters** : des valeurs calculées à partir de l'état (par ex. `isLoggedIn`) ;
- des **actions** : ce qu'on peut faire (se connecter, ajouter une carte).

> **💬 Exemple :** l'`authStore` des exercices garde l'utilisateur connecté. Le menu, la page de profil et le routeur lisent tous le même store : quand l'utilisateur se déconnecte, tous les écrans le savent immédiatement.

### 🧩 Les composables : la logique réutilisable
Un **composable** est une fonction Vue qui regroupe une logique réutilisable, avec son propre état. Par convention, son nom commence par `use`. Contrairement à un store, chaque composant qui l'utilise a **sa propre copie** de cet état.

> **💬 Exemple :** dans l'exercice [En route pour Ilum](/exercices/en-route-pour-ilum/intro), `useMotionDetector` enveloppe le plugin Motion de Capacitor et `useHapticFeedback` le plugin Haptics. La page du sabre laser les utilise sans savoir comment ils lisent les capteurs.

| | Store Pinia | Composable |
| --- | --- | --- |
| **Sert à** | Partager un état dans toute l'app | Réutiliser une logique |
| **L'état** | Un seul, partagé par tous les écrans | Une copie par composant qui l'utilise |
| **Exemples** | Utilisateur connecté, réseau, panier | Lire un capteur, faire vibrer, jouer un son |
| **Dossier** | `stores/` | `composables/` |

## ⚖️ 2.3.6 Ce que l'architecture doit prendre en compte
L'architecture ne se choisit pas au hasard : elle dépend des **fonctionnalités** de l'app et des **limites** du mobile. Trois questions à se poser au début d'un projet :

### 📶 L'app doit-elle marcher sans réseau ?
Dans le métro, en montagne, dans un sous-sol, le réseau disparaît. Si l'app doit continuer à fonctionner, il faut **garder des données sur le téléphone** et les **synchroniser** au retour du réseau. Ça ajoute une partie importante à la couche données : stockage local, file d'attente, synchronisation. C'est le sujet du **2.4**.

### 🔒 Qu'est-ce qui doit rester sur le serveur ?
Tout ce qui est dans l'app peut être lu par quelqu'un de motivé : on peut décompiler une app ou inspecter ses échanges réseau. Donc :
- **les secrets** (clé secrète Supabase, clés d'API payantes) restent sur le serveur ;
- **les règles de sécurité** (qui peut lire ou modifier quoi) sont vérifiées par le serveur, avec les **RLS** de Supabase. Un bouton caché dans l'interface ne protège rien.

C'est le lien avec le **2.5** (authentification) et avec l'exercice [Row Level Security](/exercices/apprendre-supabase/rls).

### 📱 Quelles limites du mobile ?
- **Réseau lent ou instable** : prévoir des chargements, des erreurs claires, et éviter de tout recharger à chaque écran.
- **Batterie** : ne pas interroger le serveur ou les capteurs sans arrêt (2.2).
- **Mises à jour lentes** : une nouvelle version de l'app passe par les stores, puis chaque utilisateur doit la mettre à jour. Une règle placée côté serveur se change tout de suite, pour tout le monde.

::: details **🎓 Pour aller plus loin : MVC, MVVM, Clean Architecture**
Ces noms désignent des façons classiques d'organiser les mêmes 3 couches. Ils viennent du web et du desktop, et on les retrouve sur Android, iOS, Flutter ou React Native.

- **MVC (Model – View – Controller)** : le *Controller* fait le lien entre l'interface (*View*) et les données (*Model*). Simple, mais le Controller a tendance à tout grossir.
- **MVVM (Model – View – ViewModel)** : le *ViewModel* garde l'état de l'écran, et l'interface se met à jour toute seule quand cet état change (*data binding*). C'est l'idée de Vue : les données réactives remplacent le code qui met l'écran à jour à la main. Un store Pinia joue un peu le rôle d'un ViewModel partagé.
- **Clean Architecture** : sépare encore plus finement, avec une couche *domaine* qui contient les règles métier, indépendante de l'interface et des données. Utile pour les gros projets à long terme, souvent trop lourde pour une petite app.

Le nom compte moins que le principe : **ce qui affiche ≠ ce qui décide ≠ ce qui stocke**.
:::

## 🔗 2.3.7 Références et ressources
- [Vue.js – Gestion de l'état (Pinia)](https://vuejs.org/guide/scaling-up/state-management)
- [Vue.js – Composables](https://vuejs.org/guide/reusability/composables)
- [Pinia – Documentation](https://pinia.vuejs.org)
- [Supabase – Clés d'API (publishable et secret)](https://supabase.com/docs/guides/api/api-keys)
- [Supabase – Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Android Developers – Guide de l'architecture d'une app](https://developer.android.com/topic/architecture)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Une app mobile se partage entre le **téléphone** (interface, logique, données locales, plugins) et le **cloud** (Supabase : comptes, base de données, fichiers, règles RLS). Sur le téléphone, on sépare **3 couches** : ce qui affiche, ce qui décide, ce qui stocke. Dans un projet Ionic Vue : `views/` et `components/` pour l'interface, `stores/` (Pinia) pour l'état partagé, `composables/` pour la logique réutilisable, `services/` et `lib/` pour les données. L'architecture dépend des besoins : le **hors ligne** ajoute du stockage local et de la synchronisation, la **sécurité** reste sur le serveur, et les **limites du mobile** (réseau, batterie, mises à jour) se prévoient dès le départ.
:::
