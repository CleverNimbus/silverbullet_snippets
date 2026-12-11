---
name: Library/CleverNimbus/Digests
tags: meta/library
description: Compact journal and inbox pages into newest-first digest pages, merging and replacing sections on re-runs.
---
Two incremental compaction commands for "many small pages" workflows. Both are safe to re-run: they merge existing digest sections and replace a section whose source page still exists, then delete the digested pages.

# Journal: Digest
Command **Journal: Digest** compacts every `Diary/Journal/<date>` page into `Diary/Journal/Digest`, newest first. Each day entry starts with its date as a heading, glued to its content; entries are separated by `---` with no blank lines. Empty paragraphs and headings with no content under them are dropped. Existing digest sections are merged in date order (re-running replaces a day whose journal page still exists), then the journal pages are deleted. Incremental: call it from time to time.

```space-lua
journal = journal or {}

local function lineIter(text) return (text .. "\n"):gmatch("([^\n]*)\n") end
local function rstrip(s) return (s:gsub("[%s]+$", "")) end

local function stripFrontmatter(text)
  local lines, started, inFm = {}, false, false
  for line in lineIter(text) do
    if not started then
      started = true
      if line:match("^%-%-%-%s*$") then inFm = true else table.insert(lines, line) end
    elseif inFm then
      if line:match("^%-%-%-%s*$") or line:match("^%.%.%.%s*$") then inFm = false end
    else
      table.insert(lines, line)
    end
  end
  return table.concat(lines, "\n")
end

-- Drop empty paragraphs: collapse blank-line runs, keep non-blank blocks
local function cleanBody(text)
  local blocks, cur = {}, {}
  for line in lineIter(text) do
    if line:match("^%s*$") then
      if #cur > 0 then table.insert(blocks, table.concat(cur, "\n")) ; cur = {} end
    else
      table.insert(cur, line)
    end
  end
  if #cur > 0 then table.insert(blocks, table.concat(cur, "\n")) end
  -- drop empty heading paragraphs: blocks that are nothing but a heading line
  local kept = {}
  for _, b in ipairs(blocks) do
    local onlyHeading = true
    for line in lineIter(b) do
      if not line:match("^#+%s") then onlyHeading = false break end
    end
    if not onlyHeading then table.insert(kept, b) end
  end
  return table.concat(kept, "\n\n")
end

-- opts.dryRun: build the digest text but write/delete nothing.
-- opts.confirm(n): called with the journal page count; false cancels.
function journal.compact(opts)
  local folder = "Diary/Journal/"
  local digestPage = "Diary/Journal Digest"

  local pages = {}
  for _, p in ipairs(space.listPages()) do
    local d = p.name:match("^" .. folder .. "(%d%d%d%d%-%d%d%-%d%d)$")
    if d then table.insert(pages, { name = p.name, date = d }) end
  end
  table.sort(pages, function(a, b) return a.date < b.date end)
  if #pages == 0 then return { migrated = 0 } end

  -- split an existing digest into sections keyed by their date line
  local sections, order, preamble = {}, {}, {}
  if space.pageExists(digestPage) then
    local cur
    for line in lineIter(space.readPage(digestPage)) do
      local d = line:match("^#+%s+(%d%d%d%d%-%d%d%-%d%d)%s*$")
      if d then
        cur = d
        if not sections[cur] then sections[cur] = {} ; table.insert(order, cur) end
      elseif cur then
        table.insert(sections[cur], line)
      else
        table.insert(preamble, line)
      end
    end
    -- drop a trailing "---" separator absorbed into a section body
    for _, d in ipairs(order) do sections[d] = rstrip(rstrip(table.concat(sections[d], "\n")):gsub("%-%-%-%s*$", "")) end
  end

  -- migrate: one section per date, empty paragraphs removed
  for _, p in ipairs(pages) do
    local body = cleanBody(stripFrontmatter(space.readPage(p.name)))
    if not sections[p.date] then table.insert(order, p.date) end
    sections[p.date] = body
  end
  table.sort(order, function(a, b) return a > b end)

  local entries = {}
  for _, d in ipairs(order) do
    if sections[d] ~= "" then entries[#entries + 1] = "# " .. d .. "\n" .. sections[d]
    else entries[#entries + 1] = "# " .. d end
  end
  local text = table.concat(entries, "\n---\n")
  local pre = rstrip(table.concat(preamble, "\n"))
  if pre ~= "" then text = pre .. "\n\n" .. text end
  text = text .. "\n"

  if opts and opts.dryRun then return { migrated = #pages, digest = text } end
  if opts and opts.confirm and not opts.confirm(#pages) then return { migrated = 0, cancelled = true } end

  space.writePage(digestPage, text)
  for _, p in ipairs(pages) do space.deletePage(p.name) end
  return { migrated = #pages, digest = text }
end

command.define {
  name = "Journal: Digest",
  run = function()
    local res = journal.compact {
      confirm = function(n)
        return editor.confirm("Compact " .. n .. " journal pages into Diary/Journal/Digest?")
      end,
    }
    if res.cancelled then return end
    if res.migrated == 0 then
      editor.flashNotification("No journal pages to compact")
      return
    end
    if editor.getCurrentPage():match("^Diary/Journal/") then editor.navigate("Diary/Journal/Digest") end
    editor.flashNotification(res.migrated .. " journal entries compacted into Diary/Journal/Digest")
  end
}
```

# Inbox: Digest
Command **Inbox: Digest** compacts every `Diary/Inbox/*` page into `Diary/Inbox/Digest`, newest first (by the capture stamp in the page name, falling back to last modified). Each entry starts with a heading carrying the page name, glued to its content; entries are separated by `---` with no blank lines. Empty paragraphs and headings with no content under them are dropped; empty inbox pages produce no paragraph and are kept as-is. Existing digest sections are merged (re-running replaces a section whose inbox page still exists), then the digested inbox pages are deleted. Incremental: call it from time to time.

```space-lua
-- shortcut: helpers duplicated from the Journal Digest chunk (locals don't cross space-lua blocks); unify if both change
inbox = inbox or {}

local function lineIter(text) return (text .. "\n"):gmatch("([^\n]*)\n") end
local function rstrip(s) return (s:gsub("[%s]+$", "")) end

local function stripFrontmatter(text)
  local lines, started, inFm = {}, false, false
  for line in lineIter(text) do
    if not started then
      started = true
      if line:match("^%-%-%-%s*$") then inFm = true else table.insert(lines, line) end
    elseif inFm then
      if line:match("^%-%-%-%s*$") or line:match("^%.%.%.%s*$") then inFm = false end
    else
      table.insert(lines, line)
    end
  end
  return table.concat(lines, "\n")
end

-- Drop empty paragraphs: collapse blank-line runs, keep non-blank blocks
local function cleanBody(text)
  local blocks, cur = {}, {}
  for line in lineIter(text) do
    if line:match("^%s*$") then
      if #cur > 0 then table.insert(blocks, table.concat(cur, "\n")) ; cur = {} end
    else
      table.insert(cur, line)
    end
  end
  if #cur > 0 then table.insert(blocks, table.concat(cur, "\n")) end
  local kept = {}
  for _, b in ipairs(blocks) do
    local onlyHeading = true
    for line in lineIter(b) do
      if not line:match("^#+%s") then onlyHeading = false break end
    end
    if not onlyHeading then table.insert(kept, b) end
  end
  return table.concat(kept, "\n\n")
end

-- Sort key from the page-name capture stamp (yymmdd[_-]hhmmss); falls back to lastModified digits
local function sortKey(name, lastModified)
  local a, b = name:match("^Diary/Inbox/(%d%d%d%d%d%d)[_%-](%d%d%d%d%d%d)")
  if a then return "20" .. a .. b end
  return ((lastModified or ""):gsub("%D", "")):sub(1, 14)
end

-- Same key for a digest heading, so old sections keep their date when merged
local function keyDate(k)
  local a, b = k:match("^(%d%d%d%d%d%d)[_%-](%d%d%d%d%d%d)")
  if not a then return "0" end
  return "20" .. a .. b
end

-- opts.dryRun: build the digest text but write/delete nothing.
-- opts.confirm(n): called with the digested inbox page count; false cancels.
function inbox.compact(opts)
  local folder = "Diary/Inbox/"
  local digestPage = "Diary/Inbox Digest"

  local pages = {}
  for _, p in ipairs(space.listPages()) do
    local leaf = p.name:match("^" .. folder .. "(.+)$")
    if leaf and p.name ~= digestPage then
      table.insert(pages, { name = p.name, leaf = leaf, key = sortKey(p.name, p.lastModified) })
    end
  end
  if #pages == 0 then return { migrated = 0 } end
  table.sort(pages, function(a, b) return a.key > b.key end)

  -- split an existing digest into sections keyed by their capture-stamp heading
  local sections, order, preamble = {}, {}, {}
  if space.pageExists(digestPage) then
    local cur
    for line in lineIter(space.readPage(digestPage)) do
      local h = line:match("^#+%s+(%d%d%d%d%d%d[_%-]%d%d%d%d%d%d.-)%s*$")
      if h then
        cur = h
        if not sections[cur] then sections[cur] = {} ; table.insert(order, cur) end
      elseif cur then
        table.insert(sections[cur], line)
      else
        table.insert(preamble, line)
      end
    end
    -- drop a trailing "---" separator absorbed into a section body
    for _, k in ipairs(order) do sections[k] = rstrip(rstrip(table.concat(sections[k], "\n")):gsub("%-%-%-%s*$", "")) end
  end

  -- migrate: one section per page, empty paragraphs removed; empty pages produce nothing and are kept
  local migrated, skipped = 0, 0
  for _, p in ipairs(pages) do
    local body = cleanBody(stripFrontmatter(space.readPage(p.name)))
    if body == "" then
      skipped = skipped + 1
    else
      if not sections[p.leaf] then table.insert(order, p.leaf) end
      sections[p.leaf] = body
      p.migrate = true
      migrated = migrated + 1
    end
  end
  table.sort(order, function(a, b) return keyDate(a) > keyDate(b) end)

  local entries = {}
  for _, k in ipairs(order) do
    if sections[k] ~= "" then entries[#entries + 1] = "# " .. k .. "\n" .. sections[k] end
  end
  local text = table.concat(entries, "\n---\n")
  local pre = rstrip(table.concat(preamble, "\n"))
  if pre ~= "" then text = pre .. "\n\n" .. text end
  text = text .. "\n"

  if opts and opts.dryRun then return { migrated = migrated, skipped = skipped, digest = text } end
  if opts and opts.confirm and not opts.confirm(migrated) then return { migrated = 0, cancelled = true } end

  space.writePage(digestPage, text)
  for _, p in ipairs(pages) do
    if p.migrate then space.deletePage(p.name) end
  end
  return { migrated = migrated, skipped = skipped, digest = text }
end

command.define {
  name = "Inbox: Digest",
  run = function()
    local res = inbox.compact {
      confirm = function(n)
        return editor.confirm("Compact " .. n .. " inbox pages into Diary/Inbox/Digest?")
      end,
    }
    if res.cancelled then return end
    if res.migrated == 0 then
      editor.flashNotification("No inbox pages to compact")
      return
    end
    if editor.getCurrentPage():match("^Diary/Inbox/") then editor.navigate("Diary/Inbox/Digest") end
    local msg = res.migrated .. " inbox entries compacted into Diary/Inbox/Digest"
    if res.skipped > 0 then msg = msg .. " (" .. res.skipped .. " empty kept)" end
    editor.flashNotification(msg)
  end
}
```
