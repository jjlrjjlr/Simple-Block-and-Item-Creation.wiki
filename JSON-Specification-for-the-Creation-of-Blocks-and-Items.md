## Values common to both items and blocks

```
"type": <string>
```
`type` is a string that represents the block/item type the file is meant to represent, this is a required field that must equal one of the following:

- `simple_block` - A very basic block that has no functionality. Primarily meant for decorative purposes.
- `simple_item` - A simple item with no special functionality.

---

```
"id": <string>
```
`id` is a string that represents the block/item id that this file is meant to represent. The id can be any valid string so long as it isn't left empty (i.e. `""` is not valid).

---

```
"display": {
	"model": <string>,
	"textures": {
		"example": <string>
	}
}
```
`display` holds model and blockstate information. This isn't required for blocks or items to be registered in-game, though failure to supply this information will lead to untextured/unmodeled blocks/items.

`model` is a string that represents the parent model for the block/item. If this value is missing defaults will be used as follows, blocks will default to `minecraft:block/cube_all`, and items will default to `minecraft:item/generated`.

`textures` holds all texture values, this object is copied directly to the blocks/items model file. 

---

## Block specific values

```
"material": <string>
```
`material` is the material the block for the block. If this is left empty or missing entirely it will default to `wool`. Any vanilla or modded material is valid. A list of supported materials can be found here <>.

---

```
"lightlevel": <integer>
```
`lightlevel` is an integer used to set the amount of light given off by the represented block. If this value is missing the resulting block will not give off any light.

---

```
"hardness": <integer>
```
`hardness` is an integer used to set the hardness value of the resulting block. If this value is missing it will default to 0 (zero). A block with a hardness of 0 will break instantly. For reference here is a short list of hardness values for vanilla blocks:

- Obsidian : 50
- Ender Chest : 22
- Stone : 1.5
- Dirt : 0.5
- Glass : 0.3

---
```
"resistance": <float>
```
`resistance` is used to set blast resistance. This is not a required value. For a list of blast resistance values see <>.

---
```
"slipperiness": <float>
```
`slipperiness` is used to set how slippery the block is. This is not a required value.

---
```
"break_by_hand": <boolean>
```
`break_by_hand` is used to set whether or not a block can be broken by hand.

---
```
"velocity_multiplier": <float>
```
`velocity_multiplier`.

---
```
"block_item": {
	"is_fireproof": <boolean>,
	"max_count": <integer>,
	"max_damage": <integer>,
	"rarity": <string>,
	"food": {
		"hunger": <integer>,
		"saturation": <integer>,
		"is_meat": <boolean>,
		"is_always_edible": <boolean>,
		"is_snack": <boolean>,
		"effects": [
			{
				"effect_id": <string>,
				"duration": <integer>,
				"amplifier": <integer>,
				"is_ambient": <boolean>,
				"is_visible": <boolean>,
				"chance": <float>
			}
		]
	}
}
```
`block_item` contains all the item properties for the block being created. All valid item values can be used here.

`is_fireproof` sets whether or not the item can be destroyed by fire or lava. Defaults to false.

`max_count` sets the maximum this item can stack to in an inventory.

`max_damage` sets the maximum number of uses an item has.

`rarity` sets the rarity of the item. The rarity can be any one of:

- `uncommon`
- `common`
- `rare`
- `epic`

`food` contains all the properties necessary to make the item edible.

`hunger` sets the amount of hunger restored when this item is consumed. Defaults to 1.

`saturation` sets the amount if saturation restored when this item is consumed. Defaults to 1.

`is_meat` sets whether or not this item is meat. Defaults to false.

`is_always_edible` sets whether or not this item can be consumed while at full hunger. Defaults to false.

`is_snack`.

`effects` is a list of effect objects, each containing all the properties for the effect being applied, that the player is given when consuming the item. Multiple effects can be listed.

`effect_id` the string id for the effect being applied, can be any valid vanilla or modded effect (i.e. `slowness`).

`duration` the duration the effect lasts for in ticks (20 ticks is equal to one second). Defaults to 1.

`amplifier` the level for the applied effect with 0 (zero) being level 1.

`is_ambient`.

`is_visible` whether or not the effect is visible.

`chance` the chance of this effect being applied when the item is consumed. `0.0` being never and `1.0` being always (i.e. `0.25` would be a 25% chance of the effect being applied). Defaults to `1.0`.

