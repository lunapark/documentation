---
description: "Créez et utilisez des variables pour stocker et manipuler des données dans vos scripts visuels."
---

<script setup lang="ts">
import PreviewCounterVideo from '/assets/images/visual-scripting/variables/preview-counter.webm';
import {LogicType} from "@luna-park/logicnodes";

import Screen1 from '/assets/images/visual-scripting/variables/score-variable.png';
import Screen2 from '/assets/images/visual-scripting/variables/score-text.png';
import Screen3 from '/assets/images/visual-scripting/variables/update-graph.png';
import AddButtonVideo from '/assets/images/visual-scripting/variables/add-button.webm';
</script>

# Variables

Les variables sont des conteneurs utilisés pour stocker des informations que vous pouvez utiliser et manipuler dans votre graphe.

Par exemple :

- un nom d'utilisateur (texte)
- un score (un nombre)
- une liste d'éléments (un tableau)

## Types de variables

Voici les types de données que vous pouvez utiliser :

- **Texte** (<DSchemaType :schema="LogicType.string()" />), une chaîne de caractères représentant du texte<br>
  exemple : <DSchemaValue value="Hello World" />
- **Nombre** (<DSchemaType :schema="LogicType.number()" />), un nombre, positif ou négatif, avec ou sans décimale<br>
  exemple : <DSchemaValue :value="42" />
- **Booléen** (<DSchemaType :schema="LogicType.boolean()" />), une valeur qui est soit `Vrai` soit `Faux`<br>
  exemple : <DSchemaValue :value="true" />
- **Tableau** (<DSchemaType :schema="LogicType.array(LogicType.number())" />), une liste ordonnée de valeurs<br>
  exemple : <DSchemaValue :value="[1, 2, 3]" />
- **Objet** (<DSchemaType :schema="LogicType.object({name: LogicType.string(), age: LogicType.number()})" />), un ensemble de propriétés et de valeurs<br>
  exemple : <DSchemaValue :value="{ name: 'John', age: 30 }" />

Ce sont les types les plus courants. Voir [Types de données](./types) pour tous les types (records, unions, types nommés...).

Une variable peut aussi être **calculée** : sa valeur est recalculée automatiquement (voir [plus bas](#variables-calculees)).

## Définir, afficher et mettre à jour une variable

### 1. Définir une Variable

1. Sélectionnez un composant dans l'éditeur en cliquant dessus dans l'explorateur.
2. Dans le panneau d'inspection, ajoutez une variable en cliquant sur le bouton `+` dans la section **Variables**.
3. Donnez-lui un nom et un type (par exemple, `score` de type **Nombre**).
4. Donnez-lui une valeur initiale dans la section **Défaut** (par exemple, `0`).

<DImage
:src="Screen1" :width="1280" :height="720"
alt="Inspecteur avec une variable score de type Number et une valeur par défaut de 0"
/>

### 2. Ajouter un élément d'affichage

1. Insérez un élément **Text** dans l'arborescence de votre composant et tapez-y `{score}`.
2. Dans le panneau **Properties**, liez `score` à la variable.

Pour afficher uniquement la valeur, vous pouvez plutôt lier le [**Content**](../interface/text#afficher-une-seule-valeur) de l'élément.

<DImage
:src="Screen2" :width="1280" :height="720"
alt="Élément Text avec un emplacement score, lié à la variable score dans le panneau Properties"
/>

### 3. Ajouter des boutons pour modifier la variable

1. Ajoutez deux boutons à l'interface, un pour **ajouter** et un pour **soustraire** un point au score.
2. Configurez les boutons pour déclencher un événement **On Click**.

<DImage
:src="AddButtonVideo" :width="1280" :height="720"
alt="Ajout des boutons plus et moins autour du score et configuration de leur événement On Click"
/>

### 4. Créer la logique pour mettre à jour la variable

1. Utilisez le nœud On Click connecté au bouton `+`.
2. Ajoutez les nœuds suivants :
   - `Get score` pour récupérer la valeur actuelle du score.
   - `Add (+)` pour ajouter `1` à cette valeur.
   - `Set score` pour mettre à jour la variable avec le nouveau score.
3. Répétez le processus pour le bouton `-`, mais utilisez le nœud `Subtract (-)` au lieu de `Add (+)`.

<DImage
:src="Screen3" :width="1280" :height="720"
alt="On Click sur le bouton plus définit score à score + 1"
/>

### 5. Tester et vérifier

- Passez en mode **Aperçu** pour tester votre application.
- Cliquez sur les boutons `+` et `-` dans l'interface.
- Vous devriez voir la valeur de la variable se mettre à jour en temps réel.

<DImage
  :src="PreviewCounterVideo" :width="1280" :height="720"
  alt="Mode aperçu : les boutons plus et moins mettent à jour le score"
/>

## Réactivité des variables

### Dans l'interface

Les variables peuvent être utilisées pour afficher des informations dynamiques dans l'interface utilisateur. Si vous modifiez une variable, l'interface se met automatiquement à jour pour refléter ce changement.

### Variables calculées

Les variables **calculées** sont des variables dont la valeur est automatiquement recalculée en fonction d'autres variables ou conditions.

Comment cela fonctionne :

- Une variable **calculée** dépend d'une ou plusieurs autres variables.
- Lorsque ces variables changent, la valeur de la variable **calculée** est automatiquement mise à jour.

Imaginez que vous avez une variable `score` et que vous souhaitez afficher le double de ce score dans l'interface. Vous pouvez créer une variable **calculée** qui double la valeur de `score`.

Si `score` est `10`, la variable **calculée** affichera `20`. Si `score` change à `15`, la variable **calculée** affichera automatiquement `30`.

::: tip Partager des données entre composants
Une variable appartient à son composant. Pour partager des données entre pages et composants, utilisez un [store](./store).
:::
