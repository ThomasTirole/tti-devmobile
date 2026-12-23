---
title: 3.2 Introduction à TypeScript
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

# 3.2 TypeScript<span class="blink">_</span>

<p style="font-size:1.2rem;max-width:30rem">Les bugs trouvés pendant qu'on code, pas sur le téléphone de l'utilisateur.</p>
</div>
<img src="/logo.png" alt="DEV MOBILE" />
</div>

---

<div class="chap">3.2 · Objectifs</div>

# À la fin de ce chapitre, vous saurez...

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="px-card blue"><b>01</b><p><b>Lire et écrire</b> des types, des fonctions typées et des interfaces.</p></div>
<div class="px-card"><b>02</b><p><b>Gérer</b> null et undefined sans planter.</p></div>
<div class="px-card yellow"><b>03</b><p><b>Typer</b> les données de l'app : Supabase, stores, pages.</p></div>
</div>

---

<div class="chap">3.2.1 · Qu'est-ce que TypeScript ?</div>

# Du JavaScript avec des types

```ts
let message: string = "Bonjour"
message = 67   // ❌ Type 'number' is not assignable to type 'string'.
```

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue" v-click><b>Compilé en JavaScript</b><p>Les types disparaissent : ils servent pendant qu'on code.</p></div>
<div class="px-card" v-click><b>TypeScript 7 (2026)</b><p>Compilateur réécrit en Go, 10 fois plus rapide. Le langage ne change pas.</p></div>
</div>

---

<div class="chap">3.2.2 · Pourquoi Ionic l'utilise ?</div>

# L'IDE connaît les bonnes valeurs

```ts
import { Camera, CameraResultType } from '@capacitor/camera'

Camera.getPhoto({
  quality: 70,                       // "high" : refusé
  resultType: CameraResultType.Uri,  // l'IDE propose les valeurs
})
```

<div class="px-card yellow mt-4" v-click>Autocomplétion, documentation au survol, erreurs <b>avant</b> de lancer l'app.</div>

---

<div class="chap">3.2.3 · La différence en une minute</div>

# Un contrat

```ts
function addition(a: number, b: number): number {
  return a + b
}

addition(2, "3")   // ❌ en JavaScript : "23", sans erreur
```

---

<div class="chap">3.2.4 · Les types de base</div>

# Les types de base

```ts
let title: string = "Note"
let count = 3                          // inféré : number
let tags: string[] = ["cours", "mobile"]
let photo: string | null = null        // union : un texte, ou rien
let statut: 'todo' | 'done' = 'todo'   // 'fini' : refusé
```

<div class="px-card yellow mt-4" v-click><b>any</b> désactive tout : à éviter. On type surtout les paramètres, les objets et les données qui viennent de l'extérieur.</div>

---

<div class="chap">3.2.5 · Fonctions</div>

# Paramètres et retour

```ts
function greet(name: string, title?: string): string { ... }   // optionnel
function greet(name: string, title = "M./Mme"): string { ... } // par défaut

async function loadData(): Promise<{ success: boolean }> {
  return { success: true }
}
```

---

<div class="chap">3.2.6 · Interfaces</div>

# La forme d'un objet

```ts
interface Task {
  id: number
  title: string
  completed: boolean
  dueDate?: string      // optionnelle
}

const task: Task = { id: 1, title: "Acheter du lait", completed: false }
```

<div class="px-card blue mt-4" v-click>Rien d'oublié, pas de faute de frappe, et l'IDE propose les propriétés.</div>

---

<div class="chap">3.2.7 · null et undefined</div>

# La donnée peut manquer

```ts
const note: Task | null = await chargerNote(42)

note.title             // ❌ 'note' is possibly 'null'.
note?.title            // ✅ chaînage optionnel
if (note) { ... }      // ✅ on vérifie avant
```

<div class="px-card yellow mt-4" v-click><b>note!.title</b> fait taire l'erreur... qui revient sur le téléphone de l'utilisateur.</div>

---

<div class="chap">3.2.8 · Dans un composant Vue</div>

# lang="ts"

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Task } from '@/types/Task'

const tasks = ref<Task[]>([])
const remaining = computed(() => tasks.value.filter(t => !t.completed).length)
const props = defineProps<{ title: string; max?: number }>()
</script>
```

---

<div class="chap">3.2.9 · Les données de l'app</div>

# src/types/ : là où TypeScript rapporte le plus

```ts
export interface Card {
  id: string
  user_id: string
  title: string
  favorite: boolean
  created_at: string
}
```

<div class="px-card blue mt-4" v-click>Une colonne renommée dans Supabase ? On corrige l'interface, TypeScript souligne tout le code à adapter.</div>

---

<div class="chap">3.2.10 · Activité · 1/6</div>

# Le compilateur a raison ?

```ts
let age: number = "17"
```

<div class="px-card yellow mt-6" v-click><b>Refusé</b> : un texte dans un number. Correction : let age = 17</div>

---

<div class="chap">3.2.10 · Activité · 2/6</div>

# Le compilateur a raison ?

```ts
function double(n: number) {
  return n * 2
}
const resultat = double(4)
```

<div class="px-card blue mt-6" v-click><b>Accepté</b> : le type de retour (number) est deviné. Pas besoin de tout écrire.</div>

---

<div class="chap">3.2.10 · Activité · 3/6</div>

# Le compilateur a raison ?

```ts
let statut: 'todo' | 'done' = 'fini'
```

<div class="px-card yellow mt-6" v-click><b>Refusé</b> : 'fini' n'est pas une des valeurs prévues. C'est exactement le but.</div>

---

<div class="chap">3.2.10 · Activité · 4/6</div>

# Le compilateur a raison ?

```ts
const tasks = ref([])
tasks.value.push({ id: 1, title: 'Lait', completed: false })
```

<div class="px-card yellow mt-6" v-click><b>Refusé</b> : un tableau vide sans type ne peut rien contenir (never[]). Correction : ref&lt;Task[]&gt;([])</div>

---

<div class="chap">3.2.10 · Activité · 5/6</div>

# Le compilateur a raison ?

```ts
const { data } = await supabase.auth.getUser()
console.log(data.user.email)
```

<div class="px-card yellow mt-6" v-click><b>Refusé</b> : personne n'est peut-être connecté (user peut être null). Correction : data.user?.email, ou un if</div>

---

<div class="chap">3.2.10 · Activité · 6/6</div>

# Le compilateur a raison ?

```ts
interface Card { title: string }

const c: Card = { title: 'Dragon', favori: true }
```

<div class="px-card yellow mt-6" v-click><b>Refusé</b> : favori n'existe pas dans Card. Faute de frappe ou interface à compléter ?</div>

---

<div class="chap">3.2 · Synthèse</div>

# À retenir

<div class="grid grid-cols-2 gap-5 mt-4">
<div class="px-card blue"><b>Des types</b><p>string, number, boolean, tableaux, unions, interfaces.</p></div>
<div class="px-card"><b>null</b><p>?. ou un if. Jamais any, jamais !</p></div>
<div class="px-card yellow"><b>Vue</b><p>lang="ts", ref&lt;Card[]&gt;([]), defineProps&lt;...&gt;()</p></div>
<div class="px-card"><b>src/types/</b><p>Typer ce qui circule : Supabase, stores, pages.</p></div>
</div>
