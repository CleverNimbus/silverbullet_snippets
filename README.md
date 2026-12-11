# SilverBullet snippets

Personal snippets for [SilverBullet](https://silverbullet.md) v2: styling tweaks, clickable widgets, navigation menus and page-maintenance commands. Organized as a SilverBullet library repository, so each snippet group can be installed into your space separately.

> These are personal snippets shared as examples: the [Navigation](Library/CleverNimbus/Navigation.md) menus point at page names from my space, the [Alarms](Library/CleverNimbus/Alarms.md) endpoint is a LAN address and [Inventory](Library/CleverNimbus/Inventory.md) expects my item schema. Adapt the marked bits to your own space.

## Installation

Open **Workbench → Libraries** and add this repository:

```
github:CleverNimbus/silverbullet_snippets@main/Library/Repository/SilverBulletSnippets.md
```

Then install the libraries you want from the available list. You can also install any library directly using its URI, e.g.:

```
github:CleverNimbus/silverbullet_snippets@main/Library/CleverNimbus/Styling.md
```

## Available libraries

* [Styling](Library/CleverNimbus/Styling.md): editor width, header indents, left-aligned table headers, responsive column card grids (`columned-grid-*` classes), a taller command palette and a light-mode preference.
* [Widgets](Library/CleverNimbus/Widgets.md): `widgets.navigateCommandButton`, `widgets.commandButtonStyled` and `widgets.copitalkSeparator*`, clickable buttons and colored separators with light- and dark-theme styles.
* [Sync](Library/CleverNimbus/Sync.md): `System: Full SB Sync`, syncs the space and reloads the client in one command.
* [Navigation](Library/CleverNimbus/Navigation.md): `Alt-/` and `Ctrl-*` filter-box menus for pages, pickers and commands; requires [Tasks](Library/CleverNimbus/Tasks.md) and [Text](Library/CleverNimbus/Text.md).
* [Tasks](Library/CleverNimbus/Tasks.md): `Tasks: Auto Label` adds a hashtag to unlabeled tasks by page prefix; `Tasks: Clean AutoTasks` removes completed tasks.
* [Text](Library/CleverNimbus/Text.md): `Replace In All Pages` for space-wide search and replace; `Notes: Clean ChatGPT Export` for the empty list lines ChatGPT exports add.
* [Attachments](Library/CleverNimbus/Attachments.md): `Attachments: Move To Folder` with wikilink/markdown link rewriting, auto-move of new attachments on save, and `Attachments: Trash Unused`.
* [Digests](Library/CleverNimbus/Digests.md): `Journal: Digest` and `Inbox: Digest`, incremental compaction of journal/inbox pages into newest-first digests.
* [Alarms](Library/CleverNimbus/Alarms.md): `Alarms: Send Events`, parses weekly alarm times from a page and POSTs them to an HTTP endpoint (configured with `config.set`).
* [Inventory](Library/CleverNimbus/Inventory.md): `parent_breadcrumb(ref)`, cached breadcrumb helper for items organized by area, container, shelf and box.

## Development

Keep library pages under `Library/CleverNimbus/` and list every library in [Library/Repository/SilverBulletSnippets.md](Library/Repository/SilverBulletSnippets.md). Library pages carry their own documentation, `space-lua` implementation and `space-style` styles.

## License

[GPL-3.0](LICENSE)
