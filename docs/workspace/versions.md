---
description: "Keep versions of a Luna Park desktop project: save and restore versions, review changes on the canvas, use branches, merge, workspaces, and push to GitHub or GitLab."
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

Version history keeps named versions of your project, so you can see what changed, go back, and try ideas on the side. It is useful when Sidekick or a coding agent edits your project: review what it did on the canvas, and undo what you don't want, without reading code.

::: info Desktop app only
Version history is available in the [desktop app](../getting-started/desktop-app). It is a real git repository in the project folder, managed by Luna Park: you don't need to install git, and nothing leaves your computer unless you connect a [remote](#remote).
:::

## The repository

Every desktop project gets version history: Luna Park creates the repository in the project folder the first time the project opens. Open the **Versions** workspace from the toolbar of the **Workspace** panel, or click the **Versions** button of the top bar.

The history starts on a branch named `main`. Files that only matter on your computer are left out: the secrets in `.env`, the build folder, Sidekick conversations, the cookies set in the editor, and your editor state (open tabs, explorer sorting).

If the project folder is inside another git repository, Luna Park leaves it alone and version history is not available for it yet. If the repository could not be created, the **Versions** workspace shows an **Enable** button to try again.

## Save a version

A version is a named restore point of the whole project. In the **Save a version** section, the list shows the files changed since the last version. Describe the change in **What changed?**, then click **Save version**. Unsaved changes in the editor are saved first.

<DImage
:src="Save" :width="1280" :height="720"
alt="Save a version section listing the changed files, with a message typed in What changed?"
/>

**Group by folder** groups the list of changed files by folder.

The **Versions** button of the top bar does the same in a menu: switch or create a branch, save a version, check the [remote](#remote), and **Open versions** to go to the workspace.

<DImage
:src="HeaderMenu" :width="1280" :height="720"
alt="Versions menu of the top bar with the branch, the changes to save, and the Open versions button"
/>

## History

The **History** section lists the versions of every branch, newest first, as a graph. Each row has two buttons:

| Button | Action |
|---|---|
| **Compare with the current project** | Opens a [review](#review-changes) of what changed between this version and the current project. |
| **Restore** | Brings the project files back to this version. The current state is kept as a [checkpoint](#checkpoints), so a restore can be undone. |

<DImage
:src="History" :width="1280" :height="720"
alt="History graph with versions on two branches and a merge"
/>

## Review changes

A review shows the changes between an old version and the current project directly in the editor, on the canvas, rather than as text.

Start one from:

- the compare button of a version in the [history](#history);
- **Review graphs** in the summary at the end of a [Sidekick](./sidekick#review-and-undo-changes) run;
- **Review changes** in the banner of a [workspace](#workspaces).

Changed files are marked in the **Explorer**. Open one to see its changes.

### Graphs

In a logic graph, added nodes and wires are highlighted, changed nodes are marked, removed ones are drawn as ghosts, and unchanged nodes are dimmed. The review bar at the top of the graph shows the number of added, changed and removed nodes; the arrows go from one change to the next.

<DImage
:src="ReviewAfter" :width="1280" :height="720"
alt="Review of a route graph: an added log node and template node, and a changed output"
/>

**Before** and **After** switch between the old graph and the current one. The old graph is drawn with real nodes and wires, so you see the old values in place.

<DImage
:src="ReviewToggleVideo" :width="1280" :height="720"
alt="Switching a graph review between Before and After"
/>

The list button opens the changes in plain language (`Added Log`...), with the old and new values. Click a change to move to it.

<DImage
:src="ReviewChanges" :width="1280" :height="720"
alt="List of the changes of a graph, with the old values crossed out and the new ones below"
/>

When an AI is connected to Sidekick, **Summarize** asks it to describe the changes in a few sentences.

### Layouts

In a page or component, the review panel next to the layout tree lists the added, changed, moved and removed elements, with the old and new values of each property. The bar above the preview picks how to compare:

| Mode | Shows |
|---|---|
| **After** | The current version, editable, with the changes outlined. |
| **Side by side** | The old version on the left, the new one on the right. |
| **Slider** | Both versions on top of each other: drag the handle to compare. |

**Highlights** turns the outlines of changed elements on and off.

<DImage
:src="LayoutSide" :width="1280" :height="720"
alt="Side by side comparison of the old and new versions of a section, with changed elements outlined"
/>

<DImage
:src="LayoutSliderVideo" :width="1280" :height="720"
alt="Dragging the slider between the old and new versions of a section"
/>

### Undo part of a change

From a review, bring back only what you don't want, and keep the rest:

- **Undo graph** restores the old version of the graph on screen. Other graphs of the file and other files stay as they are.
- **Undo file** restores the old version of the whole file (layout, values and graphs).

Before an undo, the current state is kept as a checkpoint.

## Branches

A branch is a separate line of versions: try an idea without touching the main one. In the **Branches** section:

- type a name and click **Create branch**: the new branch starts from the current state;
- **Switch** replaces the project files with the latest version of that branch;
- **Merge** brings the versions of that branch into the current one;
- the trash button deletes the branch.

<DImage
:src="Branches" :width="1280" :height="720"
alt="Branches section with the main branch and a night-theme branch"
/>

### Merge

Before anything changes, the merge panel shows what will happen:

- **Taken from** lists the files that only changed on the other branch;
- **Combined automatically** lists the files changed on both branches in different places;
- **Conflicts** lists the files changed in the same place on both branches: pick which version to keep for each one.

Click **Merge into** to confirm. The merge creates a new version, and the state before it is kept as a checkpoint. Save a version of your current changes before merging.

<DImage
:src="Merge" :width="1280" :height="720"
alt="Merge panel listing the files taken from the night-theme branch"
/>

Luna Park merges file by file and checks that every merged file is still valid. It never writes git conflict markers in your files.

## Checkpoints

Checkpoints are automatic snapshots, taken when the project opens, and before a Sidekick run, a mass deletion, a restore, a branch switch, an undo or a merge. They are not versions: they don't appear in the history, they stay on your computer, and the oldest ones are removed. Click **Restore** to go back to one.

<DImage
:src="Checkpoints" :width="1280" :height="720"
alt="Checkpoints section with the snapshots taken before a merge and a branch switch"
/>

## Workspaces

A workspace is a separate copy of the project, in its own folder and on its own branch. Give it to Sidekick, a coding agent or another person: they can change everything without touching your copy.

1. Save a version first, then type a name in the **Workspaces** section and click **Create workspace**.
2. Click **Open** to open the workspace in a new window. Its banner shows which project it belongs to.
3. In the workspace window, click **Review changes** to [review](#review-changes) what it changed compared with the project, and save a version there.
4. Back in the project, click **Merge** to bring the workspace's versions in, or **Remove** to delete the workspace.

<DImage
:src="Workspaces" :width="1280" :height="720"
alt="Workspaces section with a pricing-page workspace and its Open, Merge and Remove buttons"
/>

Workspaces are created next to the project folder, in `<project>.workspaces/<name>`, on a branch named `workspace/<name>`. The `.env` file and the agent settings of the project are copied into them.

## Remote

Connect a remote repository (GitHub, GitLab, or any git host over HTTPS) to back up your versions and work on a project with others.

1. Create an empty repository on your git host, and a personal access token with read and write access to it.
2. In the **Remote** section, enter the repository address (`github.com/owner/repository`) and the token, then click **Connect**.

<DImage
:src="Remote" :width="1280" :height="720"
alt="Remote section with the repository address and access token fields"
/>

The token is kept in the credential store of your computer, never in the project. Leave it empty to reuse the token already saved for that host.

| Button | Action |
|---|---|
| **Check** | Looks for new versions on the remote. |
| **Pull** | Brings the versions of the remote into the current branch, with the same [merge](#merge) panel. |
| **Push** | Sends the versions of the current branch to the remote. If the remote has new versions too, pull first. |

## Without version history

Projects inside another git repository get copies in a `.history` folder instead of [checkpoints](#checkpoints), at the same moments. Projects saved with an older version of the app may also have a `.history` folder. Restore these copies from the **History** item of the project menu on the home screen.
