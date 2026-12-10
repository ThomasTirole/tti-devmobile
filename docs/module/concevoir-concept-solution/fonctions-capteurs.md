# 📡 2.2 Fonctions et capteurs

<iframe src="/slides/2-2-fonctions-capteurs/" title="2.2 Fonctions et capteurs" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/2-2-fonctions-capteurs/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Citer les **principaux capteurs** d'un téléphone et une utilisation de chacun.
- Distinguer un **capteur** (le téléphone perçoit) d'un **actionneur** (le téléphone agit : vibration, son, flash, notification).
- Expliquer ce qu'une app peut faire avec la **voix** : reconnaissance vocale et synthèse vocale.
- Dire quels capteurs sont accessibles selon le **type d'application** (web/PWA, hybride, cross-plateforme, native).
- Appliquer les bonnes pratiques de **permissions** et de **vie privée** (nLPD en Suisse, RGPD en Europe).

## 🧭 2.2.1 Introduction : les sens du smartphone
Un smartphone est un **concentré de capteurs**. Comme nous, il peut **voir** (caméra), **entendre** (micro), **sentir ses mouvements** (accéléromètre, gyroscope), **savoir où il est** (GPS) et même **sentir l'altitude** (baromètre).

Il sait aussi **agir** sur le monde : vibrer, émettre un son, allumer le flash, afficher une notification. Ce sont les **actionneurs**.

::: details **💡 Exemple concret : une app de course à pied** {open}
Une app de course utilise presque tout ce chapitre en même temps :
- le **GPS** mesure la distance, la vitesse et dessine le tracé ;
- l'**accéléromètre** compte les pas et la cadence, et prend le relais quand le GPS décroche (tunnel, forêt dense) ;
- le **baromètre** mesure le dénivelé ;
- la **montre** envoie la fréquence cardiaque par **Bluetooth** ;
- le téléphone **vibre** à chaque kilomètre (un actionneur) ;
- une **voix** annonce « Kilomètre 5, 5 minutes 12 au kilomètre » (synthèse vocale).
:::

Pour lire un capteur, une app passe par les **API du système** (Android ou iOS) ou par un **framework** qui fait le pont : un **plugin Capacitor** pour une app hybride, un **package Flutter** ou **React Native** pour une app cross-plateforme.

## 📍 2.2.2 Géolocalisation
La **géolocalisation** permet à l'appareil de connaître sa **position** en temps réel. C'est l'une des fonctions les plus utilisées sur mobile.

### 🔧 Comment ça marche ?
Le téléphone combine plusieurs sources :
- **Les satellites** : on dit « GPS », mais le GPS n'est que le système américain. Le téléphone écoute en même temps **Galileo** (Europe), **GLONASS** (Russie) et **BeiDou** (Chine). L'ensemble s'appelle le **GNSS**. Plus il voit de satellites, plus la position est rapide et précise, surtout en ville ou au fond d'une vallée. Précision : quelques mètres, à l'extérieur.
- **Les antennes du réseau mobile** : une position approximative, même à l'intérieur.
- **Le Wi-Fi et le Bluetooth** : les réseaux Wi-Fi visibles aident à se situer en intérieur.
- **Les capteurs de mouvement** : ils lissent le tracé entre deux mesures.

Le système choisit la combinaison selon la précision demandée : plus elle est grande, plus la batterie souffre.

### 🙋‍♂️ Utilisations courantes
- **Navigation** : Google Maps, Waze.
- **Livraison et transport** : Uber, Uber Eats.
- **Sport** : Strava, Runna.
- **Réseaux sociaux** : lieu d'une publication ou d'une story.
- **Météo** : prévisions de l'endroit où l'on est.

::: details **📍 Géolocalisation dans Instagram**
![insta-geoloc.gif](/2.2/insta-geoloc.gif)

#### Pastille de localisation en utilisant « Plans »
![ios-pastille-loc.png](/2.2/ios-pastille-loc.png)
:::

### 🧰 API et plugins
| Plateforme | API ou plugin | Rôle |
| --- | --- | --- |
| **Android** | `FusedLocationProviderClient` | Combine GNSS, réseau et Wi-Fi en économisant la batterie |
| **iOS** | Core Location | Position, suivi des déplacements, zones (geofencing) |
| **Capacitor** | `@capacitor/geolocation` | Position actuelle ou suivie, via un pont natif |
| **Flutter** | `geolocator` | Position actuelle ou suivie |
| **Web** | Geolocation API | Position depuis le navigateur, seulement quand la page est ouverte |

### 👍 Bonnes pratiques
- Demander la position **au moment où on en a besoin**, pas au lancement de l'app.
- Demander la **précision dont on a besoin** : une météo se contente d'une position approximative.
- Arrêter le suivi dès qu'il ne sert plus, et éviter la position **en arrière-plan** quand ce n'est pas indispensable.

> **💬 Exemple**
>
> Une app météo a besoin de la position **une fois**, approximative. Une app de livraison doit suivre le livreur **en continu**, avec précision.

## 🔃 2.2.3 Mouvement et orientation
Les capteurs de mouvement permettent au téléphone de savoir **comment il bouge** et **dans quel sens il est tenu**.

### 📡 Les principaux capteurs
| Capteur | Ce qu'il mesure | Exemple d'utilisation |
| --- | --- | --- |
| **Accéléromètre** | Les accélérations, y compris la pesanteur | Compter les pas, détecter une chute, tourner l'écran |
| **Gyroscope** | La vitesse de rotation autour des trois axes | Jeux, photos panoramiques, stabilisation vidéo |
| **Magnétomètre** | Le champ magnétique terrestre | Boussole, orientation de la carte |
| **Baromètre** | La pression de l'air | Altitude, étages montés, dénivelé |

Ces capteurs travaillent **ensemble** : le système les combine pour donner une orientation fiable.

::: details **🔬 Comment ça marche ? Matériel et logiciel**
**Le matériel** : chaque capteur est une puce **MEMS** (micro-système électromécanique), un mécanisme minuscule gravé dans le silicium, plus petit qu'un grain de riz.
- **Accéléromètre** : une micro-masse tenue par des ressorts. Quand le téléphone accélère, elle se décale un peu et la puce mesure ce décalage électriquement. Au repos, elle sent la pesanteur : le téléphone sait où est le bas.
- **Gyroscope** : une micro-masse qui vibre en permanence. Quand le téléphone tourne, une force (l'effet Coriolis) la dévie, et la puce mesure cette déviation.
- **Magnétomètre** : un capteur sensible au champ magnétique. Il voit le champ terrestre, mais aussi un aimant ou un objet en métal tout proche.
- **Baromètre** : une micro-membrane qui se déforme selon la pression de l'air, assez sensible pour sentir un étage de différence.
- **Proximité** : une petite LED infrarouge et un récepteur. Si la lumière invisible revient, c'est qu'une oreille est devant l'écran.

**Le logiciel** : chaque capteur seul est imparfait. Le gyroscope dérive avec le temps, l'accéléromètre est bruité, la boussole est perturbée par le métal. Le système les combine en permanence (la **fusion de capteurs**) pour obtenir une orientation fiable. Android propose même des capteurs **virtuels**, calculés à partir des vrais : gravité, compteur de pas, orientation. Et quand une app de boussole vous demande de dessiner un 8 avec le téléphone, c'est une **calibration logicielle**.
:::

::: details **💡 Exemples concrets** {open}
- Un jeu où l'on dirige une bille en inclinant le téléphone.
- La détection de chute de certaines montres, qui appelle les secours.
- La rotation automatique de l'écran entre portrait et paysage.
:::

### 🔧 API et plugins
| Plateforme | API ou plugin | Rôle |
| --- | --- | --- |
| **Android** | `SensorManager` | Accès à tous les capteurs matériels |
| **iOS** | Core Motion | Mouvements, orientation, podomètre, altimètre |
| **Capacitor** | `@capacitor/motion` | Accélération et orientation |
| **Flutter** | `sensors_plus` | Accéléromètre, gyroscope, magnétomètre, baromètre |
| **Web** | `DeviceMotionEvent`, `DeviceOrientationEvent` | Mouvement et orientation depuis le navigateur |

::: tip **🌐 Même une page web peut lire le mouvement**
Une page web peut lire l'accéléromètre et le gyroscope. Sur iPhone, il faut en plus **demander l'autorisation**, et seulement après une action de l'utilisateur, par exemple un appui sur un bouton « Activer les mouvements ».
:::

::: warning **⚠️ Batterie**
Lire un capteur des dizaines de fois par seconde consomme de l'énergie. On choisit la **fréquence** selon le besoin (un podomètre n'a pas besoin de la fréquence d'un jeu) et on **arrête la lecture** quand l'écran concerné n'est plus affiché.
:::

## 🔊 2.2.4 Caméra et micro
Les **caméras** et les **micros** sont les capteurs les plus riches du téléphone, et aussi les plus sensibles pour la vie privée.

### 📸 Caméra
- Photo et vidéo.
- Lecture de **codes QR** et de codes-barres.
- Reconnaissance de texte, de visages, d'objets.
- **Réalité augmentée** : placer un objet virtuel dans la pièce.

| Plateforme | API ou plugin | Rôle |
| --- | --- | --- |
| **Android** | CameraX | Accès simplifié à la caméra |
| **iOS** | AVFoundation | Capture photo, vidéo et audio |
| **Capacitor** | `@capacitor/camera`, `@capacitor/barcode-scanner` | Prendre ou choisir une photo, scanner un code |
| **Flutter** | `camera` | Accès à la caméra |

> **💬 Exemples :** Google Lens, Snapchat, les apps de scan de documents.

### 🎤 Micro
- Messages vocaux, appels, visioconférence.
- Mesure du bruit ambiant.
- Reconnaissance de musique (Shazam).

| Plateforme | API ou plugin | Rôle |
| --- | --- | --- |
| **Android** | `MediaRecorder` | Enregistrement audio |
| **iOS** | `AVAudioRecorder` | Enregistrement audio |
| **Capacitor** | plugin communautaire (ex. `capacitor-voice-recorder`) | Enregistrement audio |
| **Flutter** | `record` | Enregistrement audio |

::: details **🟢🟠 Les pastilles de couleur sur iPhone quand le micro ou la caméra sont utilisés**
#### Caméra en utilisation
![ios-camera.png](/2.2/ios-camera.png)
#### Micro en utilisation
![ios-micro.jpg](/2.2/ios-micro.jpg)
#### Derniers capteurs utilisés
![ios-capteurs-used.jpg](/2.2/ios-capteurs-used.jpg)
![ios-capteurs-used-2.jpg](/2.2/ios-capteurs-used-2.jpg)
:::

Android affiche lui aussi un indicateur vert en haut de l'écran quand la caméra ou le micro sont utilisés.

## 🗣️ 2.2.5 Reconnaissance et synthèse vocale
La voix est une fonction à part entière : le téléphone peut **comprendre** ce qu'on dit et **parler**.

| Fonction | Ce qu'elle fait | Exemples |
| --- | --- | --- |
| **Reconnaissance vocale** (parole vers texte) | Transforme ce que dit l'utilisateur en texte | Dictée d'un message, commandes vocales, sous-titres automatiques |
| **Synthèse vocale** (texte vers parole) | Lit un texte à voix haute | Annonces d'un GPS, coach de course, lecteur d'écran pour les personnes malvoyantes |

| Plateforme | Reconnaissance vocale | Synthèse vocale |
| --- | --- | --- |
| **Android** | `SpeechRecognizer` | `TextToSpeech` |
| **iOS** | Speech (`SFSpeechRecognizer`) | `AVSpeechSynthesizer` |
| **Capacitor** | `@capacitor-community/speech-recognition` | `@capacitor-community/text-to-speech` |
| **Flutter** | `speech_to_text` | `flutter_tts` |
| **Web** | Web Speech API, prise en charge partielle selon le navigateur | Web Speech API (`speechSynthesis`) |

::: tip **♿ Lien avec l'accessibilité (1.2)**
La voix rend une app utilisable sans regarder l'écran ou sans taper : en conduisant, en courant, ou pour une personne malvoyante. Les lecteurs d'écran (VoiceOver sur iPhone, TalkBack sur Android) reposent sur la synthèse vocale.
:::

## 📳 2.2.6 Les actionneurs : quand le téléphone agit
Un **capteur** permet au téléphone de **percevoir**. Un **actionneur** lui permet d'**agir** sur le monde ou sur l'utilisateur.

| Actionneur | Ce qu'il fait | Exemple d'utilisation |
| --- | --- | --- |
| **Moteur de vibration** (retour haptique) | Une vibration courte ou un motif | Confirmer une action, signaler un kilomètre, un « clic » sous le doigt |
| **Haut-parleur** | Un son ou une voix | Alarme, annonce vocale, sonnerie |
| **Flash** | De la lumière | Lampe de poche, signal lumineux |
| **Écran** | Couleur, luminosité, animation | Retour visuel, mode nuit |
| **Notifications** | Un message, un son, une vibration, même app fermée | Rappel, message reçu, livraison en approche |

| Plateforme | Vibration | Notifications |
| --- | --- | --- |
| **Android** | `VibratorManager` | `NotificationManager` |
| **iOS** | Core Haptics, `UIFeedbackGenerator` | User Notifications |
| **Capacitor** | `@capacitor/haptics` | `@capacitor/local-notifications`, `@capacitor/push-notifications` |
| **Web** | Vibration API : Chrome sur Android, **pas sur iPhone** | Notifications push : oui, sur iPhone seulement si la PWA est sur l'écran d'accueil |

::: tip **👍 Un bon retour haptique**
Le retour haptique doit **confirmer** une action (un paiement validé, un objet déplacé), pas déranger. Trop de vibrations fatiguent et vident la batterie. Sur iPhone, l'utilisateur peut couper les vibrations du système : l'app ne doit jamais compter **uniquement** sur elles pour transmettre une information.
:::

## 🌡️ 2.2.7 Autres capteurs et fonctions spéciales

### 📱 Capteurs complémentaires
| Capteur | Ce qu'il mesure | Exemple d'utilisation |
| --- | --- | --- |
| **Proximité** | Un objet proche de l'écran | Éteindre l'écran pendant un appel |
| **Lumière ambiante** | La luminosité autour | Régler automatiquement la luminosité |
| **Biométrie** | Empreinte digitale, visage (Face ID) | Déverrouiller, se connecter à une app bancaire, valider un paiement |
| **Capteurs de santé** (souvent sur la montre) | Fréquence cardiaque, oxygène dans le sang, pas | Suivi sportif, alertes santé |

### 📡 Fonctions de communication
| Fonction | Principe | Exemple d'utilisation |
| --- | --- | --- |
| **NFC** | Échange sans contact à quelques centimètres | Payer avec Apple Pay ou Google Wallet, lire une étiquette ou une carte |
| **Bluetooth** | Connexion sans fil à quelques mètres | Montre, écouteurs, cardiofréquencemètre, objets connectés |

::: details **💡 Exemple concret** {open}
Une montre connectée mesure la fréquence cardiaque et l'envoie au téléphone par **Bluetooth**. L'app affiche un graphique et **vibre** si le rythme dépasse un seuil. Un capteur, une communication et un actionneur travaillent ensemble.
:::

::: tip **🧪 Pour votre projet**
La page [Capteurs et plugins](/atelier/capteurs-plugins) de l'atelier liste les plugins Capacitor que vous pouvez utiliser, avec leur difficulté et les pièges connus (par exemple pour les données santé).
:::

## 🧱 2.2.8 Ce qu'on peut utiliser selon le type d'app
Le **type d'application** (chapitre 2.1) décide de ce que l'app peut utiliser. Une app web ou une PWA passe par le navigateur, qui donne un accès limité, surtout sur iPhone. Une app hybride, cross-plateforme ou native passe par les API du système.

| Fonction | Web / PWA | Hybride (Capacitor) | Cross-plateforme et native |
| --- | --- | --- | --- |
| Position, écran ouvert | ✅ | ✅ | ✅ |
| Position en arrière-plan (écran verrouillé) | ❌ | ⚠️ avec un plugin communautaire | ✅ |
| Caméra, micro | ✅ | ✅ | ✅ |
| Mouvement (accéléromètre, gyroscope) | ✅ (autorisation sur iPhone) | ✅ | ✅ |
| Vibration | ⚠️ Android seulement | ✅ | ✅ |
| Notifications push | ⚠️ sur iPhone, seulement installée sur l'écran d'accueil | ✅ | ✅ |
| Reconnaissance vocale | ⚠️ selon le navigateur | ✅ avec un plugin | ✅ |
| Bluetooth | ⚠️ Chrome sur Android, pas sur iPhone | ✅ avec un plugin | ✅ |
| NFC | ⚠️ Chrome sur Android, pas sur iPhone | ✅ avec un plugin | ✅ |
| Biométrie (Face ID, empreinte) | ⚠️ seulement pour se connecter (passkeys) | ✅ avec un plugin | ✅ |
| App de montre | ❌ | ❌ | ✅ en natif (Swift, Kotlin) |

✅ possible · ⚠️ possible avec des limites · ❌ impossible

> **💬 Retour au 2.1**
>
> C'est souvent **une seule fonction** qui décide du type d'app. Une app qui doit suivre un coureur pendant des heures, écran verrouillé, ne peut pas être une PWA.

## 🔒 2.2.9 Permissions et vie privée
Les capteurs donnent accès à des **données sensibles** : où l'on est, ce que l'on dit, ce que l'on voit, notre santé. Le système protège ces données par des **permissions**, et la loi encadre ce que l'entreprise en fait.

### ⚠️ Les permissions du système
- L'app **déclare** dans son code ce dont elle a besoin (par ex. `Info.plist` sur iOS, `AndroidManifest.xml` sur Android).
- L'utilisateur **accepte ou refuse** au moment où l'app en a besoin, pas à l'installation.
- Il peut **changer d'avis** à tout moment dans les réglages.

Les systèmes donnent de plus en plus de choix à l'utilisateur :

| Option | Android | iOS |
| --- | --- | --- |
| Autoriser **une seule fois** | Depuis Android 11 (position, micro, caméra) | « Autoriser une fois » pour la position |
| Position **approximative** au lieu de précise | Depuis Android 12 | Interrupteur « Position exacte » |
| Accès à **quelques photos** seulement | Accès partiel aux photos | Accès limité aux photos |
| Permission pour les **notifications** | Depuis Android 13 | Depuis toujours |

::: warning **⚠️ Un refus de trop**
Sur Android, si l'utilisateur refuse deux fois la même permission, le système ne lui repose plus la question : il doit aller lui-même dans les réglages. L'app doit donc **expliquer avant de demander**, et continuer à fonctionner si la réponse est non.
:::

::: details **❓ Permissions iOS**
#### Demande de permission
![pokemongo-permission.png](/2.2/pokemongo-permission.png)

#### Retrouver les apps par service utilisé
![ios-confidentiality.gif](/2.2/ios-confidentiality.gif)
:::

### 👍 Bonnes pratiques
1. **Minimisation** : ne demander une permission que si elle est vraiment nécessaire, et au moment où elle sert.
2. **Transparence** : expliquer pourquoi (« Nous avons besoin de votre position pour afficher la météo de l'endroit où vous êtes »).
3. **Plan B** : prévoir ce que fait l'app si l'utilisateur refuse (saisir une ville à la main, par exemple).
4. **Sécurité** : protéger les données sensibles (position, voix, santé) et ne pas les garder plus longtemps que nécessaire.
5. **Test** : vérifier que l'app reste utilisable avec des permissions refusées ou limitées.

### 📘 Cadre légal : nLPD et RGPD
En Suisse, c'est la **loi fédérale sur la protection des données (nLPD)** qui s'applique, en vigueur depuis le 1er septembre 2023. Si l'app vise aussi des utilisateurs dans l'Union européenne, le **RGPD** s'applique en plus.

La nLPD repose sur des **principes** que toute entreprise qui traite des données personnelles doit respecter :

| Principe | Ce que ça veut dire | Exemple dans une app mobile |
| --- | --- | --- |
| **Licéité** | Le traitement ne doit pas violer la loi | Pas de données récupérées en douce ou achetées à un site qui les a volées |
| **Bonne foi** | Ne pas tromper l'utilisateur, pas de traitement caché | Une app « lampe de poche » qui lit les contacts sans raison ni explication : non |
| **Proportionnalité** | Collecter le minimum, et le garder le temps nécessaire seulement | Une app météo demande une position approximative, pas les contacts. Un compte supprimé, ses données aussi |
| **Finalité** | Utiliser les données pour le but annoncé, pas pour autre chose | La position sert à livrer le repas, pas à être revendue à des annonceurs sans le dire |
| **Transparence** | Dire qui collecte quoi, pourquoi, et à qui c'est transmis | Une déclaration de confidentialité claire, et un texte qui explique la demande de permission |
| **Exactitude** | Des données justes, que l'on peut corriger | L'utilisateur peut modifier son adresse ou son profil depuis l'app |
| **Sécurité** | Protéger les données contre les fuites et les accès non autorisés | Connexion en HTTPS, mots de passe jamais stockés en clair, règles d'accès (par ex. les RLS de Supabase) |

::: tip **🤔 Permission ou consentement ?**
La fenêtre « Autoriser l'accès à la position ? » est une **permission du système**. Ce n'est pas la même chose que le **consentement** au sens de la loi. En Suisse, une entreprise n'a pas besoin du consentement pour chaque traitement de données : elle doit surtout **respecter les principes** ci-dessus. Le RGPD est plus strict : chaque traitement doit avoir une base légale, et le consentement n'est qu'une des six possibles (les autres sont par exemple le contrat ou l'obligation légale).

Exemple : une app de livraison n'a pas besoin de votre consentement pour utiliser votre adresse, puisqu'elle en a besoin pour vous livrer.
:::

> 🥇 **Règle d'or** : traitez les données de vos utilisateurs comme si c'étaient les vôtres.

## 🧩 2.2.10 Exercice : la boîte à outils des capteurs
*En classe, 10 à 15 minutes. Pas de rendu : testez, comparez, amusez-vous.*

Installez **Physics Toolbox Sensor Suite** :
- [Android (Google Play)](https://play.google.com/store/apps/details?id=com.chrystianvieyra.physicstoolboxsuite)
- [iPhone (App Store)](https://apps.apple.com/app/id1128914250)

Puis relevez un maximum de défis :
- **Chute libre** : laissez tomber un téléphone (au-dessus d'un coussin !) et observez l'accéléromètre. Que vaut l'accélération pendant la chute ?
- **Qui claque des doigts le plus fort ?** Le sonomètre départage la classe.
- **Générateur de son** : jusqu'à quelle fréquence entendez-vous encore le son ? Et l'enseignant ?
- **Boussole affolée** : approchez le téléphone d'un objet en métal ou d'un aimant. Que fait le magnétomètre ?
- **Ascenseur ou escaliers** : le baromètre voit-il la différence entre deux étages ?
- **Lampe de poche** : éclairez le capteur de lumière d'un camarade avec un flash.
- **Toupie** : faites tourner le téléphone à plat sur la table. Que mesure le gyroscope ?

> ➡️ Comparez un iPhone et un Android : voyez-vous **les mêmes capteurs** dans l'app ? Pourquoi, à votre avis ?

::: info **ℹ️ Pas les mêmes capteurs partout**
Les capteurs disponibles peuvent varier d'un appareil à l'autre : certains modèles n'ont pas de baromètre, d'autres calculent la proximité par logiciel, et iOS ne laisse pas les apps lire tous les capteurs. Si un défi ne marche pas sur votre téléphone, essayez avec celui d'un camarade.
:::

## 🔗 2.2.11 Références et ressources
- [Android Developers – Vue d'ensemble des capteurs](https://developer.android.com/guide/topics/sensors/sensors_overview)
- [Android Developers – Permissions de localisation](https://developer.android.com/develop/sensors-and-location/location/permissions/runtime)
- [Android Developers – Permission des notifications (Android 13)](https://developer.android.com/develop/ui/views/notifications/notification-permission)
- [Apple Developer – Core Motion](https://developer.apple.com/documentation/coremotion)
- [Capacitor – Liste des plugins officiels](https://capacitorjs.com/docs/apis)
- [MDN – DeviceMotionEvent.requestPermission()](https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/requestPermission_static)
- [Can I use – Vibration API](https://caniuse.com/vibration), [Web Bluetooth](https://caniuse.com/web-bluetooth), [Web NFC](https://caniuse.com/webnfc), [Reconnaissance vocale](https://caniuse.com/speech-recognition)
- [Office fédéral de la justice – FAQ sur la nouvelle loi sur la protection des données](https://www.bj.admin.ch/dam/bj/fr/data/staat/datenschutz/faq-dsr.pdf.download.pdf/faq-dsr-f.pdf)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Un smartphone **perçoit** grâce à ses capteurs (position, mouvement, caméra, micro, baromètre, biométrie) et **agit** grâce à ses actionneurs (vibration, son, flash, notifications). Il peut aussi **comprendre** et **produire** la parole. Le **type d'app** limite ce qu'on peut utiliser : une PWA n'a pas la position en arrière-plan, ni la vibration ou le Bluetooth sur iPhone. Chaque capteur sensible passe par une **permission**, demandée au bon moment et expliquée. Côté loi, la **nLPD** s'applique en Suisse (et le RGPD pour l'Europe) : collecter le minimum, dire pourquoi, protéger les données.
:::
