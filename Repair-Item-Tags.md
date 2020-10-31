**artifact_repair_items.json** is the tag for any item that can repair an artifact. By default, this is the vanilla experience bottle.

**metal_weapon_repair_items.json** is the tag for any item that can repair (metal) melee weapons. By default, this is iron ingots and steel ingots.

**metal_armor_repair_items.json** is the tag for any item that can repair metal armors. By default, this is iron ingots and steel ingots.

**non_metal_armor_repair_items.json** is the tag for any item that can repair non-metal armors. By default, this is leather.

To overwrite or add to these tags, create a datapack that has the path dungeons_gear/tags/items. In that items folder, create any JSON files with an identical name to the tag you want to overwrite or add to. Inside each JSON file at the top, put "replace:true" if you want to overwrite the tag completely, or "replace:false" if you just want to add items to the tag.