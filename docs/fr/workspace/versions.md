---
description: "Gardez des versions d'un projet Luna Park sur l'application de bureau : enregistrez et restaurez des versions, vérifiez les modifications sur le canevas, utilisez des branches, fusionnez, créez des espaces de travail et publiez sur GitHub ou GitLab."
---

<script setup lang="ts">
import Save from "/assets/images/workspace/versions/save.png";
import History from "/assets/images/workspace/versions/history.png";
import HeaderMenu from "/assets/images/workspace/versions/header-menu.png";
import ReviewAfter from "/assets/images/workspace/versions/review-after.png";
import ReviewChanges from "/assets/images/workspace/versions/review-changes.png";
import ReviewToggleVideo from "/assets/images/workspace/versions/review-toggle.webm";
import LayoutSide from "/assets/images/workspace/versions/layout-side.png";
import LayoutSliderVideo from "/assets/images/workspace/versions/layout-slider.webm";
import Branches from "/assets/images/workspace/versions/branches.png";
import Merge from "/assets/images/workspace/versions/merge.png";
import Checkpoints from "/assets/images/workspace/versions/checkpoints.png";
import Workspaces from "/assets/images/workspace/versions/workspaces.png";
import Remote from "/assets/images/workspace/versions/remote.png";
</script>

# Versions

L'historique des versions garde des versions nommées de votre projet : vous voyez ce qui a changé, vous revenez en arrière, et vous essayez des idées à côté. C'est utile quand Sidekick ou un agent de code modifie votre projet : vérifiez ce qu'il a fait sur le canevas, et annulez ce que vous ne voulez pas, sans lire de code.

::: info Application de bureau uniquement
L'historique des versions est disponible dans l'[application de bureau](../getting-started/desktop-app). C'est un vrai dépôt git dans le dossier du projet, géré par Luna Park : vous n'avez pas besoin d'installer git, et rien ne quitte votre ordinateur tant que vous ne connectez pas de [dépôt distant](#depot-distant).
:::

## Le dépôt

Chaque projet desktop a un historique des versions : Luna Park crée le dépôt dans le dossier du projet à sa première ouverture. Ouvrez l'espace **Versions** depuis la barre d'outils du panneau **Workspace**, ou cliquez sur le bouton **Versions** de la barre supérieure.

L'historique commence sur une branche nommée `main`. Les fichiers qui ne concernent que votre ordinateur sont exclus : les secrets du fichier `.env`, le dossier de build, les conversations Sidekick, les cookies définis dans l'éditeur, et l'état de votre éditeur (onglets ouverts, tri de l'explorateur).

Si le dossier du projet se trouve dans un autre dépôt git, Luna Park n'y touche pas et l'historique des versions n'est pas encore disponible pour lui. Si le dépôt n'a pas pu être créé, l'espace **Versions** affiche un bouton **Enable** pour réessayer.

## Enregistrer une version

Une version est un point de restauration nommé de tout le projet. Dans la section **Save a version**, la liste montre les fichiers modifiés depuis la dernière version. Décrivez la modification dans **What changed?**, puis cliquez sur **Save version**. Les modifications non enregistrées de l'éditeur sont enregistrées d'abord.

<DImage
:src="Save" :width="1280" :height="720"
alt="Section Save a version avec la liste des fichiers modifiés et un message saisi dans What changed?"
/>

**Group by folder** regroupe la liste des fichiers modifiés par dossier.

Le bouton **Versions** de la barre supérieure fait la même chose dans un menu : changer de branche ou en créer une, enregistrer une version, vérifier le [dépôt distant](#depot-distant), et **Open versions** pour aller dans l'espace.

<DImage
:src="HeaderMenu" :width="1280" :height="720"
alt="Menu Versions de la barre supérieure avec la branche, les modifications à enregistrer et le bouton Open versions"
/>

## Historique

La section **History** liste les versions de toutes les branches, de la plus récente à la plus ancienne, sous forme de graphe. Chaque ligne a deux boutons :

| Bouton | Action |
|---|---|
| **Compare with the current project** | Ouvre une [vérification](#verifier-les-modifications) de ce qui a changé entre cette version et le projet actuel. |
| **Restore** | Ramène les fichiers du projet à cette version. L'état actuel est gardé comme [point de sauvegarde](#points-de-sauvegarde) : une restauration peut être annulée. |

<DImage
:src="History" :width="1280" :height="720"
alt="Graphe de l'historique avec des versions sur deux branches et une fusion"
/>

## Vérifier les modifications

Une vérification montre les modifications entre une ancienne version et le projet actuel directement dans l'éditeur, sur le canevas, plutôt qu'en texte.

Lancez-en une depuis :

- le bouton de comparaison d'une version de l'[historique](#historique) ;
- **Review graphs** dans le résumé à la fin d'une exécution de [Sidekick](./sidekick#verifier-et-annuler-les-modifications) ;
- **Review changes** dans le bandeau d'un [espace de travail](#espaces-de-travail).

Les fichiers modifiés sont marqués dans l'**Explorer**. Ouvrez-en un pour voir ses modifications.

### Graphes

Dans un graphe logique, les nœuds et fils ajoutés sont surlignés, les nœuds modifiés sont marqués, les nœuds supprimés sont dessinés en transparence, et les nœuds inchangés sont atténués. La barre de vérification en haut du graphe affiche le nombre de nœuds ajoutés, modifiés et supprimés ; les flèches passent d'une modification à la suivante.

<DImage
:src="ReviewAfter" :width="1280" :height="720"
alt="Vérification d'un graphe de route : un nœud log et un nœud template ajoutés, et une sortie modifiée"
/>

**Before** et **After** basculent entre l'ancien graphe et le graphe actuel. L'ancien graphe est dessiné avec de vrais nœuds et de vrais fils : vous voyez les anciennes valeurs à leur place.

<DImage
:src="ReviewToggleVideo" :width="1280" :height="720"
alt="Bascule d'une vérification de graphe entre Before et After"
/>

Le bouton de liste affiche les modifications en langage courant (`Added Log`...), avec les anciennes et les nouvelles valeurs. Cliquez sur une modification pour y aller.

<DImage
:src="ReviewChanges" :width="1280" :height="720"
alt="Liste des modifications d'un graphe, avec les anciennes valeurs barrées et les nouvelles en dessous"
/>

Quand une IA est connectée à Sidekick, **Summarize** lui demande de décrire les modifications en quelques phrases.

### Mises en page

Dans une page ou un composant, le panneau de vérification à côté de l'arbre de mise en page liste les éléments ajoutés, modifiés, déplacés et supprimés, avec les anciennes et les nouvelles valeurs de chaque propriété. La barre au-dessus de l'aperçu choisit comment comparer :

| Mode | Affiche |
|---|---|
| **After** | La version actuelle, modifiable, avec les modifications entourées. |
| **Side by side** | L'ancienne version à gauche, la nouvelle à droite. |
| **Slider** | Les deux versions superposées : faites glisser la poignée pour comparer. |

**Highlights** active ou désactive le contour des éléments modifiés.

<DImage
:src="LayoutSide" :width="1280" :height="720"
alt="Comparaison côte à côte de l'ancienne et de la nouvelle version d'une section, avec les éléments modifiés entourés"
/>

<DImage
:src="LayoutSliderVideo" :width="1280" :height="720"
alt="Glissement de la poignée entre l'ancienne et la nouvelle version d'une section"
/>

### Annuler une partie d'une modification

Depuis une vérification, ramenez seulement ce que vous ne voulez pas, et gardez le reste :

- **Undo graph** restaure l'ancienne version du graphe affiché. Les autres graphes du fichier et les autres fichiers ne changent pas.
- **Undo file** restaure l'ancienne version de tout le fichier (mise en page, valeurs et graphes).

Avant une annulation, l'état actuel est gardé comme point de sauvegarde.

## Branches

Une branche est une suite de versions séparée : essayez une idée sans toucher à la principale. Dans la section **Branches** :

- saisissez un nom et cliquez sur **Create branch** : la nouvelle branche part de l'état actuel ;
- **Switch** remplace les fichiers du projet par la dernière version de cette branche ;
- **Merge** apporte les versions de cette branche dans la branche actuelle ;
- le bouton corbeille supprime la branche.

<DImage
:src="Branches" :width="1280" :height="720"
alt="Section Branches avec la branche main et une branche night-theme"
/>

### Fusionner

Avant toute modification, le panneau de fusion montre ce qui va se passer :

- **Taken from** liste les fichiers modifiés uniquement sur l'autre branche ;
- **Combined automatically** liste les fichiers modifiés sur les deux branches à des endroits différents ;
- **Conflicts** liste les fichiers modifiés au même endroit sur les deux branches : choisissez la version à garder pour chacun.

Cliquez sur **Merge into** pour confirmer. La fusion crée une nouvelle version, et l'état d'avant est gardé comme point de sauvegarde. Enregistrez une version de vos modifications en cours avant de fusionner.

<DImage
:src="Merge" :width="1280" :height="720"
alt="Panneau de fusion listant les fichiers repris de la branche night-theme"
/>

Luna Park fusionne fichier par fichier et vérifie que chaque fichier fusionné reste valide. Il n'écrit jamais de marqueurs de conflit git dans vos fichiers.

## Points de sauvegarde

Les points de sauvegarde (**Checkpoints**) sont des copies automatiques, prises à l'ouverture du projet, et avant une exécution de Sidekick, une suppression en masse, une restauration, un changement de branche, une annulation ou une fusion. Ce ne sont pas des versions : ils n'apparaissent pas dans l'historique, restent sur votre ordinateur, et les plus anciens sont supprimés. Cliquez sur **Restore** pour revenir à l'un d'eux.

<DImage
:src="Checkpoints" :width="1280" :height="720"
alt="Section Checkpoints avec les copies prises avant une fusion et un changement de branche"
/>

## Espaces de travail

Un espace de travail (**Workspace**) est une copie séparée du projet, dans son propre dossier et sur sa propre branche. Confiez-le à Sidekick, à un agent de code ou à une autre personne : ils peuvent tout modifier sans toucher à votre copie.

1. Enregistrez d'abord une version, puis saisissez un nom dans la section **Workspaces** et cliquez sur **Create workspace**.
2. Cliquez sur **Open** pour ouvrir l'espace de travail dans une nouvelle fenêtre. Son bandeau indique à quel projet il appartient.
3. Dans la fenêtre de l'espace de travail, cliquez sur **Review changes** pour [vérifier](#verifier-les-modifications) ce qu'il a changé par rapport au projet, et enregistrez-y une version.
4. De retour dans le projet, cliquez sur **Merge** pour apporter les versions de l'espace de travail, ou sur **Remove** pour le supprimer.

<DImage
:src="Workspaces" :width="1280" :height="720"
alt="Section Workspaces avec un espace pricing-page et ses boutons Open, Merge et Remove"
/>

Les espaces de travail sont créés à côté du dossier du projet, dans `<projet>.workspaces/<nom>`, sur une branche nommée `workspace/<nom>`. Le fichier `.env` et les réglages d'agent du projet y sont copiés.

## Dépôt distant

Connectez un dépôt distant (GitHub, GitLab, ou tout hébergeur git en HTTPS) pour sauvegarder vos versions et travailler à plusieurs sur un projet.

1. Créez un dépôt vide sur votre hébergeur git, et un jeton d'accès personnel avec les droits de lecture et d'écriture sur ce dépôt.
2. Dans la section **Remote**, saisissez l'adresse du dépôt (`github.com/owner/repository`) et le jeton, puis cliquez sur **Connect**.

<DImage
:src="Remote" :width="1280" :height="720"
alt="Section Remote avec les champs d'adresse du dépôt et de jeton d'accès"
/>

Le jeton est gardé dans le gestionnaire d'identifiants de votre ordinateur, jamais dans le projet. Laissez-le vide pour réutiliser le jeton déjà enregistré pour cet hébergeur.

| Bouton | Action |
|---|---|
| **Check** | Cherche de nouvelles versions sur le dépôt distant. |
| **Pull** | Apporte les versions du dépôt distant dans la branche actuelle, avec le même panneau de [fusion](#fusionner). |
| **Push** | Envoie les versions de la branche actuelle au dépôt distant. Si le dépôt distant a aussi de nouvelles versions, faites d'abord un pull. |

## Sans historique des versions

Les projets situés dans un autre dépôt git ont des copies dans un dossier `.history` à la place des [points de sauvegarde](#points-de-sauvegarde), aux mêmes moments. Les projets enregistrés avec une ancienne version de l'application peuvent aussi avoir un dossier `.history`. Restaurez ces copies depuis l'entrée **History** du menu du projet sur l'écran d'accueil.
