---
title: 1.2 Les standards ergonomiques et l'expérience utilisateur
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

# 1.2 Ergonomie et expérience utilisateur<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Concevoir des interfaces qui s'adaptent à l'humain, et non l'inverse.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">1.2 · Objectifs</div>

# À la fin de ce chapitre, vous savez...

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="px-card blue"><b>01</b><p>Expliquer ce qu'est un <b>standard ergonomique</b> et pourquoi il compte sur mobile.</p></div>
<div class="px-card"><b>02</b><p>Décrire les <b>7 principes</b> de la norme EN ISO 9241-110.</p></div>
<div class="px-card"><b>03</b><p>Identifier les grands <b>principes UX/UI</b> sur mobile.</p></div>
<div class="px-card yellow"><b>04</b><p>Appliquer les <b>bonnes pratiques</b> d'ergonomie dans une interface.</p></div>
</div>

---

<div class="chap">1.2.1 · Introduction</div>

# L'ergonomie, c'est quoi ?

<div class="px-card yellow mt-4" style="font-size:1.3rem">
Adapter un système à ses utilisateurs pour qu'il soit <b>facile</b>, <b>efficace</b> et <b>agréable</b> à utiliser : rapidement, sans effort inutile, sans frustration.
</div>

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>Petit écran</b><p>Chaque pixel compte.</p></div>
<div class="px-card"><b>En mouvement</b><p>L'attention de l'utilisateur est limitée.</p></div>
<div class="px-card"><b>Au doigt</b><p>Tactile, parfois au soleil, dans le bruit ou dans un bus qui secoue.</p></div>
</div>

---

<div class="chap">1.2.1 · Ergonomie et esthétique</div>

# Joli ne veut pas dire ergonomique

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

### Ergonomie et esthétique
Une app peut être superbe mais pénible à utiliser. À l'inverse, une interface simple et sobre peut offrir une excellente expérience.

</div>
<div class="px-card blue">

### Exemple : une messagerie
Envoyer un message doit prendre **moins de trois actions** : ouvrir, taper, envoyer. S'il faut fouiller dans des menus, c'est raté.

</div>
</div>

<p style="font-family:'Jersey 10';font-size:1.9rem;margin-top:2.2rem">L'interface s'adapte à l'humain, pas l'inverse.</p>

---

<div class="chap">1.2.2 · La norme EN ISO 9241-110</div>

# La norme EN ISO 9241-110

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue">

### Ce que c'est
Les **principes ergonomiques de base** des interfaces homme-machine. Un cadre pour juger si une app est vraiment **centrée sur l'utilisateur**.

</div>
<div class="px-card">

### Version actuelle : 2020
Elle remplace la version de 2006. Pensée au départ pour les logiciels de bureau, elle s'applique aussi au **web et au mobile**.

</div>
</div>

<div class="px-card yellow mt-8"><b>Nouveau en 2020 :</b> l'<b>engagement de l'utilisateur</b> devient un principe à part entière.</div>

---

<div class="chap">1.2.2 · Les 7 principes (1 à 4)</div>

# Les 7 principes · 1 à 4

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>1. Adéquation aux tâches</b><p>Faire la tâche sans étapes inutiles. <i>Créer une note en un clic.</i></p></div>
<div class="px-card"><b>2. Autodescriptivité</b><p>On comprend où on est et ce qu'on peut faire. <i>Icône poubelle, titre clair.</i></p></div>
<div class="px-card"><b>3. Conformité aux attentes</b><p>Ça marche comme prévu, selon les conventions. <i>Le bouton Retour est là où on l'attend.</i></p></div>
<div class="px-card blue"><b>4. Facilité d'apprentissage</b><p>L'app se découvre facilement. <i>Petit tutoriel au premier lancement.</i></p></div>
</div>

---

<div class="chap">1.2.2 · Les 7 principes (5 à 7)</div>

# Les 7 principes · 5 à 7

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue"><b>5. Contrôlabilité</b><p>L'utilisateur garde la main : annuler, interrompre, revenir. <i>Annuler l'envoi d'un e-mail.</i></p></div>
<div class="px-card"><b>6. Robustesse face aux erreurs</b><p>Éviter les erreurs et les corriger facilement. <i>Confirmation avant une suppression.</i></p></div>
<div class="px-card yellow"><b>7. Engagement de l'utilisateur</b><p>Donner envie et inspirer confiance. <i>Animations agréables, transparence sur les données.</i></p></div>
</div>

<p class="mt-8">Ce ne sont pas des règles rigides, mais des <b>repères</b> pour juger si une interface est claire et rassurante.</p>

---

<div class="chap">1.2.3 · UX et UI</div>

# UX ou UI ?

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue">

### UX · User Experience
L'**expérience vécue** : est-ce utile, efficace, agréable ? Quelles émotions ?

</div>
<div class="px-card">

### UI · User Interface
L'**aspect visuel et interactif** : boutons, typographie, couleurs, icônes.

</div>
</div>

<div class="px-card yellow mt-8">Objectif commun : une app <b>utile</b>, <b>simple</b>, <b>cohérente</b> et <b>agréable</b>.</div>

---

<div class="chap">1.2.3 · Clarté et hiérarchie</div>

# Clarté et hiérarchie visuelle

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

Une bonne interface **guide le regard** : titre clair, action principale mise en avant, espacements cohérents.

</div>
<div class="px-card blue">

### Exemple
Dans une app de transport, « Acheter un billet » est bien plus visible que « Historique des voyages ».

</div>
</div>

---

<div class="chap">1.2.3 · Cohérence graphique</div>

# Cohérence graphique

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

Couleurs, icônes et comportements restent **identiques d'un écran à l'autre**. On ne réapprend pas l'interface à chaque écran.

</div>
<div class="px-card blue">

### Exemple
Si le bouton de validation est vert sur un écran, il ne devient pas rouge ailleurs.

</div>
</div>

---

<div class="chap">1.2.3 · Feedback immédiat</div>

# Feedback immédiat

Chaque action déclenche une **réaction** visible, sonore ou haptique.

<div class="grid grid-cols-3 gap-6 mt-6">
<div class="px-card blue"><b>Visuel</b><p>Animation de chargement, icône qui se coche.</p></div>
<div class="px-card"><b>Message</b><p>Confirmation ou notification.</p></div>
<div class="px-card"><b>Haptique</b><p>Légère vibration.</p></div>
</div>

<p class="mt-8"><b>Exemple :</b> le cœur qui se remplit quand on ajoute un favori.</p>

---

<div class="chap">1.2.3 · Prévisibilité et contrôle</div>

# Prévisibilité et contrôle

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

L'utilisateur sait toujours **où il se trouve** et **ce qui va se passer**. Transitions douces et titres d'écran clairs.

</div>
<div class="px-card blue">

### Exemple
La barre de navigation montre l'onglet actif : Accueil, Profil, Paramètres.

</div>
</div>

---

<div class="chap">1.2.3 · Accessibilité</div>

# Accessibilité

Une interface utilisable par **tous**, y compris avec un handicap visuel, auditif ou moteur.

<div class="grid grid-cols-2 gap-5 mt-5">
<div class="px-card blue"><b>Texte ajustable</b><p>Respecter la taille choisie dans les réglages.</p></div>
<div class="px-card"><b>Contraste</b><p>Au moins <b>4.5:1</b> pour le texte (WCAG 2.2).</p></div>
<div class="px-card"><b>Zones tactiles</b><p>Au moins <b>44 × 44 pt</b> (iOS) et <b>48 × 48 dp</b> (Android).</p></div>
<div class="px-card blue"><b>Lecteurs d'écran</b><p>Compatible VoiceOver et TalkBack.</p></div>
</div>

---

<div class="chap">1.2.4 · Guidelines · Apple</div>

# Apple · Human Interface Guidelines

<div class="grid grid-cols-3 gap-5 mt-4">
<div class="px-card blue"><b>Hiérarchie</b><p>Les commandes flottent au-dessus du contenu et le mettent en valeur.</p></div>
<div class="px-card"><b>Harmonie</b><p>Les formes de l'interface suivent celles de l'appareil.</p></div>
<div class="px-card"><b>Cohérence</b><p>Suivre les conventions, quelle que soit la taille d'écran.</p></div>
</div>

<div class="px-card yellow mt-6"><b>Depuis iOS 26 (2025) : Liquid Glass.</b> Barres et boutons ressemblent à du verre qui laisse voir le contenu derrière.</div>

<p class="mt-4" style="font-size:.95rem">Avant 2025, les HIG parlaient de clarté, déférence et profondeur : vous les trouverez encore souvent en ligne.</p>

---

<div class="chap">1.2.4 · Guidelines · Google</div>

# Google · Material Design

<div class="timeline" style="grid-template-columns:repeat(3,1fr)">
<div><div class="year">2014</div><p><b>Material Design</b><br>Métaphore du papier et de la lumière, ombres</p></div>
<div><div class="year">2021</div><p><b>Material You (M3)</b><br>Les couleurs s'adaptent au fond d'écran</p></div>
<div><div class="year">2025</div><p><b>M3 Expressive</b><br>Plus de couleurs, formes variées, animations « à ressort »</p></div>
</div>

<div class="grid grid-cols-3 gap-5 mt-8">
<div class="px-card blue"><b>Personnalisation</b></div>
<div class="px-card"><b>Hiérarchie visuelle</b></div>
<div class="px-card"><b>Cohérence</b> entre apps Android</div>
</div>

---

<div class="chap">1.2.4 · Comparaison</div>

# HIG vs Material Design

| | Apple HIG | Google Material Design |
|---|---|---|
| Philosophie | Minimalisme et élégance | Expressivité et personnalisation |
| Interaction | Gestes naturels, transitions douces | Animations « à ressort », retours visibles |
| Ton visuel | Neutre, transparent (Liquid Glass) | Coloré, couleurs dynamiques |
| Flexibilité | Environnement fermé et cohérent | Environnement ouvert et personnalisable |

<div class="px-card yellow mt-6">Respectez les conventions du système sur lequel vous travaillez, pour ne pas dépayser vos utilisateurs.</div>

---

<div class="chap">1.2.5 · Bonnes pratiques · Un objectif par écran</div>

# Un objectif par écran

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

Chaque écran a une **intention claire** : consulter, acheter, envoyer. Trop d'actions majeures au même endroit, et l'utilisateur se perd.

</div>
<div class="px-card blue">

### Exemple
Une app bancaire sépare « Solde », « Paiements » et « Paramètres ».

</div>
</div>

---

<div class="chap">1.2.5 · Bonnes pratiques · Navigation</div>

# Navigation simple et cohérente

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

On sait toujours **où on est** et **comment revenir en arrière**. Menus et boutons visibles, logiques, constants.

</div>
<div class="px-card blue">

### Exemple
Une barre en bas d'écran avec **3 à 5 onglets** maximum : Accueil, Recherche, Profil...

</div>
</div>

---

<div class="chap">1.2.5 · Bonnes pratiques · L'essentiel d'abord</div>

# Prioriser le contenu essentiel

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card">

L'espace est limité : l'information la plus importante va **en haut**, lisible en un regard.

</div>
<div class="px-card blue">

### Exemple
Une app météo affiche d'abord la température actuelle, puis les prévisions détaillées.

</div>
</div>

---

<div class="chap">1.2.5 · Bonnes pratiques · Erreurs</div>

# Des messages d'erreur clairs

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card grey" style="text-align:center">
<p style="font-size:1rem">Plutôt que</p>
<p style="font-family:'Jersey 10';font-size:2.4rem">Erreur 401</p>
</div>
<div class="px-card blue" style="text-align:center">
<p style="font-size:1rem">Préférez</p>
<p style="font-size:1.3rem"><b>Le mot de passe doit contenir au moins 8 caractères.</b></p>
</div>
</div>

<p class="mt-8">Bonus : proposez toujours une <b>solution</b> ou un lien direct pour corriger.</p>

---

<div class="chap">1.2.5 · Bonnes pratiques · Tester</div>

# Tester, observer, ajuster

<div class="steps" style="grid-template-columns:repeat(3,1fr)">
<div class="px-card blue"><div class="n">1</div><b>Tester</b><p>Avec de vrais utilisateurs</p></div>
<div class="px-card"><div class="n">2</div><b>Observer</b><p>Où bloquent-ils ? Où hésitent-ils ?</p></div>
<div class="px-card yellow"><div class="n">3</div><b>Ajuster</b><p>Corriger les points de friction</p></div>
</div>

<p style="margin-top:2.2rem">Une interface n'est jamais parfaite du premier coup. On le verra en détail au chapitre <b>5.2</b>.</p>

---

<div class="chap">1.2.6 · Exercice 1</div>

# Exercice 1 · Évaluer l'ergonomie d'une app

<div class="px-card blue mt-6">

Choisissez une app que vous utilisez souvent (Instagram, CFF...) et analysez-la selon **3 principes** de la norme EN ISO 9241-110.

</div>

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="px-card"><b>Forces et faiblesses</b><p>Qu'est-ce qui marche bien, qu'est-ce qui gêne ?</p></div>
<div class="px-card"><b>Deux principes à vérifier</b><p>Conformité aux attentes et robustesse face aux erreurs.</p></div>
</div>

---

<div class="chap">1.2.6 · Exercice 2</div>

# Exercice 2 · Apple ou Google ?

<p>Par deux, avec votre propre téléphone · <b>20 minutes</b></p>

<div class="grid grid-cols-3 gap-4 mt-3" style="font-size:1rem">
<div class="px-card blue" style="text-align:center"><b>Mail</b> vs <b>Gmail</b></div>
<div class="px-card" style="text-align:center"><b>Plans</b> vs <b>Google Maps</b></div>
<div class="px-card" style="text-align:center"><b>Calendrier</b> vs <b>Google Agenda</b></div>
</div>

<div class="grid grid-cols-4 gap-4 mt-5" style="font-size:.95rem">
<div class="px-card"><b>Navigation</b><p>Onglets ? Retour ?</p></div>
<div class="px-card"><b>Composants</b><p>Boutons, menus, bouton flottant</p></div>
<div class="px-card"><b>Apparence</b><p>Typo, icônes, couleurs</p></div>
<div class="px-card"><b>Gestes</b><p>Même geste, même résultat ?</p></div>
</div>

<div class="px-card yellow mt-5">

Chaque différence vient-elle des **HIG** ou de **Material** ? Quelle app est la plus ergonomique, selon quel principe ISO ?

</div>

<p class="mt-3" style="font-size:.9rem">Sur Android : l'app Google sur votre téléphone + les captures de l'app Apple (App Store).</p>
