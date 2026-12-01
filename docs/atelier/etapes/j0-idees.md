# J0 – Idées de projet

**Jalon fixe : à rendre et à présenter le jeudi 3 décembre après-midi.**

Chaque binôme propose **3 idées d'application**. Pour chacune, vous rédigez une fiche. Le formateur en retient une, au plus tard le vendredi 4 décembre, et vous attaquez le cadrage le lundi suivant.

Prenez le temps de bien les réfléchir : plus l'idée est claire maintenant, plus la suite sera simple.

## Temps à disposition

Vous avez le mercredi entier et le début du jeudi après-midi pour préparer vos 3 idées. C'est le temps qu'il faut pour des fiches complètes et réfléchies : explorez, comparez avec des apps existantes, discutez-en à deux.

Le mercredi en fin de journée, le formateur fait un point rapide avec chaque binôme.

::: tip Utilisation de l'IA
Trouvez vos idées vous-mêmes : c'est à vous de les imaginer, de les documenter et de les peaufiner. Une fois vos fiches rédigées, l'IA peut vous aider à vérifier la faisabilité technique (capteurs, plugins, temps disponible), à contrôler que vous respectez les consignes, ou à vous faire des suggestions d'amélioration. Elle ne doit pas générer vos idées ni vos fiches à votre place.
:::

## Contenu d'une fiche (2 à 3 pages)

1. Le **nom** de l'application et une phrase qui la résume.
2. Le **problème** : à quel besoin elle répond, dans quelle situation.
3. Les **utilisateurs** : qui l'utilise, quand et où. Décrivez un utilisateur type en quelques lignes.
4. Les **fonctionnalités** : 6 à 8, en indiquant celles qui vous semblent indispensables.
5. Le **parcours d'un utilisateur** : racontez, étape par étape, comment votre utilisateur type se sert de l'app, de l'ouverture jusqu'à ce qu'il a obtenu ce qu'il voulait.
6. Les **fonctions natives** utilisées (voir ci-dessous).
7. Les **données** : ce que l'app enregistre, et ce qui devrait rester accessible sans connexion.
8. Un **croquis de l'écran principal** : à la main et photographié, ou fait rapidement sur l'ordinateur.
9. Deux **applications existantes** qui ressemblent à la vôtre, et ce qui fait la différence.
10. Ce qui vous paraît **le plus difficile** à réaliser.

### Les fonctions natives

Les fonctions natives, c'est ce que l'application utilise du téléphone lui-même, au-delà de l'écran. Par exemple :

- l'**appareil photo** ;
- le **mouvement** : gyroscope, accéléromètre, podomètre… ;
- la **position** (géolocalisation) ;
- les **notifications** et les **vibrations** ;
- le **microphone** ;
- la **boussole**, la **biométrie** (empreinte, visage), le **partage**, etc.

Indiquez celles que votre app utiliserait et à quoi elles serviraient. Vous n'avez pas besoin de savoir comment les utiliser techniquement : vous l'apprendrez en module.

### Quel type d'app choisir ?

Avec Ionic, votre application tourne dans une vue web à l'intérieur d'une app native. C'est parfait pour des interfaces, mais limité quand il faut beaucoup de puissance de calcul ou d'affichage.

| Ça marche bien | C'est possible, mais à simplifier | À éviter |
| --- | --- | --- |
| Gestion, suivi, collection, liste | Jeu en 2D avec des animations (tower defense, petit jeu d'action) | Jeu en 3D |
| Réseau social simple, messagerie, mises à jour en direct (Supabase Realtime) | Jeu multijoueur en action simultanée (type Clash Royale) : faisable avec Supabase Realtime, mais à tester dès le début | Réalité augmentée |
| Quiz, jeu au tour par tour, y compris à plusieurs | Suivi de position pendant une activité | Traitement vidéo lourd |
| Carte et lieux autour de soi | Commande vocale, enregistrement audio | Bluetooth avec des objets connectés |

Les jeux ne sont pas interdits, au contraire. Prévoyez simplement une version réalisable dans le temps de l'atelier, quitte à l'enrichir ensuite.

## Présentation orale

Le jeudi après-midi, chaque binôme présente ses 3 idées en **5 minutes**, puis répond aux questions.

## Critères minimaux

- Les 3 fiches sont rendues et chacune traite les 10 points.
- Chaque idée utilise au moins 2 fonctions natives, avec un usage clair pour chacune.
- Chaque idée peut se faire avec Ionic, Capacitor et Supabase.

::: tip Comment l'idée est choisie
Le formateur retient l'idée qui permet le mieux de pratiquer ce qu'on voit en module, tout en restant faisable dans le temps de l'atelier. Une idée trop ambitieuse peut être réduite avant d'être validée.
:::
