---
title: 2.4 Persistance et scénarios offline
info: M335 - DEV <MOBILE/> - devmobile.ch
transition: fade
routerMode: hash
fonts:
  provider: none
drawings:
  persist: false
layout: default
---

<div class="cover-wrap">
<div>
<div class="chap">M335 · Chapitre 2 · Élaborer le concept de solution</div>

# 2.4 Persistance et scénarios offline<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Tunnel, cave, mode avion : l'app doit continuer à marcher.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">2.4 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Ranger</b> chaque donnée au bon endroit : clé-valeur, base locale, fichiers, coffre-fort.</p></div>
<div class="px-card"><b>02</b><p><b>Choisir</b> une stratégie de cache pour afficher vite.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Décrire</b> un scénario offline-first : local, file d'attente, synchro, conflits.</p></div>
</div>

---

<div class="chap">2.4.1 · Pourquoi ?</div>

# Ce que l'utilisateur attend

<div class="grid grid-cols-2 gap-5 mt-6">
<div class="px-card" v-click><b>S'ouvrir tout de suite</b><p>Pas d'écran blanc en attendant le réseau.</p></div>
<div class="px-card" v-click><b>Se souvenir</b><p>Ses réglages, sa connexion.</p></div>
<div class="px-card" v-click><b>Montrer quelque chose</b><p>Les dernières données, même en mode avion.</p></div>
<div class="px-card" v-click><b>Ne rien perdre</b><p>Ce qu'il a fait hors ligne part quand le réseau revient.</p></div>
</div>

<div class="px-card yellow mt-6" v-click><b>La persistance</b> : garder des données sur le téléphone, pour qu'elles survivent à la fermeture de l'app, au redémarrage et aux coupures.</div>

---

<div class="chap">2.4.2 · Où stocker quoi ?</div>

<img src="/ou-stocker-quoi.svg" alt="Où stocker quoi sur le téléphone" style="height:25.5rem;margin:.4rem auto 0;border:4px solid var(--ink)" />

---

<div class="chap">2.4.3 · Clé-valeur · Preferences</div>

# Un dictionnaire : une clé, une valeur

```ts
import { Preferences } from '@capacitor/preferences'

await Preferences.set({ key: 'theme', value: 'dark' })
const { value } = await Preferences.get({ key: 'theme' })   // 'dark' ou null
```

<div class="grid grid-cols-3 gap-4 mt-5">
<div class="px-card blue"><b>Natif</b><p>UserDefaults (iOS), SharedPreferences (Android).</p></div>
<div class="px-card"><b>Du texte</b><p>Un objet ? JSON.stringify puis JSON.parse.</p></div>
<div class="px-card yellow"><b>Pas une base, pas chiffré</b><p>Pas de liste de 500 cartes, pas de mot de passe.</p></div>
</div>

---

<div class="chap">2.4.4 · Base locale · SQLite</div>

# Beaucoup d'éléments ? Une vraie base

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

- **Chercher** : `WHERE titre LIKE '%dragon%'`
- **Trier** : `ORDER BY updated_at DESC`
- **Relier** : une quête et ses étapes
- **Modifier un seul élément**

</div>
<div class="px-card blue"><b>@capacitor-community/sqlite</b><p>Une base SQL dans un fichier du téléphone, sans serveur. Peut être chiffrée (SQLCipher).</p><p>Dans les exercices : les <b>cartes</b> sont dans SQLite.</p></div>
</div>

---

<div class="chap">2.4.5 · Fichiers · Filesystem</div>

# Photos, PDF, audio

| Dossier | Ce qui s'y passe | Pour quoi ? |
|---|---|---|
| Directory.Data | Gardé tant que l'app est installée | Photos de l'utilisateur |
| Directory.Cache | Le système peut le vider | Images qu'on peut retélécharger |

<div class="px-card yellow mt-6">Le <b>fichier</b> dans Filesystem, son <b>chemin</b> dans SQLite. Et on fait le ménage : une photo pèse plusieurs Mo.</div>

---

<div class="chap">2.4.6 · Le cache</div>

# Afficher vite, même sans réseau

| Stratégie | Comment ? | Quand ? |
|---|---|---|
| Cache d'abord | Le cache, et le réseau seulement s'il est vide ou trop vieux | Liste des quêtes, catalogue |
| Réseau d'abord | Le réseau, et le cache s'il ne répond pas | Solde, statut d'une commande |
| Cache puis réseau | Le cache tout de suite, puis mise à jour | Fils d'actualité, cartes |

---

<div class="chap">2.4.6 · Le cache · Conseil</div>

<div class="grid grid-cols-2 gap-8 items-center mt-4">
<div>

# On étiquette tout !

<p style="font-size:1.25rem">Comme au frigo d'un restaurant : chaque donnée en cache garde <b>la date</b> où elle a été rangée.</p>
<p style="font-size:1.25rem" v-click>Sinon, impossible de savoir si elle est encore bonne.</p>
</div>
<img src="/walkin-cooler.jpg" alt="Chambre froide étiquetée" style="max-height:24rem;border:4px solid var(--ink)" />
</div>

---

<div class="chap">2.4.7 · Offline-first</div>

<img src="/local-dabord.svg" alt="Local d'abord, cloud ensuite" style="height:25.5rem;margin:.4rem auto 0;border:4px solid var(--ink)" />

---

<div class="chap">2.4.7 · Offline-first · Le réseau</div>

# Connecté ≠ Internet qui marche

```ts
import { Network } from '@capacitor/network'

Network.addListener('networkStatusChange', (status) => {
  if (status.connected) syncOfflineQueue()   // rejouer la file
})
```

<div class="px-card yellow mt-4" v-click>Le Wi-Fi du café qui attend qu'on accepte ses conditions dit aussi « connecté ».</div>

<div class="grid grid-cols-3 gap-4 mt-4">
<div class="px-card blue" v-click><b>Chaque envoi peut échouer</b><p>try / catch + délai maximum. Échec : dans la file.</p></div>
<div class="px-card" v-click><b>Network = un signal</b><p>Une petite requête de test avant de synchroniser.</p></div>
<div class="px-card blue" v-click><b>Retirer après le OK</b><p>Une action ne quitte la file qu'après la réponse du serveur.</p></div>
</div>

---

<div class="chap">2.4.7 · Offline-first · Les conflits</div>

# Modifiée hors ligne ET sur le serveur : qui gagne ?

<div class="grid grid-cols-2 gap-4 mt-4">
<div class="px-card blue"><b>La plus récente</b><p>On compare updated_at. Notes, cartes.</p></div>
<div class="px-card"><b>Le serveur</b><p>Il fait foi. Stock, réservations.</p></div>
<div class="px-card yellow"><b>Le local</b><p>App perso sur un seul appareil. C'est le choix des exercices.</p></div>
<div class="px-card"><b>On demande</b><p>L'utilisateur choisit. Documents importants.</p></div>
</div>

---

<div class="chap">2.4.7 · Offline-first · Les erreurs</div>

# Le réseau mobile est instable

<div class="steps" style="grid-template-columns:repeat(4,1fr)">
<div class="px-card blue" v-click><span class="n">1</span><p><b>Réessayer</b><br>1 s, 2 s, 4 s... sans insister.</p></div>
<div class="px-card" v-click><span class="n">2</span><p><b>Retomber</b><br>sur les données locales.</p></div>
<div class="px-card yellow" v-click><span class="n">3</span><p><b>Désactiver</b><br>ce qui ne marche pas hors ligne (payer).</p></div>
<div class="px-card blue" v-click><span class="n">4</span><p><b>Informer</b><br>« Hors ligne : envoi plus tard ».</p></div>
</div>

---

<div class="chap">2.4.8 · Activité</div>

# Mission CityQuest

<div class="grid grid-cols-2 gap-6 mt-4">
<div class="px-card blue"><b>Manche 1 · Le tri · tous</b><p>12 données à ranger : clé-valeur, base locale, fichiers, stockage sécurisé, ou rien à garder. Une phrase de justification.</p></div>
<div class="px-card yellow"><b>Manche 2 · Le tunnel · une situation par groupe</b><p>1 parking · 2 redémarrage · 3 Wi-Fi du café · 4 deux téléphones (groupe de 3)</p></div>
</div>

<p class="mt-5">3 groupes de 2 + 1 groupe de 3 · 12 + 10 minutes · fiche PDF ou Word sur devmobile.ch · 2 minutes de présentation par groupe</p>

---

<div class="chap">2.4 · Synthèse</div>

# À retenir

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>4 rangements</b><p>Preferences, SQLite, Filesystem, stockage sécurisé. Pas localStorage pour ce qui compte.</p></div>
<div class="px-card"><b>Le cache</b><p>Afficher tout de suite, avec une date.</p></div>
<div class="px-card yellow"><b>Offline-first</b><p>Local d'abord, file d'attente, synchro au retour du réseau.</p></div>
<div class="px-card"><b>Une règle de conflit</b><p>Choisie à l'avance, et expliquée.</p></div>
</div>
