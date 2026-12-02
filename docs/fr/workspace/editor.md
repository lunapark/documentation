---
description: "Découvrez les panneaux, la barre supérieure, les modes et les raccourcis clavier de l'éditeur Luna Park."
---

<script setup lang="ts">
import Screen1 from '/assets/images/layout/editor/overview.png';
import Screen2 from '/assets/images/layout/editor/explorer.png';
import Screen3 from '/assets/images/layout/editor/options.png';
import Screen4 from '/assets/images/layout/editor/inspector.png';
import Screen5 from '/assets/images/layout/editor/console.png';
import Screen6 from '/assets/images/layout/editor/main-view.png';
import ImmersiveVideo from '/assets/images/layout/editor/immersive.webm';
import Workspace from '/assets/images/layout/editor/workspace.png';
import {faDiagramProject, faSwatchbook, faShelves, faCog, faTowerCell, faClockRotateLeft} from "@fortawesome/pro-solid-svg-icons";
</script>

# Éditeur

L'éditeur vous permet de construire votre application en utilisant des mises en page et une logique visuelle. Il se compose de plusieurs panneaux qui servent différents objectifs. Chaque panneau est redimensionnable, et sa taille est mémorisée.

<DImage
:src="Screen1" :width="1280" :height="720"
alt="Vue d'ensemble de l'éditeur Luna Park"
/>

## Le Workspace

Les boutons du **Workspace**, en haut à gauche de l'éditeur, ouvrent les vues qui concernent tout le projet. Chaque vue s'ouvre dans un onglet de la vue principale, à côté de vos fichiers.

<DImage
:src="Workspace" :width="1280" :height="720"
alt="Boutons du Workspace au-dessus de l'explorateur, avec le workspace Tokens ouvert dans la vue principale"
/>

| Workspace | Contenu |
|---|---|
| <LIcon :icon="faDiagramProject" /> **App map** | Une carte des fichiers du projet et de leurs liens : quels composants en affichent d'autres, naviguent vers des pages, appellent des routes et des fonctions, ou lisent et écrivent des stores et des tables. |
| <LIcon :icon="faSwatchbook" /> **Tokens** | Les design [tokens](../styling/tokens) (couleurs, polices, longueurs) et la stratégie responsive. |
| <LIcon :icon="faShelves" /> **Libraries** | Les [bibliothèques de nœuds](../visual-scripting/libraries) intégrées, les [plugins](../integrations/plugins) et les [packages npm](../integrations/npm). |
| <LIcon :icon="faCog" /> **Settings** | **General** (nom de l'application, mode d'historique), **SEO** (voir [SEO](../deployment/seo)), **Progressive Web App** (voir [Application web](../deployment/web)), **Backend** (cookie salt), les **Cookies** définis dans l'éditeur et les **Stores** (les réinitialiser, ou effacer leurs [valeurs persistées](../logic/store#reinitialiser-les-stores)). |
| <LIcon :icon="faTowerCell" /> **Injection** | Le code injecté dans l'application : **Head**, **Body**, **Script** et **Style** (voir [Style avancé](../styling/advanced-style)). |
| <LIcon :icon="faClockRotateLeft" /> **Versions** | Application de bureau uniquement : enregistrer et restaurer des versions, branches, espaces de travail et dépôt distant (voir [Versions](./versions)). |

Chaque workspace est divisé en sections : la barre d'outils en haut permet d'aller à une section.

## L'Explorateur

L'explorateur est situé en haut à gauche de l'éditeur, sous le Workspace. Il liste les [fichiers de votre projet](./project-files). Créez un nouveau fichier avec un `clic droit`, ouvrez-le avec un `double-clic`, renommez-le avec `F2` et supprimez-le avec la touche `Suppr`. Vous pouvez créer des dossiers pour mieux organiser votre projet, mais la structure n'affecte pas la logique de votre application.

Le bouton de tri bascule entre un tri par type et un tri par nom.

<DImage
:src="Screen2" :width="1280" :height="720"
alt="Panneau de l'explorateur avec les fichiers du projet"
/>

## Panneau des Options

Le panneau des options est situé en bas à gauche de l'éditeur. Son contenu dépend du fichier ouvert :

- pour une page ou un composant, il affiche l'**arborescence de mise en page** (utilisez **Collapse layout** pour la replier), voir [Builder](../interface/builder#l-arborescence-de-mise-en-page) ;
- pour un script, une route ou un store, il liste ses variables locales (**Local Variables**) et ses fonctions (**Functions**).

<DImage
:src="Screen3" :width="1280" :height="720"
alt="Panneau des options affichant l'arborescence d'un composant"
/>

## Onglets

Chaque fichier ouvert a un onglet au-dessus de la vue principale. Faites un clic droit sur un onglet pour le fermer (**Close**), fermer les autres (**Close other tabs**) ou tous les fermer (**Close all tabs**).

## L'Inspecteur

L'inspecteur est situé sur le côté droit de l'éditeur. Il affiche les informations de l'élément sélectionné (un fichier, un élément de mise en page, un nœud logique, etc.). Utilisez le bouton d'épingle pour le garder sur l'élément courant pendant que vous en sélectionnez d'autres.

<DImage
:src="Screen4" :width="1280" :height="720"
alt="Inspecteur affichant les propriétés d'un élément de mise en page"
/>

## La Console

La console est située en bas de l'éditeur. Elle vous permet d'afficher des valeurs pour déboguer votre application. Pour afficher une valeur, utilisez le nœud `Log` dans l'éditeur de logique. La valeur est aussi envoyée à la console de votre navigateur.

Le panneau du bas a d'autres onglets :

- **Components** liste les composants que vous pouvez ajouter à une page : les vôtres, dans les dossiers de votre projet, et ceux de vos plugins, un dossier par plugin. Chaque carte affiche un aperçu en direct. Glissez une carte sur le canevas ou dans l'arbre de mise en page pour l'insérer. Voir [Builder](../interface/builder).
- **Templates**, quand vos plugins en fournissent, liste des composants prêts à l'emploi. Glissez-en un dans l'**Explorer** pour l'ajouter à votre projet comme nouveau fichier.

Pointez votre curseur sur la bordure du panneau et faites-la glisser pour le redimensionner, ou utilisez le bouton de bascule pour le masquer.

<DImage
:src="Screen5" :width="1280" :height="720"
alt="Panneau de la console avec des valeurs affichées"
/>

## La Vue Principale

La vue principale est la partie centrale de l'éditeur. Elle affiche le fichier de travail. Pour une page ou un composant, trois modes sont disponibles :

| Mode | Description |
|---|---|
| **Builder** | Modifiez la mise en page visuellement. Des panneaux latéraux donnent accès à **Quick style**, **Properties**, **Events**, **Rendering**, **Classes**, **Style**, **Media query** et **Hover**. Voir [Builder](../interface/builder) pour ajouter des éléments et [Événements](../interface/events) pour réagir aux clics. |
| **Preview** | Utilisez le composant comme dans l'application finale. |
| **Logic** | Modifiez le graphe de script visuel du composant. |

La barre d'outils en bas à gauche de la vue principale passe d'un mode à l'autre (`Alt + 1`, `Alt + 2`, `Alt + 3`), et a des boutons pour le [mode insertion](../interface/builder#avec-le-mode-insertion), **Interact with the preview**, **Preview text**, **Lock mode across pages**, **Preview code** et **Open preview in new window**. Pour les composants, elle règle aussi le cadre (**Frame**) et le fond (**Background**) du canevas, et **Show versions** affiche plusieurs versions du composant côte à côte. Voir [Aperçu](../interface/preview).

<DImage
:src="Screen6" :width="1280" :height="720"
alt="Vue principale en mode builder"
/>

## Navigator et Finder

Appuyez deux fois sur `Shift` pour ouvrir le **Navigator** :

- appuyez sur `F` pour le **Finder** : cherchez n'importe quel fichier ou élément du projet, déplacez-vous avec les flèches et ouvrez avec `Entrée`. Raccourci : `Ctrl + Shift + F` ;
- appuyez sur `S` pour [Sidekick](./sidekick), l'assistant IA. Raccourci : `Ctrl + Shift + X`.

`Échap` le ferme.

## La Barre Supérieure

Les vues qui concernent tout le projet (tokens, bibliothèques, réglages, injection) sont dans le [Workspace](#le-workspace).

| Bouton | Contenu |
|---|---|
| Save / Auto-save | Sauvegarder le projet, ou activer la sauvegarde automatique. |
| Undo / Redo | Annuler ou rétablir la dernière modification. |
| **Sidekick AI** | Ouvrir ou fermer [Sidekick](./sidekick), l'assistant IA. |
| **Compile** | Déployer ou exporter l'application (voir [Compilation](../deployment/compilation)). |
| Plugins | Un bouton par plugin installé, avec sa configuration (**Config**) et ses réglages (**Settings**). |
| **History** | Instantanés locaux du fichier courant. Ils ne sont pas sauvegardés. |
| **Debug** | **Import/Export** : copier tout le projet dans le presse-papiers, ou en coller un. |
| **Flags** | Options de l'éditeur (**Autosave**, **Immersive**, **Light Mode**) et de session (animations, affichage de débogage...). |
| **Help** | Liens vers Discord, YouTube et cette documentation. |

L'[application desktop](../getting-started/desktop-app) ajoute les boutons **MCP server** et **Native app**.

## Raccourcis Clavier

| Contexte | Raccourci | Action |
|---|---|---|
| Partout | `Ctrl + S` | Sauvegarder |
| Partout | `Ctrl + Z` / `Ctrl + Y` | Annuler / Rétablir |
| Partout | `Shift` `Shift` | Navigator |
| Partout | `Ctrl + Shift + F` | Finder |
| Partout | `Ctrl + Shift + X` | Sidekick |
| Explorateur, arborescence, variables | `Ctrl + X` / `C` / `V` | Couper / Copier / Coller |
| Explorateur, arborescence, variables | `F2` | Renommer |
| Explorateur, arborescence, variables | `Suppr` | Supprimer |
| Builder | Maintenir `Ctrl` | Déplacer rapidement les éléments |
| Graphe de logique | Voir [Le Graphe](../visual-scripting/graph) | |

Faites un clic droit sur un élément de mise en page pour plus d'actions : **Create before**, **Create after**, **Create inside**, **Wrap in component**, **Unwrap and delete**, **Copy Style** et **Paste Style**.

## Mode Immersif

Le **mode immersif** masque les panneaux latéraux (explorateur, inspecteur, console) pour maximiser l'espace disponible sur le canevas. Les panneaux réapparaissent lorsque vous en avez besoin.

Activez-le en cochant **Immersive** dans le menu **Flags** de la barre supérieure.

Une fois fermés, les panneaux apparaissent comme une fine barre avec leur nom sur les bords de l'écran. Survolez la barre d'un panneau pour le rouvrir.

Le mode immersif est idéal lorsque vous travaillez sur des mises en page complexes ou que vous souhaitez une vue dégagée du canevas.

<DImage :src="ImmersiveVideo" :width="1280" :height="720" alt="Éditeur en mode immersif avec panneaux cachés" />
