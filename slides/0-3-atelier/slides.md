---
title: Atelier de développement mobile
info: Atelier - DEV <MOBILE/> - devmobile.ch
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
<div class="chap">Atelier · Développement mobile · 2026-2027</div>

# Atelier de développement mobile<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Votre première vraie app mobile, en binôme, de l'idée jusqu'à la démo finale.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">Atelier · Le principe</div>

# Ce qu'on va faire

<div class="px-card yellow mt-6" style="font-size:1.35rem">
En binôme, réaliser une <b>application mobile</b> qui fonctionne sur un <b>vrai téléphone</b>, testée et documentée.
</div>

<div class="grid grid-cols-2 gap-8 mt-8">
<div class="px-card blue" v-click>

### Module 335, le vendredi
La théorie : ergonomie, capteurs, persistance, Ionic, Capacitor, publication, tests.

</div>
<div class="px-card" v-click>

### Atelier, le reste de la semaine
La pratique : vous appliquez tout ça sur votre propre projet.

</div>
</div>

---

<div class="chap">Atelier · Infos pratiques</div>

# Quand ?

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue">
<div class="big-num">02.12</div>
<p>Début de l'atelier</p>
</div>
<div class="px-card">
<div class="big-num">3,5</div>
<p>jours par semaine : lundi, mardi, mercredi, jeudi après-midi</p>
</div>
<div class="px-card yellow">
<div class="big-num">25.03</div>
<p>Présentation finale, jeudi après-midi</p>
</div>
</div>

---

<div class="chap">Atelier · La stack</div>

# Avec quoi ?

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue" v-click>

### Ionic 8 + Vue
L'interface et les composants mobiles.

</div>
<div class="px-card" v-click>

### Capacitor 8
L'accès au téléphone : capteurs, appareil photo, stockage...

<b>8.5 minimum</b> pour l'iPhone.

</div>
<div class="px-card yellow" v-click>

### Supabase
Base de données, connexion des utilisateurs, stockage en ligne.

</div>
</div>

<p class="mt-8">Stack imposée : c'est celle qu'on voit en module. Pour Supabase, à vous de creuser la doc.</p>
<p class="mt-2">Les versions comptent : toujours <b>@8</b> dans vos <b>npm install</b> Capacitor, sinon npm installe la 9.</p>

---

<div class="chap">Atelier · Les grandes phases</div>

# Le déroulement

<div class="steps">
<div class="px-card blue" v-click><div class="n">1</div><b>Idées</b><p>3 idées, 1 projet retenu</p></div>
<div class="px-card" v-click><div class="n">2</div><b>Conception</b><p>Cadrage, wireframes, maquettes, données</p></div>
<div class="px-card" v-click><div class="n">3</div><b>Pitch</b><p>Présenter le projet avant Noël</p></div>
<div class="px-card blue" v-click><div class="n">4</div><b>Développement</b><p>3 sprints de 2 semaines</p></div>
<div class="px-card yellow" v-click><div class="n">5</div><b>Rendu</b><p>Tests, doc, démo finale</p></div>
</div>

---

<div class="chap">Atelier · Calendrier</div>

# Les jalons

<div style="font-size:.82em">

| Jalon | Date | Type | À présenter |
| --- | --- | --- | --- |
| J0 Idées | jeudi 03.12 | **Fixe** | 3 fiches idées, présentées à l'oral |
| J1 Cadrage | mercredi 09.12 | Avec marge | Backlog, répartition, planning, plugins |
| J2 Conception | mercredi 16.12 | Avec marge | Wireframes et maquettes Figma, charte, données |
| Pitch | mardi 22.12 | **Fixe** | 5 minutes par binôme |
| J3 App de départ | mercredi 20.01 | Avec marge | Base Supabase, app sur téléphone, connexion |
| Revues de sprint | mer. 03.02 et 24.02 | Avec marge | Démo sur téléphone |
| J4 MVP | mercredi 10.03 | **Fixe** | Toutes les fonctionnalités indispensables |
| J5 Rendu final | jeudi 25.03 | **Fixe** | Tests, documentation, présentation |

</div>

---

<div class="chap">Atelier · Les jalons</div>

# Des délais à respecter

<div class="grid grid-cols-2 gap-8 mt-8">
<div class="px-card yellow" v-click>
<b>Jalons fixes</b>
<p>J0, Pitch, J4 MVP, Rendu final. Tout le monde présente en même temps : la date ne bouge pas.</p>
</div>
<div class="px-card blue" v-click>
<b>Jalons avec marge</b>
<p>J1, J2, J3, revues de sprint. Une demi-journée à une journée de retard, en prévenant. Pas plus.</p>
</div>
</div>

<p class="mt-8" v-click>Ce qui n'est pas prêt est évalué tel quel, et le respect des jalons compte dans l'évaluation.</p>

---

<div class="chap">Atelier · J0</div>

# Jeudi : 3 idées d'app

Pour chaque idée, une fiche de 2 à 3 pages :

<div class="grid grid-cols-3 gap-5 mt-6" style="font-size:1rem">
<div class="px-card blue">
<ul>
<li>Nom + une phrase</li>
<li>Le problème résolu</li>
<li>Les utilisateurs</li>
</ul>
</div>
<div class="px-card">
<ul>
<li>6 à 8 fonctionnalités</li>
<li>Le parcours d'un utilisateur</li>
<li>Les fonctions natives utilisées</li>
<li>Les données à enregistrer</li>
</ul>
</div>
<div class="px-card yellow">
<ul>
<li>Un croquis de l'écran principal</li>
<li>2 apps qui ressemblent</li>
<li>Le plus difficile à faire</li>
</ul>
</div>
</div>

<p class="mt-8">Jeudi après-midi : <b>5 minutes</b> par binôme pour présenter vos 3 idées.</p>

---

<div class="chap">Atelier · J0</div>

# Les fonctions natives ?

<p>Ce que l'app utilise <b>du téléphone</b>, au-delà de l'écran :</p>

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue" v-click><b>Position</b><p>GPS, lieux autour de soi</p></div>
<div class="px-card blue" v-click><b>Mouvement</b><p>Gyroscope, accéléromètre, podomètre</p></div>
<div class="px-card blue" v-click><b>Appareil photo</b><p>Photo, scan de QR code</p></div>
<div class="px-card" v-click><b>Notifications</b><p>Rappels, vibrations</p></div>
<div class="px-card" v-click><b>Micro</b><p>Note vocale, commande à la voix</p></div>
<div class="px-card" v-click><b>Et plus</b><p>Boussole, biométrie, santé...</p></div>
</div>

<p class="mt-6" v-click>Pas besoin de savoir comment les utiliser : vous l'apprendrez en module.</p>

---

<div class="chap">Atelier · J0</div>

# Quel type d'app ?

| Ça marche bien | Possible, à simplifier | À éviter |
| --- | --- | --- |
| Gestion, suivi, collection | Jeu 2D animé (tower defense...) | Jeu en 3D |
| Réseau social, messagerie, direct | Multijoueur en action simultanée | Réalité augmentée |
| Quiz, jeu au tour par tour | Suivi de position pendant une activité | Vidéo lourde |
| Carte et lieux autour de soi | Commande vocale | Bluetooth, objets connectés |

<p class="mt-6">Les jeux ne sont pas interdits : prévoyez une version faisable, quitte à l'enrichir ensuite.</p>

---

<div class="chap">Atelier · Exigences</div>

# Une vraie app mobile

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="px-card blue" v-click>
<b>2 plugins Capacitor</b>
<p>Dont au moins un capteur : position, mouvement, boussole, podomètre...</p>
</div>
<div class="px-card" v-click>
<b>Hors ligne</b>
<p>Au moins une fonctionnalité utilisable sans connexion.</p>
</div>
<div class="px-card" v-click>
<b>Sécurité</b>
<p>Connexion Supabase, RLS sur toutes les tables, clés hors de GitHub.</p>
</div>
<div class="px-card yellow" v-click>
<b>Sur un vrai téléphone</b>
<p>Installée, testée et montrée sur un téléphone Android ou un iPhone (Mac de l'atelier).</p>
</div>
</div>

---

<div class="chap">Atelier · Développement</div>

# Le flux Git

<div class="px-card" style="padding:.4rem">
<img src="/gitflow.svg" alt="Git flow : feature et fix vers develop, develop vers main" style="width:100%;max-height:300px;object-fit:contain" />
</div>

<p class="mt-4">Une branche par fonctionnalité ou correction, fusionnée dans <b>develop</b> par pull request, relue par l'autre membre du binôme. Commits : <b>feat:</b> · <b>fix:</b> · <b>docs:</b></p>

---

<div class="chap">Atelier · Organisation</div>

# Quand me trouver ?

| Jour | Formateur | Pour vous |
| --- | --- | --- |
| Lundi | Absent | Travail en autonomie |
| Mardi | 07h30 – 11h00 | Questions, points rapides |
| Mercredi | Toute la journée | Validations, jalons, revues |
| Jeudi après-midi | Autre salle, joignable | Questions si besoin |

<p class="mt-6">Ce qui doit être validé : le <b>mardi matin</b> ou le <b>mercredi</b>.</p>

---

<div class="chap">Atelier · IA</div>

# L'IA, oui, mais

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue" v-click>

### Pour vous aider
- Maquettes, prototypes pour tester une idée
- Données de test, cas de test, doc
- Comprendre une erreur, trouver une piste
- Idées de couleurs, de mise en page

</div>
<div class="px-card yellow" v-click>

### Vous restez aux commandes
- L'IA propose, vous décidez
- Vous comprenez votre code
- Un prototype IA sert à valider une idée : le code de l'app, vous le réimplémentez

</div>
</div>

<p class="mt-8" style="font-family:'Jersey 10';font-size:1.8rem">Expérimentez, testez : c'est votre première app mobile.</p>

---

<div class="chap">Atelier · Évaluation</div>

# Sur quoi vous êtes évalués

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue" v-click><b>Quantité et qualité</b><p>Du travail réalisé</p></div>
<div class="px-card" v-click><b>Consignes</b><p>Critères minimaux de chaque étape</p></div>
<div class="px-card yellow" v-click><b>Avancement</b><p>Et respect des jalons</p></div>
<div class="px-card" v-click><b>Travail en binôme</b><p>Chacun porte ses fonctionnalités</p></div>
<div class="px-card blue" v-click><b>Proactivité</b><p>Chercher, proposer, ne pas attendre</p></div>
<div class="px-card" v-click><b>Récap PDF</b><p>Tout est sur devmobile.ch, section Atelier</p></div>
</div>

---

<div class="cover-wrap">
<div>
<div class="chap">Atelier · C'est parti</div>

# À vous de jouer<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Formez vos binômes et lancez-vous sur vos 3 idées. Présentation jeudi après-midi.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>
