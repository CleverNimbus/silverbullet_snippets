---
name: Library/CleverNimbus/Navigation
tags: meta/library
description: Keyboard-navigable filter-box menus for pages, pickers and commands, bound to Alt-/ and Ctrl-*.
---
Two keyboard-navigable popup menus built with `editor.filterBox`, each entry tagged with the key that selects it (1, 2, 3...). The entries below are personal examples — edit the `options` table and the matching `choice.name` handlers to point at your own pages and commands.

* **Navigation: Nav Quick Menu** (`Alt-/`): jump to pages and pickers.
* **Navigation: Operations menu** (`Ctrl-*`): common operations. Invokes commands from the [Tasks](Tasks.md) and [Text](Text.md) libraries.

```space-lua
-- This command creates a keyboard-navigable popup menu
command.define {
    name = "Navigation: Nav Quick Menu",
    key = {"Alt-/"},
    run = function()
        -- 1. Define options using the standard structure { name = "Text" }
        local options = {
            { name = "🤖 Usages Opencode go 1" },
            { name = "🗣️ Usages Copilot 2" },
            { name = "📓 Journal 3" },
            { name = "📖 Page Picker 4" },
            { name = "📇 Tag Picker 5" },
            { name = "⏰ Alarms 6" },
        }

        -- 2. Use editor.filterBox to launch the selection popup
        local choice = editor.filterBox("Select an action:", options, "Choose a shortcut...")

        -- 3. Perform actions based on the selection name
        if choice then
            if choice.name == "🤖 Usages Opencode go 1" then
             editor.navigate("AI/AI Usages - Opencode Go")
            elseif choice.name == "🗣️ Usages Copilot 2" then
              editor.navigate("AI/AI Usages - Copilot")
            elseif choice.name == "📓 Journal 3" then
                editor.invokeCommand("Journal: Today")
            elseif choice.name == "📖 Page Picker 4" then
                editor.invokeCommand("Navigate: Page Picker")
            elseif choice.name == "📇 Tag Picker 5" then
                editor.invokeCommand("Navigate: Tag Picker")
            elseif choice.name == "⏰ Alarms 6" then
              editor.navigate("Diary/Alarms")
            end
        end
    end
}

command.define {
    name = "Navigation: Operations menu",
    key = {"Ctrl-*"},
    run = function()
        -- 1. Define options using the standard structure { name = "Text" }
        local options = {
            { name = "🏠 Go to Home 1" },
            { name = "⬅️ Go Back 2" },
            { name = "🪐 Space Search 3" },
            { name = "🏷️ Tasks: Auto Label" },
            { name = "🔂 Replace In All Pages" },
        }

        -- 2. Use editor.filterBox to launch the selection popup
        local choice = editor.filterBox("Select an action:", options, "Choose a shortcut...")

        -- 3. Perform actions based on the selection name
        if choice then
            if choice.name == "🏠 Go to Home 1" then
                editor.navigate("index")
            elseif choice.name == "⬅️ Go Back 2" then
                editor.invokeCommand("Navigate: Back in History")
            elseif choice.name == "🪐 Space Search 3" then
                editor.invokeCommand("Space: Search")
            elseif choice.name == "🏷️ Tasks: Auto Label" then
              editor.invokeCommand("Tasks: Auto Label")
            elseif choice.name == "🔂 Replace In All Pages" then
              editor.invokeCommand("Replace In All Pages")
            end
        end
    end
}
```
