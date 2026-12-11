---
name: Library/CleverNimbus/Inventory
tags: meta/library
description: Cached parent-breadcrumb helper for inventory items organized by area, container, shelf and box.
---
`parent_breadcrumb(ref)` returns the name of the top-most parent (the *area*) of an inventory item, given its `ref`. Items are expected to be tagged items with a `container_type` of `area`, `container`, `shelf` or `box`, a `name`, and a `parent` field pointing at the `ref` of the containing item. The hierarchy walk is cached, so repeated calls on the same page are cheap.

Typical use in a template that renders an item together with its breadcrumb:

```markdown
${parent_breadcrumb(it.ref)}
```

Change the `container_type` list in the query to match your own inventory schema.

```space-lua
local itemsByRef = {}
local breadcrumbCache = {}
local itemsInitialized = false

function parent_breadcrumb(p_ref)
    if not itemsInitialized then
      local theItems = query[[
        from item = index.items()
        where table.includes({"area", "container", "shelf", "box"}, item.container_type)
        select item
      ]]
      for item in theItems do
        itemsByRef[item.ref] = item
        itemsInitialized = true
      end
    end
    if breadcrumbCache[p_ref] then
        return breadcrumbCache[p_ref]
    end
    local result = {
        area = "MISSING",
        container = "MISSING",
        shelf = "",
        box = ""
    }
    local item = itemsByRef[p_ref]
    while item do
        result[item.container_type] = item.name
        item = itemsByRef[item.parent]
    end
    breadcrumbCache[p_ref] = result
    return result.area
end
```
