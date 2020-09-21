Texture file names are associated with tiles and entities in the following way:
* entity.png - the default texture for an entity with an unrecognized type
* entity-TYPE.png - the default texture for an entity with the type TYPE
* entity-TYPE[PROPERTY=VALUE].png - the texture for an entity with the type TYPE and a property PROPERTY set to the value VALUE
* entity-TYPE[PROPERTY1=VALUE1,PROPERTY2=VALUE2].png - the texture for an entity with the type TYPE and given property values (possibly many)
* tile.png - the default texture for a tile with an unrecognized type
* tile-TYPE.png - the default texture for an tile with the type TYPE
* tile-TYPE[PROPERTY=VALUE].png  - the texture for a tile with the type TYPE and a property PROPERTY set to the value VALUE
* entity-TYPE[PROPERTY1=VALUE1,PROPERTY2=VALUE2].png - the texture for a tile with the type TYPE and given property values (possibly many)

Animations will be handled in the standard file naming scheme used by texture packer. 

All textures for a game will be within a single texture atlas named game.json and game.png