# Capteurs et plugins

Votre application doit utiliser **au moins 2 plugins Capacitor**, dont **au moins un capteur avancé** (tableau ci-dessous). Le deuxième plugin est libre : un autre capteur ou un plugin de la deuxième liste.

L'atelier utilise **Capacitor 8** (8.5 minimum). Installez toujours la version de chaque plugin qui correspond à Capacitor 8 : sans version, npm installe celle faite pour Capacitor 9, qui ne fonctionnera pas.

- La plupart des plugins suivent la version de Capacitor : ajoutez `@8`, par exemple `npm install @capacitor/geolocation@8`.
- Quatre plugins ont leur propre numérotation : `barcode-scanner`, `calendar`, `contacts` et `health-fitness`. Pour eux, ajoutez `@latest-8`, par exemple `npm install @capacitor/contacts@latest-8`.

Cette page sert de catalogue pour choisir. Pour comprendre comment ça marche, voir le module : [Fonctions et capteurs](../module/concevoir-concept-solution/fonctions-capteurs.md) et [APIs Capacitor](../module/programmer-application/api-capacitor.md).

## Capteurs avancés (au moins un)

| Capteur | Plugin | Exemples d'usage | Difficulté |
| --- | --- | --- | --- |
| Position GPS | [`@capacitor/geolocation`](https://capacitorjs.com/docs/apis/geolocation) | Lieux autour de soi, carte de ses sorties, check-in, détection de proximité | Facile |
| Mouvement (accéléromètre, gyroscope) | [`@capacitor/motion`](https://capacitorjs.com/docs/apis/motion) | Secouer pour une action, incliner pour piloter un jeu, détecter une chute | Moyen |
| Orientation, boussole | [`@capacitor/motion`](https://capacitorjs.com/docs/apis/motion) | Pointer vers un lieu, jeu d'orientation | Moyen |
| Podomètre | [`@capgo/capacitor-pedometer`](https://github.com/Cap-go/capacitor-pedometer) (communautaire) | Compter ses pas, défis sportifs | Moyen |
| Données santé et activité | [`@capacitor/health-fitness`](https://capacitorjs.com/docs/apis/health-fitness) | Lire pas, distance, fréquence cardiaque, sommeil, calories depuis Health Connect (Android) ou Apple Santé (iOS) | Difficile |

::: warning Points d'attention
- La position et le mouvement demandent une **permission** à l'utilisateur : prévoyez le cas où il refuse.
- Testez les capteurs sur un **vrai téléphone** : le navigateur et l'émulateur les simulent mal, ou pas du tout.
- Le suivi de position **en continu en arrière-plan** est complexe et très encadré par Android et iOS. Préférez une position lue quand l'app est ouverte.
- Sur Android, le podomètre ne compte que les pas (pas de distance ni d'allure).
- Health Fitness : installez la version pour Capacitor 8 avec `npm install @capacitor/health-fitness@latest-8` (un simple `npm install` prend la version 2, faite pour Capacitor 9). Le plugin ne marche pas dans le navigateur, et sur Android il exige une politique de confidentialité accessible en ligne (URL en `https://`). Prévoyez-la dès le début si vous partez là-dessus.
:::

## Autres plugins

| Fonction | Plugin | Exemples d'usage | Difficulté |
| --- | --- | --- | --- |
| Appareil photo, galerie | [`@capacitor/camera`](https://capacitorjs.com/docs/apis/camera) | Photo de profil, photo d'un objet ou d'un lieu | Facile |
| Scan de codes | [`@capacitor/barcode-scanner`](https://capacitorjs.com/docs/apis/barcode-scanner) | QR code, code-barres d'un produit | Facile |
| Vibrations | [`@capacitor/haptics`](https://capacitorjs.com/docs/apis/haptics) | Retour au toucher, alerte dans un jeu | Facile |
| Notifications locales | [`@capacitor/local-notifications`](https://capacitorjs.com/docs/apis/local-notifications) | Rappels, minuteur | Facile |
| Notifications push | [`@capacitor/push-notifications`](https://capacitorjs.com/docs/apis/push-notifications) | Message reçu, nouvel événement | Difficile |
| Partage | [`@capacitor/share`](https://capacitorjs.com/docs/apis/share) | Partager un résultat, un lien | Facile |
| Calendrier | [`@capacitor/calendar`](https://capacitorjs.com/docs/apis) | Ajouter un événement au calendrier du téléphone | Moyen |
| Contacts | [`@capacitor/contacts`](https://capacitorjs.com/docs/apis) | Inviter un contact | Moyen |
| Carte | [`@capacitor/google-maps`](https://capacitorjs.com/docs/apis/google-maps) | Afficher des lieux sur une carte (clé Google nécessaire) | Moyen |
| Biométrie (empreinte, visage) | [`@aparajita/capacitor-biometric-auth`](https://github.com/aparajita/capacitor-biometric-auth) (communautaire) | Déverrouiller l'app | Moyen |
| Microphone | Plugins communautaires (enregistrement audio, reconnaissance vocale) | Note vocale, commande à la voix | Difficile |

## Plugins obligatoires de toute façon

Ces plugins ne comptent pas dans les 2 : ils font partie des [exigences techniques](exigences-techniques.md) de base.

| Fonction | Plugin |
| --- | --- |
| État du réseau (hors ligne) | [`@capacitor/network`](https://capacitorjs.com/docs/apis/network) |
| Stockage local | [`@capacitor/preferences`](https://capacitorjs.com/docs/apis/preferences) ou SQLite |

## Trouver d'autres plugins

- [Liste des plugins officiels Capacitor](https://capacitorjs.com/docs/apis)
- [Plugins communautaires Capacitor](https://github.com/capacitor-community)
- [Capawesome](https://capawesome.io/plugins/) et [Capgo](https://capgo.app/plugins/) : catalogues de plugins tiers

Avant d'utiliser un plugin communautaire, vérifiez qu'il est compatible avec votre version de Capacitor et qu'il a été mis à jour récemment. En cas de doute, demandez au formateur.
