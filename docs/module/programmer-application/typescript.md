# 🌀 3.2 Introduction à TypeScript

<iframe src="/slides/3-2-typescript/" title="3.2 Introduction à TypeScript" style="width:100%;aspect-ratio:16/9;border:0" allowfullscreen></iframe>

<a href="/slides/3-2-typescript/" target="_blank">Ouvrir les slides en plein écran</a>

Dans le projet de départ et dans les chapitres suivants, le code Ionic Vue est écrit en **TypeScript** (fichiers `.ts`, `<script setup lang="ts">`). L'objectif n'est pas de faire de vous des experts, mais de vous donner **les bases pour lire et écrire du code propre et fiable** dans un projet Ionic.

## 🎯 Objectif d'apprentissage
À la fin de ce chapitre, vous serez capables de :
- expliquer ce qu'est **TypeScript** et ce qu'il apporte par rapport à JavaScript ;
- lire et écrire des **types simples**, des **fonctions typées** et des **interfaces** ;
- gérer les valeurs **`null` et `undefined`** sans planter ;
- utiliser TypeScript dans un **composant Vue** et pour **les données de l'app** (Supabase, stores) ;
- **lire un message d'erreur** TypeScript au lieu de le contourner.

## 🤔 3.2.1 Qu'est-ce que TypeScript ?
**TypeScript** est un langage créé par Microsoft. C'est un **sur-ensemble de JavaScript** : tout code JavaScript valide est aussi du TypeScript valide. TypeScript ajoute une seule chose : des **types**.

::: warning **⚠️ Important**
TypeScript **n'est jamais exécuté** tel quel. Il est **compilé en JavaScript**, le seul langage que comprennent le navigateur et la WebView du téléphone. Les types disparaissent à la compilation : ils servent **pendant que vous codez**.
:::

::: code-group
```js [JavaScript.js]
let message = "Bonjour"
message = 67 // accepté... et peut-être un bug plus tard
```

```ts [TypeScript.ts]
let message: string = "Bonjour"
message = 67 // ❌ Type 'number' is not assignable to type 'string'.
```
:::

> **💬 TypeScript en 2026**
>
> TypeScript 7 (juillet 2026) a un compilateur entièrement réécrit en Go, environ **10 fois plus rapide**. Le langage, lui, ne change pas : ce que vous apprenez ici vaut pour toutes les versions. Le projet de départ utilise TypeScript 5.9.

## ⁉️ 3.2.2 Pourquoi Ionic utilise TypeScript ?
Ionic et Capacitor ont **beaucoup d'options**, d'**API** et de **valeurs précises** à respecter. TypeScript apporte :
- une **autocomplétion** intelligente dans l'IDE ;
- la **documentation** affichée au survol, sans quitter le code ;
- la détection des erreurs courantes (mauvais type, propriété qui n'existe pas, faute de frappe) **avant de lancer l'app**.

::: details **🖼️ Exemple : prendre une photo avec Capacitor** {open}
Selon la [documentation de l'API Camera](https://capacitorjs.com/docs/apis/camera#imageoptions), `quality` attend un nombre de 0 à 100, et `resultType` une valeur précise de `CameraResultType`.
::: code-group
```js [JavaScript.js]
import { Camera } from '@capacitor/camera'

Camera.getPhoto({
  quality: "high",   // pas d'erreur... jusqu'au moment où l'utilisateur prend une photo
  resultType: "uri",
})
```

```ts [TypeScript.ts]
import { Camera, CameraResultType } from '@capacitor/camera'

Camera.getPhoto({
  quality: 70,                       // un nombre, sinon erreur dans l'IDE
  resultType: CameraResultType.Uri,  // l'IDE propose les valeurs possibles
})
```
:::

## 🆚 3.2.3 La différence en une minute
TypeScript **ne change pas la logique** : il ajoute un **contrat**.

::: code-group
```js [JavaScript.js]
function addition(a, b) {
  return a + b
}

addition(2, "3") // "23" : pas d'erreur, mais un résultat faux
```

```ts [TypeScript.ts]
function addition(a: number, b: number): number {
  return a + b
}

addition(2, "3") // ❌ erreur détectée avant l'exécution
```
:::

## 🧩 3.2.4 Les types de base

| Type | Exemple | Description |
| --- | --- | --- |
| `string` | `"Note"` | Texte |
| `number` | `3`, `4.5` | Nombre (entier ou à virgule) |
| `boolean` | `true` | Vrai ou faux |
| `string[]` | `["cours", "mobile"]` | Tableau de textes (aussi `Array<string>`) |
| `string \| null` | `null` | Une **union** : un texte, ou rien |
| `'todo' \| 'done'` | `'done'` | Une union de **valeurs précises** |
| `any` | | Désactive le typage : **à éviter** |
| `unknown` | | Type inconnu, mais qu'il faut vérifier avant d'utiliser : plus sûr que `any` |

```ts
let title: string = "Note"
let count: number = 3
let done: boolean = false
let tags: string[] = ["cours", "mobile"]
let photo: string | null = null                // pas encore de photo
let statut: 'todo' | 'done' = 'todo'           // 'fini' serait refusé
```

::: tip **🧑‍💻 L'inférence**
Souvent, on n'écrit même pas le type : `let count = 3` suffit, TypeScript **devine** que c'est un `number`. On écrit les types surtout pour les **paramètres de fonctions**, les **objets** et les **données qui viennent de l'extérieur** (API, base de données).
:::

## 🧱 3.2.5 Fonctions : paramètres et valeur de retour

::: details **Fonction simple**
::: code-group
```js [JavaScript.js]
function greet(name) {
  return "Bonjour " + name
}
```
```ts [TypeScript.ts]
function greet(name: string): string {
  return "Bonjour " + name
}
```
:::
::: details **Paramètre optionnel**
::: code-group
```js [JavaScript.js]
function greet(name, title) {
  if (title) {
    return "Bonjour " + title + " " + name
  }
  return "Bonjour " + name
}
```
```ts [TypeScript.ts]
function greet(name: string, title?: string): string {
  if (title) {
    return "Bonjour " + title + " " + name
  }
  return "Bonjour " + name
}
```
:::
::: details **Paramètre par défaut**
::: code-group
```js [JavaScript.js]
function greet(name, title = "M./Mme") {
  return "Bonjour " + title + " " + name
}
```
```ts [TypeScript.ts]
function greet(name: string, title = "M./Mme"): string {
  return "Bonjour " + title + " " + name
}
```
:::
::: details **Fonction `async`**
::: code-group
```js [JavaScript.js]
async function loadData() {
  return { success: true }
}
```
```ts [TypeScript.ts]
async function loadData(): Promise<{ success: boolean }> {
  return { success: true }
}
// Une fonction async renvoie toujours une promesse (Promise) du type annoncé.
```
:::

## 📜 3.2.6 Objets et interfaces
Quand les données deviennent plus riches, une **interface** décrit leur forme une fois pour toutes :

::: code-group
```js [JavaScript.js]
const task = {
  id: 1,
  title: "Acheter du lait",
  completed: false,
}
```
```ts [TypeScript.ts]
interface Task { // [!code ++]
  id: number // [!code ++]
  title: string // [!code ++]
  completed: boolean // [!code ++]
  dueDate?: string // propriété optionnelle // [!code ++]
} // [!code ++]

const task: Task = {
  id: 1,
  title: "Acheter du lait",
  completed: false,
}
```
:::
> L'avantage : on **n'oublie aucune propriété**, on **évite les fautes de frappe** (`complted` est refusé), et l'IDE **propose** les propriétés en écrivant `task.`.

## ⚠️ 3.2.7 `null`, `undefined` et erreurs fréquentes
Une donnée peut **manquer** : pas encore chargée, pas de réseau, utilisateur pas connecté. JavaScript ne prévient pas et l'app plante à l'exécution. TypeScript, lui, **refuse** d'utiliser une valeur qui peut être vide :

```ts
const note: Task | null = await chargerNote(42)

note.title.toUpperCase()          // ❌ 'note' is possibly 'null'.

note?.title.toUpperCase()         // ✅ chaînage optionnel : undefined si note est null

if (note) {                       // ✅ ou on vérifie avant
  console.log(note.title.toUpperCase())
}
```

::: warning **⚠️ Le point d'exclamation n'est pas une solution**
`note!.title` dit à TypeScript « fais-moi confiance, ce n'est jamais null ». L'erreur disparaît de l'IDE... et revient sur le téléphone de l'utilisateur. On l'évite, comme `any`.
:::

## 🧪 3.2.8 TypeScript dans un composant Vue
Dans un composant Ionic Vue, il suffit d'ajouter `lang="ts"` :

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Task } from '@/types/Task'

const count = ref(0)                           // inféré : Ref<number>
const tasks = ref<Task[]>([])                  // un tableau vide : on précise le type
const remaining = computed(() => tasks.value.filter(t => !t.completed).length)

const props = defineProps<{ title: string; max?: number }>()   // props typées
const emit = defineEmits<{ done: [id: number] }>()             // événements typés
</script>
```

::: details **`reactive` typé**
```ts
import { reactive } from 'vue'

interface User {
  id: number
  name: string
  aura: number
}

const user = reactive<User>({
  id: 1,
  name: "Thomas",
  aura: 1000000,
})
```
:::

## 🗃️ 3.2.9 Typer les données de l'app
C'est là que TypeScript rapporte le plus : les données qui **circulent** entre Supabase, les stores et les pages. Dans le projet de départ, les types vont dans `src/types/` (2.3) :

```ts
// src/types/Card.ts : la forme d'une ligne de la table cards
export interface Card {
  id: string
  user_id: string
  title: string
  favorite: boolean
  created_at: string
}
```

```ts
// src/stores/cardsStore.ts
import { defineStore } from 'pinia'
import type { Card } from '@/types/Card'

export const useCardsStore = defineStore('cards', {
  state: () => ({
    cards: [] as Card[],
    loading: false,
  }),
  getters: {
    favorites: (state): Card[] => state.cards.filter(c => c.favorite),
  },
})
```

Si quelqu'un renomme une colonne dans Supabase (`favorite` devient `is_favorite`), il suffit de corriger l'interface : TypeScript **souligne tous les endroits** du code à adapter.

> **💬 Pour aller plus loin**
>
> Supabase peut générer les types de toutes vos tables automatiquement (`npx supabase gen types typescript`). Pratique pour l'atelier, mais commencez par écrire vos interfaces à la main : c'est là qu'on comprend.

## 🧩 3.2.10 Activité : le compilateur a raison
Six petits bouts de code s'affichent dans les slides. Pour chacun, à main levée : **est-ce que TypeScript accepte ?** Si non, quel est le message, et comment corriger **sans** `any` ni `!` ?

## 🏆 3.2.11 Bonnes pratiques pour ce module
- Typez **ce qui circule** : paramètres de fonctions, props, stores, données de Supabase.
- Laissez TypeScript **deviner** le reste (inférence).
- Préférez les types précis (`'todo' | 'done'`) aux types vagues (`string`), et jamais `any`.
- Gérez `null` avec `?.` ou un `if`, pas avec `!`.
- **Lisez** les messages d'erreur : ils disent presque toujours exactement ce qui ne va pas.

::: tip
TypeScript est un **filet de sécurité**, pas une contrainte : chaque erreur rouge dans l'IDE est un bug qui n'arrivera pas sur le téléphone de l'utilisateur.
:::

## 🔗 3.2.12 Références
- [TypeScript – Documentation](https://www.typescriptlang.org/docs/)
- [Vue – TypeScript avec la Composition API](https://vuejs.org/guide/typescript/composition-api.html)
- [Pinia – TypeScript](https://pinia.vuejs.org/core-concepts/state.html#TypeScript)
- [Supabase – Générer les types](https://supabase.com/docs/guides/api/rest/generating-types)
- [Annonce de TypeScript 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)

## 📔 TL;DR
::: details Récapitulatif du chapitre {open}
TypeScript, c'est du JavaScript avec des **types**, compilé en JavaScript : les erreurs sont trouvées **pendant qu'on code**. Les bases : `string`, `number`, `boolean`, tableaux, **unions** (`string | null`, `'todo' | 'done'`), fonctions typées et **interfaces**. On gère `null` avec `?.` ou un `if`, jamais avec `any` ou `!`. Dans Vue : `lang="ts"`, `ref<Card[]>([])`, `defineProps<...>()`. Le plus utile : typer les **données de l'app** dans `src/types/` pour que tout le code (stores, pages) suive.
:::
