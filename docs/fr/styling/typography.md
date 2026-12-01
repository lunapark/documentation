---
description: "Configurez les balises, polices, tailles, graisses, espacements et alignements du texte dans Luna Park."
---

<script setup lang="ts">
import {faLink} from "@fortawesome/pro-solid-svg-icons";
import Screen1 from "/assets/images/fundamentals/styling/semantic-tags.png";
</script>

# Typographie

La typographie dans Luna Park contrôle la manière dont le texte est affiché dans votre application : taille, graisse, police, espacement, alignement...

## Balises HTML

Chaque élément de texte peut être rendu avec une balise HTML différente selon son rôle dans la page :

- `span` : texte en ligne (par défaut).
- `p` : paragraphe standard.
- `div` : bloc générique.
- `h1`, `h2`, `h3` : titres.
- `caption`, `th`, `td` : légende, cellule d'en-tête et cellule d'un [tableau](../interface/builder#tableaux).

<DImage
:src="Screen1" :width="1280" :height="720"
alt="Exemple d'utilisation de sémantique"
/>


_Note: Choisissez la balise selon la sémantique du contenu, pas selon son apparence._

## Propriétés typographiques

Les propriétés de texte se trouvent dans l'onglet **Style**. Elles sont divisées en deux catégories : **Font** et **Text**.

### Font

Ces propriétés contrôlent la base typographique de vos éléments.


| Propriété | Description |
|------------|--------------|
| **Color** | Définit la couleur du texte. |
| **Family** | Choisit la police utilisée (globale ou personnalisée). |
| **Letter Spacing** | Ajuste l'espacement entre les lettres. |
| **Line Height** | Définit la hauteur de ligne. |
| **Size** | Détermine la taille du texte. |
| **Style** | Définit le style de la police (normal, italique, etc.). |
| **Weight** | Contrôle l'épaisseur du texte (light, regular, bold, etc.). |

### Text

Ces propriétés contrôlent la disposition et les effets appliqués au texte.

| Propriété | Description |
|------------|--------------|
| **Align** | Aligne le texte (gauche, centre, droite, justifié). |
| **Decoration** | Applique une décoration (underline, line-through, etc.). |
| **Overflow** | Gère le débordement du texte (clip, ellipsis, etc.). |
| **Shadow** | Ajoute une ombre portée au texte. |
| **Transform** | Transforme le texte (uppercase, capitalize, lowercase). |
| **Vertical Align** | Aligne verticalement le contenu d'une cellule de tableau, ou un élément en ligne par rapport au texte qui l'entoure. Proposé uniquement pour les balises auxquelles il s'applique habituellement. |
| **Wrap** | Définit si le texte se casse automatiquement ou reste sur une seule ligne. |

## Bonnes pratiques

Il est recommandé de définir un système cohérent, en l'occurrence :

- Une échelle de tailles régulière, en utilisant préférablement un token avec **<LIcon :icon="faLink" />**
- Une ou deux familles de polices maximum.
- Des règles constantes de graisse et d'espacement.

