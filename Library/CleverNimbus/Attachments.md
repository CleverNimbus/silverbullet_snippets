---
name: Library/CleverNimbus/Attachments
tags: meta/library
description: Move attachments into one folder with link rewriting, auto-move new attachments on save, and trash unreferenced files.
---
# Attachments: Move To Folder
Command **Attachments: Preview Move To Folder** is a *dry run*: for documents with the given extensions that aren't already in the target folder (default `Resources`), it shows in a side panel which files would be moved and which page lines would change. Nothing is written.

Defaults: `config.set("attachmentFolder", "Assets")`, `config.set("attachmentExtensions", "png,jpg,pdf")`.

Links that would be rewritten:

* wikilinks: `[[file.png]]`, `![[file.png]]`, `[[file.png|alias]]`, `[[/file.png]]`
* markdown links/images: `![](file.png)`, `[x](../x/file.png)`, `[x](/file.png)` (also `%20`-encoded), rewritten as absolute `/Resources/...`

Auto-move on save is active: a `file:changed` listener moves any newly written attachment (paste/upload, document-editor save, sync) into `Resources` automatically — same move + link rewrite as the command, without the confirm. Files already under `Resources` (and `Library/`, `_`, `.plug.js`) are left alone; the command stays available for bulk cleanup.

```space-lua
local EXCLUDE = { "^Library/", "^_", "%.plug%.js$" }

local function dirname(p)
  return p:match("^(.*)/[^/]*$") or ""
end

local function basename(p)
  return p:match("([^/]*)$")
end

-- Relative path from folder `fromDir` to `target` (both space-root based)
local function relPath(fromDir, target)
  local from = {}
  for part in fromDir:gmatch("[^/]+") do table.insert(from, part) end
  local to = {}
  for part in target:gmatch("[^/]+") do table.insert(to, part) end
  local i = 1
  while i <= #from and i < #to and from[i] == to[i] do i = i + 1 end
  local out = {}
  for _ = i, #from do table.insert(out, "..") end
  for j = i, #to do table.insert(out, to[j]) end
  return table.concat(out, "/")
end

local function excluded(name, folder)
  if name:sub(1, #folder + 1) == folder .. "/" then return true end
  for _, p in ipairs(EXCLUDE) do
    if name:match(p) then return true end
  end
  return false
end

local function uniqueTarget(folder, name, taken)
  local base = basename(name)
  local stem, ext = base:match("^(.*)(%.[^%.]+)$")
  if not stem then stem, ext = base, "" end
  local candidate = folder .. "/" .. base
  local n = 1
  while taken[candidate] or space.fileExists(candidate) do
    candidate = folder .. "/" .. stem .. "_" .. n .. ext
    n = n + 1
  end
  taken[candidate] = true
  return candidate
end

-- Plain (non-pattern) replace of all occurrences
local function replacePlain(text, find, repl)
  local out = {}
  local pos = 1
  while true do
    local s, e = string.find(text, find, pos, true)
    if not s then break end
    table.insert(out, string.sub(text, pos, s - 1))
    table.insert(out, repl)
    pos = e + 1
  end
  table.insert(out, string.sub(text, pos))
  return table.concat(out)
end

local function rewrite(text, pageName, old, new)
  -- Wikilinks (absolute from space root)
  for _, o in ipairs({ old, "/" .. old }) do
    for _, suffix in ipairs({ "]]", "|", "#" }) do
      text = replacePlain(text, "[[" .. o .. suffix, "[[" .. new .. suffix)
    end
  end
  -- Markdown links: absolute, and relative to this page's folder
  local targets = { "/" .. old, relPath(dirname(pageName), old) }
  local encoded = (new:gsub(" ", "%%20"))
  local newLink = "/" .. encoded
  for _, t in ipairs(targets) do
    local tEnc = (t:gsub(" ", "%%20"))
    for _, variant in ipairs({ t, tEnc }) do
      for _, suffix in ipairs({ ")", " " }) do
        text = replacePlain(text, "](" .. variant .. suffix, "](" .. newLink .. suffix)
      end
      text = replacePlain(text, "](<" .. variant .. ">", "](</" .. new .. ">")
    end
  end
  return text
end

local function hasExt(name, exts)
  local ext = name:match("%.([^%./]+)$")
  return ext ~= nil and exts[ext:lower()] == true
end

local function collectMoves()
--  local folder = editor.prompt("Target folder", config.get("attachmentFolder", "Resources"))
  local folder = "Resources"
  if not folder or folder == "" then return nil end
  folder = (folder:gsub("^/+", ""))
  folder = (folder:gsub("/+$", ""))

--  local extInput = editor.prompt("File extensions (comma separated)",
--    config.get("attachmentExtensions", "png,jpg,jpeg,gif,webp,svg,pdf,zip,7z,rar,sh"))
  local extInput = "png,jpg,jpeg,gif,webp,svg,pdf,zip,7z,rar,sh"
  if not extInput or extInput == "" then return nil end
  local exts = {}
  for e in extInput:gmatch("[^,%s]+") do
    local clean = (e:gsub("^%.", ""))
    exts[string.lower(clean)] = true
  end

  local moves = {}
  local taken = {}
  for _, doc in ipairs(space.listDocuments()) do
    if hasExt(doc.name, exts) and not excluded(doc.name, folder) then
      table.insert(moves, { old = doc.name, new = uniqueTarget(folder, doc.name, taken) })
    end
  end
  if #moves == 0 then
    editor.flashNotification("Nothing to move")
    return nil
  end
  return folder, moves
end

command.define {
  name = "Attachments: Move To Folder",
  run = function()
    local folder, moves = collectMoves()
    if not moves then return end
    if not editor.confirm("Move " .. #moves .. " file(s) to '" .. folder .. "' and update links? (run Preview first)") then
      return
    end

    for _, m in ipairs(moves) do
      space.writeDocument(m.new, space.readDocument(m.old))
      space.deleteDocument(m.old)
    end

    local changed = 0
    for _, page in ipairs(space.listPages()) do
      local text = space.readPage(page.name)
      local updated = text
      for _, m in ipairs(moves) do
        updated = rewrite(updated, page.name, m.old, m.new)
      end
      if updated ~= text then
        space.writePage(page.name, updated)
        changed = changed + 1
      end
    end
    editor.flashNotification("Moved " .. #moves .. " file(s), updated " .. changed .. " page(s)")
  end
}
```

```space-lua

-- Auto-move on save: any matching document written to the space (paste/upload,
-- document-editor save, sync) is moved to the target folder, links updated.
-- Runs on "file:changed" rather than "editor:documentSaving", which only fires
-- for text-document editor saves *before* the bytes are written — the common
-- paste/upload path never triggers it.
local AUTO_EXTS = {}
for e in ("png,jpg,jpeg,gif,webp,svg,pdf,zip,7z,rar,sh"):gmatch("[^,%s]+") do
  AUTO_EXTS[e:lower()] = true
end

local function autoMoveAttachment(name)
  if not hasExt(name, AUTO_EXTS) or excluded(name, "Resources") then return end
  local new = uniqueTarget("Resources", name, {})
  space.writeDocument(new, space.readDocument(name))
  space.deleteDocument(name)
  local changed = 0
  for _, page in ipairs(space.listPages()) do
    local text = space.readPage(page.name)
    local updated = rewrite(text, page.name, name, new)
    if updated ~= text then
      space.writePage(page.name, updated)
      changed = changed + 1
    end
  end
  -- pcall: no editor UI in headless clients
  pcall(editor.flashNotification, "Auto-moved " .. name .. " to " .. new .. " (" .. changed .. " page(s) updated)")
end

event.listen {
  name = "file:changed",
  run = function(e)
    local ok, err = pcall(autoMoveAttachment, e.data[1])
    if not ok then print("Auto-move failed: " .. tostring(err)) end
  end
}
```

# Attachments: Trash Unused
**Attachments: Trash Unused** finds resource files (extensions from `attachmentExtensions`) that no page references — by basename, plain or `%20`-encoded — and moves them to a trash folder (default `Resources/Trash`). Same collision suffixes (`_1`, `_2`) as the Move command; referenced files are never touched. Recoverable from the trash folder.

```space-lua
-- shortcut: helpers duplicated from the Move Attachments chunk (locals don't cross space-lua blocks); unify if both change
command.define {
  name = "Attachments: Trash Unused",
  run = function()
--    local folder = editor.prompt("Trash folder", config.get("attachmentTrashFolder", "Resources/Trash"))
    local folder = "Resources/Trash"
    if not folder or folder == "" then return end
    folder = (folder:gsub("^/+", "")):gsub("/+$", "")

--    local extInput = editor.prompt("File extensions (comma separated)",
--      config.get("attachmentExtensions", "png,jpg,jpeg,gif,webp,svg,pdf,zip,7z,rar,sh"))
    local extInput = "png,jpg,jpeg,gif,webp,svg,pdf,zip,7z,rar,sh"
    if not extInput or extInput == "" then return end
    local exts = {}
    for e in extInput:gmatch("[^,%s]+") do
      exts[string.lower((e:gsub("^%.", "")))] = true
    end

    local texts = {}
    for _, page in ipairs(space.listPages()) do
      texts[#texts + 1] = space.readPage(page.name)
    end
    local function used(base)
      local enc = (base:gsub(" ", "%%20"))
      for _, t in ipairs(texts) do
        if t:find(base, 1, true) or (enc ~= base and t:find(enc, 1, true)) then return true end
      end
      return false
    end

    local moves = {}
    local taken = {}
    for _, doc in ipairs(space.listDocuments()) do
      local ext = doc.name:match("%.([^%./]+)$")
      local skip = doc.name:match("^Library/") or doc.name:match("^_")
        or doc.name:sub(1, #folder + 1) == folder .. "/"
      if ext and exts[ext:lower()] and not skip then
        local base = doc.name:match("([^/]*)$")
        if not used(base) then
          local stem, sfx = base:match("^(.*)(%.[^%.]+)$")
          stem = stem or base
          sfx = sfx or ""
          local candidate = folder .. "/" .. base
          local n = 1
          while taken[candidate] or space.fileExists(candidate) do
            candidate = folder .. "/" .. stem .. "_" .. n .. sfx
            n = n + 1
          end
          taken[candidate] = true
          moves[#moves + 1] = { old = doc.name, new = candidate }
        end
      end
    end
    if #moves == 0 then
      editor.flashNotification("No unused resources found")
      return
    end
    if not editor.confirm("Move " .. #moves .. " unused file(s) to '" .. folder .. "'? (recoverable from the trash folder)") then
      return
    end
    for _, m in ipairs(moves) do
      space.writeDocument(m.new, space.readDocument(m.old))
      space.deleteDocument(m.old)
    end
    editor.flashNotification("Trashed " .. #moves .. " unused file(s)")
  end
}
```
