# Présentation de l'atelier

<iframe src="/slides/0-3-atelier/" title="Présentation de l'atelier" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/0-3-atelier/" target="_blank">Ouvrir les slides en plein écran</a>

L'atelier de développement mobile est la partie pratique du [module 335](../module/presentation.md). En binôme, vous réalisez une application mobile complète, de l'idée jusqu'à la présentation finale, en mettant en pratique ce que vous voyez en module.

> Le but : une application qui fonctionne sur un vrai téléphone, testée et documentée.

## Le récapitulatif en PDF

Toutes les infos importantes sur 3 pages : jalons, calendrier, exigences, Git flow, organisation.

<a href="/atelier/recap-atelier-26-27.pdf" target="_blank" rel="noopener" style="display:inline-block;padding:12px 22px;background:linear-gradient(90deg,#4f46e5,#4f46f9);color:#ffffff;text-decoration:none;border-radius:12px;border:0;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);transition:transform .16s ease,box-shadow .16s ease;margin:0 10px 10px 0;" onmouseover="this.style.transform='translateY(-3px)';this.style.boxShadow='0 14px 28px rgba(15,23,42,0.16)'" onmouseout="this.style.transform='none';this.style.boxShadow='0 8px 20px rgba(15,23,42,0.12)'" aria-label="Voir le récapitulatif PDF dans un nouvel onglet">Voir le PDF</a>
<a href="/atelier/recap-atelier-26-27.pdf" download="Recap-Atelier-DevMobile-2026-2027.pdf" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;border:2px solid #4f46e5;text-decoration:none;border-radius:12px;border:0;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);transition:transform .16s ease,box-shadow .16s ease;margin:0 10px 10px 0;" onmouseover="this.style.transform='translateY(-3px)';this.style.boxShadow='0 14px 28px rgba(15,23,42,0.16)'" onmouseout="this.style.transform='none';this.style.boxShadow='0 8px 20px rgba(15,23,42,0.12)'" aria-label="Télécharger le récapitulatif PDF">Télécharger le PDF</a>

## Informations générales

| | |
| --- | --- |
| Début | mercredi 2 décembre 2026 |
| Fin | jeudi 25 mars 2027 (présentation finale) |
| Horaire | lundi, mardi et mercredi toute la journée, jeudi après-midi |
| Groupes | binômes |
| Module en parallèle | M335, le vendredi |

## La stack

| Outil | Version | Rôle |
| --- | --- | --- |
| [Ionic](https://ionicframework.com/docs) (Vue) | **8.8** (Vue 3.5) | L'interface et les composants mobiles |
| [Capacitor](https://capacitorjs.com/docs) | **8.6** (8.5 minimum) | L'accès au téléphone : capteurs, appareil photo, stockage… |
| [Supabase](https://supabase.com/docs) | supabase-js **2.x** | La base de données, l'authentification et le stockage en ligne |
| [Node.js](https://nodejs.org) | **22** ou plus récent | Faire tourner les outils (npm, Ionic, Capacitor) |

Cette stack est imposée, puisque l'atelier sert à pratiquer ce que vous voyez en module. Pour Supabase, une partie du travail consiste à chercher par vous-mêmes dans la documentation.

Vous testez sur **Android ou sur iPhone**, au choix :

| Plateforme | Outil | Où |
| --- | --- | --- |
| Android | Android Studio (Otter ou plus récent) | Votre PC |
| iPhone | Xcode 26, compte Apple gratuit | Le Mac de l'atelier |

::: warning Les versions comptent
Ionic 9 et Capacitor 9 sont sortis, mais l'atelier reste en **Ionic 8 et Capacitor 8** : c'est ce que décrit le module, et beaucoup de plugins ne sont pas encore passés en 9.

- Un `npm install @capacitor/...` **sans version** installe la 9, incompatible avec le reste du projet. Précisez toujours la version : `npm install @capacitor/core@8 @capacitor/ios@8 @capacitor/android@8` et `npm install -D @capacitor/cli@8`. Pour les plugins, voir [Capteurs et plugins](capteurs-plugins.md).
- Sur iPhone, il faut **Capacitor 8.5 minimum** : en dessous, l'application reste sur un écran noir (voir [Tester son app sur iPhone](../tips-and-tricks/tester-sur-iphone.md)).
- Vérifiez votre version avec `npx cap --version`.
:::

## Les étapes

L'atelier suit des **jalons**, communs à tous les groupes. Chaque étape a ses livrables et un contenu minimum à atteindre.

1. [Le calendrier et les jalons](calendrier.md)
2. Les étapes, une page chacune :
    - [J0 – Idées de projet](etapes/j0-idees.md)
    - [J1 – Cadrage](etapes/j1-cadrage.md)
    - [J2 – Conception](etapes/j2-conception.md)
    - [Pitch](etapes/pitch.md)
    - [J3 – App de départ](etapes/j3-app-depart.md)
    - [Sprints de développement](etapes/sprints.md)
    - [J4 – MVP complet](etapes/j4-mvp.md)
    - [J5 – Rendu final](etapes/j5-rendu-final.md)
3. [Les exigences techniques](exigences-techniques.md) et le catalogue des [capteurs et plugins](capteurs-plugins.md)
4. [L'organisation du travail](organisation.md) : jalons, Kanban, Git, IA, disponibilités du formateur

::: warning Les jalons sont des délais à respecter
Le J0, le pitch, le J4 et le rendu final sont fixes. Pour les autres, un retard d'une demi-journée à une journée est toléré, pas plus. Ce qui n'est pas prêt à la date est évalué tel quel, puis vous le terminez sans bloquer la suite. Voir [Organisation du travail](organisation.md#les-jalons).
:::

## Lien avec le module

| Étape de l'atelier | Objectifs du module 335 |
| --- | --- |
| Idées, cadrage, conception | 1. Analyser la donnée et le scénario · 2. Concevoir le concept de solution |
| Développement | 3. Programmer l'application |
| Fiche store, publication | 4. Préparer la publication |
| Tests et rendu final | 5. Vérifier et tester l'application |

## Évaluation

Le travail est évalué tout au long de l'atelier, sur :

- la **quantité** et la **qualité** du travail réalisé ;
- le **respect des consignes** et des critères minimaux de chaque étape ;
- l'**avancement** et le respect des jalons ;
- la **répartition du travail** dans le binôme : chacun porte ses fonctionnalités, et ça se voit dans les commits et les pull requests ;
- la **proactivité** et l'**autonomie** : chercher des solutions, proposer, ne pas attendre qu'on vienne vous débloquer.
