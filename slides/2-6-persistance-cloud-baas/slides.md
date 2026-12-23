---
title: 2.6 Persistance cloud et BaaS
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

# 2.6 Persistance cloud et BaaS<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Un backend complet, sans installer de serveur.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">2.6 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Associer</b> un besoin à la bonne brique : Database, Auth, Storage, Realtime, Edge Functions.</p></div>
<div class="px-card"><b>02</b><p><b>Écrire</b> des droits d'accès en phrases, puis en règles RLS.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Choisir</b> un mode temps réel, une région, un plan, et comparer les BaaS.</p></div>
</div>

---

<div class="chap">2.6.1 · Pourquoi le cloud ?</div>

# Ce que le téléphone seul ne sait pas faire

<div class="grid grid-cols-2 gap-5 mt-6">
<div class="px-card" v-click><b>Partager</b><p>Le classement de tous les joueurs.</p></div>
<div class="px-card" v-click><b>Retrouver</b><p>Ses quêtes sur sa tablette.</p></div>
<div class="px-card" v-click><b>Sauvegarder</b><p>Changer de téléphone sans tout perdre.</p></div>
<div class="px-card" v-click><b>Vérifier et garder un secret</b><p>Un compte, une clé d'API payante, une règle anti-triche.</p></div>
</div>

<div class="px-card yellow mt-6" v-click>Le local (2.4) et le cloud ne s'opposent pas : ils se complètent.</div>

---

<div class="chap">2.6.2 · Le BaaS</div>

<img src="/backend-maison-vs-baas.svg" alt="Backend maison ou BaaS" style="height:25.5rem;margin:.4rem auto 0;border:4px solid var(--ink)" />

---

<div class="chap">2.6.2 · Le BaaS · Limites</div>

# Rien n'est gratuit

<div class="grid grid-cols-3 gap-5 mt-8">
<div class="px-card blue"><b>Dépendance</b><p>Changer de BaaS demande du travail. Moins avec PostgreSQL, un standard.</p></div>
<div class="px-card"><b>Coûts</b><p>Ils grandissent avec les utilisateurs et les données.</p></div>
<div class="px-card yellow"><b>Où sont les données ?</b><p>Données personnelles : la nLPD s'applique (2.2).</p></div>
</div>

---

<div class="chap">2.6.3 · Les cinq briques</div>

# Supabase, c'est cinq briques

| Brique | À quoi ça sert | Exemple |
|---|---|---|
| Database | Tables PostgreSQL + API automatique | Les quêtes, les scores |
| Auth | Comptes, connexion, sessions | Se connecter avec Google |
| Storage | Fichiers, dans des buckets | Photos, avatars |
| Realtime | Être prévenu tout de suite | Le classement en direct |
| Edge Functions | Du code côté serveur | Vérifier un QR code |

---

<div class="chap">2.6.3 · Les cinq briques · Le code</div>

# Un seul client pour tout

```ts
await supabase.from('scores').insert({ quest_id: 42, points: 30 })              // Database
await supabase.storage.from('photos').upload(`${user.id}/quete-42.jpg`, photo)   // Storage
await supabase.functions.invoke('valider-qr', { body: { code } })                 // Edge Function
```

<div class="px-card yellow mt-6" v-click><b>Edge Function</b> dès que le code doit rester secret ou impossible à truquer : tout ce qui est dans l'app peut être lu et modifié.</div>

---

<div class="chap">2.6.4 · Les règles RLS · En phrases</div>

# D'abord des phrases (comme au J2)

| Table | Lire | Ajouter | Modifier | Supprimer |
|---|---|---|---|---|
| quests | Tout le monde | Personne | Personne | Personne |
| scores | Tout le monde | Le joueur, pour lui-même | Personne | Personne |
| profiles | Les joueurs connectés | Le joueur, pour lui-même | Son propre profil | Personne |

---

<div class="chap">2.6.4 · Les règles RLS · En SQL</div>

# Puis une policy par case

```sql
alter table scores enable row level security;

create policy "Tout le monde lit les scores"
on scores for select using (true);

create policy "Le joueur ajoute ses propres scores"
on scores for insert to authenticated with check (user_id = auth.uid());
```

<div class="grid grid-cols-2 gap-4 mt-4">
<div class="px-card blue" v-click><b>using</b><p>Quelles lignes on peut voir ou toucher.</p></div>
<div class="px-card" v-click><b>with check</b><p>Quelles valeurs on peut écrire.</p></div>
</div>

---

<div class="chap">2.6.4 · Les règles RLS · Pièges</div>

# Trois pièges classiques

<div class="steps" style="grid-template-columns:repeat(3,1fr)">
<div class="px-card yellow" v-click><span class="n">1</span><p><b>RLS désactivée</b><br>la clé publishable ouvre toute la table.</p></div>
<div class="px-card" v-click><span class="n">2</span><p><b>RLS sans policy</b><br>plus rien ne passe : liste vide, sans erreur.</p></div>
<div class="px-card blue" v-click><span class="n">3</span><p><b>« Personne »</b><br>= ne pas créer de policy pour cette action.</p></div>
</div>

---

<div class="chap">2.6.5 · Le temps réel</div>

# Le serveur prévient l'app

| Mode | Ce qu'il fait | Gardé ? | Exemple |
|---|---|---|---|
| Changements de la base | Ligne ajoutée, modifiée, supprimée | Oui | Le classement |
| Broadcast | Un message à tout le canal | Non | « Untel écrit... » |
| Presence | Qui est connecté en ce moment | Non | L'équipe en ligne |

<div class="px-card yellow mt-6" v-click>Les règles RLS s'appliquent. On n'écoute que sur l'écran qui en a besoin, et on <b>ferme le canal</b> en le quittant (batterie).</div>

---

<div class="chap">2.6.6 · Région et plan</div>

# À savoir avant de créer un projet

<div class="grid grid-cols-2 gap-6 mt-4">
<div class="px-card blue"><b>Région</b><p>Choisie une fois pour toutes. Pour la Suisse : <b>Zurich</b>.</p></div>
<div class="px-card"><b>Plan gratuit</b><p>2 projets actifs, 500 Mo de base, 1 Go de fichiers, pas de sauvegarde automatique.</p></div>
</div>

<div class="px-card yellow mt-6" v-click><b>Pause après une semaine sans activité.</b> Avant une démo après les vacances : ouvrez votre projet la veille.</div>

---

<div class="chap">2.6.7 · Les autres BaaS</div>

# Supabase, Firebase, Appwrite

| | Supabase | Firebase | Appwrite |
|---|---|---|---|
| Base | PostgreSQL (SQL) | Firestore (NoSQL), SQL Connect | Tables ou documents |
| Règles | RLS en SQL | Security Rules | Permissions |
| Open source | Oui | Non | Oui |
| Idéal pour | Données liées, SQL standard | Écosystème Google | Auto-hébergement simple |

---

<div class="chap">2.6.8 · Local et cloud ensemble</div>

# Le cycle complet

<div class="steps" style="grid-template-columns:repeat(5,1fr)">
<div class="px-card blue" v-click><span class="n">1</span><p><b>Afficher</b><br>SQLite, tout de suite.</p></div>
<div class="px-card" v-click><span class="n">2</span><p><b>Rafraîchir</b><br>nouveautés de Supabase.</p></div>
<div class="px-card yellow" v-click><span class="n">3</span><p><b>Agir</b><br>local d'abord, file hors ligne.</p></div>
<div class="px-card" v-click><span class="n">4</span><p><b>Vérifier</b><br>RLS refuse ? On prévient.</p></div>
<div class="px-card blue" v-click><span class="n">5</span><p><b>Écouter</b><br>le temps réel.</p></div>
</div>

---

<div class="chap">2.6.9 · Activité</div>

# CityQuest, épisode 2 : en ligne !

<div class="grid grid-cols-2 gap-6 mt-4">
<div class="px-card blue"><b>Manche 1 · Quelle brique ? · tous</b><p>12 besoins : Database, Auth, Storage, Realtime, Edge Function, ou rien dans le cloud.</p></div>
<div class="px-card yellow"><b>Manche 2 · Les règles · une table par groupe</b><p>quests · scores · profiles · team_messages (groupe de 3). Les droits en phrases, puis une policy SQL.</p></div>
</div>

<p class="mt-5">3 groupes de 2 + 1 groupe de 3 · 12 + 10 minutes · fiche PDF ou Word sur devmobile.ch · à la présentation, les autres groupes jouent les tricheurs</p>

---

<div class="chap">2.6 · Synthèse</div>

# À retenir

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Un BaaS</b><p>Database, Auth, Storage, Realtime, Edge Functions : fournis.</p></div>
<div class="px-card"><b>Les règles, c'est vous</b><p>En phrases, puis en policies RLS. Sans RLS, tout est ouvert.</p></div>
<div class="px-card yellow"><b>Temps réel</b><p>Base, Broadcast, Presence. On ferme le canal.</p></div>
<div class="px-card"><b>Avant de créer</b><p>Région (Zurich), limites du plan gratuit, clé secrète jamais dans l'app.</p></div>
</div>
