---
name: Library/CleverNimbus/Styling
tags: meta/library
description: Editor width, header indents, left-aligned table headers, responsive column card grids, a taller command palette and a light-mode preference.
---
Visual tweaks for the editor and interface: a wider editor, left-aligned headings and table headers, responsive card grids for columned lists, and a taller command palette.

# Light mode preference
Forces the light theme regardless of the system preference. Remove this block if you prefer SilverBullet to follow your system setting.

```lua
editor.setUiOption("darkMode", false);
```

# General styling
* 90% editor width.
* Table headers aligned left.
* Heading lines not indented (headings start at the left edge).
* Lists with the classes `columned-grid-8`, `columned-grid-6` or `columned-grid-4` render as card grids with 8, 6 or 4 columns; cards collapse to 4 columns below 900px and a single column below 600px. Use them on a page like this:

```
.columned-grid-6
* [[Some page]]
* [[Another page]]
```

```space-style
html {
  --editor-width: 90% !important;
}
th {
  text-align: left;
}
.sb-header-inside.sb-line-h1 {
    text-indent: 0ch !important;
}
.sb-header-inside.sb-line-h2 {
    text-indent: 0ch !important;
}
.sb-header-inside.sb-line-h3 {
    text-indent: 0ch !important;
}
.sb-header-inside.sb-line-h4 {
    text-indent: 0ch !important;
}
.sb-header-inside.sb-line-h5 {
    text-indent: 0ch !important;
}
.sb-header-inside.sb-line-h6 {
    text-indent: 0ch !important;
}

:is(.columned-grid-8, .columned-grid-6, .columned-grid-4) > ul {
  display: grid;
  grid-template-columns: repeat(8, minmax(0, 1fr));
  column-gap: 1rem;
  row-gap: 0;
  margin-top: 0;
  margin-bottom: 0;
  padding-left: 0;
  list-style: none;
}

.columned-grid-6 > ul {
  grid-template-columns: repeat(6, minmax(0, 1fr));
}

.columned-grid-4 > ul {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

:is(.columned-grid-8, .columned-grid-6, .columned-grid-4) > ul > li {
  min-width: 0;
  margin-top: 0;
  margin-bottom: 0;
  background: #3a3a3a;
  border: 1px solid #555;
  border-radius: 4px;
  padding: 0.65rem 0.8rem;
  color: #f2f2f2;
}

:is(.columned-grid-8, .columned-grid-6, .columned-grid-4) > ul > li a {
  color: inherit;
  text-decoration: none;
  display: block;
}

:is(.columned-grid-8, .columned-grid-6, .columned-grid-4) > ul > li:hover {
  background: #4a4a4a;
  border-color: #777;
}

@media (max-width: 900px) {
  :is(.columned-grid-8, .columned-grid-6) > ul {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  :is(.columned-grid-8, .columned-grid-6, .columned-grid-4) > ul {
    grid-template-columns: 1fr;
  }
}
```

# Command palette height
Gives the command palette and other filter-box results a taller, scrollable list.

```space-style
.sb-modal-backdrop .sb-nav-body {
    max-height: calc(70dvh - 120px) !important;
    overflow-y: auto !important;
}

.sb-modal-box .sb-result-list {
    max-height: calc(70dvh - 120px) !important;
    overflow-y: auto !important;
}
```
