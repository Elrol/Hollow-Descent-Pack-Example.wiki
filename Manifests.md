# Description
The manifest is the core of the pack. It contains many very important things that will break the pack if not included or done incorrectly

# Example
```json
{
	"type": "manifest",
	"id": "example",
	"is_core": false,
	"locked": false,
	"name": "Example",
	"desc": "The example pack",
	"author": "Elrol",
	"version": "1.0.0",
	"min_game_version": "1.1.0",
	"license": "N/A",
	"dependencies": [],
	"levels": [
		{
			"example:level_one": 1
		}
	],
	"default_tile_mappings": {
		{
			"J": "example:floors/clean"
		}
	}
}
```

# File Contents
`"type"`: This must be set to: `"manifest"`, otherwise it wont be read properly. Additionally, the file must be named `manifest.json` and be put in the root location of your pack and not in any subfolder

`"id"`: This is a unique string used to identify your pack. It is the same text you will use as the namespace for [Resource Locations](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) that point to something from this pack.

`"is_core"`: If this is set to true, then it will be force loaded into the game and not allow players to disable it. This should almost always be false, but this definition is also optional and can safely be removed. If it isn't included, it will default to false

`"locked"`: If this is set to true, it will prevent the player from editing this pack in the editor at all. While they still can change the files manually or set this to true themselves, it should be set to true when uploading the pack to GitHub but isn't a requirement

`"name"`: This is the display name for your pack, which will be viewed in various places like the Pack Manager Menu

`"desc"`: This is a description of your pack so people know what the pack contains before installing it

`"author"`: Shows who the author(s) of the pack is is(are)

`"version"`: Tells the pack manager what version this manifest is for to let the manager know if the current pack they have is outdated compared to the most updated files

`"min_game_version"`: The minimum game version this pack can be used for. If someone tries to use this pack on an outdated version of the game, it will prevent it from loading since the pack was made for a newer version

`"max_game_version"`: The last version of the game that this pack works for. If the game updates the file structure of packs in some way, it may break if used past this version. 

`"license"`: This is the license for your pack so players know how it can or can't be used

`"dependencies"`: This is a list of pack IDs that this pack requires to be loaded or the pack won't be activated

`"levels"`: This is a [Pool](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Pool) of levels that this pack adds. The weight from these are added to any/all level tags listed in each level. 

`"default_tile_mappings"`: this is a [Key Set](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Key-Set) that will be used in any [Room](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Room) that this pack adds. [Rooms](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Room) can add their own mappings and will take priority over the pack mappings. Finally, these mappings are added to a global mapping and will overwrite any existing keys in it. This is just useful as a fallback but best practice is just to define them here or in the [Room](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Room) instead

