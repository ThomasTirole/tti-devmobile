---
title: 3.1 Mise en place de l'environnement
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
<div class="chap">M335 · Chapitre 3 · Programmer une application</div>

# 3.1 L'environnement<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Les bons outils, dans les bonnes versions.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">3.1 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Installer</b> et vérifier Node, Git, l'IDE et Android Studio.</p></div>
<div class="px-card"><b>02</b><p><b>Expliquer</b> pourquoi on reste en version 8 cette année.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Lancer</b> le projet de départ et le voir comme sur un téléphone.</p></div>
</div>

---

<div class="chap">3.1.1 · Les outils</div>

# Ce qu'il vous faut

| Outil | À quoi il sert |
|---|---|
| Node.js (npm) | Dépendances, serveur de développement, compilation |
| WebStorm ou VS Code | Écrire le code, avec l'aide de TypeScript |
| Git | Versionner, travailler à deux |
| Android Studio | App Android, émulateur, téléphone Android |
| Xcode (Mac) | App iOS, simulateur, iPhone : sur le Mac de l'atelier |

---

<div class="chap">3.1.2 · Les versions</div>

# Ionic 9 et Capacitor 9 sont sortis...

<div class="grid grid-cols-2 gap-6 mt-4">
<div class="px-card blue"><b>... mais on reste en 8</b><p>Ionic 8, Capacitor 8 (8.5 minimum), Vue 3.5, Node 22 ou plus.</p></div>
<div class="px-card"><b>Pourquoi ?</b><p>Plugins prêts, documentation du module, projet de départ. En entreprise aussi : on fige une version stable.</p></div>
</div>

<div class="px-card yellow mt-6" v-click><b>Toujours préciser la version d'un plugin</b> : npm install @capacitor/camera@latest-8. Sans ça : la version 9, incompatible.</div>

---

<div class="chap">3.1.3 · Installer et vérifier</div>

# Trois commandes

```bash
node -v          # 22 ou plus
npm -v
git --version
```

<div class="px-card yellow mt-6" v-click>Node trop ancien ? Les commandes Capacitor échouent. Mettez-le à jour <b>avant</b> de continuer.</div>

---

<div class="chap">3.1.4 · Le projet de départ</div>

# Pas d'ionic start cette année

```bash
cd devmobile-2627-starter
npm install
cp .env.example .env     # Windows : copy .env.example .env
npm run dev              # http://localhost:5173
```

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue" v-click><b>Rechargement automatique</b><p>On enregistre, le navigateur se met à jour.</p></div>
<div class="px-card" v-click><b>Mode appareil</b><p>F12, puis Ctrl+Maj+M : iPhone ou Pixel, et on recharge.</p></div>
</div>

---

<div class="chap">3.1.5 · Anatomie du projet</div>

# Les trois couches du 2.3

| Dossier | Couche |
|---|---|
| views/, components/ | Ce qui affiche |
| stores/, composables/ | Ce qui décide |
| services/, lib/supabase.ts | Ce qui stocke |
| types/ | Les formes des données (3.2) |
| capacitor.config.ts | appId et nom : avant d'ajouter Android et iOS ! |

---

<div class="chap">3.1.6 · Où tester ?</div>

# Navigateur, émulateur, vrai téléphone

| Où | Pour quoi | Limites |
|---|---|---|
| Navigateur | 90 % du développement | Pas de vrais capteurs |
| Émulateur / simulateur | App native, tailles d'écran | Lent, capteurs simulés |
| Vrai téléphone | Capteurs, caméra, performances | Il faut compiler et installer |

<div class="px-card yellow mt-6" v-click>On développe dans le navigateur, on teste sur un vrai téléphone <b>à chaque fonctionnalité</b>.</div>

---

<div class="chap">3.1.7 · Activité</div>

# Votre environnement est-il prêt ?

<div class="steps" style="grid-template-columns:repeat(3,1fr)">
<div class="px-card blue"><span class="n">1</span><p><b>Vérifier</b><br>node -v et git --version.</p></div>
<div class="px-card"><span class="n">2</span><p><b>Lancer</b><br>npm install, npm run dev.</p></div>
<div class="px-card yellow"><span class="n">3</span><p><b>Modifier</b><br>le titre d'AccueilPage.vue.</p></div>
<div class="px-card blue"><span class="n">4</span><p><b>Observer</b><br>le rechargement automatique.</p></div>
<div class="px-card"><span class="n">5</span><p><b>Comparer</b><br>iPhone et Pixel en mode appareil.</p></div>
<div class="px-card yellow"><span class="n">6</span><p><b>Compiler</b><br>npm run build, sans erreur.</p></div>
</div>

---

<div class="chap">3.1 · Synthèse</div>

# À retenir

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Les outils</b><p>Node 22+, IDE, Git, Android Studio, Xcode sur Mac.</p></div>
<div class="px-card"><b>Version 8</b><p>On fige une version stable. Plugins en @latest-8.</p></div>
<div class="px-card yellow"><b>Le projet de départ</b><p>npm install, npm run dev, mode appareil.</p></div>
<div class="px-card"><b>Tester</b><p>Navigateur au quotidien, vrai téléphone régulièrement.</p></div>
</div>
