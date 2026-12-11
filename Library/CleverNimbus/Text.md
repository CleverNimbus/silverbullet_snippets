---
name: Library/CleverNimbus/Text
tags: meta/library
description: Replace text across all non-meta pages, and clean the bulky list separators ChatGPT exports add.
---
Page-text maintenance commands.

# Replace In All Pages
Adds **Replace In All Pages**: prompts for a search and replacement text, asks for confirmation, then replaces every plain-text occurrence in all pages not tagged `meta`. Reports the number of replacements and pages touched. Use carefully — there is no undo beyond your sync history.

```space-lua
command.define {
  name = "Replace In All Pages",
  run = function()
    local search = editor.prompt("Search")
    if not search or search == "" then return end
    local replace = editor.prompt("Replace")
    if replace == nil then return end

    if not editor.confirm("Replace '" .. search .. "' with '" .. replace .. "' in all non-meta pages?") then
      return
    end

    local function replaceAll(text)
      local out, i, n = {}, 1, 0
      while true do
        local s, e = string.find(text, search, i, true)
        if not s then break end
        table.insert(out, string.sub(text, i, s - 1))
        table.insert(out, replace)
        i = e + 1
        n = n + 1
      end
      table.insert(out, string.sub(text, i))
      return table.concat(out), n
    end

    local pages, total = 0, 0
    for p in query[[from index.tag("page") where not table.includes(_.tags or {}, "meta")]] do
      local text = space.readPage(p.name)
      local new, n = replaceAll(text)
      if n > 0 then
        space.writePage(p.name, new)
        pages = pages + 1
        total = total + n
      end
    end
    editor.flashNotification(total .. " replacements in " .. pages .. " pages")
  end
}
```

# Notes: Clean ChatGPT Export
ChatGPT exports put a whitespace-only 4-space line between every list item, which renders lists loose and bulky. **Notes: Clean ChatGPT Export** removes those lines from every page under `Notes/` — fenced code blocks are left untouched, and the command is idempotent. `notes.cleanChatGPTExport({dryRun = true})` only reports what would change.

```space-lua
notes = notes or {}

function notes.cleanChatGPTExport(opts)
  opts = opts or {}
  local pages, lines, changed = 0, 0, {}
  for _, p in ipairs(space.listPages()) do
    if p.name:startsWith("Notes/") then
      local out, inFence, removed = {}, false, 0
      for line in (space.readPage(p.name) .. "\n"):gmatch("([^\n]*)\n") do
        if line:match("^%s*```") then inFence = not inFence end
        if not inFence and line:match("^ +$") then
          removed = removed + 1
        else
          out[#out + 1] = line
        end
      end
      if removed > 0 then
        pages = pages + 1
        lines = lines + removed
        changed[#changed + 1] = p.name .. " (" .. removed .. ")"
        if not opts.dryRun then space.writePage(p.name, table.concat(out, "\n")) end
      end
    end
  end
  return { pages = pages, lines = lines, changed = changed }
end

command.define {
  name = "Notes: Clean ChatGPT Export",
  run = function()
    local res = notes.cleanChatGPTExport()
    if res.pages == 0 then
      editor.flashNotification("No ChatGPT separator lines found under Notes/")
      return
    end
    editor.flashNotification("Cleaned " .. res.pages .. " Notes pages, removed " .. res.lines .. " empty lines")
  end
}
```
