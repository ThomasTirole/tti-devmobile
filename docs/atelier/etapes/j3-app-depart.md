# J3 – App de départ

**Jalon avec marge : mercredi 20 janvier.**

Avant d'attaquer les fonctionnalités, votre application doit **tourner sur un vrai téléphone** et **parler à Supabase**. C'est la base sur laquelle vous construirez tous les sprints.

Le J3 se fait en trois étapes. Si vous avez fini une étape en avance, passez à la suivante : vous pouvez commencer dès que votre pitch est prêt.

| Quand | Étape |
| --- | --- |
| dès le mercredi 23.12, puis lundi 11 et mardi 12.01 | 1. La base Supabase |
| mercredi 13 et jeudi 14.01 | 2. Le projet Ionic sur le téléphone |
| lundi 18 et mardi 19.01 | 3. L'app branchée sur Supabase |
| **mercredi 20.01** | **J3** |

::: tip Travail à deux
Chaque étape se partage selon votre répartition du J1 : chacun crée ses propres tables, ses règles et ses données de test, et chacun installe l'app sur son téléphone. Les deux membres doivent savoir expliquer toute la base.
:::

## 1. La base Supabase

Vous partez de votre [modèle de données](j2-conception.md#modele-de-donnees) et de votre tableau des droits d'accès du J2.

Le module aborde la persistance cloud le vendredi 15 janvier : d'ici là, c'est à vous de chercher dans la [documentation Supabase](https://supabase.com/docs), en particulier les pages [Tables](https://supabase.com/docs/guides/database/tables) et [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security).

### Les tables

- Créez toutes les tables de votre modèle, avec les bons types, les clés primaires et les clés étrangères.
- Les comptes sont gérés par Supabase (table `auth.users`). Votre table de profils y est reliée par l'identifiant (`uuid`), sans mot de passe.
- Écrivez le script de création dans un fichier `supabase/schema.sql` de votre repo, pour pouvoir recréer la base à tout moment.

### Les règles d'accès (RLS)

- Activez la RLS sur **toutes** les tables.
- Traduisez chaque ligne de votre tableau des droits en règles (policies). Une table avec la RLS activée et sans règle est inaccessible : c'est normal.
- Ajoutez les règles au fichier `supabase/schema.sql`.
- Testez chaque règle avec **deux comptes différents** : ce que l'un peut faire, ce que l'autre ne doit pas pouvoir faire. Notez vos tests dans un fichier `supabase/tests-rls.md` (action, compte utilisé, résultat attendu, résultat obtenu).

### L'authentification

- Activez la connexion par e-mail et mot de passe.
- Créez un profil automatiquement à l'inscription (trigger sur `auth.users`), ou décidez qui le crée et notez-le.

### Les données de test

- Écrivez un fichier `supabase/seed.sql` qui remplit la base avec des données réalistes : au moins deux comptes, et assez de lignes pour remplir vos écrans.
- Si votre app stocke des fichiers (photos, sons, images), créez le bucket Storage et ses règles d'accès.

## 2. Le projet Ionic sur le téléphone

Vous partez du **projet de départ** (Ionic 8, Vue, Capacitor 8.7, client Supabase prêt) : [télécharger devmobile-2627-starter.zip](/atelier/devmobile-2627-starter.zip). Lisez d'abord son `README`.

Votre repo `2627-devmobile-<nom-de-l-app>` existe déjà, vous y ajoutez le projet :

1. Clonez votre repo sur votre ordinateur (un seul membre).
2. Décompressez le ZIP et copiez **le contenu** du dossier `devmobile-2627-starter` à la racine de votre repo, fichiers cachés compris (`.gitignore`, `.env.example`). Si votre repo a déjà un `README`, gardez le vôtre et reprenez les infos utiles de celui du projet de départ.
3. Faites un premier commit sur `main` (`chore: projet de départ`) et poussez.
4. Créez la branche `develop` depuis `main` et poussez-la. L'autre membre clone ensuite le repo.
5. Chacun lance `npm install`, puis crée son propre fichier `.env`.
- Remplacez l'`appId` et le nom de l'app dans `capacitor.config.ts`, **avant** d'ajouter Android et iOS.
- Ajoutez Android et iOS, puis installez l'app sur **vos deux téléphones** (voir [Générer et installer une APK](../../tips-and-tricks/generate-install-apk.md) et [Tester son app sur iPhone](../../tips-and-tricks/tester-sur-iphone.md)).
- Vérifiez les versions : `npx cap --version` (8.5 minimum) et Ionic 8 dans `package.json`.
- **Testez vos plugins** : chacun installe son plugin principal (version `@latest-8`), l'appelle depuis une page de test et vérifie qu'il marche sur le téléphone. C'est le moment de découvrir les problèmes de permissions, pas au sprint 2.
- Mettez en place votre structure de pages et d'onglets selon vos wireframes, avec des pages vides.

## 3. L'app branchée sur Supabase

- Créez le fichier `.env` à partir de `.env.example`. Il ne doit **jamais** arriver sur GitHub.
- Mettez en place l'inscription, la connexion et la déconnexion.
- La session reste active quand on ferme et rouvre l'app.
- Les pages qui demandent un compte redirigent vers la connexion si l'utilisateur n'est pas connecté.
- Au moins un écran affiche des données réelles venant de Supabase (vos données de test).
- Vérifiez dans l'app ce que vous avez testé dans Supabase : avec deux comptes, chacun ne voit et ne modifie que ce qu'il a le droit.

## Le flux Git dès maintenant

- Une branche par tâche, une pull request vers `develop`, relue par l'autre membre (voir [Sprints de développement](sprints.md#le-flux-git)).
- Les tâches du J3 sont dans votre Kanban, attribuées à chacun.

## Si vous avez fini en avance

- Ajoutez le bandeau « hors ligne » avec `@capacitor/network`.
- Préparez le cache local de vos données avec `@capacitor/preferences`.
- Appliquez votre thème avec le générateur de couleurs Ionic.

Ne commencez pas les stories du sprint 1 avant d'avoir montré le J3 au formateur.

## Critères minimaux

- Le fichier `supabase/schema.sql` crée toutes les tables du modèle, avec la RLS activée et les règles d'accès.
- Le fichier `supabase/seed.sql` remplit la base avec au moins deux comptes et des données de test.
- Les règles d'accès ont été testées avec deux comptes, et les tests sont notés dans `supabase/tests-rls.md`.
- L'application s'installe et se lance sur un vrai téléphone, pour chaque membre.
- Chaque membre a testé son plugin principal sur son téléphone.
- Un utilisateur peut s'inscrire, se connecter et se déconnecter, et la session reste active.
- Au moins un écran affiche des données venant de Supabase.
- Le code est sur GitHub, sur la branche `develop`, et le fichier `.env` n'y est pas.
