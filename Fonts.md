# Fonts Module

The Fonts module (`RGXFonts`) is the largest subsystem in RGX-Framework, providing font registration, querying, application, style management, dropdown generation, and live preview across 14 source files.

---

## File Layout

| File | Purpose |
|---|---|
| `definitions.lua` | Font definition table (36 built-ins), `unavailableFonts` blocklist (10 entries), module table creation |
| `init.lua` | Module bootstrap, `RegisterModule()` call |
| `registry.lua` | `Register`, `RegisterAddonFont`, `RegisterFontPack`, `RegisterBuiltInFonts` |
| `query.lua` | `GetPath`, `Get`, `GetFont`, `List`, `ListAvailable`, `FindByPath`, `ResolveName` |
| `defaults.lua` | `SetDefault`, `GetDefault`, `SetDefaultSize`, `SetDefaultFlags` |
| `apply.lua` | `Apply`, `Quick`, `ApplyChildren`, `CreateString`, `FromTemplate` |
| `normalize.lua` | `SplitFlags`, `NormalizeFlags`, `DescribeFlags`, `NormalizeColorValue`, `NormalizeShadowOffset` |
| `styles.lua` | `NormalizeStyle`, `CreateStyle`, `GetStyle`, `ApplyStyle`, `ApplyStyleMap` |
| `grouping.lua` | `GetGroupedFonts`, `BuildGroupedFontItems`, `GetCategoryLabel` |
| `dropdowns.lua` | `CreateFontDropdown`, `CreateSimpleFontSelector` |
| `controls.lua` | `CreateFontSettingControl`, `AttachFontSelector`, `GetOptionValues` |
| `menuitems.lua` | `CreateFontMenuItems`, `CreateFlagMenuItems`, `CreateSizeMenuItems`, `CreateStyleMenuItems` |
| `selectors.lua` | `CreateStyleSelector`, `AttachStyleSelector`, `CreateStyleEditorFrame` |
| `preview.lua` | `CreateTestFrame`, `ToggleTestFrame`, `_GetPreviewSample`, `_ApplyPreviewSelection` |

---

## Font Definitions

### Built-in Fonts (36)

All built-in fonts are defined in `definitions.lua` as an array of tables:

```lua
{
    name    = "Inter-Regular",       -- canonical name used in all API calls
    path    = "Interface\\AddOns\\RGX-Framework\\fonts\\Inter-Regular.ttf",
    flags   = "",                     -- default flags
    size    = 12,                     -- default size
    category = "Inter",              -- grouping category
    locale  = "",                     -- optional locale restriction
}
```

### Font Categories

Built-in fonts are organized into these categories:

| Category | Fonts |
|---|---|
| Inter | Inter-Regular, Inter-Bold, Inter-Italic, Inter-BoldItalic, Inter-Light, Inter-Medium, Inter-SemiBold |
| Nunito | Nunito-Regular, Nunito-Bold, Nunito-Italic, Nunito-BoldItalic, Nunito-Light, Nunito-SemiBold |
| Poppins | Poppins-Regular, Poppins-Bold, Poppins-Italic, Poppins-BoldItalic, Poppins-Light, Poppins-SemiBold |
| Raleway | Raleway-Regular, Raleway-Bold, Raleway-Italic, Raleway-BoldItalic, Raleway-Light, Raleway-SemiBold |
| Montserrat | Montserrat-Regular, Montserrat-Bold |
| Merriweather | Merriweather-Regular, Merriweather-Bold |
| Cinzel | Cinzel-Regular |
| Audiowide | Audiowide-Regular |
| Orbitron | Orbitron-Regular |
| Oswald | Oswald-Regular |
| Playfair Display | PlayfairDisplay-Regular, PlayfairDisplay-Bold |
| WoW Defaults | GameFontNormal, GameFontHighlight, GameFontDisable, GameFontNormalHuge, GameFontNormalLarge, GameFontNormalSmall, GameFontNormalSmall2, FrizQuad |

### Unavailable Fonts (Blocklist)

These 10 fonts are registered but **blocked from selection** in dropdowns:

```lua
unavailableFonts = {
    "Audiowide-Regular",
    "Cinzel-Regular",
    "Merriweather-Regular",
    "Merriweather-Bold",
    "Montserrat-Regular",
    "Montserrat-Bold",
    "Orbitron-Regular",
    "Oswald-Regular",
    "PlayfairDisplay-Regular",
    "PlayfairDisplay-Bold",
}
```

They appear in `Fonts:List()` but are excluded from `Fonts:ListAvailable()` and all dropdown/menu item generators. `Fonts:GetPath()` and `Fonts:Get()` still return their data — they can be applied programmatically if needed.

---

## Registry API

### `Fonts:Register(name, path, opts)`

Register a custom font.

```lua
Fonts:Register("MyCustomFont", "Interface\\AddOns\\MyAddon\\fonts\\custom.ttf", {
    flags = "OUTLINE",
    size = 14,
    category = "Custom",
    locale = "",
})
```

**Behavior:**
- Stores in `Fonts._fonts[name]`
- Invalidates `_groupedFontsCache` and `_availableListCache`
- Warns and overwrites if font already registered

### `Fonts:RegisterAddonFont(addonName, fontFile, opts)`

Shorthand for addon-bundled fonts. Constructs the path automatically:

```lua
Fonts:RegisterAddonFont("MyAddon", "fonts\\header.ttf", { category = "MyAddon" })
-- → path = "Interface\\AddOns\\MyAddon\\fonts\\header.ttf"
```

### `Fonts:RegisterFontPack(addonName, files, opts)`

Register multiple fonts from one addon:

```lua
Fonts:RegisterFontPack("MyAddon", {
    "fonts\\regular.ttf",
    "fonts\\bold.ttf",
    "fonts\\italic.ttf",
}, { category = "MyAddon" })
```

Font names are derived from the filename (without extension).

### `Fonts:RegisterBuiltInFonts()`

Iterates the `definitions` table and registers each. Called automatically during module init. You should not need to call this manually.

---

## Query API

### `Fonts:GetPath(name)` → `string|nil`

Returns the file path for a registered font:

```lua
local path = Fonts:GetPath("Inter-Regular")
-- → "Interface\AddOns\RGX-Framework\fonts\Inter-Regular.ttf"
```

### `Fonts:Get(name)` → `table|nil`

Returns the full definition table:

```lua
local def = Fonts:Get("Inter-Regular")
-- → { name = "Inter-Regular", path = "...", flags = "", size = 12, category = "Inter", locale = "" }
```

### `Fonts:GetFont(name, size, flags)` → `path, size, flags`

Returns the tuple needed for `FontString:SetFont()`. Falls back to the default font if the requested name is not found:

```lua
local path, size, flags = Fonts:GetFont("Inter-Bold", 16, "OUTLINE")
myFontString:SetFont(path, size, flags)
```

### `Fonts:List()` → `table`

Returns an array of **all** registered font names, including unavailable ones. Order is registration order.

### `Fonts:ListAvailable()` → `table`

Returns an array of font names **excluding** those in `unavailableFonts`. This is the list used by dropdowns and menu items. Result is cached in `_availableListCache` and invalidated on `Register()`.

### `Fonts:FindByPath(path)` → `string|nil`

Reverse lookup: find a font name by its file path.

```lua
local name = Fonts:FindByPath("Interface\\AddOns\\RGX-Framework\\fonts\\Inter-Bold.ttf")
-- → "Inter-Bold"
```

### `Fonts:ResolveName(input)` → `string|nil`

Attempts to resolve a name or path to a canonical font name. Checks direct name first, then path lookup.

---

## Defaults API

### Default Values

| Setting | Value |
|---|---|
| Default font | `"Inter-Regular"` |
| Default size | `12` |
| Default flags | `""` |

### `Fonts:SetDefault(name)`

Set the global default font. Must be a registered font name:

```lua
Fonts:SetDefault("Inter-Bold")
```

### `Fonts:GetDefault()` → `string`

Returns the current default font name.

### `Fonts:SetDefaultSize(size)`

Set the global default size. Clamped to `[6, 72]`:

```lua
Fonts:SetDefaultSize(14)
```

### `Fonts:SetDefaultFlags(flags)`

Set the global default flags:

```lua
Fonts:SetDefaultFlags("OUTLINE")
```

---

## Apply API

### `Fonts:Apply(fontString, name, size, flags)` → `bool`

Apply a font to a FontString:

```lua
local success = Fonts:Apply(myText, "Inter-Bold", 16, "OUTLINE")
```

Returns `false` if the font is not found (and applies the default font instead).

### `Fonts:Quick(fontString)` → `bool`

Apply the current default font/size/flags:

```lua
Fonts:Quick(myText)
```

### `Fonts:ApplyChildren(parent, name, size, flags)`

Apply a font to **all** FontString children of a frame:

```lua
Fonts:ApplyChildren(myFrame, "Inter-Regular", 11, "")
```

### `Fonts:CreateString(parent, name, size, flags, text)` → `FontString`

Create a new FontString with font applied:

```lua
local fs = Fonts:CreateString(myFrame, "Inter-Bold", 14, "OUTLINE", "Hello World")
```

### `Fonts:FromTemplate(fontString, template, overrides)` → `bool`

Apply a preset style template:

| Template | Size | Flags | Notes |
|---|---|---|---|
| `"header"` | 24 | `"THICKOUTLINE"` | Top-level headers |
| `"title"` | 18 | `"OUTLINE"` | Section titles |
| `"subtitle"` | 14 | `""` | Subsection headers |
| `"body"` | 12 | `""` | Body text |
| `"small"` | 10 | `""` | Small text |
| `"caption"` | 9 | `"MONOCHROME"` | Captions, footnotes |
| `"custom"` | 12 | `""` | No-op base; requires overrides |

```lua
Fonts:FromTemplate(titleText, "title")
Fonts:FromTemplate(bodyText, "body", { size = 13, flags = "OUTLINE", color = {1,1,1,1} })
```

`overrides = { size, flags, color, shadow }`. `color` is passed through `NormalizeColorValue`.

---

## Flag Helpers

### `Fonts:SplitFlags(flags)` → `table`

```lua
local parts = Fonts:SplitFlags("OUTLINE, MONOCHROME")
-- → {"OUTLINE", "MONOCHROME"}
```

Handles commas, spaces, and trims each part.

### `Fonts:NormalizeFlags(flags)` → `string`

```lua
Fonts:NormalizeFlags("  monochrome , OUTLINE  ")
-- → "MONOCHROME,OUTLINE"
```

Trims, deduplicates, sorts alphabetically, joins with commas.

### `Fonts:DescribeFlags(flags)` → `string`

```lua
Fonts:DescribeFlags("OUTLINE,MONOCHROME")
-- → "Outline, Monochrome"
```

Human-readable flag description.

### Valid Flag Values

| Flag | WoW Constant |
|---|---|
| `""` | None |
| `"OUTLINE"` | Thin outline |
| `"THICKOUTLINE"` | Thick outline |
| `"MONOCHROME"` | Monochrome rendering |
| `"OUTLINE,MONOCHROME"` | Combined outline + monochrome |

---

## Normalize Helpers

### `Fonts:NormalizeColorValue(val)` → `r, g, b, a`

Accepts any of these formats:

```lua
-- ColorMixin
Fonts:NormalizeColorValue(CreateColor(1, 0, 0, 1))

-- Table {r, g, b, a}
Fonts:NormalizeColorValue({1, 0, 0, 1})

-- Hex string
Fonts:NormalizeColorValue("ff0000")
Fonts:NormalizeColorValue("#ff0000")
Fonts:NormalizeColorValue("ffff0000")
```

### `Fonts:NormalizeShadowOffset(val)` → `x, y`

```lua
-- Single number (both x and y)
Fonts:NormalizeShadowOffset(2)       -- → 2, 2

-- Array
Fonts:NormalizeShadowOffset({2, 1})  -- → 2, 1

-- Named keys
Fonts:NormalizeShadowOffset({x=2, y=1}) -- → 2, 1
```

---

## Styles

Styles are named presets combining font, size, flags, color, and shadow into a single reusable configuration.

### `Fonts:CreateStyle(name, opts)`

```lua
Fonts:CreateStyle("MyHeader", {
    font = "Inter-Bold",
    size = 18,
    flags = "OUTLINE",
    color = {1, 0.9, 0.2, 1},
    shadow = { offset = {1, -1}, color = {0, 0, 0, 0.8} },
})
```

### `Fonts:GetStyle(name)` → `table|nil`

```lua
local style = Fonts:GetStyle("MyHeader")
```

### `Fonts:ApplyStyle(fontString, styleName)` → `bool`

```lua
Fonts:ApplyStyle(myText, "MyHeader")
```

Returns `false` if the style is not found.

### `Fonts:ApplyStyleMap(fontString, styleMap, key)` → `bool`

Apply a style from a map by key. Useful when you have a table of styles and want to pick one dynamically:

```lua
Fonts:ApplyStyleMap(myText, {
    header = { font = "Inter-Bold", size = 18, flags = "OUTLINE" },
    body = { font = "Inter-Regular", size = 12 },
}, "header")
```

### `Fonts:NormalizeStyle(style)` → `table`

Fill in defaults for a partial style table:

```lua
local full = Fonts:NormalizeStyle({ font = "Inter-Bold" })
-- → { font = "Inter-Bold", size = 12, flags = "", color = {1,1,1,1}, shadow = nil }
```

---

## Grouping

### `Fonts:GetGroupedFonts()` → `table`

Returns fonts organized by category:

```lua
local groups = Fonts:GetGroupedFonts()
-- → {
--     Inter = { "Inter-Regular", "Inter-Bold", ... },
--     Nunito = { "Nunito-Regular", "Nunito-Bold", ... },
--     ...
-- }
```

Cached in `_groupedFontsCache`. Invalidated on every `Register()` call.

### `Fonts:BuildGroupedFontItems(opts)` → `table`

Build nested menu items for dropdowns. Each group becomes a parent item; each font becomes a leaf item.

**Dual-schema items** are produced for compatibility with both RGX's `MenuUtil` system and legacy `UIDropDownMenu`:

```lua
local items = Fonts:BuildGroupedFontItems({ keepShownOnClick = true })

-- Each group item:
{
    text = "Inter",
    children = { ... },    -- RGX MenuUtil
    menuList = <same ref>, -- legacy UIDropDownMenu
    hasArrow = true,
    notCheckable = true,
}

-- Each leaf item:
{
    text = "Inter-Regular",
    value = "Inter-Regular",   -- RGX
    arg1 = "Inter-Regular",    -- legacy
    onClick = function() end,  -- RGX
    func = <same ref>,         -- legacy
    checked = function() ... end,
    keepShownOnClick = true,
}
```

Unavailable fonts are **excluded** from leaf items.

`opts = { keepShownOnClick = bool, onSelect = function(fontName) end }`.

### `Fonts:GetCategoryLabel(cat)` → `string`

Returns a human-friendly label for a category name. Falls back to the raw category string if no special mapping exists.

---

## Dropdowns & Controls

### `Fonts:CreateFontDropdown(parent, opts)` → `table`

Creates a full font selection dropdown using `CreateNestedDropdown` internally.

```lua
local holder = Fonts:CreateFontDropdown(parent, {
    title = "Select Font",
    onChange = function(fontName)
        print("Selected:", fontName)
    end,
})
```

The holder contains the dropdown, button, and text widgets. Selection is handled via the holder's `onChange` callback — `buildItems()` does **not** pass `onSelect` to `BuildGroupedFontItems`.

### `Fonts:CreateSimpleFontSelector(parent, opts)` → `table`

Simplified font selector without nested grouping. Fonts appear in a flat list.

### `Fonts:CreateFontSettingControl(parent, opts)` → `table`

Dropdown + reset button, bound to a saved variable:

```lua
local control = Fonts:CreateFontSettingControl(parent, {
    label = "Header Font",
    storage = MyAddonDB.profile,
    key = "fontFamily",
    onChange = function(fontName)
        -- triggered on change
    end,
})
-- Reads from storage[key], writes on selection, resets to default
```

### `Fonts:AttachFontSelector(dropdown, opts)`

Attach font selection behavior to an existing dropdown widget.

### `Fonts:GetOptionValues()` → `table`

Returns the flat array of available font names for dropdown population.

---

## Menu Items

### `Fonts:CreateFontMenuItems(opts)` → `table`

Delegates to `BuildGroupedFontItems(opts)`. Single source of truth for font menu item generation.

### `Fonts:CreateFlagMenuItems(current, onChange)` → `table`

Generate flag selection menu items:

```lua
local items = Fonts:CreateFlagMenuItems("OUTLINE", function(flags)
    print("Flags:", flags)
end)
-- → {
--     { text = "None",          value = "",                  checked = false, onClick = fn },
--     { text = "Outline",      value = "OUTLINE",           checked = true,  onClick = fn },
--     { text = "Thick Outline", value = "THICKOUTLINE",     checked = false, onClick = fn },
--     { text = "Monochrome",   value = "MONOCHROME",        checked = false, onClick = fn },
--     { text = "Outline + Mono", value = "OUTLINE,MONOCHROME", checked = false, onClick = fn },
-- }
```

### `Fonts:CreateSizeMenuItems(current, onChange)` → `table`

Generate size selection menu items (preset sizes from 8 to 24).

### `Fonts:CreateStyleMenuItems(current, onChange)` → `table`

Generate named style selection menu items from registered styles.

---

## Selectors

### `Fonts:CreateStyleSelector(parent, opts)` → `table`

Full style editor widget combining:

1. Font family dropdown
2. Size slider (6–72)
3. Flags menu
4. Live preview FontString

```lua
local selector = Fonts:CreateStyleSelector(parent, {
    value = { font = "Inter-Regular", size = 12, flags = "" },
    onChange = function(style)
        -- style.font, style.size, style.flags
    end,
})

selector:Refresh()           -- rebuild UI from current value
local val = selector:GetValue()  -- → { font, size, flags }
selector:SetValue({ font = "Inter-Bold", size = 16, flags = "OUTLINE" })
```

### `Fonts:AttachStyleSelector(dropdown, opts)`

Attach style selector behavior to an existing dropdown.

### `Fonts:CreateStyleEditorFrame(parent, opts)` → `Frame`

Full standalone style editor frame with all controls and preview.

---

## Preview

### `Fonts:CreateTestFrame()` → `Frame`

Creates a font preview/test frame displaying sample text in various registered fonts with size/flag options.

### `Fonts:ToggleTestFrame()`

Toggle the test frame visibility. Creates it on first call.

### Internal

- `_GetPreviewSample(fontName)` — returns sample text for a given font
- `_ApplyPreviewSelection(fontString, fontName, size, flags)` — apply preview selection to a FontString

---

## Caching

| Cache | Invalidation Trigger |
|---|---|
| `_groupedFontsCache` | Any `Register()` call |
| `_availableListCache` | Any `Register()` call |

Both caches are lazily rebuilt on next access after invalidation.

---

## Font Application Flow

```
Fonts:Apply(fontString, name, size, flags)
    │
    ├─ Fonts:GetFont(name, size, flags)
    │   ├─ Fonts:Get(name) → lookup _fonts[name]
    │   └─ Fallback → default font if name not found
    │
    └─ fontString:SetFont(path, size, flags)
```

```
Fonts:FromTemplate(fontString, template, overrides)
    │
    ├─ Lookup template preset (header/title/body/etc.)
    ├─ Apply overrides (size, flags, color)
    │   └─ NormalizeColorValue(color)
    │   └─ NormalizeShadowOffset(shadow.offset)
    │
    └─ Fonts:Apply(fontString, font, size, flags)
```

---

## Integration with Dropdowns Module

`CreateFontDropdown` and `BuildGroupedFontItems` use the [[Dropdowns]] module's `CreateNestedDropdown` internally. The font module provides the data (grouped items), and the dropdowns module provides the widget and rendering.

Key connection points:
- `Fonts:CreateFontDropdown(parent, opts)` → `Dropdowns:CreateNestedDropdown(parent, { items = fn, ... })`
- `Fonts:BuildGroupedFontItems(opts)` → `Dropdowns:CopyItem()` for each item
- `Fonts:CreateFontMenuItems(opts)` → same as `BuildGroupedFontItems`

---

## WoW Default Fonts

The 8 WoW default fonts are registered as special entries. They use WoW's built-in font paths and cannot be overridden:

| Name | Source |
|---|---|
| `GameFontNormal` | `GameFontNormal` template |
| `GameFontHighlight` | `GameFontHighlight` template |
| `GameFontDisable` | `GameFontDisable` template |
| `GameFontNormalHuge` | `GameFontNormalHuge` template |
| `GameFontNormalLarge` | `GameFontNormalLarge` template |
| `GameFontNormalSmall` | `GameFontNormalSmall` template |
| `GameFontNormalSmall2` | `GameFontNormalSmall2` template |
| `FrizQuad` | `Fonts\\FRIZQT__.TTF` |

These are always available and are never in the blocklist.
