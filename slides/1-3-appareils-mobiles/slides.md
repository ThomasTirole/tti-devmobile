---
title: 1.3 Caractéristiques des appareils mobiles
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
<div class="chap">M335 · Chapitre 1 · Analyser la donnée et le scénario</div>

# 1.3 Caractéristiques des appareils mobiles<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Écrans, orientations, saisie, capteurs : ce que l'appareil impose à votre design.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">1.3 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p>Identifier les caractéristiques <b>physiques et logicielles</b> des appareils mobiles.</p></div>
<div class="px-card"><b>02</b><p>Comprendre l'impact des <b>tailles d'écran</b>, <b>résolutions</b> et <b>orientations</b>.</p></div>
<div class="px-card yellow"><b>03</b><p>Adapter vos interfaces aux <b>modes de saisie</b> et aux <b>contextes d'usage</b>.</p></div>
</div>

---

<div class="chap">1.3.1 · Panorama · Types d'appareils</div>

# Cinq familles d'appareils

<div class="steps">
<div class="px-card blue"><b>Smartphone</b><p>Le plus courant, polyvalent</p></div>
<div class="px-card"><b>Tablette</b><p>Lecture, vidéo, bureautique, création</p></div>
<div class="px-card"><b>Montre</b><p>Santé, notifications rapides</p></div>
<div class="px-card"><b>Objets connectés</b><p>Assistants vocaux, maison, voiture</p></div>
<div class="px-card yellow"><b>Pliable</b><p>Un grand écran qui se plie (Galaxy Z Fold, iPhone Duo)</p></div>
</div>

---

<div class="chap">1.3.1 · Panorama · Une app, plusieurs formats</div>

# Une messagerie, trois appareils

<div class="grid grid-cols-3 gap-6 mt-6">
<div class="px-card"><b>Montre</b><p>Affiche les notifications. Réponse rapide, dictée ou écriture manuscrite.</p></div>
<div class="px-card blue"><b>Smartphone</b><p>Rédiger et envoyer des messages.</p></div>
<div class="px-card"><b>Tablette</b><p>Conversation et liste des contacts côte à côte.</p></div>
</div>

<div class="px-card yellow mt-8"><b>Responsive design :</b> l'interface « respire » sur un grand écran et reste claire sur un petit.</div>

---

<div class="chap">1.3.2 · Affichage · Les notions</div>

# Taille, résolution, densité

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Taille (pouces)</b><p>La diagonale de l'écran. 6,3" = 16 cm.</p></div>
<div class="px-card"><b>Résolution (pixels)</b><p>Le nombre de points affichés. 2622 × 1206.</p></div>
<div class="px-card"><b>Densité (ppi)</b><p>Pixels par pouce : la netteté. 460 ppi.</p></div>
<div class="px-card blue"><b>Pixel ratio</b><p>Pixels physiques par pixel logique : 2x, 3x.</p></div>
</div>

---

<div class="chap">1.3.2 · Affichage · Comparatif</div>

# Trois appareils, trois densités

| Appareil | Taille | Résolution | Densité | Système |
|---|---|---|---|---|
| iPhone 17 | 6.3" | 2622 × 1206 | 460 ppi | iOS |
| Galaxy S25 | 6.2" | 2340 × 1080 | 416 ppi | Android |
| iPad (A16) | 10.9" | 2360 × 1640 | 264 ppi | iPadOS |

<div class="px-card yellow mt-8">L'iPhone a presque <b>deux fois plus de pixels par pouce</b> que l'iPad. Un bouton de 100 pixels physiques y serait presque deux fois plus petit.</div>

---

<div class="chap">1.3.2 · Affichage · Pixels logiques</div>

# La solution : les pixels logiques

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue">

### Points et dp
Les systèmes ne comptent pas en pixels physiques mais en **pixels logiques** : les **points** sur iOS, les **dp** sur Android.

</div>
<div class="px-card">

### Résultat
Un bouton de 44 points garde à peu près **la même taille réelle** sur tous les appareils. Il est juste **plus net** sur un écran dense.

</div>
</div>

---

<div class="chap">1.3.2 · Affichage · Bonnes pratiques</div>

# Bonnes pratiques d'affichage

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue"><b>Unités relatives</b><p><b>em</b>, <b>dp</b>, <b>sp</b>, <b>%</b> plutôt que des pixels fixes.</p></div>
<div class="px-card"><b>Icônes vectorielles</b><p>SVG, Material Symbols : nettes partout.</p></div>
<div class="px-card"><b>Texte lisible</b><p>16 px minimum pour le texte courant.</p></div>
<div class="px-card"><b>Espacements</b><p>Trop serré = erreurs de saisie.</p></div>
<div class="px-card blue"><b>Plusieurs densités</b><p>Testez sur différents écrans.</p></div>
<div class="px-card yellow"><b>Simulateurs</b><p>Android Studio et Xcode pour vérifier le rendu.</p></div>
</div>

---

<div class="chap">1.3.3 · Orientation · Portrait et paysage</div>

# Portrait ou paysage ?

<div class="grid grid-cols-2 gap-8 mt-6 items-center">
<div class="px-card blue" style="text-align:center">
<div style="width:90px;height:150px;border:4px solid var(--ink);margin:0 auto .7rem;background:#fff"></div>
<b>Portrait</b><p>Lecture, navigation, messagerie</p>
</div>
<div class="px-card" style="text-align:center">
<div style="width:150px;height:90px;border:4px solid var(--ink);margin:30px auto .7rem;background:var(--screen)"></div>
<b>Paysage</b><p>Vidéo, tableaux de bord, beaucoup de jeux</p>
</div>
</div>

<p class="mt-6">L'application doit <b>s'adapter</b> au changement d'orientation, ou le <b>bloquer</b> volontairement.</p>

---

<div class="chap">1.3.3 · Orientation · Rotation automatique</div>

# Verrouiller ou s'adapter ?

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="px-card"><b>Verrouiller</b><p>Utile pour un jeu ou certaines vidéos.</p></div>
<div class="px-card blue"><b>S'adapter</b><p>Utile pour la lecture, les formulaires, les cartes.</p></div>
</div>

<div class="grid grid-cols-3 gap-5 mt-6" style="font-size:1rem">
<div class="px-card"><b>YouTube</b><p>La vidéo passe en plein écran en paysage.</p></div>
<div class="px-card"><b>Google Maps</b><p>L'interface s'adapte, le menu reste à sa place.</p></div>
<div class="px-card"><b>Jeux</b><p>Clash Royale en portrait, PUBG Mobile en paysage.</p></div>
</div>

---

<div class="chap">1.3.3 · Orientation · Bonnes pratiques</div>

# Concevoir pour les deux orientations

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Zones flexibles</b><p>Qui se redimensionnent seules.</p></div>
<div class="px-card"><b>Pas de positions fixes</b><p>Évitez les coordonnées absolues.</p></div>
<div class="px-card"><b>Layouts responsives</b><p>Flexbox, Grid, ConstraintLayout.</p></div>
<div class="px-card blue"><b>Continuité</b><p>Testez le passage portrait ↔ paysage.</p></div>
</div>

<p class="mt-6"><b>Exemple :</b> un calendrier montre la liste des événements en portrait et le mois complet en paysage.</p>

---

<div class="chap">1.3.4 · Saisie · Le tactile</div>

# Le tactile, la norme

<div class="steps">
<div class="px-card blue"><b>Tap</b><p>Toucher bref pour sélectionner</p></div>
<div class="px-card"><b>Double tap</b><p>Zoomer ou valider</p></div>
<div class="px-card"><b>Swipe</b><p>Faire glisser, naviguer</p></div>
<div class="px-card"><b>Long press</b><p>Menu contextuel</p></div>
<div class="px-card yellow"><b>Pinch</b><p>Zoomer, dézoomer</p></div>
</div>

<p style="margin-top:2.2rem">Une bonne app reconnaît les gestes <b>sans confusion</b> et donne un <b>feedback clair</b>.</p>

---

<div class="chap">1.3.4 · Saisie · La voix</div>

# La saisie vocale et les assistants

<div class="grid grid-cols-3 gap-5 mt-4">
<div class="px-card blue"><b>Dictée</b><p>Écrire un message sans taper.</p></div>
<div class="px-card"><b>Commandes</b><p>« Mets un minuteur de 10 minutes. »</p></div>
<div class="px-card"><b>Langage naturel</b><p>Siri, Gemini, Alexa.</p></div>
</div>

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="px-card"><b>Exemple</b><p>« Itinéraire vers la maison » dans Google Maps, sans toucher l'écran.</p></div>
<div class="px-card grey"><b>Limite</b><p>Moins adaptée au bruit et aux actions qui demandent de la précision.</p></div>
</div>

---

<div class="chap">1.3.4 · Saisie · Le stylet</div>

# Le stylet

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue">

### Appareils
Galaxy S Ultra (S Pen), iPad (Apple Pencil).

### Usages
Écriture manuscrite, dessin, retouche photo, annotation.

</div>
<div class="px-card">

### Exemple
Dans une app de notes, l'écriture à la main est transformée en texte numérique.

</div>
</div>

---

<div class="chap">1.3.4 · Saisie · Autres interactions</div>

# D'autres façons d'interagir

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Capteur de proximité</b><p>L'écran s'éteint quand on approche le téléphone de l'oreille.</p></div>
<div class="px-card"><b>Retour haptique</b><p>Une vibration confirme une action, par exemple le passage en mode silencieux.</p></div>
</div>

<p class="mt-8">Plus naturel, mais à concevoir avec soin pour éviter les <b>erreurs de manipulation</b>.</p>

---

<div class="chap">1.3.5 · Capteurs</div>

# Une boîte à capteurs

| Capteur | Rôle | Exemple |
|---|---|---|
| GPS | Localiser | Navigation, météo, livraison |
| Accéléromètre | Mouvement, inclinaison | Podomètre, rotation d'écran |
| Gyroscope | Rotation | Jeux, réalité augmentée |
| Proximité | Présence | Écran éteint pendant un appel |
| Lumière | Luminosité ambiante | Luminosité automatique |
| Micro, caméra | Son, image | Appels, scan de QR code |
| Biométrie | Authentification | Empreinte, reconnaissance faciale |

---

<div class="chap">1.3.5 · Capteurs · Combiner</div>

# Combiner les capteurs : Pokémon GO

<div class="grid grid-cols-4 gap-4 mt-6">
<div class="px-card blue"><b>GPS</b><p>Localiser le joueur</p></div>
<div class="px-card"><b>Accéléromètre</b><p>Vérifier qu'il marche</p></div>
<div class="px-card"><b>Caméra</b><p>Afficher les Pokémon en réalité augmentée</p></div>
<div class="px-card yellow"><b>Gyroscope</b><p>Suivre l'orientation du téléphone</p></div>
</div>

<p class="mt-8">On approfondira les capteurs au chapitre <b>2.2</b>.</p>

---

<div class="chap">1.3.6 · Contextes · Environnement</div>

# Le contexte environnemental

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue"><b>Lumière</b><p>L'écran doit rester lisible au soleil.</p></div>
<div class="px-card"><b>Bruit</b><p>La saisie vocale peut échouer.</p></div>
<div class="px-card"><b>Mouvement</b><p>À pied, dans le train, en voiture.</p></div>
</div>

<p class="mt-8"><b>Exemple :</b> une app GPS doit rester utilisable d'une seule main, même en mouvement.</p>

---

<div class="chap">1.3.6 · Contextes · Contraintes techniques</div>

# Les contraintes techniques

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card"><b>Batterie</b><p>Une app énergivore est vite désinstallée.</p></div>
<div class="px-card blue"><b>Performance</b><p>Les vieux téléphones gèrent mal les animations lourdes.</p></div>
<div class="px-card"><b>Connexion</b><p>Prévoir un mode hors ligne et des sauvegardes locales.</p></div>
</div>

<p class="mt-8"><b>Exemple :</b> une app de notes fonctionne sans réseau et se synchronise ensuite.</p>

---

<div class="chap">1.3.6 · Contextes · Facteurs humains</div>

# Les facteurs humains

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card"><b>Fatigue visuelle</b><p>Éviter les interfaces trop lumineuses ou surchargées.</p></div>
<div class="px-card blue"><b>Taille du doigt</b><p>Zones tactiles d'au moins 44 pt (iOS) ou 48 dp (Android).</p></div>
<div class="px-card"><b>Interruptions</b><p>Sauvegarder l'état automatiquement.</p></div>
</div>

<p style="font-family:'Jersey 10';font-size:1.9rem;margin-top:2.2rem">Règle d'or : l'app s'adapte à l'utilisateur, pas l'inverse.</p>

---

<div class="chap">1.3.7 · Exercice 1</div>

# Exercice 1 · Analyse d'appareils

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue" style="text-align:center"><b style="font-size:1.4rem">iPhone 17</b></div>
<div class="px-card" style="text-align:center"><b style="font-size:1.4rem">Galaxy S25</b></div>
</div>

<div class="px-card yellow mt-8">

Quelles différences techniques (**écran**, **densité**, **capteurs**) influencent le design d'une même application ?

</div>

---

<div class="chap">1.3.7 · Exercice 2</div>

# Exercice 2 · Et si Instagram était en paysage ?

<p>Seul ou par deux · sur papier ou dans Figma / Excalidraw · <b>20 minutes</b></p>

<div class="grid grid-cols-2 gap-6 mt-4 items-center">
<div class="px-card blue" style="text-align:center">
<div style="width:190px;height:110px;border:4px solid var(--ink);margin:.3rem auto .7rem;background:#fff;display:flex;align-items:center;justify-content:center;font-family:'Jersey 10';font-size:4.5rem;line-height:1">?</div>
Redessinez un écran principal en paysage : le <b>fil d'actualité</b> ou la <b>messagerie</b>.
</div>
<div class="px-card">

À vous de décider **où placer chaque élément**&nbsp;: menus, boutons, contenus...

**Plusieurs réponses sont valables.** Laissez parler votre imagination, et soyez prêts à expliquer vos choix.

</div>
</div>

<p class="mt-6" style="font-family:'Jersey 10';font-size:1.6rem">Rendu : votre maquette en paysage</p>
