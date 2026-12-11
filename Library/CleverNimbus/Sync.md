---
name: Library/CleverNimbus/Sync
tags: meta/library
description: One-shot full sync command that syncs the space and reloads the client in a single keystroke.
---
Adds **System: Full SB Sync**: it syncs the space, then reloads the system and the UI, so one command gets your space fully up to date after being offline or on another device.

Useful bound to a key or placed on a button in your home page.

```space-lua
command.define {
  name = "System: Full SB Sync",
  run = function()
    editor.invokeCommand("Sync: Space")
    editor.invokeCommand("System: Reload")
    editor.invokeCommand("Client: Reload UI")
  end
}
```
