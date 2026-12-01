# J0 – Idées de projet

**À rendre et à présenter le jeudi 3 décembre après-midi.**

Chaque binôme propose **3 idées d'application**. Pour chacune, vous rédigez une fiche. Le formateur en retient une, au plus tard le vendredi 4 décembre, et vous attaquez le cadrage le lundi suivant.

Prenez le temps de bien les réfléchir : plus l'idée est claire maintenant, plus la suite sera simple.

## Déroulement

### Mercredi 2 décembre

| Moment | Ce que vous faites | À montrer |
| --- | --- | --- |
| Début de matinée | Présentation de l'atelier, formation des binômes | |
| Matinée | **Exploration** : chacun installe et teste 3 applications qu'il utilise ou qui l'intéressent, et note ce qu'elles font bien, ce qui manque, et quelles fonctions natives elles utilisent | La liste des apps testées et vos notes |
| Fin de matinée | **Brainstorming** en binôme : au moins 10 idées en vrac, sans filtre, puis vous en gardez 3 | Les 10 idées et les 3 retenues, au formateur avant midi |
| Après-midi | Rédaction des **3 fiches** (contenu ci-dessous), croquis compris | |
| Fin d'après-midi | Point d'étape avec le formateur | Au moins une fiche complète |

### Jeudi 3 décembre après-midi

| Moment | Ce que vous faites |
| --- | --- |
| Début d'après-midi | Finalisation des fiches et préparation de la présentation (3 à 4 slides ou les fiches à l'écran) |
| Ensuite | Présentations : 5 minutes par binôme, puis questions |

## Contenu d'une fiche (1 à 2 pages)

1. Le **nom** de l'application et une phrase qui la résume.
2. Le **problème** : à quel besoin elle répond, dans quelle situation.
3. Les **utilisateurs** : qui l'utilise, quand et où. Décrivez un utilisateur type en quelques lignes.
4. Les **fonctionnalités** : 6 à 8, en indiquant celles qui vous semblent indispensables.
5. Les **fonctions natives** utilisées (voir ci-dessous).
6. Les **données** : ce que l'app enregistre, et ce qui devrait rester accessible sans connexion.
7. Un **croquis de l'écran principal** : à la main et photographié, ou fait rapidement sur l'ordinateur.
8. Deux **applications existantes** qui ressemblent à la vôtre, et ce qui fait la différence.
9. Ce qui vous paraît **le plus difficile** à réaliser.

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

- Les 3 fiches sont rendues et chacune traite les 9 points.
- Chaque idée utilise au moins 2 fonctions natives, avec un usage clair pour chacune.
- Chaque idée peut se faire avec Ionic, Capacitor et Supabase.

::: tip Comment l'idée est choisie
Le formateur retient l'idée qui permet le mieux de pratiquer ce qu'on voit en module, tout en restant faisable dans le temps de l'atelier. Une idée trop ambitieuse peut être réduite avant d'être validée.
:::
