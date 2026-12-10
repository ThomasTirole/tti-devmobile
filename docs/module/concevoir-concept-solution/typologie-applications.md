# 🪪 2.1 Typologie des applications mobiles

<iframe src="/slides/2-1-typologie-applications/" title="2.1 Typologie des applications mobiles" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/2-1-typologie-applications/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- Expliquer, pour chacun des quatre types d'applications (**native**, **web/PWA**, **hybride**, **cross-plateforme**), son **principe de fonctionnement**, une **force** et une **limite**.
- Analyser les **besoins d'un client** en vue du choix d'un type d'application.
- **Recommander** un type d'application pour ce client, en le justifiant par au moins **trois critères** et en nommant au moins **un compromis** accepté.

::: details INFO
Le module distingue **quatre grands types d'applications** :
1. **Natives** : développées spécifiquement pour Android ou pour iOS, avec les outils de chaque plateforme.
2. **Web et PWA** : des sites utilisés dans le navigateur, que l'on peut aussi installer sur l'écran d'accueil (PWA).
3. **Hybrides** : une application web placée dans une coquille native et affichée par une **WebView** (ex. Ionic + Capacitor).
4. **Cross-plateformes** : un seul code, dans un langage propre au framework, qui produit une vraie application pour chaque système, **sans WebView** (ex. Flutter, React Native).
:::

## 🤔 2.1.1 Pourquoi plusieurs types d'applications ?
Imaginez que votre chef vous dise demain : « On veut une app mobile pour nos clients. » Avant d'écrire la moindre ligne de code, **qu'est-ce que vous lui demandez ?**

Qui sont les clients ? Sur quels téléphones ? Avec quel budget, pour quand, pour faire quoi ? Ces questions sont les **critères** qui permettent de choisir le type d'application. On va voir pourquoi chacun est important, et comment ils définissent le type d'application (2.1.7).

Avant de choisir, il faut se souvenir de ce qu'on a vu au chapitre 1.1 : le monde mobile repose sur **deux systèmes**, **iOS** et **Android**, qui ont chacun leurs **outils**, leurs **langages**, leurs **règles** et leur **store**. À cela s'ajoute le **web mobile**, accessible depuis n'importe quel navigateur.

Les entreprises se posent donc toujours la même question :

> _Comment atteindre tous nos utilisateurs sans multiplier les coûts, les efforts et les délais ?_

Il n'y a pas de réponse unique. Chaque approche cherche un **équilibre différent** entre trois choses :
- la **performance** et l'accès au téléphone (capteurs, notifications, fluidité) ;
- le **coût** (une ou deux bases de code, une ou deux équipes) ;
- l'**accessibilité** (store ou simple lien, installation ou non).

C'est pour cela que quatre grandes approches existent :
- le **développement natif**, pour des performances et une intégration au système maximales ;
- le **développement web** et les **PWA**, pour une application accessible partout, sans store ;
- les **applications hybrides**, qui placent une application web dans une coquille native ;
- les **solutions cross-plateformes**, qui produisent de vraies applications natives à partir d'un seul code.

::: warning 💡 À retenir
Il n'existe pas de « meilleure » approche universelle : le bon choix dépend toujours du **besoin du client** et de son **contexte** (public, fonctionnalités, budget, équipe, maintenance).
:::

## 📱 2.1.2 Les applications natives
Les **applications natives** sont développées spécifiquement pour **un système d'exploitation**, avec les **langages** et les **outils officiels** de la plateforme :

- pour **Android** : **Kotlin** (ou Java), dans **Android Studio** ;
- pour **iOS** : **Swift** (ou Objective-C), dans **Xcode**, sur un Mac.

Elles sont compilées pour chaque système et publiées sur les **stores officiels** (Google Play, App Store).
Elles utilisent directement les **API du système** et ont accès à **tout le matériel** du téléphone : caméra, GPS, Bluetooth, capteurs, notifications, biométrie, widgets, montre connectée...

**Force** : la meilleure **performance**, la meilleure **fluidité** et une intégration parfaite avec le système. Les nouveautés d'Apple et de Google sont disponibles **dès leur sortie**.

**Limite** : pour être sur Android **et** sur iOS, il faut **deux bases de code** dans deux langages différents. Cela signifie souvent deux équipes, des tests séparés et des coûts plus élevés.

::: details **💡 Exemples concrets** {open}
- **WhatsApp** et **TikTok** sont développées en natif : elles ont besoin d'un accès complet à la caméra, au micro et au stockage, et doivent rester très fluides.
- Les applications intégrées au téléphone (Réglages, Appareil photo, Messages) sont toutes natives.
:::

> 💬 En résumé, le natif est le choix privilégié quand la **performance**, la **sécurité** et l'**intégration au système** comptent plus que le **budget** et le **délai**.

## 🌐 2.1.3 Les applications web et les PWA
### Les applications web mobiles
Une **application web mobile** ne s'installe pas depuis un store : elle s'ouvre dans le **navigateur** (Safari, Chrome, Firefox...). Elle est développée avec les langages du web : **HTML**, **CSS** et **JavaScript**.

**Force** : l'**universalité**. Un seul code fonctionne sur tous les appareils, sans installation, et chaque mise à jour est disponible **immédiatement** pour tout le monde.

**Limite** : l'accès au téléphone reste **limité**. Le navigateur propose des API web (géolocalisation, caméra, partage...), mais pas tout ce que permet le natif (Bluetooth, widgets, NFC sur iPhone, etc.), et le support varie selon le navigateur.

::: details **💡 Exemples concrets** {open}
**Wikipédia**, la version mobile de **X** ou la plupart des **e-banking consultables dans le navigateur** sont des applications web : parfaites pour consulter de l'information, moins adaptées aux jeux ou aux interactions complexes.
:::

### Focus : les Progressive Web Apps (PWA)
Une **Progressive Web App (PWA)** est une application web qui va plus loin. Grâce à un **manifeste** (nom, icône, couleurs) et à un **service worker** (un script qui gère le cache), elle peut :
- être **installée** sur l'écran d'accueil comme une application ;
- s'ouvrir **en plein écran**, sans barre d'adresse ;
- fonctionner **hors ligne** grâce au cache ;
- envoyer des **notifications push**. Sur iPhone, c'est possible depuis iOS 16.4, mais **uniquement** si la PWA a été ajoutée à l'écran d'accueil.

Depuis **iOS 26**, tout site ajouté à l'écran d'accueil depuis Safari s'ouvre par défaut comme une web app, sans barre d'adresse. Sur Android, Chrome propose « Installer et créer un raccourci » dans son menu ⋮.

::: details **💡 Exemple concret** {open}
**Starbucks** propose une PWA pour consulter le menu, composer sa commande et la payer, même avec une connexion intermittente. Lors de son lancement, la PWA pesait **233 Ko**, contre **148 Mo** pour l'application iOS de l'époque : **99,84 % plus légère**.
:::

::: tip 🕹️ Essayez par vous-même !
Installez la PWA de Starbucks sur votre téléphone, sans passer par un store :
- **iPhone (Safari)** : ouvrez [starbucks.com](https://www.starbucks.com), touchez l'icône **≡** dans la barre d'adresse, puis **Partager**, **En voir plus** et **Sur l'écran d'accueil**. Laissez **Ouvrir comme app web** activé et touchez **Ajouter**.
- **Android (Chrome)** : ouvrez [starbucks.com](https://www.starbucks.com), touchez **⋮** en haut à droite, puis **Installer et créer un raccourci** et **Installer**.

Lancez ensuite l'application depuis votre écran d'accueil : vous venez d'installer une PWA.
:::

![Installer une PWA en 5 étapes, sur iPhone et sur Android](/2.1/installer-pwa.svg)

> 💬 Les PWA sont une bonne réponse quand le budget est limité et que l'application sert surtout à **consulter** et à **commander**, sans besoin poussé du matériel.

::: tip 🛠️ Créer votre propre PWA
Si créer une PWA vous intéresse, la section Trucs et astuces explique ce qu'il faut ajouter à un site (manifeste, service worker) et comment le faire dans un projet Vue : [Transformer un site en PWA](../../tips-and-tricks/creer-une-pwa.md).
:::

## 💻 2.1.4 Les applications hybrides
Une **application hybride** est une **application web** (HTML, CSS, JavaScript) placée dans une **coquille native**. Elle s'installe depuis les stores comme une application classique.

Techniquement, l'interface est affichée par une **WebView** : un navigateur intégré à l'application, sans barre d'adresse. Pour accéder au téléphone, l'application passe par des **plugins** qui font le **pont** entre le JavaScript et le code natif (caméra, GPS, notifications, stockage...).

![Architecture d'une application hybride : code web, WebView, coquille native et plugins](/2.1/hybride-architecture.svg)

::: tip 💬 Ionic + Capacitor : ce que vous utilisez dans ce module
**Ionic** fournit les composants d'interface (boutons, listes, onglets) qui imitent le style iOS et Android. **Capacitor** est la coquille native : il crée les projets Android et iOS, contient la WebView et fournit les plugins (`@capacitor/camera`, `@capacitor/geolocation`...).
Votre application Vue tourne donc dans une WebView, et chaque plugin vous donne accès à une fonction du téléphone. C'est exactement ce que vous ferez à l'atelier.
:::

**Force** : on **réutilise les compétences web** et souvent du code existant. Un seul code produit une application Android, iOS et même web, publiée sur les stores.

**Limite** : l'interface passe par une WebView. Les animations lourdes, la 3D ou les très longues listes peuvent manquer de fluidité, et chaque fonction du téléphone dépend de l'existence d'un **plugin** (officiel ou communautaire).

::: details **💡 Exemples concrets** {open}
- En 2012, l'application **Facebook** était hybride (HTML5 dans une coquille native). Elle était lente, et Mark Zuckerberg a déclaré que miser autant sur HTML5 plutôt que sur le natif avait été la plus grande erreur stratégique de l'entreprise. Facebook est passé au natif la même année.
- Aujourd'hui, les WebView sont bien plus rapides. Ionic cite parmi ses clients des banques comme **Société Générale** ou **BNY Mellon**, et beaucoup d'**applications internes** d'entreprise, de **commerces** ou d'**écoles** sont hybrides : elles n'ont pas besoin d'animations complexes, mais doivent coûter peu et être vite disponibles.
:::

> 💬 En résumé : l'hybride est un très bon compromis quand l'équipe vient du web et que l'application ne demande pas de performances graphiques élevées.

## ⚛️ 2.1.5 Les applications cross-plateformes
::: info 🤔 Hybride ou cross-plateforme : quelle différence ?
Les deux permettent d'avoir **un seul code** pour Android et iOS. Alors, qu'est-ce qui les distingue ? Réfléchissez avant de lire la suite.
:::

Une **application cross-plateforme** (ou multiplateforme) est écrite **une seule fois**, dans le **langage propre au framework** (Dart pour Flutter, JavaScript ou TypeScript avec React pour React Native, Kotlin, C#), puis **compilée** en une vraie application pour chaque système.

La différence avec l'hybride : **il n'y a pas de WebView**. L'interface est affichée :
- soit avec les **composants natifs** du système (React Native, .NET MAUI) ;
- soit par le **moteur graphique du framework**, qui dessine lui-même chaque pixel (Flutter).

On obtient ainsi une application **plus fluide** qu'en hybride, presque comme en natif, avec un seul code.

Il y a donc **deux différences** avec l'hybride :
1. **Le code** : une app hybride est **toujours** du code web (HTML, CSS, JavaScript). Une app cross-plateforme est écrite dans le langage et avec les composants **propres à son framework** : un code Flutter ne se réutilise pas dans React Native, et aucun des deux n'utilise HTML ou CSS.
2. **L'affichage** : pas de WebView.

![Un code ou deux codes : natif, hybride et cross-plateforme](/2.1/un-code-deux-codes.svg)

::: details **💡 Sans WebView, qu'est-ce que l'app exécute ?**
Le résultat est une vraie application installable, comme une app native : un fichier **APK** ou **AAB** pour Android, **IPA** pour iOS. Ce qui tourne à l'intérieur dépend du framework :
- **Flutter** : le code Dart est **compilé en code machine** pour le processeur du téléphone, et le moteur Impeller dessine l'interface.
- **Kotlin Multiplatform** : le code Kotlin est compilé comme une app Android classique, et en **code machine** pour iOS.
- **.NET MAUI** : le C# est compilé à l'avance en code machine sur iOS, et tourne avec l'environnement .NET sur Android.
- **React Native** : le JavaScript est exécuté par un **moteur JavaScript intégré à l'app** (Hermes), qui pilote les vrais composants natifs. Il y a du JavaScript, mais ni navigateur, ni HTML.
:::

### Principaux frameworks cross-plateformes
| Framework | Langage | Principe | Exemples d'applications |
| --- | --- | --- | --- |
| **Flutter** (Google) | Dart | Dessine sa propre interface avec son moteur **Impeller** | Google Pay, Nubank, Crédit Agricole (Pologne) |
| **React Native** (Meta) | JavaScript / TypeScript | Utilise les **composants natifs** du système, pilotés en JavaScript | Shopify, Discord, Coinbase |
| **Kotlin Multiplatform** (JetBrains) | Kotlin | Partage la **logique** (et l'interface avec Compose Multiplatform) | McDonald's, Duolingo, Netflix (apps de tournage) |
| **.NET MAUI** (Microsoft) | C# | Compile vers des applications natives depuis l'écosystème .NET | Applications d'entreprise (ex. Demant, appareils auditifs) |

**Force** : un seul code, des **performances proches du natif** et une interface fluide sur les deux systèmes.

**Limite** : il faut apprendre un **langage** et un **framework** spécifiques (Dart, React, Kotlin, C#), on **dépend** de ce framework et de ses mises à jour, et les toutes dernières nouveautés d'Apple ou de Google demandent parfois d'écrire du code natif en plus.

::: details **💡 Pourquoi si peu d'applications connues sont 100 % cross-plateformes ?**
On a l'impression que les grandes applications sont presque toutes natives. Il y a plusieurs raisons :
- **Elles existaient avant.** Instagram, Spotify ou WhatsApp sont nées vers 2010, avant React Native (2015) et Flutter (2017). Elles ont été codées en natif, et tout réécrire coûterait trop cher. Elles migrent donc écran par écran : Instagram utilise par exemple React Native pour une partie de ses écrans. Le résultat est un mélange.
- **Elles ont les moyens du natif.** Le cross-plateforme sert surtout à économiser. Un géant qui a déjà deux grosses équipes iPhone et Android n'a pas ce problème, et il préfère la performance maximale et les nouveautés d'Apple et de Google dès leur sortie.
- **Les applications 100 % cross-plateformes sont souvent petites** : l'app d'un club, d'un commerce, d'une start-up, une application interne d'entreprise. Ce sont exactement les cas où le budget compte, et donc des applications que personne ne connaît.
- **Les entreprises le disent rarement.** Rien n'oblige à publier avec quoi une application est faite, donc beaucoup ne sont pas vérifiables.

En résumé, le cross-plateforme est le choix logique pour une **nouvelle** application avec un **budget limité**, et c'est pour cela qu'on le voit surtout là où on ne regarde pas.
:::

::: details **💡 Pour aller plus loin : peut-on mélanger les approches ?**
Oui. Toutes ces approches finissent dans un vrai projet Android et un vrai projet iOS, où l'on peut ajouter du code natif (Swift, Kotlin) quand c'est nécessaire. Certaines grandes apps natives contiennent aussi quelques écrans en React Native ou en Flutter.

Dans ce module et à l'atelier, on s'en tient à **une seule approche, 100 % hybride** (Ionic + Capacitor), pour ne pas tout compliquer.
:::

## 🧮 2.1.6 Comparatif global
Le schéma montre ce qui se trouve entre votre code et le téléphone pour chaque type ; le tableau compare leurs forces et leurs limites.

![Les quatre types d'applications : ce qui se trouve entre votre code et le système](/2.1/architectures.svg)

| | **Native** | **Web / PWA** | **Hybride** | **Cross-plateforme** |
| --- | --- | --- | --- | --- |
| **Code** | 2 codes (Swift + Kotlin) | 1 code web | 1 code web (HTML, CSS, JS) | 1 code propre au framework (Dart, React, Kotlin, C#) |
| **Interface affichée par** | Composants natifs | Navigateur | WebView | Composants natifs ou moteur propre |
| **Performance** | Excellente | Moyenne | Bonne | Très bonne |
| **Accès au téléphone** | Complet | Limité (API web) | Large, via plugins | Large, via modules natifs |
| **Distribution** | Stores | Lien, sans store | Stores (et web) | Stores |
| **Maintenance** | Lourde (2 codes) | Très simple | Simple | Simple |
| **Coût** | Élevé | Faible | Moyen | Moyen |
| **Cas d'usage typique** | Banque, réseau social, jeu | Information, commande simple | App métier, équipe web | Nouvelle app grand public à budget maîtrisé |

### 🔬 Analyse et interprétation
- **Native** : la meilleure qualité, mais le développement le plus long et le plus cher.
- **Web / PWA** : la plus accessible et la moins chère, mais l'accès au matériel est limité.
- **Hybride** : un compromis pratique pour une équipe web et une application sans graphisme lourd.
- **Cross-plateforme** : une solution moderne pour une application performante à budget modéré.

> 💬 Le tableau donne des tendances, pas des règles : c'est le **contexte du client** qui décide.

## 🧭 2.1.7 Comment choisir la bonne approche ?
Pour recommander un type d'application, on analyse le besoin du client avec **cinq critères**. Ce sont les critères que vous utiliserez dans l'exercice 3.

1. **Public cible et distribution**
   - Qui va utiliser l'application, sur quels téléphones (iOS, Android, les deux) ? Doit-elle être sur les **stores**, ou un **lien** suffit-il ? Est-ce une application **publique** ou **interne** ?
   - Tendance : un seul système (par ex. une flotte de téléphones d'entreprise) → le natif reste abordable ; un public mixte → un code partagé (cross-plateforme ou hybride) est plus rentable ; un simple lien suffit → web ou PWA.
2. **Fonctionnalités et performance**
   - Quels capteurs et fonctions sont indispensables (caméra, GPS, biométrie, notifications, hors ligne, Bluetooth) ? Faut-il des animations, de la 3D, du temps réel ?
   - Tendance : priorité à la **performance** → natif ou cross-plateforme ; besoin limité du matériel et **rapidité de mise en ligne** → web ou hybride.
3. **Budget et délais**
   - Combien le client peut-il investir, et pour quand l'application doit-elle être prête ?
   - Tendance : deux codes natifs coûtent le plus cher ; le cross-plateforme et l'hybride **mutualisent** les coûts ; le web est le moins cher.
4. **Compétences de l'équipe**
   - Qui va développer l'application, et avec quelles compétences ?
   - Tendance : équipe issue du **web** → hybride ou PWA ; équipes **iOS et Android** déjà en place → natif, ou cross-plateforme si elles acceptent un nouveau framework.
5. **Maintenance à long terme**
   - Qui va maintenir l'application, pendant combien de temps, et à quel rythme de mises à jour ?
   - Tendance : une seule base de code = des mises à jour plus rapides et moins d'écarts entre Android et iOS.

![Choisir une approche : une question à la fois pour une piste de départ](/2.1/choisir-approche.svg)

::: details 💡 Pourquoi « boutique en ligne » mène-t-il à une PWA ?
Dans une boutique en ligne, les clients arrivent surtout depuis Google, une publicité ou un lien partagé. Leur demander d'installer une app avant d'acheter, c'est perdre des clients en route. Une PWA s'ouvre directement depuis le lien, reste trouvable sur Google et n'a besoin que d'un catalogue et d'un paiement, pas des capteurs du téléphone.

C'est une tendance, pas une règle : les grandes boutiques (Galaxus, Amazon...) ont aussi une app native pour leurs clients fidèles.
:::

::: warning 💡 Un choix = des compromis
Aucune solution ne coche toutes les cases. Recommander un type d'application, c'est aussi dire **ce qu'on accepte de perdre** : un peu de fluidité, un coût plus élevé, une dépendance à un framework, une présence sans store... Un bon argumentaire nomme toujours ses compromis, et **qui les paie** :
- **le client** (celui qui commande et paie l'app) : un coût plus élevé, un délai plus long, moins de visibilité s'il n'est pas sur les stores, une dépendance à un framework ;
- **les utilisateurs** : une app moins fluide, une installation moins simple (une PWA s'ajoute à la main à l'écran d'accueil, personne ne la leur propose dans un store), des notifications limitées sur iPhone ;
- **l'équipe de développement** : apprendre un nouveau langage, maintenir deux codes, écrire un plugin natif quand il n'en existe pas.

N'oubliez pas ce qu'on a vu au chapitre 1.2 : on fait une application qui s'adapte à ses **utilisateurs**, pas l'inverse. Un compromis payé par l'équipe est souvent plus acceptable qu'un compromis payé par les utilisateurs.
:::

::: details **💡 Exemple concret** {open}
Une **application de covoiturage locale** à budget limité pourrait être développée en **Flutter** : un seul code pour Android et iOS, un rendu fluide et une maintenance simple.
Compromis accepté : l'équipe doit apprendre Dart, et l'application dépend des mises à jour de Flutter.
:::

## 🧩 2.1.8 Activités pédagogiques
### 🧠 Exercice 1 - Identifier les types d'applications
Pour chacune de ces applications, retrouvez son type (native, web/PWA, hybride ou cross-plateforme) grâce au chapitre ou à une recherche : **Starbucks (starbucks.com)**, **Shopify**, **Nubank**, **WhatsApp**.
> ➡️ Pour chacune, notez votre source.
>
> ➡️ Pourquoi est-il si difficile de deviner le type d'une application **seulement en l'utilisant** ?

### ⚖️ Exercice 2 - Comparatif de solutions
Vous devez créer une application pour un **festival de musique** : programme, billetterie et carte interactive du site.
> ➡️ Comparez les avantages et inconvénients d'une application **native**, **web/PWA** et **cross-plateforme** pour ce festival.
>
> ➡️ Recommandez la solution la plus pertinente selon les objectifs et le budget, en justifiant votre choix.

### 🏢 Exercice 3 - Études de cas clients
*Par groupes de 3. 20 minutes d'analyse, puis 3 minutes de présentation par groupe.*

Chaque groupe reçoit **un cas client**. Votre mission : analyser le besoin du client et lui **recommander un type d'application** (native, web/PWA, hybride ou cross-plateforme).

Attention : aucun cas n'a de réponse évidente. Les clients ont des envies parfois **contradictoires**, et plusieurs choix peuvent se défendre. Ce qui compte, c'est la **qualité de votre argumentation** : des **faits tirés du cas**, pas des opinions.

<a href="/2.1/fiche-groupe-cas-clients.pdf" target="_blank" rel="noopener" style="display:inline-block;padding:12px 22px;background:linear-gradient(90deg,#4f46e5,#4f46f9);color:#ffffff;text-decoration:none;border-radius:12px;border:0;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Voir la fiche de groupe</a>
<a href="/2.1/fiche-groupe-cas-clients.pdf" download="Fiche-groupe-cas-clients.pdf" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;text-decoration:none;border-radius:12px;border:2px solid #4f46e5;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger la fiche (PDF)</a>
<a href="/2.1/fiche-groupe-cas-clients.docx" download="Fiche-groupe-cas-clients.docx" style="display:inline-block;padding:12px 22px;background:#ffffff;color:#4f46e5;text-decoration:none;border-radius:12px;border:2px solid #4f46e5;font-weight:600;box-shadow:0 8px 20px rgba(15,23,42,0.12);margin:0 10px 10px 0;">Télécharger la fiche à remplir (Word)</a>

**Ce que votre fiche de groupe doit contenir** (c'est aussi le plan de votre présentation) :
1. **Le contexte** : qui est le client et que veut-il, en 2 ou 3 phrases.
2. **Les critères décisionnels** : au moins **3 besoins ou contraintes** déterminants, chacun relié à un **passage précis du cas**.
3. **Les informations importantes** : ce qui pourrait faire changer le choix (une contrainte cachée, une demande contradictoire...).
4. **Votre recommandation** : le type d'application (et un framework si vous en proposez un).
5. **Votre justification** : au moins **3 critères** parmi les cinq du 2.1.7.
6. **Le compromis accepté** : au moins **un** point que votre solution fait moins bien, **qui le paie** (le client, les utilisateurs ou l'équipe) et pourquoi vous l'acceptez.

::: details **🧩 Étude de cas 1 – HelvBank Mobile**
<a href="/2.1/cas-1-helvbank.pdf" target="_blank" rel="noopener">Voir le cas en PDF</a> · <a href="/2.1/cas-1-helvbank.pdf" download="Cas-1-HelvBank.pdf">Télécharger</a>

**Le client**
HelvBank est une banque suisse de taille moyenne : **1,2 million de clients**, dont **800 000** utilisent déjà l'application mobile actuelle. Les clients se répartissent presque à parts égales entre **iPhone (52 %)** et **Android (48 %)**.

**La situation actuelle**
L'application actuelle a **10 ans**. Il en existe deux versions natives, développées par deux équipes séparées : **6 développeurs iOS** (Swift) et **5 développeurs Android** (Kotlin). Les deux versions ont pris des chemins différents : les nouveautés arrivent sur iPhone, puis sur Android **trois mois plus tard**, et les deux applications n'ont plus tout à fait le même aspect. La banque emploie aussi **20 développeurs web** pour son e-banking.

**Ce que veut la banque**
- Consultation des comptes, virements, paiement des **QR-factures** et des **eBill**.
- Connexion par **biométrie** (Face ID, empreinte digitale).
- Gestion des cartes : blocage, déblocage, limites.
- **Notifications push** pour chaque transaction importante.
- Ajout des cartes au **portefeuille du téléphone** (Apple Wallet, Google Wallet) et raccourcis vocaux (Siri, Google Assistant).
- Sortie de la nouvelle application dans **18 mois**, sur les deux systèmes **le même jour**.

**Contexte et contraintes**
- Budget : **4 millions de francs** sur 2 ans.
- Chaque composant externe (framework, bibliothèque) doit passer un **audit de sécurité** interne, qui prend environ **2 mois**.
- Le moindre ralentissement ou bug d'affichage est perçu par les clients comme un problème de sécurité.

**Ce qu'on a entendu en réunion**
- *La directrice générale* : « Je ne veux plus que nos clients Android attendent trois mois. Une fonction sort le même jour pour tout le monde. »
- *Le responsable de la sécurité* : « Moins on dépend de code externe, mieux je dors. »
- *Le chef de l'équipe iOS* : « Mes développeurs sont des experts Swift. Si on change de technologie, certains partiront. »
- *Le directeur financier* : « Payer deux équipes pour développer deux fois la même chose, je ne le comprends plus. »

> **🔎 Questions**
>
> * Quel type d'application recommandez-vous (native, web/PWA, hybride, cross-plateforme), et avec quel framework éventuel ?
> * Quels sont les **arguments principaux** de votre choix ? Reliez chacun à un passage du cas.
> * Que faites-vous des **deux équipes natives** actuelles ?
> * Quels **compromis** acceptez-vous (coût, délai, dépendance, ressenti des équipes) ?
:::

::: details **🧩 Étude de cas 2 – AgendaCulturel**
<a href="/2.1/cas-2-agendaculturel.pdf" target="_blank" rel="noopener">Voir le cas en PDF</a> · <a href="/2.1/cas-2-agendaculturel.pdf" download="Cas-2-AgendaCulturel.pdf">Télécharger</a>

**Le client**
AgendaCulturel est une **association romande** qui regroupe une trentaine de théâtres, de cinémas indépendants et de salles de concert. Elle publie le programme de toutes ces salles sur un site web, qui reçoit **40 000 visites par mois**, dont **70 % depuis un téléphone**. L'association envoie aussi une **newsletter** à 12 000 abonnés.

**Ce que veut l'association**
- Afficher le **programme** des événements, filtrable par date, lieu et type de spectacle.
- Montrer les **événements proches** de l'utilisateur, grâce à sa **position**.
- Rediriger vers la **billetterie** de chaque salle (l'association ne vend pas de billets elle-même).
- Enregistrer des **favoris** et recevoir une **notification** quand un spectacle favori n'a plus que quelques places ou est annulé.
- Consulter le programme **sans connexion**, par exemple dans le train ou dans une salle sans réseau.
- Publier des **articles** (interviews, critiques, recommandations).

**Contexte et contraintes**
- Budget : **15 000 francs** pour le développement, puis **3 000 francs par an** pour la maintenance. L'association vit de **subventions** et de **bénévolat**.
- Équipe : **un webmaster à 40 %**, qui maîtrise HTML, CSS et JavaScript et gère le site actuel. Personne ne connaît Swift, Kotlin ou un autre framework mobile.
- Public : très **large**, des étudiants aux retraités, dont une partie est peu à l'aise avec la technologie et n'installe jamais d'application.
- L'application doit être prête pour la **prochaine saison**, dans **6 mois**.

**Ce qu'on a entendu en réunion**
- *Le président* : « Les grandes salles ont toutes leur application sur l'App Store. Si on n'y est pas, on n'existe pas. »
- *La responsable de la communication* : « La moitié de notre public ne sait pas ce qu'est un store. Ils cliquent sur le lien de la newsletter, c'est tout. »
- *Le webmaster* : « Je veux bien apprendre, mais je n'ai que deux jours par semaine. »
- *La trésorière* : « Un compte développeur Apple, c'est 99 dollars par an ? Il faut aussi compter ça. »

> 🔎 Questions
>
> * Quelle approche technique recommandez-vous (native, web/PWA, hybride, cross-plateforme) ?
> * Quels sont les **arguments principaux** de votre choix ? Reliez chacun à un passage du cas.
> * Comment votre solution gère-t-elle les **notifications** sur iPhone et sur Android ?
> * Quels **compromis** acceptez-vous ? Que répondez-vous au **président** ?
:::

::: details **🧩 Étude de cas 3 – TechServ Mobile**
<a href="/2.1/cas-3-techserv.pdf" target="_blank" rel="noopener">Voir le cas en PDF</a> · <a href="/2.1/cas-3-techserv.pdf" download="Cas-3-TechServ.pdf">Télécharger</a>

**Le client**
TechServ est une entreprise de **maintenance industrielle**. Ses **60 techniciens** interviennent sur des machines dans des usines partout en Suisse.

**La situation actuelle**
Au bureau, les techniciens utilisent un **intranet web** (développé en **Vue.js** avec une **API REST**) pour consulter leurs interventions et encoder leurs rapports. Sur le terrain, ils remplissent des **feuilles papier**, qu'ils ressaisissent au retour. Environ **10 % des rapports** contiennent des erreurs de recopie.

**Ce que veut l'entreprise**
- Voir la **liste des interventions du jour**, issue du système existant.
- Consulter la **fiche d'une machine** : historique et documentation (PDF parfois lourds).
- **Scanner le QR code** collé sur chaque machine pour l'identifier.
- Prendre **5 à 10 photos** par intervention (pièce cassée, installation finale).
- Encoder le **rapport** sur place et faire **signer le client** sur l'écran.
- **Travailler sans réseau** : beaucoup d'interventions ont lieu dans des sous-sols ou des halles sans connexion. Tout doit se synchroniser au retour du réseau.

**Contexte et contraintes**
- Les techniciens ont des **téléphones Android Samsung** fournis et gérés par l'entreprise. Les **8 cadres** utilisent leur **iPhone** pour consulter les rapports.
- L'application est **strictement interne** : elle ne doit pas apparaître sur les stores publics.
- L'entreprise a une **équipe de 4 développeurs web** (Vue.js), formés aux frameworks modernes (par un certain M. Tirole, aux modules 293 et 294), qui maintient l'intranet.
- Budget : **120 000 francs**, pour une mise en service dans **6 mois**.

**Ce qu'on a entendu en réunion**
- *Le directeur* : « On a déjà une équipe et une API qui marchent. Je ne veux pas payer une formation à une nouvelle technologie. »
- *Un technicien* : « La dernière fois qu'on nous a donné un site web pour le terrain, il plantait dans les sous-sols et on perdait tout. »
- *Le chef des développeurs* : « Pourquoi pas une simple PWA ? On l'aurait en trois mois. »
- *Le responsable informatique* : « Les iPhone des cadres, on s'en occupe aussi, mais ce n'est pas la priorité. »

> 🔎 Questions
>
> * Quelle approche technique recommandez-vous (native, web/PWA, hybride, cross-plateforme) ?
> * Quels sont les **arguments principaux** de votre choix ? Reliez chacun à un passage du cas.
> * Comment gérez-vous le **mode hors ligne** (rapports, photos, signatures) ?
> * Comment distribuez-vous l'application **sans store public** ?
> * Quels **compromis** acceptez-vous ? Que répondez-vous au **chef des développeurs** ?
:::

::: tip **💬 Présentation**
Chaque groupe présente son cas en **3 minutes** : contexte, critères décisionnels, recommandation, justification et compromis. L'enseignant pose ensuite une question au groupe sur sa décision.
:::

## 🔗 2.1.9 Références et ressources
- [Android Developers – Android Studio](https://developer.android.com/studio)
- [Apple Developer – Xcode et Swift](https://developer.apple.com/xcode/)
- [Ionic Framework (v8)](https://ionicframework.com/docs)
- [Capacitor (v8)](https://capacitorjs.com/docs)
- [Flutter (Google)](https://flutter.dev) et [le moteur Impeller](https://docs.flutter.dev/perf/impeller)
- [React Native (Meta)](https://reactnative.dev) et [sa vitrine d'applications](https://reactnative.dev/showcase)
- [Kotlin Multiplatform (JetBrains)](https://kotlinlang.org/docs/multiplatform/case-studies.html)
- [.NET MAUI (Microsoft)](https://learn.microsoft.com/dotnet/maui/)
- [MDN – Progressive Web Apps](https://developer.mozilla.org/docs/Web/Progressive_web_apps)
- [WebKit – Web Push pour les web apps sur iOS (16.4)](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- [WebKit – Nouveautés de Safari 26 : tout site peut devenir une web app](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)
- [Starbucks PWA – étude de cas (Nearform, ex-Formidable)](https://commerce.nearform.com/work/starbucks-progressive-web-app)
- [TechCrunch (2012) – Zuckerberg et le pari HTML5 de Facebook](https://techcrunch.com/2012/09/11/mark-zuckerberg-our-biggest-mistake-with-mobile-was-betting-too-much-on-html5/)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Il existe quatre types d'applications mobiles. Les **natives** (Swift, Kotlin) offrent la meilleure performance mais demandent deux codes. Les **applications web et PWA** fonctionnent partout et s'installent sans store, avec un accès limité au téléphone. Les **hybrides** (Ionic + Capacitor) placent une application web dans une **WebView** et accèdent au téléphone par des plugins. Les **cross-plateformes** (Flutter, React Native, KMP, .NET MAUI) produisent une vraie application native à partir d'un seul code, **sans WebView**. Le choix se fait selon cinq critères : public et distribution, fonctionnalités, budget et délais, compétences, maintenance. Il n'y a pas de meilleure approche, seulement une approche adaptée au client, avec ses compromis.
:::
