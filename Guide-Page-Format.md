# Guide Page Format

Guide pages are all written in a subset of markdown.

*(Most of this page needs filling out, however here is a list of basic tags)*

## Simple single tags
Every tag has is in the form &lt;name arguments/&gt; - where the name is the tag name, and the ending '/' signifies that this tag is by itself. Some tags also have arguments in the form of "key-value pairs", for example:

```xml
"level"="42"
```

### New Page
&lt;new_page/&gt; will move the content after it to the next page.

### Links
These will make a link to another guide book page, using the title and icon from that linked page. Alternatively you can make a link to an ItemStack or Statement even if they don't have an existing guide book page.
For example:

```xml
<link to="buildcraftunofficial:config/json_insn_format"/>
```

will result in:

- [[JSON Instruction Format]]

or:

```xml
<link to="minecraft:iron_ingot" type="item_stack"/>
```

will result in:

- [Iron Ingot](https://minecraft.wiki/w/Iron_Ingot)

### Chapters
&lt;chapter/&gt; will create a "chapter heading", that's displayed in the chapter list as a coloured heading. It has one possible argument: "level", which must be an integer that's 0 or greater. Alternatively you can use multiple hash symbols (#) just like normal markdown format to create headings. The number of #'s (minus one) equals the level of the heading.
For example:

```xml
 ### Level 3 chapter
<chapter name="Another level 3 chapter" level="2"/>
```

will result in:
#### Level 3 chapter

#### Another level 3 chapter

## Simple double tags
All of these must surround some content: and they must have both a starting tag &lt;italic&gt; and an ending tag &lt;/italic&gt;
They all affect the contained text between the starting and end tags.

- *italic*
- **bold**
- <ins>underlined</ins>
- ~~strikethrough~~
- red
- black
- dark_blue
- dark_green
- dark_aqua
- dark_red
- dark_purple
- gold
- gray
- dark_gray
- blue
- green (green)
- aqua (aqua)
- light_purple
- yellow (yellow)
- white (white)

It is not a good idea to use green, aqua, yellow, or white because it is generally very difficult to see any of those colours on the page.

## Toggled tags
All of the following tags are option based, and can be enabled or disabled by the player.

### Lore
If the "Show Lore [ ]" box is ticked then everything in the &lt;no_lore&gt; tag will be hidden, otherwise everything in the &lt;lore&gt; tag will be hidden.

The lore tag should be used to show "in-game" guide information, narrated from the perspective of the player. (As if they were actively researching how everything worked). The inverse is for a more formal, wikipedia-like tone used to convey the information, pure and simple.

This is enabled by default in-game, and always disabled in exports.

### Hints
If the "Show Hints [ ]" box is ticked then everything in the &lt;no_hint&gt; tag will be hidden, otherwise everything in the &lt;hint&gt; tag will be hidden.

The hint tag should be used to show extra "hints" that the described thing can be used for, or different ways of using it in combinations with other blocks/items. Essentially this is for "recommended usages" of different things. (As working this out is part of the fun it is not required. As such this is disabled by default, but toggle-able in-game and planned to be toggle-able when exported.

### Detail
If the "display.guideBookEnableDetail" configuration option is set to "true" then everything in the &lt;no_detail&gt; tag will be hidden, otherwise everything in the &lt;detail&gt; tag will be hidden.

The detail tag should be used to show all of the numbers used when calculating various things, like pipe flow rate, extraction rate, pulse rate, etc.

This is disabled by default, but toggle-able in-game and planned to be toggle-able when exported.

## Misc
### Recipe (singular)
This tag shows the first recipe found for the given item stack. For example:

```xml
<recipe stack="buildcraftunofficial:gear_stone"/>
```

**Recipe**

<table>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Stone Crafting Materials</sub></td><td align="center" width="40" height="40"></td></tr>
<tr><td align="center" width="40" height="40"><sub>Stone Crafting Materials</sub></td><td align="center" width="40" height="40"><sub>Wooden Gears</sub></td><td align="center" width="40" height="40"><sub>Stone Crafting Materials</sub></td></tr>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Stone Crafting Materials</sub></td><td align="center" width="40" height="40"></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_stone.png" width="40" height="40" alt="Stone Gear" title="Stone Gear"> **Stone Gear**

<sub>Ingredients: _Stone Crafting Materials_ (any) · _Wooden Gears_ (any)</sub>

You can also pin one specific recipe by its registry id with the `id` attribute. Use this when matching by item stack can't single out the recipe you want — for example a crafting recipe whose output carries data components (a specific gate variant), which the component-aware output match won't surface from a bare item stack:

```xml
<recipe id="buildcraftunofficial:gate_basic"/>
```

<table>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Brick</sub></td><td align="center" width="40" height="40"></td></tr>
<tr><td align="center" width="40" height="40"><sub>Brick</sub></td><td align="center" width="40" height="40"><sub>Redstone</sub></td><td align="center" width="40" height="40"><sub>Brick</sub></td></tr>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Cobblestone</sub></td><td align="center" width="40" height="40"></td></tr>
</table>

→ **Gate**

<sub>Ingredients: [Brick](https://minecraft.wiki/w/Brick) · [Redstone](https://minecraft.wiki/w/Redstone) · [Cobblestone](https://minecraft.wiki/w/Cobblestone)</sub>

Add `type="assembling"` to pin an Assembly Table recipe instead, looked up by its registry name (rather than a crafting recipe's id). This lets a page interleave a gate's crafting and assembly recipes in a deliberate order:

```xml
<recipe id="gate-and-IRON-NO_MODIFIER" type="assembling"/>
```

### Recipe cycle
`recipe_cycle` folds a family of near-identical recipes into a single panel that cycles through them in lock-step — the inputs, output and (for assembly) the MJ cost all advance to the next recipe together. Use it to collapse, say, a gate's AND and OR variants, or a whole set of swap recipes, into one compact animated entry instead of many. Select the recipes with `match` — a substring tested against each recipe's id (or, with `type="assembling"`, its registry name). Below, one panel cycles the Iron Gate's AND and OR assembly recipes (`match="-IRON-NO_MODIFIER"` selects both):

```xml
<recipe_cycle type="assembling" match="-IRON-NO_MODIFIER"/>
```

### Recipes
This tag shows all recipes for the given item stack. For example:

```xml
<recipes stack="buildcraftunofficial:gear_wood">
```

**Recipe**

<table>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Wooden Rods</sub></td><td align="center" width="40" height="40"></td></tr>
<tr><td align="center" width="40" height="40"><sub>Wooden Rods</sub></td><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Wooden Rods</sub></td></tr>
<tr><td align="center" width="40" height="40"></td><td align="center" width="40" height="40"><sub>Wooden Rods</sub></td><td align="center" width="40" height="40"></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/gear_wood.png" width="40" height="40" alt="Wood Gear" title="Wood Gear"> **Wood Gear**

<sub>Ingredients: _Wooden Rods_ (any)</sub>

### Usages
Similar to recipes, this shows all usages for the given item stack. For example:

```xml
<usages stack="buildcraftunofficial:engine_redstone">
```

### Recipes and usages
This effectively combines the above two tags into one, for example:

```xml
<recipes_usages stack="buildcraftunofficial:pipe_structure">
```

**Crafting**

<table>
<tr><td align="center" width="40" height="40"><sub>Normal Cobblestones</sub></td><td align="center" width="40" height="40"><sub>Gravel</sub></td><td align="center" width="40" height="40"><sub>Normal Cobblestones</sub></td></tr>
</table>

→ <img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/pipes/structure.png" width="40" height="40" alt="Cobblestone Structure Pipe" title="Cobblestone Structure Pipe"> **Cobblestone Structure Pipe** ×8

<sub>Ingredients: _Normal Cobblestones_ (any) · [Gravel](https://minecraft.wiki/w/Gravel)</sub>

**Used to craft:** [[Pipe Plug]], [[Pipe Power Adaptor]]

### Group
This shows groups appropriate for the given item, statement, etc.

### Images
This shows an image. There are 3 arguments:
* src: The source location for the image.
* width: The width that the image will be shown with. Defaults to the width of the source image (however this might not be what you want)
* height: The height that the image will be shown with.

For example:

```xml
<image src="buildcraftunofficial:item/wrench" width="64" height="64"/>
```

<img src="https://raw.githubusercontent.com/legoj15/BuildCraft/main/src/main/resources/assets/buildcraftunofficial/textures/item/wrench.png" width="64" height="64" alt="image">

<!-- generated by scripts/guide-to-wiki.py; hand edits are overwritten -->
