# 🎨 1.2 Les standards ergonomiques et l'expérience utilisateur

<iframe src="/slides/1-2-ergonomie-ux/" title="1.2 Les standards ergonomiques et l'expérience utilisateur" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/1-2-ergonomie-ux/" target="_blank">Ouvrir les slides en plein écran</a>

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capable :
- Expliquer ce qu'est un **standard ergonomique** et pourquoi il est essentiel dans la conception mobile.
- Décrire les **principes de la norme EN ISO 9241-110**.
- Identifier les **principes fondamentaux de l'UX/UI mobile**.
- Appliquer des bonnes pratiques d'ergonomie dans la conception d'interfaces.

## 📖 1.2.1 Introduction à l'ergonomie mobile
L'**ergonomie** désigne l'ensemble des principes visant à **adapter un système à ses utilisateurs** afin qu'il soit facile, efficace et agréable à utiliser. 
En d'autres termes, une interface ergonomique permet d'accomplir une tâche **rapidement**, **sans effort inutile**, et **sans frustration**.

Sur mobile, cette notion est particulièrement importante :
- L'écran est **petit** ; chaque pixel compte !
- L'utilisateur est souvent **en mouvement** ; son attention est donc limitée.
- Les interactions se font par **tactile**, parfois dans des contextes bruyants, instables ou lumineux.

> 💬 **Différence entre ergonomie et esthétique**
> 
> Une application peut être visuellement superbe... mais difficile à utiliser. À l'inverse, une interface simple et sobre peut offrir une excellente expérience utilisateur.

::: details **💡 Exemple concret** {open}
Pensez à une application de messagerie : pour être ergonomique, elle doit permettre d'envoyer un message en **moins de trois actions** (ouvrir, taper, envoyer).
Si l'utilisateur doit naviguer dans plusieurs menus avant de trouver le champ de texte, l'application échoue sur le plan ergonomique.
:::

::: danger **🎯 Objectif**
Vous devez apprendre à concevoir des interfaces qui **s'adaptent à l'humain**, et non l'inverse !
:::

## 📜 1.2.2 La norme EN ISO 9241-110
La norme **EN ISO 9241-110** définit les **principes ergonomiques de base** pour les interfaces homme-machine.
Elle fournit un cadre de référence pour évaluer si une application est réellement **centrée sur l'utilisateur**.
Initialement conçue pour les logiciels de bureau, elle s'applique aujourd'hui pleinement aux applications web et mobiles.

La version actuelle date de **2020**. Elle a remplacé celle de 2006 et ajouté un nouveau principe : l'**engagement de l'utilisateur**.

Voici ses **7 principes d'interaction**, illustrés par des exemples mobiles :

| Principe | Description | Exemple concret |
| --- | --- | --- |
| **1. Adéquation aux tâches de l'utilisateur** | L'application permet de faire la tâche efficacement, sans étapes inutiles. | Dans une app de notes, créer une note en un clic sans passer par plusieurs menus. |
| **2. Autodescriptivité** | L'utilisateur comprend à tout moment où il est et ce qu'il peut faire, sans explication. | Une icône « poubelle » pour supprimer, un titre d'écran clair. |
| **3. Conformité aux attentes de l'utilisateur** | L'interface se comporte comme prévu, selon les conventions connues, et de façon cohérente. | Les boutons « Retour » et « Partager » sont placés là où on s'y attend. |
| **4. Facilité d'apprentissage** | L'application se découvre et s'apprend facilement. | Un court tutoriel au premier lancement, des gestes qu'on peut découvrir. |
| **5. Contrôlabilité** | L'utilisateur garde la main : il peut annuler, interrompre, revenir en arrière. | Annuler l'envoi d'un e-mail dans Gmail, mettre en pause un téléchargement. |
| **6. Robustesse face aux erreurs d'utilisation** | L'application évite les erreurs et permet de les corriger facilement. | « Annuler » après une suppression, confirmation avant une action irréversible. |
| **7. Engagement de l'utilisateur** | L'application donne envie de l'utiliser et inspire confiance. | Animations agréables, messages bienveillants, transparence sur les données. |

::: warning **💡 À retenir**
Ces principes ne sont pas des règles rigides : ils constituent des **repères universels** pour juger si une interface est intuitive, claire et rassurante.
:::

::: details **📜 Et l'ancienne version de 2006 ?**
Vous trouverez encore souvent sur Internet l'ancienne liste de 2006 : **adaptation à la tâche, autodescriptivité, contrôlabilité, conformité aux attentes, tolérance aux erreurs, adaptabilité (individualisation) et facilité d'apprentissage**. La version 2020 a fusionné l'adaptabilité dans les autres principes et ajouté l'**engagement de l'utilisateur**.
:::

## 🧭 1.2.3 Les grands principes UX/UI sur mobile
L'**UX (User Experience)** et l'**UI (User Interface)** sont deux notions complémentaires :
- L'**UX** s'intéresse **à l'expérience vécue par l'utilisateur** (utilité, efficacité, émotions).
- L'**UI** concerne **l'aspect visuel et interactif** de l'interface (boutons, typographie, couleurs, icônes).

### 🧠 Objectif commun
Créer une application qui soit à la fois **utile**, **simple**, **cohérente**, et **agréable à utiliser**.

### 🪶 Clarté et hiérarchie visuelle
Une bonne interface hiérarchise les informations pour **guider le regard**.
Les éléments importants doivent être visibles immédiatement : un titre clair, un bouton d'action principal mis en avant, des espacements cohérents.

> 💬 Exemple : sur une app de transport, le bouton "Acheter un billet" est davantage visible que "Historique des voyages".

### 🔁 Cohérence graphique
Les couleurs, icônes et comportements doivent rester identiques d'un écran à l'autre.
Cela évite de "réapprendre" l'interface à chaque navigation.

> 💬 Exemple : si le bouton de validation est vert sur un écran, il ne doit pas être rouge ailleurs.

### ⚡ Feedback immédiat
Chaque action de l'utilisateur doit déclencher une réaction visuelle, sonore ou haptique :
- Animation de chargement,
- Message ou notification de confirmation,
- Vibration légère

> 💬 Exemple : une icône qui se coche après l'ajout d'un favori indique que l'action a bien été enregistrée.

### 🔮 Prévisibilité et contrôle
L'utilisateur doit toujours savoir **où il se trouve** et **ce qui va se passer**.
Des transitions douces et des titres d'écran clairs renforcent le sentiment de maîtrise.

> 💬 Exemple : une barre de navigation affichant l'onglet actif ("Accueil", "Profil", "Paramètres").

### 👁️ Accessibilité
Une interface inclusive doit être utilisable par tous, y compris les personnes avec handicaps visuels, auditifs ou moteurs.
Quelques bonnes pratiques :
- Taille de texte ajustable,
- Contraste suffisant (WCAG 2.2 : ratio de **4.5:1** minimum pour le texte),
- Zones tactiles d'au moins **44 × 44 pt** sur iOS et **48 × 48 dp** sur Android,
- Compatibilité avec les lecteurs d'écran (VoiceOver, TalkBack). 

> 💬 Exemple : Les boutons "+" et "-" d'une calculatrice doivent être bien espacés pour éviter les erreurs tactiles.

## 🪧 1.2.4 Les guidelines officielles (Apple & Google)
Les deux principaux écosystèmes mobiles, **Apple** et **Google**, ont chacun défini leurs propres **lignes directrices de conception**.
Ces documents servent de **références mondiales** pour garantir la cohérence et la qualité des applications publiées sur leurs plateformes.

### 🍎 Apple - Human Interface Guidelines (HIG)
Les **Human Interface Guidelines** sont les règles de conception définies par Apple pour iOS, iPadOS, watchOS, macOS et visionOS.
Elles reposent sur une idée simple : **l'interface doit s'effacer au profit du contenu**.

Depuis 2025 et iOS 26, Apple utilise un nouveau matériau visuel, le **Liquid Glass** : les barres et les boutons ressemblent à du verre qui laisse voir le contenu derrière.

**📘 Principes clés (version actuelle) :**
- **Hiérarchie** : les commandes flottent au-dessus du contenu et le mettent en valeur.
- **Harmonie** : les formes de l'interface suivent celles de l'appareil (coins arrondis, écrans).
- **Cohérence** : on suit les conventions de la plateforme, quelle que soit la taille de l'écran.
> 🎯 L'objectif est d'obtenir une **interface fluide**, **élégante** et **discrète**, où tout semble *« aller de soi »*.

::: details **💡 Exemples concrets :** {open}
- Les barres d'onglets et de navigation en Liquid Glass laissent voir le contenu derrière elles.
- Les animations renforcent la compréhension (glissement, fondu).
- Le geste « swipe back » depuis le bord gauche permet de revenir en arrière naturellement.
:::

::: details **📜 Avant 2025**
Les anciennes HIG parlaient de **clarté**, **déférence** et **profondeur**. Vous trouverez encore ces trois mots dans beaucoup de ressources en ligne.
:::


::: tip 🔗 Ressource officielle
👉 [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
:::

### 🤖 Google - Material Design
**Material Design** est le système visuel de Google.
Introduit en 2014, il reposait à l'origine sur la métaphore du **papier et de la lumière**, où les éléments semblent flotter sur des plans différents.
Il a évolué avec **Material You** (Material 3, 2021), qui adapte les couleurs au fond d'écran de l'utilisateur, puis avec **Material 3 Expressive** (2025, Android 16), plus coloré, avec des formes variées et des animations « à ressort ».

**📘 Principes clés :**
- **Personnalisation** : les couleurs de l'interface s'adaptent aux goûts de l'utilisateur (couleurs dynamiques).
- **Hiérarchie visuelle** : couleurs, tailles et formes guident l'attention vers l'action principale.
- **Cohérence** : mêmes composants et comportements sur toutes les applications Android.

::: details **💡 Exemples concrets :** {open}
- Le **Floating Action Button (FAB)** pour une action principale (ex : « + Nouveau »).
- La **barre de navigation** en bas de l'écran pour passer d'une section à l'autre.
- Des transitions et des animations fluides entre les écrans.
> 🎯 L'objectif est d'obtenir une **interface vivante**, **dynamique** et **familière** pour l'utilisateur Android.
:::

::: tip 🔗 Ressource officielle
👉 [Material Design 3 (Google)](https://m3.material.io/)
:::

### ⚖️ Comparaison HIG vs Material Design
| Aspect      | Apple HIG                           | Google Material Design                  |
| ----------- | ----------------------------------- | --------------------------------------- |
| Philosophie | Minimalisme et élégance             | Expressivité et personnalisation        |
| Interaction | Gestes naturels, transitions douces | Animations « à ressort », retours visibles |
| Ton visuel  | Neutre, transparent (Liquid Glass)  | Coloré, couleurs dynamiques             |
| Flexibilité | Environnement fermé et cohérent     | Environnement ouvert et personnalisable |

::: warning **💡 À retenir**
Chaque système a sa logique propre. En tant que développeur ou designer, vous devez **respecter les conventions du système** sur lequel vous travaillez, afin de ne pas "dépayser" vos utilisateurs.
:::

## 👍 1.2.5 Bonnes pratiques d'ergonomie mobile
Concevoir une interface ergonomique, c'est avant tout **réduire la charge cognitive** de l'utilisateur et **rendre les actions naturelles**.
Voici les principales bonnes pratiques à retenir :

### 🎯 Un objectif par écran
Chaque écran doit avoir une **intention claire** : consulter, acheter, envoyer, etc.
Si plusieurs actions majeures cohabitent, l'utilisateur risque de se perdre.

> 💬 Exemple : Une application bancaire sépare clairement les écrans "Solde", "Paiements" et "Paramètres".

### 🗺️ Navigation simple et cohérente
L'utilisateur doit toujours savoir **où il est et comment revenir en arrière**.
Les menus et boutons doivent être **visibles**, **logiques** et **constants**.

> 💬 Exemple : Une barre de navigation en bas d'écran avec 3 à 5 onglets maximum ("Accueil", "Recherche", "Profil", etc.) favorise la compréhension

### 🗒️ Prioriser le contenu essentiel
Sur mobile, l'espace est limité : il faut aller à l'essentiel.
Les informations les plus importantes doivent être placées **en haut de l'écran** et accessibles en un regard.

> 💬 Exemple : Une app météo affiche d'abord la température actuelle avant les prévisions détaillées.

### ⚠️ Messages d'erreurs clairs
Les erreurs doivent être compréhensibles, utiles et réparables.
Préférez :
> "Le mot de passe doit contenir au moins 8 caractères", plutôt que :
> "Erreur 401".

💡 Bonus : proposez toujours une **solution ou un lien direct** pour corriger l'erreur.

### 🧪 Tester, observer, ajuster
Une interface réussie n'est jamais parfaite du premier coup.
Les tests utilisateurs permettent d'identifier les **points de friction** et d'améliorer l'expérience réelle.
> 🎯 Vous verrez dans le chapitre [5.2 - Tests non fonctionnels](../verifier-tester/exigences-non-fonctionnelles.md) comment évaluer concrètement l'ergonomie et la satisfaction des utilisateurs.

## 🧩 1.2.6 Activités pédagogiques
### 📝 Exercice 1 - Évaluer l'ergonomie d'une application mobile
Choisissez une application mobile que vous utilisez fréquemment (Instagram, CFF, etc.).
Analysez-la selon **trois principes** de la norme **EN ISO 9241-110**.
> ➡️ Quelles forces et faiblesses remarquez-vous ?
> 
> ➡️ L'application respecte-t-elle la conformité aux attentes et la robustesse face aux erreurs ?

### ⚖️ Exercice 2 - Comparaison iOS / Android
*Par deux : un téléphone Android et un iPhone par binôme. 20 minutes.*

Choisissez une application présente sur les deux téléphones et ouvrez **le même écran** côte à côte. Pas besoin de compte :
- **les apps du système** : Réglages / Paramètres, Horloge, Calculatrice, Appareil photo, Météo, Contacts. C'est là que les règles d'Apple et de Google se voient le mieux.

::: info Et les autres apps ?
Beaucoup d'apps (CFF Mobile, Instagram, Spotify...) ont presque le même look sur iOS et Android : elles suivent leur propre charte graphique plutôt que celle du système. C'est un choix de design intéressant à mentionner, mais pour cet exercice, les apps du système montrent mieux les différences.
:::

Comparez-les sur ces points :

| À observer | Questions |
| --- | --- |
| **Navigation** | Où sont les onglets ? Comment revient-on en arrière (bouton, geste) ? |
| **Composants** | Boutons, bouton flottant, interrupteurs, menus, fenêtres de confirmation : se ressemblent-ils ? |
| **Apparence** | Typographie, icônes, couleurs : qu'est-ce qui change ? |
| **Gestes** | Les mêmes gestes donnent-ils le même résultat ? |

> ➡️ Pour chaque différence, dites si elle vient des règles d'Apple (HIG) ou de Google (Material Design).
>
> ➡️ Selon vous, quelle version est la plus ergonomique, et pourquoi ? Appuyez-vous sur au moins un principe de la norme EN ISO 9241-110.
>
> ➡️ **Rendu :** le tableau rempli et une conclusion de 2-3 phrases.

::: tip Bonus : Apple ou Google ?
Vous avez fini ? Sur un seul téléphone, comparez une app d'Apple et l'app de Google qui fait la même chose : **Mail** et **Gmail**, **Plans** et **Google Maps**, **Calendrier** et **Google Agenda**. Les apps de Google gardent une partie du style Material Design même sur iPhone.
:::

### 📱 Exercice 3 - Ce que le mobile garde
*Par deux, avec un ordinateur et un téléphone. 20 minutes, puis 10 minutes de mise en commun.*

🎯 **Objectif :** comprendre que concevoir pour mobile, c'est **trier et hiérarchiser**, pas rapetisser la page.

**1. Choisissez un site** connu, utilisable sans vous connecter, et différent de celui des autres binômes : CFF, MétéoSuisse, RTS Info, Galaxus, Migros, le site de l'école, un club de sport...

**2. Comparez** sa page d'accueil sur l'ordinateur et sur le téléphone, côte à côte, et remplissez la grille :

| | Sur ordinateur | Sur mobile |
| --- | --- | --- |
| **En premier** : qu'est-ce qu'on voit sans faire défiler ? | | |
| **Caché** : qu'est-ce qui part dans un menu, un onglet, un « voir plus » ? | | |
| **Transformé** : qu'est-ce qui change de forme (menu, colonnes, boutons) ? | | |
| **Disparu** : qu'est-ce qui n'existe plus du tout ? | | |
| **Action principale** : où est-elle, et combien de gestes pour l'atteindre ? | | |

**3. Jugez** les choix du site :
> ➡️ Selon vous, que vient faire un utilisateur sur ce site **depuis son téléphone** ? Est-ce bien ce qui est mis en avant ?
>
> ➡️ Quel choix trouvez-vous **réussi**, et lequel **raté** ? Justifiez avec un principe du chapitre (l'essentiel d'abord, un objectif par écran, hiérarchie visuelle, adéquation aux tâches...).

> ➡️ **Rendu :** la grille remplie et les réponses aux deux questions.

**Mise en commun :** chaque binôme montre en une minute le choix le plus réussi et le plus raté de son site.

::: tip Bonus
Le site a aussi une **app** (CFF, MétéoSuisse, Galaxus...) ? Comparez les trois versions : ordinateur, site mobile et app. Qu'est-ce que l'app fait de plus ? (Lien avec le chapitre 1.1 : web app ou app native.)
:::

[//]: # (### 🏋️ Exercice 3 - Améliorer une interface)

[//]: # (On vous montre la capture d'écran d'une application mal conçue : texte miniuscule, boutons trop proches, icônes incompréhensibles.)

[//]: # (> ➡️ Proposez au moins **trois améliorations ergonomiques** précises et justifiées selon les principes étudiés.)

[//]: # ()
[//]: # (💡 **Astuce :** appuyez-vous sur les 7 principes de la norme ISO pour argumenter vos choix.)

## 🔗 1.2.7 - Référence et ressources
- **EN ISO 9241-110:2020** - *Ergonomic principles for human-system interaction*
- **Google Material Design 3** - [https://m3.material.io/](https://m3.material.io/)
- **Apple Human Interface Guidelines** - [https://developer.apple.com/design/human-interface-guidelines/](https://developer.apple.com/design/human-interface-guidelines/)
- **Nielsen Norman Group (NN/g)** - [Ten Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- **W3C - WCAG 2.2** - [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/)
- **W3C - Accessibility Principles** - [https://www.w3.org/WAI/fundamentals/accessibility-principles/](https://www.w3.org/WAI/fundamentals/accessibility-principles/)







## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
Ce chapitre explique l’ergonomie mobile et les 7 principes de la norme ISO 9241-110 (version 2020), puis relie UX et UI à des principes concrets. Il compare les guidelines Apple HIG et Google Material Design. Il propose des bonnes pratiques pour concevoir des interfaces claires, cohérentes, accessibles et testables.
:::

