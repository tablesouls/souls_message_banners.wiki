# Banner Styles
Much of the message banner can be customized, and they are registered via banner styles that are found inside `assets/<namespace>/smb_styles/[banner_style].json`. 

* Campfires uses the [campfire_lit.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/campfire_lit.json) banner style
* Bosses uses the [entity_felled.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/entity_felled.json) banner style
* Special bosses like the Ender Dragon uses the [dragon_felled.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/dragon_felled.json) banner style

You can view all possible values for the banner style [here](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/smb_styles/default.json).

You may also modify existing text of a banner style by editing the [lang file](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/assets/souls_message_banners/lang/en_us.json).

# Triggers
Likewise, triggers run from the server and chooses a specific banner style from the client to use.

Here is an example of the new trigger file:
```
{
  "type": "entity_died",
  "target_entities": [
    "minecraft:ender_dragon"
  ],
  "display_mode": "dimension",
  "style": "souls_message_banners:dragon_felled",
  "priority": 1
}
```

Here are more built-in triggers:
* [ender_dragon.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/data/souls_message_banners/smb_triggers/ender_dragon.json)
* [bosses.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/data/souls_message_banners/smb_triggers/bosses.json)
* [wither.json](https://github.com/tablesouls/souls_message_banners/blob/master/src/main/resources/data/souls_message_banners/smb_triggers/wither.json)

You can view all built in triggers [here](https://github.com/tablesouls/souls_message_banners/tree/master/src/main/resources/data/souls_message_banners/smb_triggers).

(tip: if you have the Field Guide mod, you may use the #fieldguide:bosses tag to include more modded bosses)

## Trigger Types
* `entity_died` - After an entity dies
* `entity_spawned` - After an entity spawns
* `player_died` - After a player dies
* `player_spawned` - After a player spawns
* `player_set_spawn` - After a player set a new spawn point
* `block_state_changed_on_interact` - After a block changes state when player has interacted with it
* `waystone_activation` - After a waystone has been activated
* `bonfire_lit` - After a bonfire has been lit
* `raid_status` - After a raid has ended

## Trigger Targets
Certain triggers utilize a specific list of targets, see below.
* `target_entities` - For types that utilize entities
* `target_players` - For types that utilize players
* `target_blocks` - For types that utilize blocks
* `targets` - For special types such as raid status

Targets can either be an entity id, entity type tag, or regex. Here are some examples:
* `minecraft:ender_dragon` - An entity id
* `#forge:bosses` - Entity type tag
* `minecraft:.*` - Regex to select all `minecraft` namespace entities
* `.*` - Regex to select all entities


## Trigger Conditions
This are conditions that can be used on certain trigger types
* Entity related triggers
    * `radius`
    * `killer`
    * `apotheosis_rarities`
* Blockstate related triggers
    * `new_blockstate`
    * `old_blockstate`

Here is an example:
```
{
  "type": "entity_died",
  "target_entities": [
    "minecraft:donkey"
  ],
  "conditions": {
    "radius": 48,
    "killer": true
  },
  "message": { "translate": "souls_message_banners.message.entity_felled" },
  "style": "souls_message_banners:entity_felled"
}
```

## Trigger Display Mode
This determines which players will see the message banner. Note that the radius would require a radius condition.

`display_mode` (def: radius)
* `all_players` 
* `dimension`
* `radius`

You can toggle each banner style from the client config. 

***
While there are limited triggers, you can send message banners to players via commands or kubejs methods.

`/souls_message_banners [text] [banner_style_id]`

`MessageBannerAPI.send(player, "text", "souls_message_banners:default")`