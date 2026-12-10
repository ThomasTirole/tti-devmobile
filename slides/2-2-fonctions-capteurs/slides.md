---
title: 2.2 Fonctions et capteurs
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

# 2.2 Fonctions et capteurs<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Ce que le téléphone perçoit, ce qu'il produit, et ce qu'une app a le droit d'en faire.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">2.2 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Citer</b> les principaux capteurs et actionneurs, avec un usage pour chacun.</p></div>
<div class="px-card"><b>02</b><p><b>Dire</b> ce qu'on peut utiliser selon le type d'app (web, hybride, cross, native).</p></div>
<div class="px-card yellow"><b>03</b><p><b>Appliquer</b> les bonnes pratiques de permissions et de vie privée (nLPD).</p></div>
</div>

---

<div class="chap">2.2.1 · Introduction · Les sens du smartphone</div>

# Percevoir et agir

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Capteurs : il perçoit</b><p><b>Voir</b> (caméra), <b>entendre</b> (micro), <b>sentir ses mouvements</b> (accéléromètre, gyroscope), <b>savoir où il est</b> (GPS), <b>sentir l'altitude</b> (baromètre).</p></div>
<div class="px-card yellow"><b>Actionneurs : il agit</b><p><b>Vibrer</b>, émettre un <b>son</b> ou une <b>voix</b>, allumer le <b>flash</b>, afficher une <b>notification</b>.</p></div>
</div>

<p class="mt-8">L'app y accède par les <b>API du système</b> ou par un <b>plugin</b> (Capacitor, Flutter, React Native).</p>

---

<div class="chap">2.2.1 · Introduction · Exemple</div>

# Une app de course utilise presque tout

<div class="grid grid-cols-3 gap-4 mt-4">
<div class="px-card blue" v-click><b>GPS</b><p>Distance, vitesse, tracé.</p></div>
<div class="px-card blue" v-click><b>Accéléromètre</b><p>Pas et cadence, même dans un tunnel.</p></div>
<div class="px-card blue" v-click><b>Baromètre</b><p>Dénivelé.</p></div>
<div class="px-card" v-click><b>Bluetooth</b><p>Le cardio de la montre.</p></div>
<div class="px-card yellow" v-click><b>Vibration</b><p>À chaque kilomètre.</p></div>
<div class="px-card yellow" v-click><b>Voix</b><p>« Kilomètre 5, 5 min 12 au kilomètre. »</p></div>
</div>

---

<div class="chap">2.2.2 · Géolocalisation · Principe</div>

# Où suis-je ?

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Satellites (GNSS)</b><p>GPS (USA), Galileo (Europe), GLONASS (Russie), BeiDou (Chine). Quelques mètres, à l'extérieur.</p></div>
<div class="px-card"><b>Antennes mobiles</b><p>Approximatif, mais marche à l'intérieur.</p></div>
<div class="px-card"><b>Wi-Fi et Bluetooth</b><p>Les réseaux visibles aident en intérieur.</p></div>
<div class="px-card"><b>Capteurs de mouvement</b><p>Lissent le tracé entre deux mesures.</p></div>
</div>

<p class="mt-6">Plus de précision = <b>plus de batterie</b> consommée.</p>

---

<div class="chap">2.2.2 · Géolocalisation · Utilisations</div>

# On la croise partout

<div class="grid grid-cols-5 gap-6 mt-2 items-start">
<div class="col-span-2">

- **Navigation** : Google Maps, Waze
- **Transport, livraison** : Uber, Uber Eats
- **Sport** : Strava, Runna
- **Réseaux sociaux** : lieu d'une story
- **Météo** : là où l'on est

</div>
<img src="/insta-geoloc.gif" alt="Géolocalisation dans Instagram" style="height:21rem;border:4px solid var(--ink)" />
<img src="/ios-pastille-loc.png" alt="Pastille de localisation iOS" class="col-span-2" style="border:4px solid var(--ink)" />
</div>

---

<div class="chap">2.2.2 · Géolocalisation · Bonnes pratiques</div>

# La bonne précision, au bon moment

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card"><b>Au bon moment</b><p>Quand la fonction sert, pas au lancement de l'app.</p></div>
<div class="px-card blue"><b>La bonne précision</b><p>Une météo se contente d'une position approximative.</p></div>
<div class="px-card yellow"><b>Arrêter</b><p>Couper le suivi dès qu'il ne sert plus. L'arrière-plan seulement si indispensable.</p></div>
</div>

<p class="mt-8"><b>Météo</b> : une fois, approximatif. <b>Livraison</b> : en continu, précis.</p>

---

<div class="chap">2.2.3 · Mouvement et orientation</div>

# Comment il bouge, comment on le tient

| Capteur | Ce qu'il mesure | Exemple |
|---|---|---|
| Accéléromètre | Accélérations, pesanteur | Pas, chute, rotation de l'écran |
| Gyroscope | Vitesse de rotation (3 axes) | Jeux, panoramas, stabilisation |
| Magnétomètre | Champ magnétique terrestre | Boussole |
| Baromètre | Pression de l'air | Altitude, étages, dénivelé |

<p class="mt-6">Plugins : <b>@capacitor/motion</b> · <b>sensors_plus</b> (Flutter) · Core Motion (iOS) · SensorManager (Android)</p>

---

<div class="chap">2.2.3 · Mouvement et orientation · À savoir</div>

# Même une page web peut le lire

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Sur le web</b><p>Une page lit l'accéléromètre et le gyroscope. Sur <b>iPhone</b>, elle doit <b>demander l'autorisation</b>, après un appui sur un bouton.</p></div>
<div class="px-card yellow"><b>Batterie</b><p>Lire un capteur des dizaines de fois par seconde coûte cher. Adapter la <b>fréquence</b> au besoin, <b>arrêter</b> quand l'écran n'est plus affiché.</p></div>
</div>

---

<div class="chap">2.2.4 · Caméra et micro · Caméra</div>

# Bien plus que des photos

<div class="grid grid-cols-4 gap-4 mt-6">
<div class="px-card blue"><b>Photo, vidéo</b><p>Prendre ou choisir une image.</p></div>
<div class="px-card"><b>Codes QR</b><p>Et codes-barres.</p></div>
<div class="px-card"><b>Reconnaissance</b><p>Texte, visages, objets.</p></div>
<div class="px-card yellow"><b>Réalité augmentée</b><p>Un objet virtuel dans la pièce.</p></div>
</div>

<p class="mt-8">Plugins : <b>@capacitor/camera</b>, <b>@capacitor/barcode-scanner</b> · <b>camera</b> (Flutter) · CameraX · AVFoundation</p>

<p><b>Exemples :</b> Google Lens, Snapchat, les apps de scan de documents.</p>

---

<div class="chap">2.2.4 · Caméra et micro · Micro et pastilles</div>

# On vous voit, on vous entend

<div class="grid grid-cols-2 gap-8 mt-2 items-start">
<div>

- Messages vocaux, appels, visio
- Mesure du bruit ambiant
- Reconnaissance de musique (Shazam)

<p class="mt-4">iPhone : pastille <b>verte</b> = caméra, <b>orange</b> = micro. Android : indicateur vert en haut de l'écran.</p>
</div>
<div>
<img src="/ios-camera.png" alt="Caméra utilisée" style="border:4px solid var(--ink);margin-bottom:.8rem" />
<img src="/ios-micro.jpg" alt="Micro utilisé" style="border:4px solid var(--ink);width:60%" />
</div>
</div>

---

<div class="chap">2.2.5 · Reconnaissance et synthèse vocale</div>

# Comprendre et parler

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Reconnaissance vocale</b><p>Parole → texte. Dictée, commandes vocales, sous-titres automatiques.</p></div>
<div class="px-card yellow"><b>Synthèse vocale</b><p>Texte → parole. Annonces du GPS, coach de course, lecteurs d'écran (VoiceOver, TalkBack).</p></div>
</div>

<p class="mt-8">Plugins : <b>speech-recognition</b> et <b>text-to-speech</b> (Capacitor community) · <b>speech_to_text</b>, <b>flutter_tts</b> · Web Speech API (selon le navigateur)</p>

<p>Lien avec le <b>1.2</b> : la voix rend l'app utilisable sans regarder l'écran.</p>

---

<div class="chap">2.2.6 · Les actionneurs</div>

# Quand le téléphone agit

| Actionneur | Ce qu'il fait | Exemple |
|---|---|---|
| Vibration (haptique) | Vibration courte ou motif | Confirmer une action, chaque km |
| Haut-parleur | Son ou voix | Alarme, annonce vocale |
| Flash | Lumière | Lampe de poche |
| Écran | Couleur, animation | Retour visuel |
| Notifications | Message, même app fermée | Rappel, livraison en approche |

<p class="mt-4">Plugins : <b>@capacitor/haptics</b>, <b>local-notifications</b>, <b>push-notifications</b>. Sur le web, <b>pas de vibration sur iPhone</b>.</p>

---

<div class="chap">2.2.7 · Autres capteurs et fonctions spéciales</div>

# Et encore...

<div class="grid grid-cols-3 gap-4 mt-4">
<div class="px-card"><b>Proximité</b><p>Éteint l'écran pendant un appel.</p></div>
<div class="px-card"><b>Lumière ambiante</b><p>Règle la luminosité.</p></div>
<div class="px-card blue"><b>Biométrie</b><p>Empreinte, Face ID : se connecter, payer.</p></div>
<div class="px-card"><b>Santé</b><p>Cardio, oxygène, pas (souvent sur la montre).</p></div>
<div class="px-card yellow"><b>NFC</b><p>Sans contact à quelques cm : payer, lire une carte.</p></div>
<div class="px-card yellow"><b>Bluetooth</b><p>Montre, écouteurs, objets connectés.</p></div>
</div>

<p class="mt-6">Pour votre projet : la page <b>Capteurs et plugins</b> de l'atelier.</p>

---

<div class="chap">2.2.8 · Selon le type d'app</div>

# Le type d'app décide de ce qu'on peut utiliser

| Fonction | Web / PWA | Hybride | Cross et natif |
|---|---|---|---|
| Position, écran ouvert | Oui | Oui | Oui |
| Position écran verrouillé | Non | Avec un plugin | Oui |
| Caméra, micro, mouvement | Oui | Oui | Oui |
| Vibration | Android seulement | Oui | Oui |
| Notifications push | iPhone : si installée | Oui | Oui |
| Bluetooth, NFC | Chrome Android seulement | Avec un plugin | Oui |
| App de montre | Non | Non | En natif |

---

<div class="chap">2.2.9 · Permissions · Les choix de l'utilisateur</div>

# On demande, l'utilisateur décide

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Une seule fois</b><p>Android 11+ (position, micro, caméra). « Autoriser une fois » sur iOS.</p></div>
<div class="px-card"><b>Position approximative</b><p>Android 12+. Interrupteur « Position exacte » sur iOS.</p></div>
<div class="px-card"><b>Quelques photos seulement</b><p>Accès partiel ou limité aux photos.</p></div>
<div class="px-card yellow"><b>Notifications</b><p>Permission demandée depuis Android 13, depuis toujours sur iOS.</p></div>
</div>

<p class="mt-6">L'app <b>déclare</b> ses besoins, l'utilisateur <b>accepte au moment de l'usage</b> et peut <b>changer d'avis</b> dans les réglages.</p>

---

<div class="chap">2.2.9 · Permissions · Bien demander</div>

# Expliquer avant de demander

<div class="grid grid-cols-5 gap-8 mt-2 items-start">
<div class="col-span-3">

1. **Minimisation** : seulement ce qui sert, au moment où ça sert.
2. **Transparence** : dire pourquoi.
3. **Plan B** : l'app marche aussi si c'est non.
4. **Sécurité** : protéger, ne pas garder trop longtemps.
5. **Tester** avec des permissions refusées.

<div class="px-card yellow mt-4"><b>Android</b> : refusé deux fois, le système ne repose plus la question.</div>
</div>
<img src="/pokemongo-permission.png" alt="Demande de permission" class="col-span-2" style="height:22rem;border:4px solid var(--ink)" />
</div>

---

<div class="chap">2.2.9 · Vie privée · La loi</div>

# En Suisse : la nLPD

<p>Loi fédérale sur la protection des données, en vigueur depuis le <b>1er septembre 2023</b>. Le <b>RGPD</b> s'ajoute si l'app vise l'Union européenne.</p>

<div class="grid grid-cols-4 gap-3 mt-4">
<div class="px-card"><b>Licéité</b><p>Rien d'illégal : pas de données récupérées en douce.</p></div>
<div class="px-card"><b>Bonne foi</b><p>Pas de traitement caché : une lampe de poche qui lit les contacts, non.</p></div>
<div class="px-card blue"><b>Proportionnalité</b><p>Le minimum, le temps nécessaire : météo = position approximative.</p></div>
<div class="px-card blue"><b>Finalité</b><p>Le but annoncé : la position sert à livrer, pas à être revendue.</p></div>
<div class="px-card blue"><b>Transparence</b><p>Dire quoi, pourquoi, à qui : déclaration de confidentialité.</p></div>
<div class="px-card"><b>Exactitude</b><p>Des données justes, que l'on peut corriger dans l'app.</p></div>
<div class="px-card yellow"><b>Sécurité</b><p>HTTPS, mots de passe jamais en clair, RLS Supabase.</p></div>
</div>

---

<div class="chap">2.2.9 · Vie privée · Attention à la confusion</div>

# Permission ou consentement ?

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card"><b>Permission</b><p>La fenêtre du système : « Autoriser l'accès à la position ? »</p></div>
<div class="px-card blue"><b>Consentement</b><p>Une notion de la loi. En Suisse, pas nécessaire pour chaque traitement : il faut surtout <b>respecter les principes</b>. Le RGPD est plus strict.</p></div>
</div>

<div class="px-card yellow mt-8">Une app de livraison n'a pas besoin de votre consentement pour utiliser votre adresse : elle en a besoin pour vous livrer.</div>

---

<div class="chap">2.2.10 · Exercice · La boîte à outils des capteurs</div>

# À vous de jouer !

<div class="grid grid-cols-5 gap-6 mt-2 items-start">
<div class="col-span-1">
<img src="/physics-toolbox.jpg" alt="Physics Toolbox Sensor Suite" style="width:100%;border:4px solid var(--ink)" />
<p style="font-size:.85rem;margin-top:.4rem"><b>Physics Toolbox Sensor Suite</b><br/>Android et iPhone</p>
</div>
<div class="col-span-4">

- **Chute libre** (au-dessus d'un coussin) : que vaut l'accélération ?
- **Qui claque des doigts le plus fort ?** Sonomètre.
- **Générateur de son** : jusqu'où entendez-vous ?
- **Boussole affolée** près d'un objet en métal.
- **Baromètre** : la différence entre deux étages ?
- **Flash** sur le capteur de lumière d'un camarade.
- **Toupie** : le gyroscope.

<p class="mt-2">iPhone et Android voient-ils <b>les mêmes capteurs</b> ? Les capteurs peuvent varier d'un appareil à l'autre.</p>
</div>
</div>

---

<div class="chap">2.2 · Synthèse</div>

# Ce qu'il faut retenir

<div class="steps mt-6" style="grid-template-columns:repeat(4,1fr)">
<div class="px-card blue"><span class="n">1</span><p>Le téléphone <b>perçoit</b> (capteurs) et <b>agit</b> (actionneurs), et il sait <b>comprendre et parler</b>.</p></div>
<div class="px-card"><span class="n">2</span><p>Le <b>type d'app</b> limite l'accès : pas de position écran verrouillé en PWA, pas de vibration web sur iPhone.</p></div>
<div class="px-card"><span class="n">3</span><p>Chaque capteur sensible passe par une <b>permission</b>, demandée au bon moment et expliquée.</p></div>
<div class="px-card yellow"><span class="n">4</span><p><b>nLPD</b> : collecter le minimum, dire pourquoi, protéger.</p></div>
</div>
