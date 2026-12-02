---
description: "Prévisualisez pages et composants dans l'éditeur : modes Builder et Preview, cadre de navigateur, tailles d'appareils, breakpoints, cadre et fond des composants, versions de composant, plein écran, captures d'écran et fenêtre d'aperçu détachée."
---

<script setup lang="ts">
import ResizeVideo from '/assets/images/layout/preview/resize.webm';
import DeviceSwitchVideo from '/assets/images/layout/preview/device-switch.webm';
import Frame from '/assets/images/layout/preview/frame.png';
import DeviceMenu from '/assets/images/layout/preview/device-menu.png';
import {faArrowPointer, faArrowUpRightFromSquare, faCode, faEye, faGrid2, faLock, faPlusCircle, faText, faWrench, faBolt} from "@fortawesome/pro-solid-svg-icons";
</script>

# Aperçu

La vue principale affiche en direct la page ou le composant en cours d'édition. La barre d'outils en bas à gauche choisit comment :

| Mode | Usage |
|---|---|
| <LIcon :icon="faWrench" /> **Builder** (`Alt + 1`) | Sélectionner, déplacer et modifier les éléments. Voir [Builder](./builder). |
| <LIcon :icon="faEye" /> **Preview** (`Alt + 2`) | Utiliser la page comme un visiteur : les événements s'exécutent, les conditions et boucles utilisent les vraies valeurs, les champs mettent à jour leurs variables. |
| <LIcon :icon="faBolt" /> **Logic** (`Alt + 3`) | Modifier le graphe du fichier. Voir [Le Graphe](../visual-scripting/graph). |

## Mode Builder

En mode Builder, le canevas est fait pour l'édition :

- survoler un élément le souligne, avec sa marge (vert) et son padding (bleu) ;
- l'élément sélectionné a un badge avec son nom et sa taille, et trois boutons : la poignée pour le déplacer, le **×** pour le supprimer et, sur une instance de composant, le crayon pour modifier son contenu sur place ;
- double-cliquez sur une instance de composant pour ouvrir son fichier ;
- maintenez `Ctrl` pour faire glisser n'importe quel élément directement ;
- maintenez `Ctrl + Alt` pour souligner tous les éléments sous le curseur, pas seulement le plus profond ;
- les boucles affichent leur premier élément et les conditions sont affichées, selon leur réglage **Simulation** (voir [Conditions et boucles](./templates)).

La barre d'outils a des boutons en plus en mode Builder :

| Bouton | Effet |
|---|---|
| <LIcon :icon="faPlusCircle" /> **Insert mode** | Affiche les points d'insertion sur le canevas. Voir [Builder](./builder#avec-le-mode-insertion). |
| <LIcon :icon="faArrowPointer" /> **Interact with the preview** | Désactivé par défaut : les clics sélectionnent les éléments, les événements ne s'exécutent pas, les liens ne naviguent pas et les champs ne modifient pas les variables. Activez-le pour essayer la page sans quitter le mode Builder. Les clics sélectionnent toujours les éléments. |
| <LIcon :icon="faText" /> **Preview text** | Affiche les éléments **Text** avec leur contenu et leurs valeurs finales, au lieu du texte modifiable et des noms de variables. |

## Boutons communs

| Bouton | Effet |
|---|---|
| <LIcon :icon="faLock" /> **Lock mode across pages** | Garde le mode actuel quand vous ouvrez une autre page, depuis l'Explorer ou en suivant un lien. Sans lui, chaque page s'ouvre dans son dernier mode. |
| <LIcon :icon="faCode" /> **Preview code** | Affiche le code généré pour le fichier à côté de l'aperçu, en lecture seule. Disponible pour les composants, pages, scripts, stores, configurations, routes, crons, bases de données et médias. |
| <LIcon :icon="faArrowUpRightFromSquare" /> **Open preview in new window** | Ouvre la page ou le composant dans sa propre fenêtre. Voir [Aperçu détaché](#apercu-detache). |

Les fichiers sans canevas (scripts, stores, configurations, routes, crons, bases de données et médias) n'affichent que **Preview code**.

## Le cadre de navigateur

Les pages s'affichent dans un cadre de navigateur.

<DImage
  :src="Frame" :width="1280" :height="720"
  alt="Page affichée dans le cadre de navigateur à 768 px, avec la barre d'adresse, la règle des breakpoints et la taille au-dessus du cadre"
/>

### Barre d'adresse

La barre d'adresse affiche le chemin de la page courante. Tapez un chemin et appuyez sur `Entrée` pour naviguer, par exemple `/articles/42` pour essayer une page avec un [segment dynamique](./navigation#segments-dynamiques). Quand vous ouvrez une page au chemin dynamique, ses paramètres contiennent les noms des segments (`:id`) jusqu'à ce que vous tapiez un vrai chemin.

Les liens dans le cadre font naviguer l'aperçu. Les liens vers d'autres sites s'ouvrent dans un nouvel onglet. En modes Preview et Logic, naviguer vers une autre page ouvre son fichier. En mode Builder, le fichier ouvert ne change pas, seule la route change.

### Appareil et taille

Le bouton d'appareil en haut du cadre (**Preview device**) choisit la taille du cadre :

| Appareil | Taille |
|---|---|
| **Fit** | La taille de la vue principale. |
| **Phone** | 390×844, dans un cadre d'appareil. |
| **Tablet** | 768×1024, dans un cadre d'appareil. |
| **Laptop** | 1280 px de large. |
| **Desktop** | 1920 px de large. |
| `xs` à `xxl` | La largeur d'un [breakpoint](../styling/tokens#strategie-responsive) : 480, 640, 768, 1024, 1280 ou 1440 px. |

<DImage
  :src="DeviceMenu" :width="1280" :height="720"
  alt="Menu Preview device avec Fit, Phone, Tablet, Laptop, Desktop et les breakpoints xs à xxl"
/>

<DImage
  :src="DeviceSwitchVideo" :width="1280" :height="720"
  alt="Passage de l'aperçu de Fit à Phone et retour avec le menu des appareils"
/>

<DImage
  :src="ResizeVideo" :width="1280" :height="720"
  alt="Glisser la poignée du cadre pour le redimensionner, avec l'indication de largeur et de breakpoint"
/>

- **Rotate** passe un téléphone ou une tablette en paysage.
- Faites glisser les poignées sur les côtés du cadre pour choisir n'importe quelle largeur (de 240 à 3840 px). La largeur s'aimante aux breakpoints, et une indication affiche la largeur et le breakpoint.
- La règle sous la barre d'adresse marque les breakpoints. Cliquez sur l'un d'eux pour donner sa largeur au cadre. Le breakpoint qui s'applique à la largeur actuelle est mis en évidence.

La taille, l'appareil et le zoom s'affichent au-dessus du cadre (`Phone - 390×844 - 62%`). Quand le cadre est plus grand que la vue principale, il est dézoomé : **Show at 100%** l'affiche à sa taille réelle (faites défiler pour voir le reste), **Fit to panel** le dézoome à nouveau.

L'appareil s'applique à toutes les pages, jusqu'à la réouverture du projet. Un projet avec une stratégie responsive mobile-first s'ouvre sur **Phone**, les autres sur **Fit**.

### Plein écran

**Expand to full screen** affiche l'aperçu sur tout l'éditeur. Appuyez sur `Échap` pour quitter.

### Capture d'écran

**Take a screenshot**, au-dessus du cadre, enregistre une image du cadre sous le nom `screenshot.png`. Le navigateur demande d'abord de partager l'onglet : acceptez pour prendre la capture. Le lien n'apparaît que dans les navigateurs qui prennent en charge le partage d'écran.

## Aperçu des composants

Les composants (pas les pages) s'affichent sur un canevas, sans cadre de navigateur. En modes Builder et Preview, la barre d'outils a des boutons en plus :

| Bouton | Effet |
|---|---|
| **Frame** | La disposition du composant : **Compact** (sa taille naturelle, centré), **Stretch** (aussi large que le canevas) ou **Full** (tout le canevas). En dessous, la largeur du conteneur autour du composant, pour le voir à une taille d'écran donnée : **Auto**, **Phone**, un breakpoint, **Desktop** ou une largeur personnalisée (**Custom width**) en pixels. Les styles responsive y réagissent. Le bouton affiche la largeur actuelle. |
| **Background** | La couleur derrière le composant : **App background** ou l'un de vos [tokens](../styling/tokens) de couleur. **Checkerboard** dessine un damier derrière lui en mode Builder. |
| <LIcon :icon="faGrid2" /> **Show versions** | Affiche plusieurs versions du composant côte à côte. Voir [Versions de composant](#versions-de-composant). |

Le cadre et le fond sont enregistrés avec le composant.

### Versions de composant

Un composant change souvent d'apparence selon ses [propriétés](./components#model) : un bouton principal et un bouton secondaire, une carte avec ou sans image. **Show versions** affiche le composant une fois par version sur un canevas, pour les voir toutes pendant que vous modifiez.

- La première carte, **Default**, utilise les valeurs par défaut des propriétés.
- **Add version** ajoute une carte. Sélectionnez une carte pour régler son nom (**Name**) et ses propriétés (**Properties**) dans l'inspector.
- Chaque carte a des boutons pour la dupliquer (**Duplicate version**) et la supprimer (**Delete version**).
- Déplacez et zoomez le canevas comme le canevas de logique.

Les versions sont enregistrées avec le composant. Elles n'existent que dans l'éditeur : le composant lui-même ne change pas.

## Aperçu détaché

**Open preview in new window** ouvre la page ou le composant dans sa propre fenêtre, toujours en mode Preview. Placez-la sur un second écran pour voir le résultat pendant que vous modifiez : elle se met à jour en direct à chaque changement, sans enregistrer.

Dans l'éditeur web, la fenêtre est une popup du navigateur : si rien ne s'ouvre, autorisez les popups pour Luna Park, puis réessayez. Dans l'application de bureau, c'est une fenêtre séparée de l'application. La fenêtre détachée ne se met plus à jour quand l'éditeur est fermé.
