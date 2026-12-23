# ☁️ 2.6 Persistance cloud et Backend-as-a-Service (BaaS)

<iframe src="/slides/2-6-persistance-cloud-baas/" title="2.6 Persistance cloud et BaaS" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/2-6-persistance-cloud-baas/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Expliquer ce qu'un **backend dans le cloud** apporte à une app mobile, et ce qu'est un **BaaS**.
- Associer un besoin de l'app à la bonne **brique de Supabase** : base de données, authentification, stockage de fichiers, temps réel, fonctions serveur.
- Transformer des **droits d'accès en phrases** en **règles RLS**.
- Choisir le bon **mode temps réel** (changements de la base, Broadcast, Presence).
- Choisir une **région** et un **plan** en connaissant leurs limites, et comparer Supabase avec Firebase et Appwrite.

## 🤔 2.6.1 Pourquoi un backend dans le cloud ?
Au chapitre 2.4, l'app gardait ses données **sur le téléphone**. C'est indispensable pour la vitesse et le hors ligne, mais ça ne suffit pas :

| Ce que le téléphone seul ne sait pas faire | Exemple |
| --- | --- |
| **Partager** des données entre utilisateurs | Le classement de tous les joueurs de la ville |
| **Retrouver** ses données sur un autre appareil | Se connecter sur sa tablette et retrouver ses quêtes |
| **Sauvegarder** en cas de perte ou de casse | Changer de téléphone sans tout perdre |
| **Vérifier** qui est qui | Un compte, un mot de passe, une session (2.5) |
| **Garder un secret** | Une clé d'API payante, une règle anti-triche |

Pour tout cela, il faut un **backend** : un serveur avec une base de données, une API, des comptes utilisateurs et des règles d'accès.

::: details **💡 Exemple concret :** {open}
Dans l'app de cartes des exercices, les cartes sont dans SQLite pour s'afficher tout de suite, et dans Supabase pour être sauvegardées et retrouvées sur un autre appareil. Le local et le cloud ne s'opposent pas : ils se complètent (2.4.7).
:::

## 🏭 2.6.2 Qu'est-ce qu'un BaaS ?
Un **Backend-as-a-Service** est un backend **prêt à l'emploi**, hébergé dans le cloud. Au lieu de coder une API et d'installer un serveur, on crée un projet, on décrit ses tables, et on obtient tout de suite une base de données, une API, des comptes utilisateurs et un stockage de fichiers.

![Backend maison ou BaaS](/2.6/backend-maison-vs-baas.svg)

**Ce qu'on y gagne :**
- **Du temps** : pas de serveur à installer, à mettre à jour, à sauvegarder.
- **De la sécurité de base** : mots de passe, jetons, chiffrement des connexions sont gérés par des spécialistes.
- **Une montée en charge** gérée par le fournisseur.

**Ce qui reste à faire :**
- Les **règles d'accès** : qui a le droit de lire et d'écrire quoi (2.6.4). Le BaaS fournit l'outil, pas les règles.
- La **logique propre à l'app** : calculer des points, vérifier un QR code, envoyer un e-mail.

**Les limites :**
- **Dépendance au fournisseur** : changer de BaaS plus tard demande du travail (moins avec Supabase, qui repose sur PostgreSQL, une base standard).
- **Coûts** qui grandissent avec le nombre d'utilisateurs et de données.
- **Données hébergées ailleurs** : il faut savoir **où** (2.6.6), surtout pour des données personnelles (nLPD, 2.2).

## 🧱 2.6.3 Les cinq briques de Supabase
Supabase est le BaaS utilisé dans le module et l'atelier. Il est **open source** et construit autour de **PostgreSQL**. Un projet Supabase contient cinq briques :

| Brique | À quoi ça sert | Exemple dans une app de chasse au trésor |
| --- | --- | --- |
| **Database** | Les tables PostgreSQL, avec une **API générée automatiquement** pour chaque table | La liste des quêtes, les scores |
| **Auth** | Les comptes, la connexion, les sessions (2.5) | Créer un compte, se connecter avec Google |
| **Storage** | Les fichiers, rangés dans des **buckets** | Les photos de validation, les avatars |
| **Realtime** | Être prévenu **tout de suite** quand quelque chose change | Le classement qui bouge pendant un événement |
| **Edge Functions** | Du code **côté serveur**, en TypeScript | Vérifier un QR code sans que le joueur puisse tricher |

Dans l'app, tout passe par le même client `supabase` (celui de `lib/supabase.ts`, 2.3) :

```typescript
// Database : lire et écrire dans une table
const { data: quetes } = await supabase.from('quests').select('*').order('points', { ascending: false })
await supabase.from('scores').insert({ quest_id: 42, points: 30 })

// Storage : envoyer un fichier dans un bucket
await supabase.storage.from('photos').upload(`${user.id}/quete-42.jpg`, photo, { contentType: 'image/jpeg' })

// Edge Functions : appeler du code qui tourne sur le serveur
const { data } = await supabase.functions.invoke('valider-qr', { body: { code: 'CQ-42-XYZ' } })
```

::: tip **🧑‍💻 Quand faut-il une Edge Function ?**
Dès que le code doit rester **secret** ou **impossible à truquer** : une clé d'API payante (météo, paiement), un calcul de points, l'envoi d'une notification. Tout ce qui est dans l'app peut être lu et modifié par un utilisateur curieux ; ce qui est dans une Edge Function, non.
:::

## 🛡️ 2.6.4 Les règles d'accès : des phrases aux règles RLS
Avec Supabase, l'app parle **directement** à la base de données, avec la clé *publishable* (2.3). Ce qui protège les données, ce sont les règles **RLS** (*Row Level Security*) : pour chaque table, PostgreSQL vérifie à chaque requête si l'utilisateur a le droit de voir ou de modifier **chaque ligne**.

On commence toujours par écrire les règles **en phrases**, comme au J2 de l'atelier :

| Table | Lire | Ajouter | Modifier | Supprimer |
| --- | --- | --- | --- | --- |
| `quests` | Tout le monde | Personne (depuis l'app) | Personne | Personne |
| `scores` | Tout le monde | Le joueur, pour lui-même | Personne | Personne |
| `profiles` | Les joueurs connectés | Le joueur, pour lui-même | Le joueur, son propre profil | Personne |

Puis on traduit chaque case en une **policy** SQL :

```sql
-- 1. Activer RLS : sans règle, plus rien ne passe
alter table scores enable row level security;

-- 2. « Lire : tout le monde »
create policy "Tout le monde lit les scores"
on scores for select
using (true);

-- 3. « Ajouter : le joueur, pour lui-même »
create policy "Le joueur ajoute ses propres scores"
on scores for insert to authenticated
with check (user_id = auth.uid());
```

Comment lire une policy :

| Mot-clé | Ce qu'il dit |
| --- | --- |
| `for select` / `insert` / `update` / `delete` | Quelle action : lire, ajouter, modifier, supprimer |
| `to authenticated` | Pour qui : seulement les utilisateurs connectés (sans `to` : tout le monde) |
| `using (...)` | Quelles lignes existantes on a le droit de **voir ou toucher** |
| `with check (...)` | Quelles nouvelles valeurs on a le droit d'**écrire** |
| `auth.uid()` | L'identifiant de l'utilisateur connecté, lu dans son jeton (2.5) |

::: warning **⚠️ Les trois pièges classiques**
- **RLS désactivée** : avec la clé publishable, n'importe qui peut lire et modifier toute la table. Supabase affiche un avertissement dans le tableau de bord : il ne faut jamais l'ignorer.
- **RLS activée sans aucune policy** : plus rien ne passe, même pour vous. L'app affiche une liste vide, sans erreur.
- **« Personne » ne veut pas dire « une policy qui refuse »** : il suffit de **ne pas créer** de policy pour cette action.
:::

Les fichiers de Storage suivent le même principe : des policies sur les buckets, par exemple « chaque joueur ne peut envoyer des photos que dans son propre dossier ».

> **💬 Dans les exercices**
>
> L'exercice [Row Level Security](/exercices/apprendre-supabase/rls) met en place ces règles pas à pas sur l'app de cartes.

## ⚡ 2.6.5 Le temps réel
Normalement, l'app **demande** les données (« donne-moi le classement »). Avec le temps réel, c'est le serveur qui **prévient** l'app dès que quelque chose change, par une connexion qui reste ouverte (*WebSocket*).

Supabase Realtime propose trois modes :

| Mode | Ce qu'il fait | Gardé dans la base ? | Exemple |
| --- | --- | --- | --- |
| **Changements de la base** (*Postgres Changes*) | Prévient quand une ligne est ajoutée, modifiée ou supprimée | Oui | Le classement se met à jour quand un score est ajouté |
| **Broadcast** | Envoie un message à tous ceux qui écoutent le même canal | Non, il passe et disparaît | « Untel tape un message... », une réaction rapide |
| **Presence** | Partage qui est connecté en ce moment | Non | Les membres de l'équipe en ligne sur la carte |

```typescript
// Écouter les nouveaux scores pour mettre le classement à jour
const canal = supabase
  .channel('classement')
  .on('postgres_changes', { event: 'INSERT', schema: 'public', table: 'scores' }, (payload) => {
    classementStore.ajouter(payload.new)
  })
  .subscribe()

// En quittant l'écran : fermer le canal
supabase.removeChannel(canal)
```

Ce qu'il faut savoir :
- Pour les changements de la base, il faut **activer le temps réel sur la table** (dans le tableau de bord). Les **règles RLS s'appliquent** : un joueur ne reçoit que les lignes qu'il a le droit de lire.
- Une connexion ouverte consomme de la **batterie** et du réseau : on n'écoute que sur l'écran qui en a besoin, et on **ferme le canal** en le quittant.
- Hors ligne, on ne reçoit rien. Au retour du réseau, on recharge les données une fois (2.4.7) avant de réécouter.

## 🌍 2.6.6 Région, plan gratuit et clés
### Où sont les données ?
À la création d'un projet Supabase, on choisit une **région**. La base, les comptes et les fichiers y sont hébergés, et **on ne peut plus changer de région ensuite**. Pour des utilisateurs en Suisse, **Zurich** (`eu-central-2`) est disponible ; c'est le plus proche, et ça simplifie la question de la protection des données (nLPD, 2.2).

### Le plan gratuit
Il suffit pour apprendre et pour les projets de l'atelier, mais il a des limites à connaître :

| Limite | Plan gratuit |
| --- | --- |
| Projets actifs | 2 au maximum |
| Inactivité | Le projet est **mis en pause après une semaine sans activité** (on le réveille depuis le tableau de bord) |
| Base de données | 500 Mo par projet |
| Fichiers (Storage) | 1 Go |
| Utilisateurs actifs | 50 000 par mois |
| Sauvegardes automatiques | Non |

::: tip **🧑‍💻 Conseil pour l'atelier**
Avant une démo ou une revue de sprint après les vacances, ouvrez votre projet Supabase la veille : s'il est en pause, le réveiller prend quelques minutes.
:::

### Les deux clés (rappel du 2.3)
- La clé **publishable** va dans l'app (`.env`) : elle ne donne que ce que les règles RLS autorisent.
- La clé **secrète** contourne RLS : elle ne sort **jamais** du serveur (Edge Functions, scripts d'administration).

## ⚖️ 2.6.7 Supabase, Firebase et les autres
Supabase n'est pas le seul BaaS. Les plus connus :

| | **Supabase** | **Firebase** (Google) | **Appwrite** |
| --- | --- | --- | --- |
| Base de données | PostgreSQL (SQL, tables, relations) | Firestore (NoSQL, documents et collections) ; SQL Connect pour PostgreSQL | Tables (TablesDB) ou documents |
| Règles d'accès | RLS en SQL | *Security Rules* (langage propre à Firebase) | Permissions par table et par ligne |
| Temps réel | Oui | Oui, historiquement son point fort | Oui |
| Open source, auto-hébergeable | Oui | Non | Oui |
| Points forts | SQL standard, relations, une seule base pour tout | Très répandu, nombreux services (analytics, notifications) | Simple, auto-hébergeable |

Comment choisir :
- Des données **structurées et liées** (joueurs, quêtes, scores) : une base **SQL** comme Supabase est naturelle.
- Des données **très variables** ou une app déjà dans l'écosystème Google : **Firebase**.
- Un hébergement **chez soi** obligatoire (école, entreprise) : **Supabase** ou **Appwrite** auto-hébergés.

> **💬 Pourquoi Supabase dans le module ?**
>
> Parce qu'il repose sur du **SQL** et sur **PostgreSQL**, des standards que vous retrouverez partout, et que ses règles d'accès s'écrivent en SQL. Ce que vous apprenez ici n'est pas enfermé dans un seul produit.

## 🔄 2.6.8 Local et cloud ensemble
Le chapitre 2.4 a posé le principe : **l'écran lit le local, le cloud sauvegarde et synchronise**. Avec un BaaS, le cycle complet devient :

1. L'app affiche les données de **SQLite** tout de suite.
2. Si le réseau répond, elle demande les nouveautés à **Supabase** et met SQLite à jour.
3. Les actions de l'utilisateur vont **d'abord en local**, puis à Supabase ; hors ligne, elles attendent dans la **file d'attente**.
4. Les **règles RLS** vérifient chaque envoi : une action refusée par le serveur doit être signalée à l'utilisateur, pas oubliée.
5. Le **temps réel** peut prévenir l'app des changements faits ailleurs (autre appareil, autre joueur).

Les détails (file d'attente, conflits, Wi-Fi « connecté » sans Internet) sont dans le [chapitre 2.4](./persistance-scenarios-offline) (section 2.4.7) et dans l'exercice [Synchronisation](/exercices/apprendre-supabase/synchronisation/sync).

## 🧩 2.6.9 Activité – Mission CityQuest, épisode 2 : en ligne !
**3 groupes de 2 et 1 groupe de 3**, comme au 2.4. Tous les groupes font la manche 1 ; pour la manche 2, chaque groupe reçoit **une** table et la présente à la classe.

La fiche de groupe se remplit sur l'ordinateur, en PDF ou en Word :

<a href="/2.6/fiche-cityquest-en-ligne.pdf" target="_blank" rel="noopener" style="display:inline-block;padding:12px 22px;background:linear-gradient(90deg,#4f46e5,#4f46f9);color:#ffffff;text-decoration:none;border-radius:12px;border:0;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Voir la fiche</a>
<a href="/2.6/fiche-cityquest-en-ligne.pdf" download="Fiche-cityquest-en-ligne.pdf" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;text-decoration:none;border-radius:12px;border:2px solid #4f46e5;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger la fiche (PDF à remplir)</a>
<a href="/2.6/fiche-cityquest-en-ligne.docx" download="Fiche-cityquest-en-ligne.docx" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;text-decoration:none;border-radius:12px;border:2px solid #4f46e5;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger la fiche à remplir (Word)</a>

::: details **🌇 CityQuest passe en ligne** {open}
L'app **CityQuest** du chapitre 2.4 grandit : la ville organise un **grand événement** d'un week-end. Les joueurs jouent **par équipes**, avec un **classement en direct** et un **chat d'équipe**. L'équipe de développement a choisi **Supabase**.
:::

### Manche 1 – Quelle brique ? (tous les groupes, 12 minutes)
Pour chaque besoin, choisissez la ou les briques : **Database** · **Auth** · **Storage** · **Realtime** · **Edge Function** · **Rien dans le cloud**. Justifiez en une phrase.

1. Créer un compte et se connecter
2. La liste des quêtes de la ville, la même pour tous les joueurs
3. Les photos de validation des quêtes
4. Le classement qui bouge en direct pendant l'événement
5. Voir quels membres de son équipe sont en ligne en ce moment
6. Envoyer un e-mail de bienvenue après l'inscription
7. Vérifier qu'un QR code scanné est valide, sans que le joueur puisse tricher
8. Le profil du joueur : pseudo et avatar
9. Le thème sombre de l'app
10. Afficher la météo grâce à un service payant (avec une clé d'API)
11. Les messages du chat d'équipe
12. « Untel est en train d'écrire... » dans le chat

### Manche 2 – Les règles (une table par groupe, 10 minutes)
Pour votre table, remplissez le tableau des droits (**Lire · Ajouter · Modifier · Supprimer**) en phrases, puis écrivez **une** de vos règles en SQL (une policy).

1. **`quests`** : les quêtes de la ville (titre, énigme, position, points).
2. **`scores`** : une ligne par quête réussie (joueur, quête, points, date).
3. **`profiles`** : le profil de chaque joueur (pseudo, avatar, équipe).
4. **`team_messages`** (groupe de 3) : les messages du chat, visibles seulement par l'équipe.

> **🏆 Mise en commun**
>
> Chaque groupe présente sa table en 2 minutes. Les autres groupes jouent les **tricheurs** : ils cherchent comment contourner les règles (« et si je mets le `user_id` de quelqu'un d'autre ? »).

## 🔗 2.6.10 Références et ressources
- [Supabase – Documentation](https://supabase.com/docs)
- [Supabase – Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase – Storage](https://supabase.com/docs/guides/storage)
- [Supabase – Realtime](https://supabase.com/docs/guides/realtime)
- [Supabase – Edge Functions](https://supabase.com/docs/guides/functions)
- [Supabase – Régions](https://supabase.com/docs/guides/platform/regions)
- [Supabase – Tarifs](https://supabase.com/pricing)
- [Firebase – Documentation](https://firebase.google.com/docs)
- [Appwrite – Databases](https://appwrite.io/docs/products/databases)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Le téléphone seul ne sait pas partager, sauvegarder, vérifier une identité ni garder un secret : il faut un **backend**. Un **BaaS** comme Supabase le fournit tout prêt : **Database** (avec une API automatique), **Auth**, **Storage**, **Realtime** et **Edge Functions** (le code secret ou anti-triche). Ce qui reste à faire : les **règles d'accès**, écrites d'abord en phrases puis en **policies RLS** (`using`, `with check`, `auth.uid()`) ; sans RLS, la clé publishable ouvre tout. Le **temps réel** a trois modes : changements de la base, Broadcast, Presence ; on ferme le canal en quittant l'écran. On choisit la **région** une fois pour toutes (Zurich pour la Suisse) et on connaît les limites du **plan gratuit** (pause après une semaine). Firebase et Appwrite sont des alternatives ; Supabase a l'avantage du SQL standard.
:::
