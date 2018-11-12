The Modloader of mcpython will load automaticly on every startup all .py files and dictonarys (here the main.py file) in the /mod-folder.

A mod should have an instance of ModLoader.Mod or G.mod which will tell other mods (and mcpython) that there's a mod which want to be registrated and which want to be informered about the stuff going around.
It should definit the getName() and the getVersion() function to tell us who he is and which version he is.
If you mod has an dependencie to another mod, use getDependencies() - function:
  a list of mods that should be in /mod folder: [<modname>{, [<minversion{, maxversion}]{, function to detect if it is correct with no arguments}}]

On every mod the on_event(name, ...) function will be callen by the following events:

game:registry:on_biome_registrate_periode
game:registry:on_block_registrate_periode
game:registry:on_entity_registrate_periode
game:registry:on_inventory:registrate_periode
game:registry:on_item_registrate_preiode
game:registry:on_crafting_recipi_registrate_periode
game:registry:on_texture_registrate_periode
game:registry:on_multiblockstructur_registrate_periode
game:registry:on_sound_registrate_periode
game:registry:on_state_registrate_periode
game:registry:on_command_registrate_periode
game:registry:on_plugin_apply #callen to apply plugins to mcpython / other mods
game:registry:on_structur_registrate_periode

there are some events that are callen when the thing is registered, but for that look at eventhandler.py