---
title: 2.3 Architecture et composants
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

# 2.3 Architecture et composants<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Ce qui affiche, ce qui décide, ce qui stocke : organiser une app pour qu'elle tienne la route.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">2.3 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Décrire</b> ce qui tourne sur le téléphone et ce qui tourne dans le cloud.</p></div>
<div class="px-card"><b>02</b><p><b>Placer</b> un morceau de code dans la bonne couche et le bon dossier.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Choisir</b> entre store Pinia et composable, et penser hors ligne et sécurité.</p></div>
</div>

---

<div class="chap">2.3.1 · Pourquoi une architecture ?</div>

# Tout dans HomePage.vue ?

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card" v-click><b>Un bug</b><p>Il faut relire 800 lignes pour le trouver.</p></div>
<div class="px-card" v-click><b>Un 2e écran</b><p>Copier-coller le code... et maintenant deux bugs.</p></div>
<div class="px-card" v-click><b>À deux</b><p>Le même fichier modifié en même temps : des conflits Git partout.</p></div>
</div>

<div class="px-card yellow mt-8" v-click><b>L'architecture</b> : donner à chaque partie du code <b>un rôle clair</b>. Plus lisible, plus facile à faire évoluer, à tester et à partager dans le binôme.</div>

---

<div class="chap">2.3.2 · De l'écran au serveur</div>

<img src="/ecran-serveur.svg" alt="De l'écran au serveur" style="height:25.5rem;margin:.4rem auto 0;border:4px solid var(--ink)" />

---

<div class="chap">2.3.2 · De l'écran au serveur · Les clés</div>

# Ce qui peut être dans l'app, et ce qui ne doit jamais y être

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Clé publishable : dans l'app</b><p>Elle ne donne que les droits autorisés par les <b>règles RLS</b>.</p></div>
<div class="px-card yellow"><b>Clé secrète : jamais dans l'app</b><p>Elle donne accès à <b>toutes</b> les données. Elle reste sur le serveur.</p></div>
</div>

<p class="mt-8">Lien avec le <b>2.1</b> : côté téléphone, c'est une app hybride. Côté cloud, ce serait pareil pour une app native.</p>

---

<div class="chap">2.3.3 · Les 3 couches</div>

# Ce qui affiche ≠ ce qui décide ≠ ce qui stocke

| Couche | Rôle | La question à se poser |
|---|---|---|
| Interface | Afficher, réagir aux clics | Ça affiche ou ça réagit à l'utilisateur ? |
| Logique et état | Décider, garder l'état | Ça décide, ou plusieurs écrans en ont besoin ? |
| Données | Lire et écrire | Ça va chercher ou enregistre des données ? |

<p class="mt-6">Chaque couche ne parle qu'à sa voisine : <b>l'interface ne parle jamais directement à Supabase</b>.</p>

---

<div class="chap">2.3.3 · Les 3 couches · Exemple</div>

# Mettre une carte en favori

<div class="steps" style="grid-template-columns:repeat(4,1fr)">
<div class="px-card blue" v-click><span class="n">1</span><p><b>Interface</b><br>On touche l'étoile. La page appelle le store.</p></div>
<div class="px-card yellow" v-click><span class="n">2</span><p><b>Logique et état</b><br>Le store inverse « favori » et appelle le service.</p></div>
<div class="px-card" v-click><span class="n">3</span><p><b>Données</b><br>Le service envoie la mise à jour à Supabase.</p></div>
<div class="px-card blue" v-click><span class="n">4</span><p><b>Interface</b><br>L'état a changé : Vue met l'étoile à jour partout.</p></div>
</div>

<p class="mt-8" v-click>La page ne sait pas <b>où</b> sont les cartes. Ajouter le hors ligne ? Seul le service change.</p>

---

<div class="chap">2.3.4 · Dans un projet Ionic Vue</div>

# Un dossier par rôle

| Dossier | Couche | Exemples des exercices |
|---|---|---|
| views/, components/ | Interface | HomePage.vue, une carte |
| stores/ | Logique et état | authStore, networkStore, cardsStore |
| composables/ | Logique | useHapticFeedback, useMotionDetector |
| services/, lib/ | Données | cardsService, sqliteService, supabase.ts |
| types/ | Modèle | Card.ts |

---

<div class="chap">2.3.4 · Dans un projet Ionic Vue · À vous</div>

# Où va ce code ?

<div class="grid grid-cols-2 gap-4 mt-4">
<div class="px-card"><b>Le bouton « Se connecter »</b><p v-click>views/ ou components/ : interface</p></div>
<div class="px-card"><b>L'utilisateur connecté, visible sur tous les écrans</b><p v-click>stores/ : état partagé</p></div>
<div class="px-card"><b>Faire vibrer le téléphone quand on gagne</b><p v-click>composables/ : logique réutilisable</p></div>
<div class="px-card"><b>Récupérer les cartes depuis Supabase</b><p v-click>services/ : données</p></div>
<div class="px-card"><b>Vérifier que le pseudo fait au moins 3 caractères</b><p v-click>Logique : store ou composable</p></div>
<div class="px-card"><b>La forme d'une carte (nom, rareté, coût)</b><p v-click>types/ : modèle</p></div>
</div>

---

<div class="chap">2.3.5 · L'état de l'app · Pinia</div>

# L'état partagé avec Pinia

<div class="grid grid-cols-3 gap-5 mt-4">
<div class="px-card blue"><b>state</b><p>Les données : l'utilisateur, les cartes.</p></div>
<div class="px-card"><b>getters</b><p>Des valeurs calculées : isLoggedIn.</p></div>
<div class="px-card yellow"><b>actions</b><p>Ce qu'on peut faire : se connecter, ajouter une carte.</p></div>
</div>

<p class="mt-6">Un seul écran en a besoin ? Une variable locale (<b>ref</b>) suffit. Plusieurs écrans ? Un <b>store</b>.</p>

<p><b>Pinia</b> est la bibliothèque officielle de Vue pour l'état partagé. Vuex, l'ancienne, ne reçoit plus de nouveautés.</p>

---

<div class="chap">2.3.5 · L'état de l'app · Store ou composable ?</div>

# Store Pinia ou composable ?

| | Store Pinia | Composable |
|---|---|---|
| Sert à | Partager un état dans toute l'app | Réutiliser une logique |
| L'état | Un seul, partagé | Une copie par composant |
| Exemples | Utilisateur connecté, réseau | Lire un capteur, vibrer, un son |
| Dossier | stores/ | composables/ (useXxx) |

<p class="mt-4">Exemple : le sabre laser d'<b>En route pour Ilum</b> utilise <b>useMotionDetector</b> et <b>useHapticFeedback</b>.</p>

---

<div class="chap">2.3.6 · Ce que l'architecture doit prendre en compte</div>

# Trois questions au début du projet

<div class="grid grid-cols-3 gap-5 mt-4">
<div class="px-card blue" v-click><b>Sans réseau ?</b><p>Garder des données sur le téléphone et synchroniser au retour du réseau. → <b>2.4</b></p></div>
<div class="px-card yellow" v-click><b>Côté serveur ?</b><p>Les secrets et les règles d'accès (RLS). Un bouton caché ne protège rien. → <b>2.5</b></p></div>
<div class="px-card" v-click><b>Limites du mobile ?</b><p>Réseau instable, batterie, mises à jour qui passent par les stores.</p></div>
</div>

<p class="mt-8" v-click>Une règle côté serveur se change <b>tout de suite</b>. Une app publiée attend la validation des stores, puis la mise à jour de chaque utilisateur.</p>

---

<div class="chap">2.3 · Pour aller plus loin</div>

# MVC, MVVM, Clean Architecture

<div class="grid grid-cols-3 gap-5 mt-4">
<div class="px-card"><b>MVC</b><p>Un Controller relie la View et le Model. Simple, mais il grossit vite.</p></div>
<div class="px-card blue"><b>MVVM</b><p>L'écran se met à jour tout seul quand l'état change. C'est l'idée de Vue.</p></div>
<div class="px-card"><b>Clean</b><p>Une couche « domaine » pour les règles métier. Pour les gros projets.</p></div>
</div>

<p class="mt-8">Le nom compte moins que le principe : <b>ce qui affiche ≠ ce qui décide ≠ ce qui stocke</b>.</p>

---

<div class="chap">2.3 · Synthèse</div>

# Ce qu'il faut retenir

<div class="steps mt-6" style="grid-template-columns:repeat(4,1fr)">
<div class="px-card blue"><span class="n">1</span><p>L'app se partage entre le <b>téléphone</b> et le <b>cloud</b> (Supabase).</p></div>
<div class="px-card"><span class="n">2</span><p><b>3 couches</b> : ce qui affiche, ce qui décide, ce qui stocke.</p></div>
<div class="px-card"><span class="n">3</span><p><b>Store</b> pour l'état partagé, <b>composable</b> pour la logique réutilisable.</p></div>
<div class="px-card yellow"><span class="n">4</span><p>Penser dès le départ au <b>hors ligne</b>, à la <b>sécurité</b> et aux <b>limites</b> du mobile.</p></div>
</div>
