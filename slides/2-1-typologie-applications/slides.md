---
title: 2.1 Typologie des applications mobiles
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

# 2.1 Typologie des applications mobiles<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Native, web, hybride, cross-plateforme : choisir et justifier selon le besoin du client.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">2.1 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Expliquer</b> les quatre types d'applications : principe, une force, une limite.</p></div>
<div class="px-card"><b>02</b><p><b>Analyser</b> les besoins d'un client en vue du choix d'un type d'application.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Recommander</b> un type, justifié par au moins 3 critères et un compromis accepté.</p></div>
</div>

---

<div class="chap">2.1.1 · Pourquoi plusieurs types ?</div>

# « Votre chef veut une app mobile pour vos clients. Avant de coder, qu'est-ce que vous lui demandez ? »

<div class="px-card yellow mt-10" style="max-width:38rem">

Toutes les questions sont bonnes à prendre. Ce sont les **critères** qui vont définir le type d'application.

</div>

---

<div class="chap">2.1.1 · Pourquoi plusieurs types ? · L'équilibre</div>

# Trois forces qui tirent dans des sens différents

<div class="grid grid-cols-3 gap-6 mt-6">
<div class="px-card blue"><b>Performance</b><p>Fluidité, accès aux capteurs, notifications, intégration au système.</p></div>
<div class="px-card"><b>Coût</b><p>Une ou deux bases de code, une ou deux équipes, maintenance.</p></div>
<div class="px-card yellow"><b>Accessibilité</b><p>Store ou simple lien, installation ou non, tous les appareils.</p></div>
</div>

<p style="font-family:'Jersey 10';font-size:1.9rem;margin-top:2.2rem">Pas de meilleure approche : le choix part du besoin du client.</p>

---


<div class="chap">2.1.2 · Applications natives · Principe</div>

# Une app par système

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card"><b>Android</b><p><b>Kotlin</b> (ou Java), dans <b>Android Studio</b>, publiée sur Google Play.</p></div>
<div class="px-card blue"><b>iOS</b><p><b>Swift</b> (ou Objective-C), dans <b>Xcode</b> sur un Mac, publiée sur l'App Store.</p></div>
</div>

<div class="px-card yellow mt-8"><b>Accès complet</b> au téléphone : caméra, GPS, Bluetooth, biométrie, widgets, montre...</div>

---

<div class="chap">2.1.2 · Applications natives · Force et limite</div>

# Le meilleur, mais deux fois

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Force</b><p>Performance et fluidité maximales. Les nouveautés d'Apple et de Google dès leur sortie.</p></div>
<div class="px-card"><b>Limite</b><p><b>Deux bases de code</b>, deux langages, souvent deux équipes. Plus long et plus cher.</p></div>
</div>

<p class="mt-8"><b>Exemples :</b> WhatsApp, TikTok, et toutes les apps intégrées au téléphone (Réglages, Appareil photo).</p>

---

<div class="chap">2.1.3 · Applications web · Principe</div>

# Une app dans le navigateur

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card"><b>Principe</b><p>HTML, CSS, JavaScript. S'ouvre dans Safari ou Chrome, sans store.</p></div>
<div class="px-card blue"><b>Force</b><p>Un seul code pour tous les appareils. Mises à jour immédiates.</p></div>
<div class="px-card"><b>Limite</b><p>Accès au téléphone limité aux API web. Moins fluide.</p></div>
</div>

<p class="mt-8"><b>Exemples :</b> Wikipédia, la version mobile de X, l'e-banking dans le navigateur.</p>

---

<div class="chap">2.1.3 · Applications web · Les PWA</div>

# PWA : un site qui se comporte comme une app

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Installée</b><p>Une icône sur l'écran d'accueil, sans store.</p></div>
<div class="px-card"><b>Plein écran</b><p>Pas de barre d'adresse.</p></div>
<div class="px-card"><b>Hors ligne</b><p>Un service worker garde les pages en cache.</p></div>
<div class="px-card yellow"><b>Notifications</b><p>Sur iPhone depuis iOS 16.4, seulement si la PWA est sur l'écran d'accueil.</p></div>
</div>

<p class="mt-6">Depuis <b>iOS 26</b>, tout site ajouté à l'écran d'accueil s'ouvre comme une web app. La PWA de Starbucks pesait <b>233 Ko</b> à son lancement, contre <b>148 Mo</b> pour l'app iOS.</p>

---

<div class="chap">2.1.3 · Applications web · À vous</div>

# Installez la PWA de Starbucks sur iPhone

<p style="margin:-.6rem 0 .6rem">Ouvrez <b>starbucks.com</b> dans Safari, puis :</p>

<img src="/installer-pwa-iphone.svg" alt="Installer une PWA sur iPhone" style="width:86%;margin:0 auto;display:block;border:4px solid var(--ink)" />

---

<div class="chap">2.1.3 · Applications web · À vous</div>

# Installez la PWA de Starbucks sur Android

<p style="margin:-.6rem 0 .6rem">Ouvrez <b>starbucks.com</b> dans Chrome, puis :</p>

<img src="/installer-pwa-android.svg" alt="Installer une PWA sur Android" style="width:72%;margin:0 auto;display:block;border:4px solid var(--ink)" />

---

<div class="chap">2.1.4 · Applications hybrides · Principe</div>

# Une app web dans une coquille native

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue"><b>Votre code web</b><p>HTML, CSS, JavaScript (Vue, Ionic...)</p></div>
<div class="px-card yellow"><b>WebView</b><p>Un navigateur intégré dans l'app, sans barre d'adresse, qui affiche l'interface.</p></div>
<div class="px-card"><b>Plugins</b><p>Le pont vers le natif : caméra, GPS, notifications, stockage.</p></div>
</div>

<p class="mt-8">Elle s'installe depuis les <b>stores</b>, comme une application classique.</p>

---

<div class="chap">2.1.4 · Applications hybrides · Architecture</div>

# Comment fonctionne une app hybride

<img src="/hybride-architecture.svg" alt="Architecture d'une app hybride" style="width:66%;margin:-.6rem auto 0;display:block;border:4px solid var(--ink)" />

---

<div class="chap">2.1.4 · Applications hybrides · Ce que vous utilisez</div>

# Ionic + Capacitor

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Ionic</b><p>Les composants d'interface (boutons, listes, onglets) au style iOS ou Android.</p></div>
<div class="px-card"><b>Capacitor</b><p>La coquille native : projets Android et iOS, WebView, plugins <b>@capacitor/camera</b>, <b>@capacitor/geolocation</b>...</p></div>
</div>

<div class="px-card yellow mt-8">Votre app Vue tourne dans une WebView : c'est ce que vous ferez à l'atelier.</div>

---

<div class="chap">2.1.4 · Applications hybrides · Force et limite</div>

# Les compétences web, dans les stores

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="px-card blue"><b>Force</b><p>On réutilise les compétences et le code web. Un code pour Android, iOS et le web.</p></div>
<div class="px-card"><b>Limite</b><p>Animations lourdes, 3D ou longues listes moins fluides. Chaque fonction dépend d'un plugin.</p></div>
</div>

<div class="px-card grey mt-6"><b>2012 :</b> l'app Facebook est hybride et lente. Zuckerberg : miser sur HTML5 plutôt que sur le natif a été <b>la plus grande erreur stratégique</b> de l'entreprise. Aujourd'hui, les WebView sont bien plus rapides.</div>

---

<div class="chap">2.1.5 · Cross-plateforme · La question</div>

# Hybride ou cross-plateforme : quelle différence ?

<div class="px-card yellow mt-10" style="max-width:36rem">

Les deux n'ont **qu'un seul code** pour Android et iOS. Alors, qu'est-ce qui les distingue ?

</div>

---

<div class="chap">2.1.5 · Cross-plateforme · Principe</div>

# Un seul code, pas de WebView

<p>Le code est <b>compilé</b> en une vraie application pour chaque système. L'interface est affichée :</p>

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="px-card blue"><b>Avec les composants natifs</b><p>React Native, .NET MAUI : de vrais boutons iOS et Android, pilotés par votre code.</p></div>
<div class="px-card"><b>Par son propre moteur</b><p>Flutter dessine lui-même chaque pixel avec son moteur Impeller.</p></div>
</div>

<p class="mt-5">Résultat : une vraie app (APK, IPA). Le code est <b>compilé</b> (Flutter, KMP) ou exécuté par un <b>moteur JavaScript intégré</b> (React Native).</p>

---

<div class="chap">2.1.5 · Cross-plateforme · Deux différences</div>

# Hybride ou cross-plateforme : le code et l'affichage

<div class="grid grid-cols-5 gap-6 mt-2 items-start">
<div class="col-span-2">
<div class="px-card yellow"><b>Hybride</b><p><b>Toujours du code web</b> (HTML, CSS, JS), affiché par une <b>WebView</b>.</p></div>
<div class="px-card blue mt-5"><b>Cross-plateforme</b><p>Le <b>code propre au framework</b> (Dart, React, Kotlin, C#), <b>sans WebView</b>.</p></div>
</div>
<img class="col-span-3" src="/un-code-deux-codes.svg" alt="Un code ou deux codes" style="width:100%;border:4px solid var(--ink)" />
</div>

---

<div class="chap">2.1.5 · Cross-plateforme · Les frameworks</div>

# Quatre frameworks à connaître

| Framework | Langage | Principe | Exemples |
|---|---|---|---|
| Flutter (Google) | Dart | Dessine sa propre interface | Google Pay, Nubank |
| React Native (Meta) | JS / TS | Composants natifs pilotés en JS | Shopify, Discord, Coinbase |
| Kotlin Multiplatform | Kotlin | Partage la logique (et l'interface) | McDonald's, Duolingo |
| .NET MAUI (Microsoft) | C# | Apps natives depuis .NET | Apps d'entreprise |

---

<div class="chap">2.1.5 · Cross-plateforme · Force et limite</div>

# Presque natif, avec un seul code

<div class="grid grid-cols-2 gap-8 mt-6">
<div class="px-card blue"><b>Force</b><p>Un seul code, des performances proches du natif, une interface fluide partout.</p></div>
<div class="px-card"><b>Limite</b><p>Un langage et un framework à apprendre. On dépend de ses mises à jour. Les toutes dernières nouveautés demandent parfois du code natif.</p></div>
</div>

---

<div class="chap">2.1.5 · Cross-plateforme · Et les grandes apps ?</div>

# Pourquoi si peu d'apps connues sont 100 % cross-plateformes ?

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card"><b>Elles existaient avant</b><p>Nées vers 2010, avant React Native (2015) et Flutter (2017). Elles migrent écran par écran.</p></div>
<div class="px-card blue"><b>Elles ont les moyens</b><p>Deux grosses équipes déjà là : pas besoin d'économiser.</p></div>
<div class="px-card"><b>Les vraies sont petites</b><p>Club, commerce, start-up, app interne : là où le budget compte.</p></div>
<div class="px-card"><b>On ne le dit pas</b><p>Rien n'oblige une entreprise à publier sa technologie.</p></div>
</div>

---

<div class="chap">2.1.5 · Cross-plateforme · Mélanger les approches</div>

# Peut-on mélanger ? Oui, souvent

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card"><b>Projet hybride</b><p>Les dossiers android/ et ios/ de Capacitor sont de vrais projets natifs : on y écrit son propre plugin en Kotlin et Swift.</p></div>
<div class="px-card blue"><b>Projet cross-plateforme</b><p>Des fichiers Swift ou Kotlin pour ce que le framework ne sait pas faire (modules natifs, platform channels).</p></div>
<div class="px-card"><b>App native existante</b><p>Quelques écrans en React Native ou Flutter (Instagram, Teams). KMP : seulement la logique partagée.</p></div>
<div class="px-card yellow"><b>WebView dans le natif</b><p>Pages d'aide, conditions, paiement affichées dans une WebView.</p></div>
</div>

---

<div class="chap">2.1.6 · Comparatif global · Les architectures</div>

# Ce qu'il y a entre votre code et le téléphone

<img src="/architectures.svg" alt="Les quatre types d'applications" style="width:74%;margin:-.4rem auto 0;display:block;border:4px solid var(--ink)" />

---

<div class="chap">2.1.6 · Comparatif global</div>

# Les quatre types côte à côte

| | Native | Web / PWA | Hybride | Cross-plateforme |
|---|---|---|---|---|
| Code | 2 codes | 1 code web | 1 code web | 1 code propre au framework |
| Affichage | Natif | Navigateur | WebView | Natif ou moteur |
| Performance | Excellente | Moyenne | Bonne | Très bonne |
| Accès au téléphone | Complet | Limité | Large (plugins) | Large |
| Distribution | Stores | Lien | Stores et web | Stores |
| Coût | Élevé | Faible | Moyen | Moyen |

---

<div class="chap">2.1.7 · Comment choisir · Les critères</div>

# Cinq critères pour décider

<div class="steps">
<div class="px-card blue"><span class="n">1</span><p><b>Public et distribution</b><br>iOS, Android ? Store ou lien ? Public ou interne ?</p></div>
<div class="px-card"><span class="n">2</span><p><b>Fonctionnalités</b><br>Capteurs, hors ligne, notifications, performance ?</p></div>
<div class="px-card"><span class="n">3</span><p><b>Budget et délais</b><br>Combien, et pour quand ?</p></div>
<div class="px-card"><span class="n">4</span><p><b>Compétences</b><br>Équipe web, ou iOS et Android ?</p></div>
<div class="px-card yellow"><span class="n">5</span><p><b>Maintenance</b><br>Qui maintient, combien de temps ?</p></div>
</div>

<p class="mt-8">Ce sont les critères de l'<b>exercice 3</b>.</p>

---

<div class="chap">2.1.7 · Comment choisir · Une piste de départ</div>

# Trois questions pour dégrossir

<img src="/choisir-approche.svg" alt="Choisir une approche" style="width:64%;margin:-.6rem auto 0;display:block;border:4px solid var(--ink)" />

---

<div class="chap">2.1.7 · Comment choisir · Les compromis</div>

# Un choix = des compromis. Qui les paie ?

<div class="grid grid-cols-3 gap-6 mt-6">
<div class="px-card"><b>Le client</b><p>Moins de performance, pas de store, un coût plus élevé.</p></div>
<div class="px-card blue"><b>Les utilisateurs</b><p>Installer l'app eux-mêmes, des notifications limitées.</p></div>
<div class="px-card yellow"><b>L'équipe</b><p>Apprendre un nouveau langage, maintenir deux codes.</p></div>
</div>

<p style="font-family:'Jersey 10';font-size:1.9rem;margin-top:2rem">Une app s'adapte à ses utilisateurs, pas l'inverse (chapitre 1.2).</p>

---

<div class="chap">2.1 · Vérification</div>

# Mini-quiz : les quatre types

<div class="px-card blue mt-8" style="max-width:34rem;text-align:center">
<p style="font-family:'Jersey 10';font-size:2.4rem;margin:.2rem 0">5 questions</p>
<p>Une par type d'application, et une sur <b>hybride ou cross-plateforme</b>.</p>
</div>

<p class="mt-8">Sur votre téléphone ou votre ordinateur.</p>

---

<div class="chap">2.1.8 · Exercice 3 · Études de cas clients</div>

# Exercice 3 · Trois clients, trois choix

<p>Groupes de 3 · un cas par groupe · <b>20 minutes</b> d'analyse, puis <b>3 minutes</b> de présentation</p>

<div class="grid grid-cols-3 gap-6 mt-6">
<div class="px-card blue"><b>Cas 1 · HelvBank</b><p>Une banque, deux équipes natives, un délai.</p></div>
<div class="px-card"><b>Cas 2 · AgendaCulturel</b><p>Une association, un petit budget, un président qui veut l'App Store.</p></div>
<div class="px-card yellow"><b>Cas 3 · TechServ</b><p>60 techniciens, des sous-sols sans réseau, une équipe web.</p></div>
</div>

<p class="mt-6">Aucun cas n'a de réponse évidente : argumentez avec des <b>faits tirés du cas</b>.</p>

---

<div class="chap">2.1.8 · Exercice 3 · Votre présentation</div>

# Votre fiche de groupe, votre présentation

<div class="steps">
<div class="px-card"><span class="n">1</span><p><b>Contexte</b><br>Le client et son besoin, en 2-3 phrases.</p></div>
<div class="px-card blue"><span class="n">2</span><p><b>Critères</b><br>Au moins 3, chacun relié à un passage du cas.</p></div>
<div class="px-card"><span class="n">3</span><p><b>Infos clés</b><br>Ce qui pourrait changer le choix.</p></div>
<div class="px-card blue"><span class="n">4</span><p><b>Choix</b><br>Le type d'app, et pourquoi (3 critères).</p></div>
<div class="px-card yellow"><span class="n">5</span><p><b>Compromis</b><br>Au moins un, qui le paie, et pourquoi vous l'acceptez.</p></div>
</div>

<p class="mt-8">Ensuite, une question de l'enseignant sur votre décision.</p>

---

<div class="chap">2.1 · Synthèse</div>

# Trois cas, trois choix

<p style="font-family:'Jersey 10';font-size:2.4rem;margin-top:2rem;max-width:44rem">Il n'y a pas d'approche universelle : le bon type d'application, c'est celui qui répond au besoin du client.</p>

<div class="px-card blue mt-8" style="max-width:40rem">À l'atelier comme en entreprise : on part du <b>besoin</b>, on pèse les <b>critères</b>, on assume ses <b>compromis</b>.</div>
