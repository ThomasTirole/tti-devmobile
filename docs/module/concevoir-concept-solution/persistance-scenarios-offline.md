# 💾 2.4 Persistance et scénarios offline

<iframe src="/slides/2-4-persistance-offline/" title="2.4 Persistance et scénarios offline" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/2-4-persistance-offline/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Expliquer **pourquoi** une app mobile garde des données sur le téléphone.
- Choisir le bon **rangement** pour une donnée : clé-valeur, base locale, fichiers ou stockage sécurisé.
- Utiliser les bons outils dans un projet **Ionic / Capacitor** : Preferences, SQLite, Filesystem.
- Choisir une **stratégie de lecture** (cache d'abord, réseau d'abord, ou les deux).
- Décrire un scénario **offline-first** : écrire en local, mettre en file, synchroniser, gérer les conflits.

## 🤔 2.4.1 Pourquoi garder des données sur le téléphone ?
Un téléphone n'est pas toujours connecté : tunnel, ascenseur, parking souterrain, train, zone rurale, mode avion... Et même avec du réseau, la connexion peut être **lente**.

Pourtant, l'utilisateur s'attend à ce que l'app :
- **s'ouvre tout de suite**, sans écran blanc ;
- **se souvienne** de ses réglages et de sa connexion ;
- **montre** les dernières données, même sans réseau ;
- **ne perde pas** ce qu'il a fait hors ligne.

C'est le rôle de la **persistance** : garder des données sur l'appareil pour qu'elles survivent à la fermeture de l'app, au redémarrage du téléphone et aux coupures de réseau.

::: details **💡 Exemple concret :** {open}
Vous ouvrez votre app de cartes dans le train, juste avant un tunnel. Sans persistance : écran vide et message d'erreur. Avec persistance : vos cartes s'affichent, vous en ajoutez une, et elle part sur Supabase dès que le réseau revient.
:::

## 🗄️ 2.4.2 Où stocker quoi ?
Sur le téléphone, il existe quatre grands **rangements**. Chacun convient à un type de donnée.

![Où stocker quoi sur le téléphone](/2.4/ou-stocker-quoi.svg)

| Rangement | Outil Ionic / Capacitor | Pour quoi ? | Exemples |
| --- | --- | --- | --- |
| **Clé-valeur** | `@capacitor/preferences` | Petites valeurs simples | Thème, langue, dernier écran vu, queue offline |
| **Base locale** | `@capacitor-community/sqlite` | Beaucoup d'éléments, recherches, tris | Cartes, notes, historique, cache d'une API |
| **Fichiers** | `@capacitor/filesystem` | Gros contenus, images, documents | Photos, PDF, audio, logs |
| **Stockage sécurisé** | Plugin de stockage sécurisé (Keychain / Keystore) | Données sensibles, chiffrées | Session de connexion, jetons (voir **2.5**) |

::: warning **⚠️ Et `localStorage` ?**
Une app Capacitor tourne dans une WebView, donc `localStorage` et IndexedDB fonctionnent. Mais la documentation de Capacitor prévient : le système peut **vider** ce stockage quand le téléphone manque de place (pour IndexedDB, au moins sur iOS). Il faut donc le considérer comme **temporaire**. Pour une donnée qu'on ne veut pas perdre, on utilise les plugins ci-dessus.
:::

> **💬 Et en natif ?**
>
> Les mêmes rangements existent partout, avec d'autres noms : sur Android, *DataStore* ou *SharedPreferences* (clé-valeur), *Room* (SQLite), le *Keystore* ; sur iOS, *UserDefaults* (clé-valeur), *SwiftData* ou *Core Data* (base locale), le *Keychain*. Capacitor utilise justement ces outils natifs derrière ses plugins.

## 🔑 2.4.3 Clé-valeur : Capacitor Preferences
Le stockage **clé-valeur** fonctionne comme un dictionnaire : une **clé** (un nom) donne accès à une **valeur** (du texte). C'est le rangement le plus simple.

```bash
npm install @capacitor/preferences@latest-8
npx cap sync
```

```typescript
import { Preferences } from '@capacitor/preferences'

// Écrire
await Preferences.set({ key: 'theme', value: 'dark' })

// Lire
const { value } = await Preferences.get({ key: 'theme' }) // 'dark', ou null si absent

// Un objet ? On le transforme en texte JSON
await Preferences.set({ key: 'filtres', value: JSON.stringify({ tri: 'date', favoris: true }) })
const filtres = JSON.parse((await Preferences.get({ key: 'filtres' })).value ?? '{}')
```

Ce qu'il faut savoir :
- Preferences utilise **UserDefaults** sur iOS et **SharedPreferences** sur Android.
- Il ne stocke que du **texte** : pour un objet, on passe par `JSON.stringify` et `JSON.parse`.
- Les données sont **effacées si l'app est désinstallée**.
- Ce n'est **pas une base de données** : la documentation le dit clairement. Pour beaucoup de données ou des recherches, on passe à SQLite.
- Ce n'est **pas chiffré** : pas de mot de passe ni de jeton de session ici (voir 2.5).

::: tip **🧑‍💻 Toujours préciser la version**
La version d'un plugin officiel suit celle de Capacitor : vos projets sont en Capacitor 8, donc les plugins en 8.x. Depuis la sortie de Capacitor 9 (fin novembre 2026), `npm install @capacitor/preferences` **sans version** installe la 9, qui refuse de fonctionner avec un projet en 8. On ajoute donc toujours `@latest-8` (la dernière version 8) : `@capacitor/preferences@latest-8`, `@capacitor/filesystem@latest-8`, `@capacitor/network@latest-8` (voir 3.1.2).
:::

## 🗃️ 2.4.4 Base locale : SQLite
Dès qu'on a **beaucoup d'éléments du même type** (des cartes, des notes, des quêtes...), on utilise une **base de données locale**. Sur mobile, le standard est **SQLite** : une vraie base SQL, stockée dans un fichier sur le téléphone, sans serveur.

Elle permet ce que Preferences ne sait pas faire :
- **chercher** (`WHERE titre LIKE '%dragon%'`) ;
- **trier** et **filtrer** (`ORDER BY updated_at DESC`) ;
- **relier** des tables (une quête et ses étapes) ;
- modifier **un seul élément** sans tout réécrire.

Avec Capacitor, le plugin le plus utilisé est `@capacitor-community/sqlite` (maintenu, version 8.x pour Capacitor 8 : `npm install @capacitor-community/sqlite@8`). Il peut aussi **chiffrer** la base avec SQLCipher.

```typescript
// Extrait de l'exercice Supabase : lire les cartes locales
const result = await db.query('SELECT * FROM cards ORDER BY updated_at DESC;')
const cards = result.values ?? []
```

> **💬 Dans les exercices**
>
> L'exercice [Synchronisation](/exercices/apprendre-supabase/synchronisation/sync) met tout ça en pratique : SQLite pour les cartes, Preferences pour la queue des actions hors ligne.

## 📂 2.4.5 Fichiers : Capacitor Filesystem
Certaines données ne sont ni des petites valeurs ni des lignes de tableau : ce sont des **fichiers**. Photos, PDF, enregistrements audio, logs...

```typescript
import { Filesystem, Directory } from '@capacitor/filesystem'

await Filesystem.writeFile({
  path: 'quetes/photo-42.jpg',
  data: photoBase64,          // contenu de l'image
  directory: Directory.Data,  // dossier privé de l'app
  recursive: true,            // crée le dossier quetes/ si besoin
})
```

Le choix du **dossier** compte :

| Dossier | Ce qui s'y passe | Pour quoi ? |
| --- | --- | --- |
| `Directory.Data` | Privé à l'app, gardé tant que l'app est installée | Photos de l'utilisateur, documents à garder |
| `Directory.Cache` | Le système **peut le vider** s'il manque de place | Images téléchargées qu'on peut retélécharger |

Bonnes pratiques :
- On stocke le **fichier** dans Filesystem et seulement son **chemin** dans SQLite (on ne met pas une photo dans une base).
- On surveille la **taille** : une photo pèse plusieurs Mo. On la redimensionne avant de la garder.
- On **fait le ménage** : supprimer les fichiers qui ne servent plus (une photo déjà envoyée, un vieux cache).

## ⚡ 2.4.6 Le cache : afficher vite, même sans réseau
Le **cache**, c'est une copie locale de données qui viennent du serveur. Il sert à afficher quelque chose **tout de suite**, puis à mettre à jour quand le réseau répond.

> **💬 Exemple :**
>
> Instagram ou YouTube affichent le dernier contenu chargé, même en mode avion. C'est du cache.

Il y a trois **stratégies de lecture** classiques :

| Stratégie | Comment ? | Quand ? |
| --- | --- | --- |
| **Cache d'abord** (*cache-first*) | On lit le cache. On n'appelle le réseau que si le cache est vide ou trop vieux. | Données qui changent peu : liste des quêtes d'une ville, catalogue |
| **Réseau d'abord** (*network-first*) | On essaie le réseau. S'il ne répond pas, on affiche le cache. | Données qui doivent être à jour : solde, statut d'une commande |
| **Cache puis réseau** (*stale-while-revalidate*) | On affiche le cache **tout de suite**, on appelle le réseau en même temps, puis on met l'écran à jour. | Fils d'actualité, listes de l'app de cartes |

::: tip **🧑‍💻 Conseil développeur :**
Enregistrez toujours **quand** les données ont été mises en cache (un *timestamp*). Comme en restauration : on étiquette tout ce qu'on met au frigo, sinon on ne sait plus ce qui est encore bon !
:::

![walkin-cooler.jpg](/2.4/walkin-cooler.jpg)

## 🔄 2.4.7 Offline-first : local d'abord, cloud ensuite
Une app **offline-first** est pensée pour marcher **sans réseau par défaut**. Le réseau sert à sauvegarder et à synchroniser, pas à afficher.

![Local d'abord, cloud ensuite](/2.4/local-dabord.svg)

### 1. Détecter le réseau
Le plugin `@capacitor/network` dit si l'appareil est en ligne et prévient quand ça change :

```typescript
import { Network } from '@capacitor/network'

const status = await Network.getStatus()      // { connected: true, connectionType: 'wifi' }

Network.addListener('networkStatusChange', (status) => {
  if (status.connected) {
    syncOfflineQueue() // le réseau est revenu : on rejoue la file (exercice Synchronisation)
  }
})
```

::: warning **⚠️ Connecté ≠ Internet qui marche**
`connected: true` veut dire que le téléphone a un réseau (Wi-Fi ou mobile), pas que le serveur répond. Le Wi-Fi d'un hôtel ou d'un café qui attend qu'on accepte ses conditions dit aussi « connecté », mais rien ne passe.
:::

Comment gérer ça ? Trois règles simples :
1. **Chaque envoi peut échouer**, même « en ligne ». On l'entoure d'un `try / catch`, avec un **délai maximum** (*timeout*) pour ne pas attendre indéfiniment. En cas d'échec, l'action va dans la file d'attente, comme si on était hors ligne.
2. **Le plugin Network sert de signal, pas de preuve.** Quand il annonce le retour du réseau, on fait d'abord une **petite requête de test** vers Supabase. Si elle répond, on lance la synchronisation ; sinon, on réessaie plus tard.
3. **On ne retire une action de la file qu'après la réponse OK du serveur.** Si l'envoi échoue au milieu, rien n'est perdu.

```typescript
// Le serveur répond-il vraiment ? (réponse en 5 secondes maximum)
async function serveurJoignable(): Promise<boolean> {
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), 5000)
  try {
    const { error } = await supabase.from('cards').select('id').limit(1).abortSignal(controller.signal)
    return !error
  } catch {
    return false
  } finally {
    clearTimeout(timer)
  }
}
```

### 2. Écrire en local, puis mettre en file
Quand l'utilisateur agit (ajouter, modifier, supprimer) :
1. on écrit **d'abord en local** (SQLite) : l'écran se met à jour tout de suite ;
2. si on est en ligne, on envoie à Supabase ;
3. si on est hors ligne (ou si l'envoi échoue), on ajoute l'action à une **file d'attente** (*queue*) gardée dans Preferences.

### 3. Synchroniser au retour du réseau
Quand le réseau revient, on **rejoue la file dans l'ordre**, puis on la vide. On en profite pour récupérer les nouveautés du serveur et mettre SQLite à jour.

### 4. Gérer les conflits
Un **conflit**, c'est quand la même donnée a été modifiée à deux endroits : sur le téléphone hors ligne, et sur le serveur (depuis un autre appareil). Il faut une **règle** pour décider qui gagne :

| Règle | Principe | Exemple d'usage |
| --- | --- | --- |
| **La plus récente gagne** (*last-write-wins*) | On compare les dates `updated_at`, la plus récente l'emporte | Notes, cartes, préférences |
| **Le serveur gagne** | La version du serveur fait foi, la modification locale est annulée | Stock d'un magasin, réservations |
| **Le local gagne** | La version du téléphone écrase celle du serveur | App personnelle utilisée sur un seul appareil |
| **On demande** | L'app montre les deux versions et l'utilisateur choisit | Documents importants |

> **💬 Dans les exercices**
>
> L'app de cartes de l'exercice Supabase choisit « le local gagne » : c'est simple et cohérent pour une app utilisée par une seule personne. Avec plusieurs appareils ou plusieurs utilisateurs, il faudrait une autre règle.

### 5. Gérer les erreurs réseau
Le réseau mobile est instable par nature. Une bonne app :
- **réessaie** sans insister : après 1 s, puis 2 s, puis 4 s... (*retry exponentiel*) ;
- **retombe sur le local** quand le réseau ne répond pas ;
- **désactive** ce qui ne peut pas marcher hors ligne (un paiement, un partage) et l'explique ;
- **informe** l'utilisateur : « Hors ligne – vos modifications seront envoyées plus tard ».

> **💬 Exemple :**
>
> Une app de livraison continue d'afficher les menus (cache), mais bloque le bouton « Commander » hors ligne : une commande doit être confirmée par le serveur.

## 🧩 2.4.8 Activité – Mission CityQuest
**3 groupes de 2 et 1 groupe de 3.** Tous les groupes font la manche 1 ; pour la manche 2, chaque groupe reçoit **une** situation et la présente à la classe.

La fiche de groupe se remplit sur l'ordinateur, en PDF ou en Word :

<a href="/2.4/fiche-mission-cityquest.pdf" target="_blank" rel="noopener" style="display:inline-block;padding:12px 22px;background:linear-gradient(90deg,#4f46e5,#4f46f9);color:#ffffff;text-decoration:none;border-radius:12px;border:0;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Voir la fiche</a>
<a href="/2.4/fiche-mission-cityquest.pdf" download="Fiche-mission-cityquest.pdf" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;text-decoration:none;border-radius:12px;border:2px solid #4f46e5;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger la fiche (PDF à remplir)</a>
<a href="/2.4/fiche-mission-cityquest.docx" download="Fiche-mission-cityquest.docx" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;text-decoration:none;border-radius:12px;border:2px solid #4f46e5;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger la fiche à remplir (Word)</a>

::: details **🌇 L'app CityQuest** {open}
Vous travaillez sur **CityQuest**, une app de **chasse au trésor en ville**.
- L'app affiche des **quêtes géolocalisées** sur une carte (énigmes, points d'intérêt, QR codes à scanner).
- Chaque quête rapporte des **points** et se **valide avec une photo**.
- Le joueur voit ses quêtes **en cours** et ses quêtes **terminées**, et un **classement** des joueurs de la ville.
- L'app doit rester utilisable avec un **réseau faible ou absent** : la ville a des tunnels, des caves et des parkings souterrains.

On ne s'occupe ici que des données gardées **sur le téléphone**.
:::

### Manche 1 – Le tri (tous les groupes, 12 minutes)
Pour chaque donnée, choisissez un rangement et justifiez en une phrase :
**Clé-valeur** · **Base locale** · **Fichiers** · **Stockage sécurisé** · **Rien à garder**

1. La session de connexion du joueur (ses jetons)
2. Le thème (sombre / clair)
3. Le réglage « télécharger les images seulement en Wi-Fi »
4. La dernière position GPS connue, pour centrer la carte au prochain lancement
5. La liste des quêtes de la ville (titre, description, coordonnées, difficulté, points)
6. Les images d'illustration des quêtes, téléchargées depuis le serveur
7. L'état de chaque quête pour le joueur (non commencée, en cours, terminée)
8. L'historique des quêtes terminées (des dizaines, puis des centaines)
9. La photo de validation d'une quête
10. Les actions faites hors ligne, en attente d'envoi
11. Le classement des joueurs de la ville
12. La position GPS en direct pendant que le joueur marche

### Manche 2 – Le tunnel (une situation par groupe, 10 minutes)
Pour votre situation, décrivez **ce que l'app fait**, **ce que le joueur voit**, et **quels rangements ou quelles règles** du chapitre vous utilisez.

1. **Le parking souterrain.** Le joueur valide une quête au 3e sous-sol : il prend la photo, mais il n'y a aucun réseau.
2. **Le redémarrage.** Le téléphone n'a plus de batterie. Le joueur le recharge et rouvre l'app, toujours sans réseau.
3. **Le Wi-Fi du café.** Le joueur se connecte au Wi-Fi gratuit d'un café, qui attend qu'il accepte ses conditions. Le téléphone affiche « connecté », mais rien ne passe. Le joueur valide deux quêtes.
4. **Les deux téléphones** (groupe de 3). Le joueur est connecté sur son téléphone et sur sa tablette. Il marque la même quête « terminée » sur la tablette (en ligne) et « abandonnée » sur le téléphone (hors ligne). Le téléphone retrouve le réseau. Quelle règle de conflit choisissez-vous, et pourquoi ?

> **🏆 Mise en commun**
>
> Chaque groupe présente sa situation en 2 minutes. Les autres groupes peuvent contester !

## 🔗 2.4.9 Références et ressources
- [Capacitor – Stockage des données (guide)](https://capacitorjs.com/docs/guides/storage)
- [Capacitor – Preferences](https://capacitorjs.com/docs/apis/preferences)
- [Capacitor – Filesystem](https://capacitorjs.com/docs/apis/filesystem)
- [Capacitor – Network](https://capacitorjs.com/docs/apis/network)
- [@capacitor-community/sqlite](https://github.com/capacitor-community/sqlite)
- [Android Developers – Vue d'ensemble du stockage des données](https://developer.android.com/training/data-storage)
- [web.dev – Stratégies de mise en cache (offline cookbook)](https://web.dev/articles/offline-cookbook)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Une app mobile garde des données sur le téléphone pour s'ouvrir vite, se souvenir de l'utilisateur et marcher sans réseau. Il y a quatre rangements : **clé-valeur** (Preferences : réglages, petites valeurs), **base locale** (SQLite : beaucoup d'éléments, recherches), **fichiers** (Filesystem : photos, documents) et **stockage sécurisé** (Keychain / Keystore : session, jetons). `localStorage` peut être vidé par le système : à réserver au temporaire. Le **cache** permet d'afficher tout de suite (cache d'abord, réseau d'abord, ou cache puis réseau). Une app **offline-first** écrit d'abord en local, met les actions en file hors ligne, les rejoue au retour du réseau et suit une **règle de conflit** claire.
:::
