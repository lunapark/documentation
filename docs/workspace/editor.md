---
description: "Learn how to use the Luna Park editor's panels, top bar, modes, and keyboard shortcuts."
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

# Editor

The editor lets you build your application using layouts and visual logic. It consists of several panels that serve different purposes. Every panel can be resized, and its size is remembered.

<DImage
:src="Screen1" :width="1280" :height="720"
alt="Overview of the Luna Park editor"
/>

## The Workspace

The **Workspace** buttons, at the top left of the editor, open the views that apply to the whole project. Each view opens as a tab in the main view, next to your files.

<DImage
:src="Workspace" :width="1280" :height="720"
alt="Workspace buttons above the explorer, with the Tokens workspace open in the main view"
/>

| Workspace | Content |
|---|---|
| <LIcon :icon="faDiagramProject" /> **App map** | A map of the project's files and how they connect: which components render others, navigate to pages, call routes and functions, or read and write stores and tables. |
| <LIcon :icon="faSwatchbook" /> **Tokens** | Design [tokens](../styling/tokens) (colors, fonts, lengths) and the responsive strategy. |
| <LIcon :icon="faShelves" /> **Libraries** | Built-in [node libraries](../visual-scripting/libraries), [plugins](../integrations/plugins), and [npm packages](../integrations/npm). |
| <LIcon :icon="faCog" /> **Settings** | **General** (app name, history mode), **SEO** (see [SEO](../deployment/seo)), **Progressive Web App** (see [Web App](../deployment/web)), **Backend** (cookie salt), the **Cookies** set in the editor, and the **Stores** (reset them, or clear their [persisted values](../logic/store#reset-stores)). |
| <LIcon :icon="faTowerCell" /> **Injection** | Code injected in the app: **Head**, **Body**, **Script**, and **Style** (see [Advanced Style](../styling/advanced-style)). |
| <LIcon :icon="faClockRotateLeft" /> **Versions** | Desktop app only: save and restore versions, branches, workspaces, and the remote repository (see [Versions](./versions)). |

Each workspace is split into sections: the toolbar at its top jumps to a section.

## The Explorer

The explorer is located at the top left of the editor, below the Workspace. It lists the [files of your project](./project-files). Create a new file with a `right-click`, open it with a `double-click`, rename it with `F2`, and delete it with the `Del` key. You can create folders to better organize your project, but the structure does not affect the logic of your application.

The sort button switches between sorting by type and by name.

<DImage
:src="Screen2" :width="1280" :height="720"
alt="Explorer panel with the project files"
/>

## Options Panel

The options panel is located at the bottom left of the editor. Its content depends on the open file:

- for a page or component, it displays the **layout tree** (use **Collapse layout** to fold it), see [Builder](../interface/builder#the-layout-tree);
- for a script, a route, or a store, it lists its **Local Variables** and **Functions**.

<DImage
:src="Screen3" :width="1280" :height="720"
alt="Options panel showing the layout tree of a component"
/>

## Tabs

Each opened file gets a tab above the main view. Right-click a tab to **Close** it, **Close other tabs**, or **Close all tabs**.

## The Inspector

The inspector is located on the right side of the editor. It displays information related to the selected element (a file, a layout element, a logic node, etc.). Use the pin button to keep it on the current element while selecting others.

<DImage
:src="Screen4" :width="1280" :height="720"
alt="Inspector displaying the properties of a layout element"
/>

## The Console

The console is located at the bottom of the editor. It lets you log values to debug your application. To display a value in it, use the `Log` node in the logic editor. The value is also sent to your browser's console.

The bottom panel has other tabs:

- **Components** lists the components you can add to a page: your own, in the folders of your project, and those of your plugins, one folder per plugin. Each card shows a live preview. Drag a card onto the canvas or into the layout tree to insert it. See [Builder](../interface/builder).
- **Templates**, when your plugins provide some, lists ready-made components. Drag one into the **Explorer** to add it to your project as a new file.

Point your cursor at the panel's border and drag it to resize it, or use the toggle button to hide it.

<DImage
:src="Screen5" :width="1280" :height="720"
alt="Console panel with logged values"
/>

## The Main View

The main view is the central part of the editor. It displays the working file. For a page or component, three modes are available:

| Mode | Description |
|---|---|
| **Builder** | Edit the layout visually. Side panels give access to **Quick style**, **Properties**, **Events**, **Rendering**, **Classes**, **Style**, **Media query**, and **Hover**. See [Builder](../interface/builder) to add elements and [Events](../interface/events) to react to clicks. |
| **Preview** | Use the component as in the final app. |
| **Logic** | Edit the component's visual scripting graph. |

The toolbar at the bottom left of the main view switches between these modes (`Alt + 1`, `Alt + 2`, `Alt + 3`), and has buttons for the [insert mode](../interface/builder#with-insert-mode), **Interact with the preview**, **Preview text**, **Lock mode across pages**, **Preview code**, and **Open preview in new window**. For components, it also sets the **Frame** and the **Background** of the canvas, and **Show versions** shows several versions of the component side by side. See [Preview](../interface/preview).

<DImage
:src="Screen6" :width="1280" :height="720"
alt="Main view in builder mode"
/>

## Navigator and Finder

Press `Shift` twice to open the **Navigator**:

- press `F` for the **Finder**: search any file or element of the project, move with the arrow keys and open with `Enter`. Shortcut: `Ctrl + Shift + F`;
- press `S` for [Sidekick](./sidekick), the AI assistant. Shortcut: `Ctrl + Shift + X`.

`Esc` closes it.

## The Top Bar

Project-wide views (tokens, libraries, settings, injection) are in the [Workspace](#the-workspace).

| Button | Content |
|---|---|
| Save / Auto-save | Save the project, or toggle automatic saving. |
| Undo / Redo | Undo or redo the last change. |
| **Sidekick AI** | Open or close [Sidekick](./sidekick), the AI assistant. |
| **Compile** | Deploy or export the app (see [Compilation](../deployment/compilation)). |
| Plugins | One button per installed plugin, with its **Config** and **Settings**. |
| **History** | Local undo snapshots of the current file. They are not saved. |
| **Debug** | **Import/Export**: copy the whole project to the clipboard, or paste one. |
| **Flags** | Editor flags (**Autosave**, **Immersive**, **Light Mode**) and session flags (animation, debug output...). |
| **Help** | Links to Discord, YouTube, and this documentation. |

The [desktop app](../getting-started/desktop-app) adds the **MCP server** and **Native app** buttons.

## Keyboard Shortcuts

| Context | Shortcut | Action |
|---|---|---|
| Everywhere | `Ctrl + S` | Save |
| Everywhere | `Ctrl + Z` / `Ctrl + Y` | Undo / Redo |
| Everywhere | `Shift` `Shift` | Navigator |
| Everywhere | `Ctrl + Shift + F` | Finder |
| Everywhere | `Ctrl + Shift + X` | Sidekick |
| Explorer, layout tree, variables | `Ctrl + X` / `C` / `V` | Cut / Copy / Paste |
| Explorer, layout tree, variables | `F2` | Rename |
| Explorer, layout tree, variables | `Del` | Delete |
| Builder | Hold `Ctrl` | Drag elements quickly |
| Logic graph | See [The Graph](../visual-scripting/graph) | |

Right-click a layout element for more actions: **Create before**, **Create after**, **Create inside**, **Wrap in component**, **Unwrap and delete**, **Copy Style**, and **Paste Style**.

## Immersive Mode

**Immersive mode** hides the side panels (explorer, inspector, console) to maximize the available space on the canvas. The panels reappear when you need them.

Enable it by checking **Immersive** in the **Flags** menu of the top bar.

Once closed, the panels appear as a thin bar with their name on the edges of the screen. Hover over a panel's bar to reopen it.

Immersive mode is ideal when working on complex layouts or when you want an unobstructed view of the canvas.

<DImage :src="ImmersiveVideo" :width="1280" :height="720" alt="Editor in immersive mode with panels hidden" />
