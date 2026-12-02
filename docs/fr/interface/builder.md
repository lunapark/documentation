---
description: "Ajoutez, imbriquez et réorganisez les éléments de mise en page en mode Builder : l'arborescence, le mode insertion, la liste des éléments, les composants de plugins et les templates."
---

<script setup lang="ts">
import LayoutTree from '/assets/images/layout/builder/layout-tree.png';
import ContextMenu from '/assets/images/layout/builder/context-menu.png';
import AddNuxtButton from '/assets/images/layout/builder/add-nuxt-button.png';
import InsertVideo from '/assets/images/layout/builder/insert.webm';
</script>

# Builder

Le mode **Builder** permet de construire l'interface d'une page ou d'un composant. Ouvrez un fichier page ou composant, et choisissez **Builder** dans le sélecteur de mode sous la vue principale. Voir [Aperçu](./preview) pour le canevas lui-même : tailles d'appareils, breakpoints et autres modes.

En mode Builder :

- la **vue principale** affiche le canevas, un rendu en direct de la mise en page ;
- le **panneau des options** (en bas à gauche) affiche l'**arborescence de mise en page**, la liste des éléments ;
- l'**inspecteur** (à droite) affiche les panneaux de l'élément sélectionné : **Element**, **Properties**, **Rendering**, **Events** et **Style**.

<DImage
:src="LayoutTree" :width="1280" :height="720"
alt="Mode Builder : l'arborescence à gauche, le canevas au milieu et l'inspecteur de l'élément sélectionné à droite"
/>

## L'arborescence de mise en page

L'arborescence reflète le canevas : chaque ligne est un élément, et les lignes indentées sont ses enfants. L'élément racine, en haut, est le composant lui-même.

- `Cliquez` sur une ligne (ou sur l'élément dans le canevas) pour le sélectionner et afficher ses panneaux dans l'inspecteur.
- `Double-cliquez` sur une ligne pour replier ou déplier ses enfants.
- Faites glisser une ligne par sa poignée pour la déplacer avant, après ou dans un autre élément. Dans le canevas, maintenez `Ctrl` pour déplacer rapidement les éléments.
- `Ctrl + X` / `Ctrl + C` / `Ctrl + V` coupent, copient et collent les éléments, `Suppr` les supprime.

Un **Block** est affiché avec sa balise HTML : **Div**, **Section**, **Table**... Si vous lui donnez un nom, la balise est entre parenthèses : **Leads (Table)**.

L'icône au début de chaque ligne indique le type de l'élément ou sa balise. Cliquez dessus pour changer le type d'un élément existant. Ouvrez **Block** dans ce menu pour choisir directement une balise, par exemple **Block** > **List** > **ul**.

## Insérer des éléments

Il y a quatre façons d'ajouter un élément.

### Depuis l'arborescence

Sous les enfants de chaque élément, l'arborescence affiche deux boutons :

- **+** ajoute un **Block** vide à la fin ;
- le bouton **liste** ouvre la liste des éléments : choisissez un type pour l'ajouter à la fin.

### Avec le menu contextuel

Faites un clic droit sur un élément de l'arborescence pour créer un élément avant (**Create before**), après (**Create after**) ou dedans (**Create inside**). Le nouvel élément est un **Block** : changez son type depuis le panneau **Element** de l'inspecteur.

Le même menu permet d'envelopper la sélection dans un nouveau **Block** (**Wrap in component**), de supprimer un élément en gardant ses enfants (**Unwrap and delete**), et de copier ou coller un style.

<DImage
:src="ContextMenu" :width="1280" :height="720"
alt="Menu contextuel d'un élément avec Create before, Create after, Create inside, Wrap in component et Copy Style"
/>

### Depuis le canevas

Sélectionnez un élément et cliquez sur **+** dans son étiquette sur le canevas pour ouvrir la liste des éléments. Le nouvel élément est ajouté après l'élément sélectionné, ou à l'intérieur s'il s'agit de l'élément racine ou d'un conteneur vide.

<DImage
:src="InsertVideo" :width="1280" :height="720"
alt="Clic sur + dans l'étiquette d'un bouton du canevas, puis choix d'un bouton Nuxt UI pour l'ajouter après le premier"
/>

### Avec le mode insertion

Activez **Insert mode** dans la barre d'outils en bas à gauche de la vue principale. Des points d'insertion apparaissent autour et à l'intérieur des éléments du canevas. Cliquez sur l'un d'eux pour ouvrir la liste des éléments et insérer l'élément à cet endroit.

## La liste des éléments

| Élément | Description |
|---|---|
| **Block** | Un conteneur qui peut avoir des enfants. Choisissez sa balise HTML (**Tag**) dans le panneau Element : `div`, `section`, `header`, `nav`, `form`, `ul`, `table`, `button`, `hr`... Les balises proches sont regroupées : **Section**, **Form**, **List**, **Table**... |
| **Table** | Un tableau prêt à l'emploi, composé d'éléments Block et Text. Voir [Tableaux](#tableaux). |
| **Package** | Un composant fourni par un [package npm](../integrations/npm) installé. |
| **Slot** | L'endroit où s'affichent les enfants donnés à ce composant. Voir [Composants](./components). |
| **Template** | Afficher un contenu sous condition, ou le répéter pour chaque élément d'une liste. Voir [Conditions et boucles](./templates). |
| **Text** | Du texte écrit directement dans le canevas, avec mise en forme et variables, ou la valeur d'une variable. Choisissez sa balise : `span`, `p`, `h1`, `h2`, `h3`, `th`, `td`... Voir [Texte](./text). |
| **HTML** | Du code HTML brut. Voir [Texte](./text#html). |
| **Link** | Un lien vers une page de votre application ou vers une URL. |
| **Input** | Un champ de texte (`input` ou `textarea`), avec un type, un placeholder et une valeur. |
| **Media** | Une image, une vidéo ou un fichier audio. |
| **Component** | L'un des composants de votre projet. Affiché dès que le projet a au moins un composant. |

::: tip Boutons
Pour un bouton stylisé, utilisez un composant de plugin comme **Nuxt UI** > **Element** > **Button**, et réglez son **label** dans le panneau **Properties**. Pour un bouton natif, utilisez un **Block** avec la balise `button`, et un élément **Text** à l'intérieur pour son libellé.
:::

## Tableaux

Choisissez **Table** dans la liste des éléments pour ajouter un tableau avec une ligne d'en-tête et deux lignes de contenu de trois cellules. Il est composé d'éléments classiques : des éléments **Block** pour `table`, `thead`, `tbody` et `tr`, et des éléments **Text** pour les cellules `th` et `td`. Modifiez le texte des cellules dans le canevas, et ajoutez, déplacez ou supprimez des lignes et des cellules comme n'importe quel élément.

Un nouvel élément prend la balise attendue par son parent :

| Parent | Nouvel élément |
|---|---|
| `table` | `tbody` |
| `thead`, `tbody`, `tfoot` | `tr` |
| `tr` dans un `thead` | `th` |
| Autre `tr` | `td` |
| `colgroup` | `col` |
| `ul`, `ol` | `li` |

Une cellule peut être un **Text**, ou un **Block** si elle contient d'autres éléments, comme un bouton. Déplacer un élément existant ne change pas sa balise.

- **Fusionner des cellules** : sélectionnez une cellule et ajoutez **Colspan** ou **Rowspan** dans le panneau **Properties**. Une cellule `th` a aussi **Scope**, qui indique aux lecteurs d'écran à quelles cellules l'en-tête s'applique.
- **Afficher une liste** : sélectionnez un `tr` du `tbody` et ajoutez une **Loop** dans le panneau **Rendering**, pour répéter la ligne pour chaque élément de la liste. Puis [liez](./bindings) le texte de ses cellules à l'élément courant.
- **Styliser le tableau** : sélectionnez le `table` et ajoutez la catégorie **Table** dans le panneau **Style**. Voir [Style](../styling/overview#stylisation-des-elements).

## Composants de plugins

Chaque [plugin](../integrations/plugins) installé qui fournit des composants ajoute une entrée à son nom (par exemple **Nuxt UI**) dans la liste des éléments, à côté de **Package**. Ouvrez-la pour choisir l'un de ses composants. Ses options apparaissent dans le panneau **Properties** de l'inspecteur, et ses propres événements dans le panneau **Events**. Si le composant a des slots (comme `leading` et `trailing` pour un bouton Nuxt UI), ils sont listés sous lui dans l'arborescence : ajoutez des éléments dans un slot pour le remplir.

<DImage
:src="AddNuxtButton" :width="1280" :height="720"
alt="Liste des éléments de l'arborescence ouverte sur Nuxt UI, Element, Button"
/>

Préférez un composant de plugin pour un widget stylisé et accessible (boutons, modales, listes déroulantes, tableaux...). Préférez les éléments natifs pour garder le contrôle total du balisage et du style.

Les plugins peuvent aussi fournir des **templates** : des composants prêts à l'emploi listés dans l'onglet **Templates** du panneau du bas. Glissez-en un dans l'**Explorer** pour l'ajouter à votre projet comme nouveau fichier.

## Sélectionner un élément

Les panneaux de l'inspecteur pour l'élément sélectionné :

| Panneau | Contenu |
|---|---|
| **Element** | Nom, type, balise HTML, [classes](../styling/classes) et [model](./components#model). |
| **Properties** | Les attributs de l'élément (ou du composant de plugin), fixes ou [liés à une variable](./bindings). |
| **Rendering** | Afficher l'élément sous une condition (**Condition**), ou le répéter avec une boucle (**Loop**) sur une liste. **Simulation** choisit son affichage dans l'éditeur. |
| **Events** | Ce qui se passe quand l'utilisateur interagit avec l'élément. Voir [Événements](./events). |
| **Style** | Quick style, media queries, survol et toutes les propriétés CSS. Voir [Style](../styling/overview). |

Donnez un nom (**Name**) aux éléments importants : il est affiché dans l'arborescence et dans le nom de leurs nœuds d'événement (`On Click (Hello button)`).

## Où est passé mon élément ?

Si un élément est dans l'arborescence mais pas dans le canevas :

- lui ou l'un de ses parents a peut-être une **Condition** fausse ou une **Loop** sur une liste vide (dans le panneau **Rendering**, ou sur un **Template**). Réglez **Simulation** sur `display` pour le voir pendant l'édition ;
- son parent n'a peut-être pas de taille (un Block vide sans marge intérieure) ;
- un style le masque peut-être (`display: none`, `opacity: 0`, en dehors d'un parent en `overflow: hidden`) ;
- une [media query](../styling/overview) change peut-être son style à la taille d'aperçu actuelle.
