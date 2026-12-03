# 🧬 1.3 - Caractéristiques des appareils mobiles

<iframe src="/slides/1-3-appareils-mobiles/" title="1.3 Caractéristiques des appareils mobiles" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/1-3-appareils-mobiles/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de : 
- Identifier les **caractéristiques physiques et logicielles** des principaux appareils mobiles.
- Comprendre l'impact des **tailles d'écran**, **résolutions** et **orientations** sur le design d'une application.
- Adapter vos interfaces aux **modes de saisie et aux contextes d'usages**

## 🖼️ 1.3.1 Panorama des appareils mobiles
Les appareils mobiles regroupent l'ensemble des dispositifs **portables** intégrant un **écran**, une **connexion réseau** et une **capacité d'interaction tactile ou vocale**.

### 🔍 Typologie des appareils
- **Smartphones** : appareils les plus courants, orientés vers la communication et la polyvalence.
- **Tablettes** : écrans plus grands, utilisés pour la lecture, la vidéo, la bureautique et la création.
- **Montres connectées (smartwatches)** : interactions limitées, orientées vers la santé et les notifications rapides.
- **Objets connectés (IoT)** : assistants vocaux, capteurs de maison, écrans embarqués, etc.
- **Appareils pliables** : un grand écran qui se plie en deux (ex. Samsung Galaxy Z Fold, Google Pixel Fold).

::: details **💡 Exemples concrets** {open}
Une application de messagerie n'aura pas le même comportement :
- Sur une **smartwatch**, elle affiche simplement les notifications. Sur certaines, l'utilisateur peut répondre par message prédéfini, par transcription textuelle via la voix ou par écriture manuscrite.
- Sur un **smartphone**, elle permet de rédiger et d'envoyer des messages.
- Sur une **tablette**, elle affiche la conversation et la liste des contacts en même temps.
:::

### 🔀 Diversité des formats
La multiplication des formats impose aux concepteurs d'applications de **penser adaptabilité**.
L'interface doit rester claire et utilisable quel que soit l'appareil.
C'est ce qu'on appelle le **design adaptatif** ou *responsive design*.
> 🎯 Objectif : une application bien conçue doit "respirer" sur un grand écran et rester claire sur un petit.

## 🖥️ 1.3.2 Affichage, tailles et résolutions
L'un des défis majeurs du développement mobile réside dans la **variété des écrans**.
Deux téléphones peuvent avoir la même taille physique mais une **densité de pixels** très différente, ce qui modifie la netteté, la lisibilité et la perception visuelle.

### 📐 Les notions essentielles
- **Taille d'écran (en pouces)**: distance diagonale de l'affichage (ex. 6,3" = 16 cm).
- **Résolution (en pixels)** : nombre de points lumineux affichés (ex. 2622 × 1206 pixels).
- **Densité (ppi ou dpi)** : nombre de pixels par pouce, influençant la netteté. (ex. 460 ppi).
- **Pixel ratio** : rapport entre pixels physiques et pixels logiques utilisés par le système. (ex. iPhone Retina : 2x ou 3x).

::: tip **📘 Pourquoi c'est important ?**
Une interface conçue pour un écran basse densité peut paraître **trop petite** ou **floue** sur un écran Retina ou AMOLED.
Les développeurs doivent donc concevoir leurs éléments graphiques de manière **proportionnelle** et **scalable**.
:::

### 📊 Exemple comparatif
| Appareil   | Taille écran | Résolution | Densité | Système |
| ---------- | ------------ | ---------- | ------- | ------- |
| iPhone 17  | 6.3"         | 2622×1206  | 460 ppi | iOS     |
| Galaxy S25 | 6.2"         | 2340×1080  | 416 ppi | Android |
| iPad (A16) | 10.9"        | 2360×1640  | 264 ppi | iPadOS  |

**💡 Observation :**
L'iPhone 17 a presque **deux fois plus de pixels par pouce** que l'iPad. Si on dessinait un bouton de 100 pixels physiques, il serait donc presque deux fois plus petit sur l'iPhone.
C'est pour ça que les systèmes travaillent en **pixels logiques** (points sur iOS, *dp* sur Android) : un bouton de 44 points garde à peu près la même taille réelle sur tous les appareils, il est juste **plus net** sur un écran à haute densité.

### 🧠 Bonnes pratiques de conception
- Utiliser des **valeurs relatives** (ex: `em`, `dp`, `sp`, `%`) plutôt que des pixels fixes.
- Privilégiez les **icônes vectorielles** (SVG, Material Icons).
- Tester vos interfaces sur **plusieurs densités d'écran**.
- Préférez des textes lisibles : minimum **16 px** (ou 16 sp) pour le texte courant sur mobile.
- Vérifiez les **marges et espacements** : trop petits = erreurs de saisie.

> 💬 Conseil : dans Android Studio ou Xcode, utilisez les simulateurs d'appareils pour vérifier la cohérence du rendu.

## 🔃 1.3.3 Orientation et adaptation de l'affichage
Les appareils mobiles permettent généralement **deux orientations principales** :
- **Portrait** (vertical) : lecture, navigation, messagerie.
- **Paysage** (horizontal) : vidéo, saisie de texte, tableaux de bord, jeux (majoritairement, bien qu'une tendance verticale existe aussi pour les smartphones).
L'application doit être capable de **s'adapter automatiquement** à ces changements d'orientation.

[//]: # (::: danger)

[//]: # (**AJOUTER PHOTOS ? EXEMPLES ? DANS DES APPLICATIONS ? ETC**)

[//]: # (:::)

[//]: # (::: danger)

[//]: # (***CHAPITRE SUR LES TYPES D'APPLICAITON ? PAR EXEMPLE LES JEUX, POURQUOI EN PAYSAGE, POURQUOI PORTRAIT, QUEL INTERET, ETC. ?***)

[//]: # (:::)
### 🔄️ Rotation automatique
Lorsque l'utilisateur fait pivoter l'appareil, le système d'exploitation réorganise automatiquement les éléments selon les **règles définies dans le design.**
Les développeurs peuvent choisir de :
- **Verrouiller** l'orientation (utile pour un jeu ou une vidéo).
- **Autoriser** l'adaptation dynamique (utile pour la lecture, les formulaires, etc.)

::: details **💡 Exemples concrets :** {open}
- **YouTube :** la vidéo bascule en plein écran lors de la rotation en paysage.
- **Google Maps :** l'interface s'adapte, mais conserve la position du menu principal.
- **Jeux mobiles :** orientation fixe pour garantir la jouabilité et le confort. Clash Royale est en portrait, PUBG Mobile en paysage.
:::

### 🎨 Bonnes pratiques
- Concevez vos écrans avec des **zones flexibles** qui se redimensionnent automatiquement.
- Évitez les éléments fixes (coordonnées absolues).
- Testez la **continuité visuelle** lors du passage portrait ↔️ paysage.
- Utilisez des layouts responsives (ex: `Flexbox`, `Grid`, `ConstraintLayout`).
> 💬 Exemple  : Dans une application de calendrier, le mode **portrait** affiche la liste des événements, tandis que le mode **paysage** affiche la **vue mensuelle complète**.

## 👆 1.3.4 Méthodes de saisie et interactions
L'une des grandes particularités des appareils mobiles réside dans la **diversité des modes d'interaction**. Contrairement à un ordinateur, le mobile offre des moyens variés de communiquer avec le système : **toucher**, **voix**, **gestes**, **stylet**, et parfois même **mouvements physiques**.

### ✋ Le tactile : la norme dominante
L'écran tactile est l'interface principale des appareils mobiles.
Il permet à l'utilisateur d'interagir directement avec les éléments visuels, sans périphérique intermédiaire.

**Les gestes les plus courants :**
- **Tap** ➡️ toucher bref pour sélectionner.
- **Double-tap** ➡️ zoomer ou valider.
- **Swipe** ➡️ faire glisser un contenu (ex. galerie d'images ou naviguer)
- **Long press** ➡️ afficher des options supplémentaires / menu contextuel.
- **Pinch / spread** ➡️ zoomer en avant ou en arrière.

::: details **💡 Exemples concrets :** {open}
Dans une application de cartes, le "pinch" permet de zoomer tandis qu'un "swipe" déplace la vue.
> 🎯 Une bonne application reconnaît plusieurs gestes **sans confusions** et offre un **feedback clair** (vibration, son, animation)

:::

### 🎙️ La saisie vocale et les assistants
Les interfaces vocales se développent grâce aux **assistants intelligents** comme Siri, Gemini (qui remplace Google Assistant) ou Alexa.
Elles permettent :
- La **dictée vocale** (ex. écrire un message sans taper).
- Les **commandes vocales** (ex. "ouvre YouTube", "mets un minuteur").
- L'**analyse du langage naturel** pour interagir plus naturellement

::: details **💡 Exemples concrets :** {open}
Dans Google Maps, vous pouvez dire "itinéraire vers la maison" sans toucher l'écran.
:::
::: warning ⚠️ Limites
La voix est utile pour la rapidité, mais moins adaptée aux environnements bruyants ou aux interactions nécessitant de la précision.
:::

### ✒️ Le stylet et les entrées manuscrites
Certains appareils comme le **Samsung Galaxy S Ultra** (S Pen) ou l'**iPad** (Apple Pencil) intègrent ou acceptent un stylet.
Le stylet permet :
- Une **saisie manuscrite** précise.
- Le **dessin** et la **retouche photo**.
- Une **interaction plus fine** (sélection d'un texte, surlignage, annotation).

::: details **💡 Exemples concrets :** {open}
Dans une application de prise de notes, le stylet peut transformer une écriture manuscrite en texte numérique.
:::

### 🤳 Autres méthodes d'interaction
- **Capteurs de proximité :** activation automatique d'actions en fonction de la distance (ex. éteindre l'écran lorsqu'on approche le téléphone de l'oreille).
- **Retour haptique :** vibration subtile qui confirme une action. (ex. vibration lorsqu'on met le téléphone en mode silencieux via le bouton latéral).
> 💬 Ces interactions rendent l'expérience plus naturelle, mais nécessitent une conception rigoureuse pour éviter les erreurs de manipulation.


## 🚨 1.3.5 Capteurs et contextes d'utilisation
Les appareils mobiles sont de véritables **boîtes à capteurs**, capables de détecter le mouvement, la lumière, la localisation, et même les données biométriques.
Ces capteurs enrichissent les applications et permettent des **expériences contextuelles et personnalisées**.

### 📍 Capteurs courants
| Type de capteur           | Fonction                               | Exemple d’utilisation                        |
| ------------------------- | -------------------------------------- | -------------------------------------------- |
| **GPS**                   | Localiser l’utilisateur                | Applications de navigation, météo, livraison |
| **Accéléromètre**         | Détecter l’inclinaison et le mouvement | Compteur de pas, rotation d’écran            |
| **Gyroscope**             | Mesurer la rotation                    | Jeux de course, réalité augmentée            |
| **Capteur de proximité**  | Détecter la présence                   | Éteindre l’écran pendant un appel            |
| **Capteur de lumière**    | Ajuster la luminosité                  | Économie d’énergie, confort visuel           |
| **Microphone / caméra**   | Capturer son et image                  | Appels, reconnaissance vocale, scan QR       |
| **Capteurs biométriques** | Authentification                       | Empreinte digitale, reconnaissance faciale   |

### ⚙️ Combiner les capteurs
Certaines applications utilisent plusieurs capteurs pour offrir une expérience plus riche et plus fluide.

::: details **💡 Exemple concret :** {open}
Si on prend l'exemple de **Pokémon GO**, l'application utilise le **GPS** pour **localiser** le joueur, l'**accéléromètre** pour détecter les **mouvements** et s'assurer que le joueur est **en train de marcher**, la **caméra** pour **afficher les Pokémon** en **réalité augmentée** et le **gyroscope** pour **ajuster l'affichage** en fonction de l'**orientation** du téléphone.
:::

## 🛑 1.3.6 Contraintes et contextes d'usage
Une application mobile n'est jamais utilisée dans un environnement idéal.
Les concepteurs doivent anticiper les **situations réelles** dans lesquelles les utilisateurs interagiront avec leur appareil.

### 🌻 Contexte environnemental
- **Lumière variable** : l'écran doit rester lisible au soleil.
- **Bruit ambiant** : la saisie vocale peut échouer.
- **Mouvements** : l'utilisateur peut marcher, conduire (👀) ou être dans les transports.
> 💬 Exemple : une application GPS doit rester utilisable d'une seule main, même en mouvement.

### 🪫 Contraintes techniques
- **Autonomie limitée** : une app énergivore sera vite désinstallée.
- **Performance** : certains appareils anciens supportent mal les animations complexes.
- **Connectivité** : prévoir des modes **hors-ligne** ou des **sauvegardes locales**.
> 💬 Exemple : une app de prise de notes doit fonctionner sans connexion et se synchroniser ensuite.

### 🤓 Facteurs humains
- **Fatigue visuelle** : éviter les interfaces trop lumineuses et surchargées
- **Taille et précision du doigt** : prévoir de grandes zones tactiles (minimum **44 × 44 pt** sur iOS, **48 × 48 dp** sur Android).
- **Interruptions fréquentes** : prévoir la sauvegarde automatique de l'état de l'application.
> **🥇 Règle d'or** : une application mobile doit s'adapter à l'utilisateur, pas l'inverse.

## 🧩 1.3.7 Activités pédagogiques
### 📝 Exercice 1 - Analyse d'appareils
Comparez deux modèles de smartphone récents (ex. iPhone 17 vs Samsung Galaxy S25).
> ➡️ Quelles différences techniques (écran, densité, capteurs) influencent le design d'une même application ?

### 🎨 Exercice 2 - Et si Instagram était en paysage ?
*Individuellement ou par deux. 20 minutes. Sur papier ou avec un outil de maquette (Figma, Excalidraw...).*

L'application Instagram ne fonctionne qu'en **portrait**. Imaginez que vous deviez la concevoir en **paysage** : redessinez l'écran principal (le fil d'actualité) dans ce format.

Posez-vous les questions suivantes en dessinant :

> ➡️ Où placez-vous la **barre de navigation** (Accueil, Recherche, Créer, Reels, Profil) : en bas, sur le côté, ailleurs ?
>
> ➡️ Que deviennent les **stories** en haut de l'écran ?
>
> ➡️ Comment affichez-vous une **publication** : la photo à gauche et les commentaires à droite ? une seule photo ou plusieurs côte à côte ?
>
> ➡️ Où vont les boutons **J'aime**, **Commenter** et **Partager** pour rester accessibles avec les pouces ?

> ➡️ **Rendu :** votre maquette en paysage, avec 2-3 annotations qui expliquent vos choix.

[//]: # (### Exercice 3 - Interactions et capteurs)

[//]: # (Imaginez une application exploitant un capteur spécifique &#40;GPS, micro, gyroscope&#41;)

[//]: # (> ➡️ Décrivez comment ce capteur améliore l'expérience utilisateur.)

[//]: # (> )

[//]: # (> ➡️ Quelles contraintes cela impose-t-il au design et à l'ergonomie ?)

## 🔗 1.3.8 Références et ressources
::: tip **📗 Ressource complémentaire :**
https://uxdesign.cc/three-simple-rules-of-good-touch-design-4590e0dd1979
:::


- [Apple Human Interface Guidelines - Accessibility (tailles minimales)](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [Google Developers - Responsive Layouts](https://developer.android.com/develop/ui/views/layout/responsive-adaptive-design-with-views?hl=fr)
- [Apple Human Interface Guidelines - Device Adaptivity and Layout](https://developer.apple.com/design/human-interface-guidelines/layout)
- [W3C - Device and Sensors APIs](https://www.w3.org/TR/generic-sensor/)
- [UX Design.cc - Designing for Touch Interfaces](https://uxdesign.cc/three-simple-rules-of-good-touch-design-4590e0dd1979)
- [Android Docs - Input and Gestures](https://developer.android.com/develop/ui/views/touch-and-input/input?hl=fr)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Ce chapitre présente la diversité des appareils et l’impact des formats d’écran, résolutions et densités sur le design. Il détaille l’adaptation à l’orientation, les modes de saisie et les gestes. Il aborde les capteurs, les contextes d’usage réels et les contraintes qui imposent un design responsive et robuste.
:::

