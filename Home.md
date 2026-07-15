# Banner Styles
Much of the message banner can be customized, and they are registered via banner styles that are found inside `assets/<namespace>/smb_styles/[banner_style].json`. 

You can view all possible values for the banner style [here](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/default.json).

You may also modify existing text of a banner style by editing the [lang file](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/lang/en_us.json).
# Triggers
Likewise, triggers run from the server and chooses a specific banner style from the client to use.

* Campfires uses the [campfire_lit.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/campfire_lit.json) banner style
* Bosses uses the [entity_felled.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/entity_felled.json) banner style
* Special bosses like the Ender Dragon uses the [dragon_felled.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/dragon_felled.json) banner style

You can toggle each banner style from the client config. 

## Custom entity felled triggers
You can also customize which entities and what banner style they should use. These are found inside `data/<namespace>/smb_entities/[arbitrary_name].json`. 

* [targets] - List of entities where the banner should appear
* [apotheosis_rarities] - List of apotheosis entity rarities (Requires Apotheosis mod)
* [style] - Resource name of the banner style
* [priority] (default: 0) - Priority order over other entity felled triggers
* [killer] (default: false) - Should the message appear to only the killer of entity. Overrides dimension & radius.
* [dimension] (default: false) - Should the message appear to all players in a dimension. Overrides radius.
* [radius] (default: 32)- The range of which players can see the entity banner from the entity's death position.

Here are the built-in entity triggers:
* [bosses.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/data/souls_message_banners/smb_entities/bosses.json)
* [ender_dragon.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/data/souls_message_banners/smb_entities/ender_dragon.json)
* [wither.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/data/souls_message_banners/smb_entities/wither.json)

(tip: if you have the Field Guide mod, you may use the #fieldguide:bosses tag to include more modded bosses)
You can leave values empty to use default.

### Targets
Targets can either be an entity id, entity type tag, or regex. Here are some examples:
* `minecraft:ender_dragon` - An entity id
* `#forge:bosses` - Entity type tag
* `minecraft:.*` - Regex to select all `minecraft` namespace entities
* `.*` - Regex to select all entities

### Apotheosis support
You can make a message banner appear only if an entity has an apotheosis rarity; in other words, apotheosis bosses.

This example will show a custom banner to all entities with uncommon rarity.
```
{
	"targets": [".*"],
	"apotheosis_rarities": [
		"apotheosis:uncommon"
	],
	"message": {
		"translate": "UNCOMMON RARITY KILLED"
	},
	"style": "souls_message_banners:apotheosis_felled"
}
```

While there are limited triggers, you can send message banners to players via commands or kubejs methods.

`/souls_message_banners [text] [banner_style_id]`

`MessageBannerAPI.send(player, "text", "souls_message_banners:default")`