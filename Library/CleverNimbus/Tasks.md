---
name: Library/CleverNimbus/Tasks
tags: meta/library
description: Auto-label tasks without a hashtag by page-name prefix, and remove completed tasks from the AutoTasks page.
---
# Tasks: Auto Label
Adds **Tasks: Auto Label**: every task that has no `#hashtag` gets one based on the page-name prefix it lives under. Edit the `rules` table at the top to map your own prefixes:

```lua
local rules = {
--  {prefix = "Work/", label = "work/task"},
  {prefix = "Diary/Journal/", label = "personal/task"},
}
```

Pages are edited from the bottom up so earlier character offsets stay valid. Run it from time to time, or bind it to a key.

```space-lua
-- Auto-label tasks w/o hashtag, by page-name prefix
local rules = {
--  {prefix = "Work/", label = "work/task"},
  {prefix = "Diary/Journal/", label = "personal/task"},
}

local function labelFor(page)
  for _, r in ipairs(rules) do
    if string.sub(page, 1, #r.prefix) == r.prefix then return r.label end
  end
end

command.define {
  name = "Tasks: Auto Label",
  run = function()
    local byPage = {}
    for t in query[[from index.tag("task")]] do
      local label = labelFor(t.page)
      if label and string.find(t.text, "%S") and not string.find(t.text, "#[%w_%-/]+") then
        byPage[t.page] = byPage[t.page] or {}
        table.insert(byPage[t.page], {pos = t.pos, label = label})
      end
    end

    local count = 0
    for page, items in pairs(byPage) do
      local text = space.readPage(page)
      -- edit from bottom up so earlier offsets stay valid
      table.sort(items, function(a, b) return a.pos > b.pos end)
      for _, it in ipairs(items) do
        local eol = string.find(text, "\n", it.pos + 1, true) or (#text + 1)
        text = string.sub(text, 1, eol - 1) .. " #" .. it.label .. string.sub(text, eol)
        count = count + 1
      end
      space.writePage(page, text)
    end
    editor.flashNotification("Labeled " .. count .. " tasks")
  end
}
```

# Tasks: Clean AutoTasks
Adds **Tasks: Clean AutoTasks**: removes completed (`[x]`) task lines from `Diary/AutoTasks` (change the `page` argument to clean another page). Handy bound to a button on the page itself.

```space-lua
tasks = tasks or {}

function tasks.cleanAutoTasks(page)
  page = page or "Diary/AutoTasks"
  local out, n = {}, 0
  for line in (space.readPage(page) .. "\n"):gmatch("([^\n]*)\n") do
    if line:match("^%s*[%*%-%+]%s*%[[xX]%]") then
      n = n + 1
    else
      table.insert(out, line)
    end
  end
  if n > 0 then space.writePage(page, table.concat(out, "\n")) end
  return n
end

command.define {
  name = "Tasks: Clean AutoTasks",
  run = function()
    local n = tasks.cleanAutoTasks()
    if editor.getCurrentPage() == "Diary/AutoTasks" then editor.reloadPage() end
    editor.flashNotification(n == 0 and "No completed tasks to remove" or ("Removed " .. n .. " completed task(s)"))
  end
}
```
