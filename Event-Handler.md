EventHandler is used for handling events
there are some events from pyglet, from modloader, from registrys and from some others
event names:

core:tick: callen every tick
core:window:on_exclusive_mouse_change: see pyglet doc
core:update: callen on every update
core:window:on_mouse_press: see pyglet doc
core:window:on_mouse_release: see pyglet doc
core:window:on_mouse_motion: see pyglet doc
core:window:on_key_press: see pyglet doc
core:window:on_key_release: see pyglet doc
core:window:on_resize: see pyglet doc
core:window:on_close: see pyglet doc
core:window:on_mouse_scroll: see pyglet doc
opengl:draw2d: callen when it is setted up to draw in 3d
opengl:draw3d: callen when it is setted up to draw in 2d
game:on_block_add_by_player: callen when a block is added by the player to the world
game:on_block_remove_by_player: callen when a block is removed by the player to the world

game:registry:on_prepare_plugin_registrate_periode
game:registry:on_biome_registrate_periode
game:registry:on_block_registrate_periode
game:registry:on_entity_registrate_periode
game:registry:on_inventory:registrate_periode
game:registry:on_item_registrate_preiode
game:registry:on_crafting_recipi_registrate_periode
game:registry:on_texture_registrate_periode
game:registry:on_multiblockstructur_registrate_periode
game:registry:on_sound_registrate_periode
game:registry:on_structur_registrate_periode
game:registry:on_plugin_apply
game:registry:on_command_registrate_periode
game:registry:on_state_registrate_periode
game:startup: callen when the modloader has finished

worldgen:newworld: callen when a world is generated

game:registry:on_language_registered
game:registry:on_mod_registrated
game:registry:on_multiblockstructurs_registrated
game:registry:on_sound_registrated
game:registry:on_state_registrated
game:registry:on_structur_registrated
game:registry:on_biome_registrated
game:registry:on_block_registrated
game:registry:on_command_registrated
game:registry:on_entity_registrated
game:registry:on_item_registrated