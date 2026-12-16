---
title: 2.5 Authentification et gestion des utilisateurs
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

# 2.5 Authentification<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Qui êtes-vous, et qu'avez-vous le droit de faire ?</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">2.5 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Comparer</b> les méthodes de connexion : mot de passe, Google / Apple, passkeys...</p></div>
<div class="px-card"><b>02</b><p><b>Expliquer</b> une session : jetons, expiration, rafraîchissement.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Protéger</b> : stockage sécurisé sur le téléphone, autorisation sur le serveur.</p></div>
</div>

---

<div class="chap">2.5.1 · Trois notions</div>

# Ne pas tout mélanger

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="px-card blue" v-click><b>Authentification</b><p>Qui êtes-vous ?</p><p>« Le mot de passe est correct. »</p></div>
<div class="px-card yellow" v-click><b>Autorisation</b><p>Avez-vous le droit ?</p><p>« Vos cartes oui, celles des autres non. »</p></div>
<div class="px-card" v-click><b>Gestion des utilisateurs</b><p>Créer, confirmer, changer le mot de passe, supprimer.</p></div>
</div>

<p class="mt-8" v-click>Et sur mobile : on veut <b>rester connecté</b> pendant des semaines, même hors ligne.</p>

---

<div class="chap">2.5.2 · Se connecter</div>

# Les méthodes de connexion

| Méthode | Pour l'utilisateur | Sécurité | Mise en place |
|---|---|---|---|
| E-mail + mot de passe | Moyenne | Dépend du mot de passe | Simple (exercices) |
| Lien magique / code | Bonne | Bonne | E-mails, deep links |
| Google / Apple | Très bonne | Bonne | Configuration fournisseur |
| Passkey | Très bonne | Très bonne | Plus complexe pour l'instant |

---

<div class="chap">2.5.2 · Se connecter · Google et Apple</div>

# La règle 4.8 de l'App Store

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="px-card"><b>Vous proposez Google ou Facebook ?</b><p>Il faut aussi une option <b>équivalente</b> qui respecte la vie privée.</p></div>
<div class="px-card blue"><b>Équivalente =</b><p>seulement nom et e-mail, e-mail masquable, pas de pub ciblée sans accord.</p></div>
</div>

<div class="px-card yellow mt-6" v-click>« Se connecter avec Apple » remplit ces conditions. On en reparle au chapitre publication.</div>

---

<div class="chap">2.5.2 · Se connecter · Passkeys</div>

# Le mot de passe qu'on ne peut pas voler

<div class="steps" style="grid-template-columns:repeat(3,1fr)">
<div class="px-card blue" v-click><span class="n">1</span><p><b>Clé privée</b><br>sur le téléphone, protégée par Face ID ou l'empreinte.</p></div>
<div class="px-card" v-click><span class="n">2</span><p><b>Clé publique</b><br>sur le serveur. Rien de secret à voler.</p></div>
<div class="px-card yellow" v-click><span class="n">3</span><p><b>Anti-hameçonnage</b><br>ne marche que sur le vrai site ou la vraie app.</p></div>
</div>

<p class="mt-6" v-click>Supabase Auth : passkeys en <b>bêta</b> depuis mai 2026.</p>

---

<div class="chap">2.5.2 · Se connecter · Biométrie</div>

# Face ID : un verrou, pas un compte

<div class="grid grid-cols-2 gap-6 mt-6">
<div class="px-card"><b>Ce que ça fait</b><p>Déverrouiller <b>sur le téléphone</b> une session ou une passkey déjà là.</p></div>
<div class="px-card yellow"><b>Ce que ça ne fait pas</b><p>Dire au serveur qui vous êtes. Le visage ne quitte jamais le téléphone.</p></div>
</div>

<p class="mt-8">L'app bancaire : mot de passe la première fois, puis Face ID à chaque ouverture.</p>

---

<div class="chap">2.5.3 · La session</div>

# Deux jetons

<div class="grid grid-cols-2 gap-6 mt-4">
<div class="px-card blue"><b>Jeton d'accès (JWT)</b><p>Envoyé à chaque requête. Court : 1 h par défaut chez Supabase.</p></div>
<div class="px-card yellow"><b>Jeton de rafraîchissement</b><p>Donne un nouveau jeton d'accès sans se reconnecter.</p></div>
</div>

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

<p class="mt-2">Un JWT est <b>signé</b> : modifié, il est refusé par le serveur.</p>

---

<div class="chap">2.5.3 · La session</div>

<img src="/vie-session.svg" alt="La vie d'une session" style="height:25.5rem;margin:.4rem auto 0;border:4px solid var(--ink)" />

---

<div class="chap">2.5.4 · Où garder la session ?</div>

# Un jeton volé = un compte volé

| Où ? | Persistant ? | Chiffré ? | Verdict |
|---|---|---|---|
| localStorage | Pas garanti | Non | À éviter |
| Preferences | Oui | Non | Pour apprendre |
| Stockage sécurisé (Keychain / Keystore) | Oui | Oui | Recommandé |

<p class="mt-6">Supabase : option <b>auth.storage</b> pour choisir où ranger la session.</p>

---

<div class="chap">2.5.5 · L'autorisation</div>

# Cacher un bouton n'est pas une sécurité

<div class="grid grid-cols-2 gap-6 mt-4">
<div class="px-card"><b>Côté app</b><p>On cache « Supprimer ». Mais la clé publishable est lisible dans l'app : on peut envoyer ses propres requêtes.</p></div>
<div class="px-card blue"><b>Côté serveur : RLS</b><p>PostgreSQL lit <b>auth.uid()</b> dans le jeton et ne laisse passer que les lignes autorisées.</p></div>
</div>

```sql
create policy "Select own cards" on cards for select using (user_id = auth.uid());
```

---

<div class="chap">2.5.6 · Une stratégie robuste</div>

# Sur mobile

<div class="steps" style="grid-template-columns:repeat(4,1fr)">
<div class="px-card blue" v-click><span class="n">1</span><p><b>Démarrage</b><br>Session enregistrée ? Accueil, sinon connexion.</p></div>
<div class="px-card" v-click><span class="n">2</span><p><b>Hors ligne</b><br>On ne déconnecte pas : données locales.</p></div>
<div class="px-card yellow" v-click><span class="n">3</span><p><b>Expiré</b><br>Rafraîchi automatiquement.</p></div>
<div class="px-card blue" v-click><span class="n">4</span><p><b>Refusé</b><br>Déconnexion propre et message clair.</p></div>
</div>

---

<div class="chap">2.5 · Synthèse</div>

# À retenir

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Qui ≠ quoi</b><p>Authentification ≠ autorisation.</p></div>
<div class="px-card"><b>Se connecter</b><p>Mot de passe, lien, Google / Apple, passkey. Face ID ne fait que déverrouiller.</p></div>
<div class="px-card yellow"><b>La session</b><p>Jeton court + jeton de rafraîchissement, dans le stockage sécurisé.</p></div>
<div class="px-card"><b>Le serveur décide</b><p>RLS. Jamais le mot de passe ni la clé secrète dans l'app.</p></div>
</div>
