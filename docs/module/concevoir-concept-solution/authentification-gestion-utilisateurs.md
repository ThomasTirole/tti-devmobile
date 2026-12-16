# 🔐 2.5 Authentification et gestion des utilisateurs

<iframe src="/slides/2-5-authentification/" title="2.5 Authentification et gestion des utilisateurs" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/2-5-authentification/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Distinguer **authentification**, **autorisation** et **gestion des utilisateurs**.
- Comparer les **méthodes de connexion** actuelles : mot de passe, lien magique, Google et Apple, passkeys, biométrie.
- Expliquer ce qu'est une **session** : jeton d'accès, jeton de rafraîchissement, expiration.
- Choisir **où garder la session** sur le téléphone, et pourquoi le stockage sécurisé est préférable.
- Expliquer pourquoi l'**autorisation se décide sur le serveur** (règles RLS de Supabase).

## 🤔 2.5.1 Qui est l'utilisateur, et qu'a-t-il le droit de faire ?
Dès qu'une app affiche des **données personnelles** (des cartes, des notes, un historique), elle doit savoir **qui** l'utilise. Sinon, tout le monde verrait tout.

Trois notions à ne pas mélanger :

| Notion | Question | Exemple |
| --- | --- | --- |
| **Authentification** | Qui êtes-vous ? | « Vous êtes bien Thomas : le mot de passe est correct. » |
| **Autorisation** | Avez-vous le droit ? | « Thomas peut modifier ses cartes, pas celles des autres. » |
| **Gestion des utilisateurs** | Comment vivent les comptes ? | Créer un compte, confirmer l'e-mail, changer de mot de passe, supprimer son compte |

Sur mobile, il y a une attente en plus : l'utilisateur veut **rester connecté**. Il se connecte une fois, puis l'app doit le reconnaître pendant des jours ou des semaines, même sans réseau.

::: details **💡 Exemple concret :** {open}
Dans l'app de cartes des exercices, Léa et Hugo utilisent la même app et la même base Supabase. Léa ne voit que ses cartes, Hugo que les siennes. L'**authentification** dit qui est connecté ; l'**autorisation** (les règles RLS) filtre les cartes.
:::

## 🔑 2.5.2 Les méthodes de connexion
### E-mail et mot de passe
La méthode la plus connue. Le serveur ne garde jamais le mot de passe en clair, seulement une **empreinte** (*hash*).
- **+** universelle, aucun compte externe nécessaire.
- **−** mots de passe faibles ou réutilisés, oublis, risque d'hameçonnage (*phishing*).

### Lien magique ou code par e-mail
L'utilisateur donne son e-mail et reçoit un **lien** ou un **code à 6 chiffres** (*OTP*, mot de passe à usage unique).
- **+** pas de mot de passe à retenir.
- **−** il faut quitter l'app pour ouvrir ses e-mails ; un lien doit ensuite rouvrir l'app (*deep link*), ce qui demande de la configuration.

### Se connecter avec Google ou Apple
L'app délègue la connexion à un **fournisseur d'identité** (protocoles OAuth 2.0 et OpenID Connect). Le fournisseur vérifie l'identité, puis renvoie une preuve à l'app.
- **+** très rapide, l'utilisateur est déjà connecté sur son téléphone.
- **−** on dépend d'un acteur externe, et certains utilisateurs refusent de lier leur compte Google ou Apple.

::: info **💬 Règle de l'App Store (4.8)**
Si une app iOS propose une connexion via un service tiers ou social (Google, Facebook...), Apple exige aussi une **option équivalente** qui respecte la vie privée : ne collecter que le nom et l'e-mail, permettre de **masquer son e-mail**, et ne pas suivre l'utilisateur pour la publicité sans son accord. « Se connecter avec Apple » remplit ces conditions. Il y a des exceptions (par exemple une app qui n'utilise que les comptes de l'entreprise) : on y reviendra au chapitre publication.
:::

### Passkeys
Une **passkey** remplace le mot de passe par une **paire de clés** : la clé privée reste sur le téléphone (protégée par Face ID, l'empreinte ou le code), la clé publique est sur le serveur. Pour se connecter, l'utilisateur pose juste son doigt ou son visage.
- **+** rien à retenir, rien à voler sur le serveur, **impossible à hameçonner** : la passkey ne fonctionne que sur le vrai site ou la vraie app.
- **−** encore récent : Supabase Auth propose les passkeys en **version bêta** depuis mai 2026, et dans une app Capacitor il faut souvent un plugin natif pour les utiliser.

### Biométrie : un verrou, pas un compte
Face ID ou l'empreinte digitale ne disent **pas au serveur** qui est l'utilisateur. Ils servent à **déverrouiller sur le téléphone** quelque chose qui existe déjà : une session, ou une passkey.

> **💬 Exemple :**
>
> Une app bancaire demande le mot de passe la première fois, puis Face ID à chaque ouverture. Face ID ne remplace pas le compte : il protège la session déjà enregistrée sur le téléphone.

### En résumé

| Méthode | Simplicité pour l'utilisateur | Sécurité | Mise en place |
| --- | --- | --- | --- |
| E-mail + mot de passe | Moyenne | Dépend du mot de passe | Simple (c'est celle des exercices) |
| Lien magique / code | Bonne | Bonne | Moyenne (e-mails, deep links) |
| Google / Apple | Très bonne | Bonne | Moyenne (configuration chez le fournisseur) |
| Passkey | Très bonne | Très bonne | Plus complexe pour l'instant |

## 🎫 2.5.3 La session : jetons et expiration
Après la connexion, l'utilisateur ne renvoie pas son mot de passe à chaque requête. Le serveur lui donne une **session**, faite de deux jetons :

| Jeton | Rôle | Durée |
| --- | --- | --- |
| **Jeton d'accès** (*access token*, un JWT) | Prouver l'identité à chaque requête | Courte : 1 heure par défaut chez Supabase |
| **Jeton de rafraîchissement** (*refresh token*) | Obtenir un nouveau jeton d'accès sans se reconnecter | Longue, utilisable une seule fois |

Le jeton d'accès voyage dans l'en-tête de chaque requête :

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Un **JWT** (*JSON Web Token*) contient des informations lisibles (l'identifiant de l'utilisateur, la date d'expiration...) et une **signature** : si quelqu'un modifie le contenu, la signature ne correspond plus et le serveur le refuse.

![La vie d'une session](/2.5/vie-session.svg)

Avec Supabase, presque tout est automatique : `supabase-js` **garde la session**, **rafraîchit** le jeton avant qu'il expire, et prévient l'app à chaque changement avec `onAuthStateChange` (c'est ce que fait l'`authStore` de l'exercice [Authentification](/exercices/apprendre-supabase/authentification)).

## 🛡️ 2.5.4 Où garder la session sur le téléphone ?
La session doit **survivre à la fermeture de l'app**, donc être stockée. Mais un jeton volé permet de se faire passer pour l'utilisateur : il faut le ranger avec soin.

| Où ? | Persistant ? | Chiffré ? | Verdict |
| --- | --- | --- | --- |
| `localStorage` de la WebView | Pas garanti : le système peut le vider (2.4) | Non | À éviter en production |
| Capacitor Preferences | Oui | Non | Acceptable pour apprendre, pas pour une vraie app |
| **Stockage sécurisé** (Keychain iOS, Keystore Android) | Oui | Oui, par le système | **Recommandé** |

Par défaut, `supabase-js` garde la session dans le `localStorage`. On peut lui donner un autre rangement avec l'option `auth.storage`. Il suffit d'un objet avec trois fonctions : `getItem`, `setItem`, `removeItem`.

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js'
import { Preferences } from '@capacitor/preferences'

const sessionStorage = {
  getItem: async (key: string) => (await Preferences.get({ key })).value,
  setItem: async (key: string, value: string) => { await Preferences.set({ key, value }) },
  removeItem: async (key: string) => { await Preferences.remove({ key }) },
}

export const supabase = createClient(url, key, {
  auth: {
    storage: sessionStorage,  // au lieu de localStorage
    persistSession: true,     // garder la session
    autoRefreshToken: true,   // rafraîchir avant l'expiration
  },
})
```

Pour une vraie app, on remplace Preferences par un **plugin de stockage sécurisé**, qui range les données dans le Keychain (iOS) ou le Keystore (Android). Par exemple `@aparajita/capacitor-secure-storage` (gratuit, version 8 pour Capacitor 8 : `npm install @aparajita/capacitor-secure-storage@8`) ; il existe aussi des solutions payantes plus complètes (Capawesome, Ionic).

::: warning **⚠️ Ce qu'on ne stocke jamais sur le téléphone**
- Le **mot de passe** de l'utilisateur (on garde la session, pas le mot de passe).
- La **clé secrète** de Supabase (voir 2.3) : seule la clé *publishable* va dans l'app.
:::

## 🚦 2.5.5 L'autorisation se décide sur le serveur
L'app peut cacher un bouton « Supprimer » aux utilisateurs qui n'en ont pas le droit. C'est bien pour l'interface, mais ce **n'est pas une sécurité** : n'importe qui peut récupérer la clé *publishable* dans l'app et envoyer ses propres requêtes à Supabase.

La vraie protection est **sur le serveur**. Avec Supabase, ce sont les règles **RLS** (*Row Level Security*) : à chaque requête, PostgreSQL lit l'identité dans le jeton (`auth.uid()`) et ne laisse passer que les lignes autorisées.

```sql
-- Chaque utilisateur ne voit que ses propres cartes
create policy "Select own cards"
on cards for select
using (user_id = auth.uid());
```

> **💬 Dans les exercices**
>
> C'est l'objet de l'exercice [Row Level Security](/exercices/apprendre-supabase/rls). Sans RLS, la clé publishable donne accès à toutes les données de la table.

## 📲 2.5.6 Une stratégie robuste sur mobile
1. **Au démarrage** : l'app regarde s'il y a une session enregistrée. Oui : on affiche directement l'accueil. Non : écran de connexion.
2. **Hors ligne** : on **ne déconnecte pas** l'utilisateur parce que le réseau a disparu. Il continue avec ses données locales (2.4), le rafraîchissement se fera au retour du réseau.
3. **Jeton expiré** : l'app le rafraîchit automatiquement, l'utilisateur ne voit rien.
4. **Rafraîchissement refusé** (mot de passe changé ailleurs, compte supprimé...) : **déconnexion propre**. On efface la session et les données locales de ce compte, et on affiche un message clair : « Votre session a expiré, veuillez vous reconnecter. »
5. **Déconnexion volontaire** : même nettoyage, pour que le prochain utilisateur du téléphone ne voie rien.

::: tip **📝 À retenir**
Une bonne app mobile garde une session **stable** (on ne se reconnecte pas tous les jours), **sécurisée** (stockage sécurisé, autorisation sur le serveur) et **tolérante au hors ligne**. Les services comme Supabase Auth font la plus grande partie du travail.
:::

## ☁️ 2.5.7 Les services d'authentification
On ne code presque plus jamais son propre système de connexion : c'est difficile à faire de façon sûre. On utilise un service spécialisé.

| Service | En bref | Idéal pour |
| --- | --- | --- |
| **Supabase Auth** | Open source, lié à la base PostgreSQL et aux règles RLS. E-mail, liens magiques, Google, Apple, passkeys (bêta) | Les projets du module et de l'atelier |
| **Firebase Authentication** | Service de Google, très répandu, connexion par SMS possible | Apps déjà construites sur Firebase |
| **Auth0, Clerk...** | Spécialistes de l'identité : connexion unique d'entreprise (SSO), rôles avancés | Entreprises, apps avec beaucoup de types d'utilisateurs |

## 🔗 2.5.8 Références et ressources
- [Supabase – Authentification](https://supabase.com/docs/guides/auth)
- [Supabase – Passkeys](https://supabase.com/docs/guides/auth/passkeys)
- [Supabase – Options du client (auth.storage)](https://supabase.com/docs/reference/javascript/initializing)
- [Supabase – Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Apple – App Review Guidelines, 4.8 Login Services](https://developer.apple.com/app-store/review/guidelines/#login-services)
- [passkeys.dev – Ressources sur les passkeys](https://passkeys.dev)
- [Capacitor – Stockage des données](https://capacitorjs.com/docs/guides/storage)
- [OWASP – Mobile Application Security](https://mas.owasp.org)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
L'**authentification** dit qui est l'utilisateur, l'**autorisation** dit ce qu'il a le droit de faire. On se connecte par mot de passe, lien magique, Google / Apple (sur iOS, avec une option respectueuse de la vie privée) ou **passkey** ; la biométrie ne fait que déverrouiller sur le téléphone. Après la connexion, l'app reçoit une **session** : un jeton d'accès court et un jeton de rafraîchissement. On la garde de préférence dans le **stockage sécurisé** (Keychain / Keystore), jamais le mot de passe ni la clé secrète. L'**autorisation se décide sur le serveur** avec les règles RLS. Sur mobile, la session doit rester stable, survivre au hors ligne et se terminer proprement.
:::
