---
name: Library/CleverNimbus/Widgets
tags: meta/library
description: Clickable command-button widgets and colored Q/A separators for pages, with light- and dark-theme styles.
---
Widget helpers you embed in pages with `${...}` expressions: large clickable buttons that navigate to a page or run a command, and colored horizontal separators.

# Command buttons
## widgets.navigateCommandButton(text, page?)
A button that navigates to `page` (default: `text`). Inline.

```markdown
${widgets.navigateCommandButton("Journal")}
```

## widgets.commandButtonStyled(text, commandName, args?)
A button that invokes command `commandName` (default: `text`) with optional `args`. Inline.

```markdown
${widgets.commandButtonStyled("Search", "Space: Search")}
```

## widgets.navigateCommandButtonStyled(text)
Navigation variant of the styled button.

Buttons wrap in a `sb-command-button-widget` box so several can sit side by side; the style block below gives them consistent sizing, hover/pressed states, keyboard focus rings and dark-theme colors.

# Separators
`widgets.copitalkSeparator(color)` draws a full-width horizontal rule in `color`; `widgets.copitalkSeparatorQ()` and `widgets.copitalkSeparatorA()` are the blue and red question/answer separators this library is named after, used in Q&A note pages:

```markdown
${widgets.copitalkSeparatorQ()}

**Q:** What was decided today?

${widgets.copitalkSeparatorA()}

**A:** ...
```

# Implementation
```space-lua
function widgets.navigateCommandButton(text, page)
  page = page or text

  return widget.new {
    display = "inline",
    html = dom.button {
      class = "sb-command-button",
      type = "button",
      onclick = function()
        editor.navigate(page)
      end,
      __rawText = text
    }
  }
end

function widgets.navigateCommandButtonStyled(text)
  if not commandName then
    commandName = text
  end

  return widget.new {
    display = "inline",
    cssClasses = { "sb-command-button-widget" },
    html = dom.button {
      class = "sb-command-button",
      type = "button",
      onclick = function()
        editor.navigate(text)
      end,
      __rawText = text
    }
  }
end

function widgets.commandButtonStyled(text, commandName, args)
  if not commandName then
    commandName = text
  end

  return widget.new {
    display = "inline",
    cssClasses = { "sb-command-button-widget" },
    html = dom.button {
      class = "sb-command-button",
      type = "button",
      onclick = function()
        editor.invokeCommand(commandName, args)
      end,
      __rawText = text
    }
  }
end

function widgets.copitalkSeparator(color)
  return widget.new {
    display = "block",
    html = dom.hr { style = "border: none; border-top: 5px solid " .. color }
  }
end

function widgets.copitalkSeparatorQ() return widgets.copitalkSeparator("#6478df") end
function widgets.copitalkSeparatorA() return widgets.copitalkSeparator("#e0645a") end
```

# Styles
```space-style
.sb-command-button-widget {
  display: inline-block;
  vertical-align: top;
  margin: 0 0.35rem 0.45rem 0;
}

.sb-command-button-widget .sb-command-button {
  appearance: none;
  -webkit-appearance: none;

  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  box-sizing: border-box;

  width: clamp(14rem, 34vw, 23rem);
  max-width: 100%;

  min-height: 2.4rem;
  padding: 0.55rem 0.85rem;

  border: 1px solid #cbd5e1;
  border-radius: 0.45rem;

  background: #f8fafc;
  color: #1f2937;

  font: inherit;
  line-height: 1.25;
  text-align: left;
  white-space: normal;
  overflow-wrap: anywhere;

  cursor: pointer;

  transition:
    background-color 0.15s ease,
    border-color 0.15s ease,
    box-shadow 0.15s ease,
    transform 0.08s ease;
}

/* Hover */
.sb-command-button-widget .sb-command-button:hover {
  background: #eef2f7;
  border-color: #94a3b8;
}

/* Pressed */
.sb-command-button-widget .sb-command-button:active {
  background: #e2e8f0;
  transform: translateY(1px);
}

/* Keyboard navigation */
.sb-command-button-widget .sb-command-button:focus-visible {
  outline: 2px solid var(--ui-accent-color, #6478df);
  outline-offset: 2px;
}

/* Dark theme */
html[data-theme="dark"] .sb-command-button-widget .sb-command-button {
  background: #252b36;
  color: #e5e7eb;
  border-color: #465064;
}

html[data-theme="dark"] .sb-command-button-widget .sb-command-button:hover {
  background: #323b4b;
  border-color: #71819c;
}

html[data-theme="dark"] .sb-command-button-widget .sb-command-button:active {
  background: #3b4658;
}
```
