# Description
A level is just the template that is used to create the actual level in-game.
It contains three different pools, one for the starting room, ending room, and then the remaining rooms

When the level is generated, it will pull a room from the starting pool and use that as the first room. Then it will pull from the room pool until it fills out the floor. Finally it pulls from the ending pool and places the last room

# Example File
```json
{
	"type": "level",
	"id": "example:level_1",
	"path_length": 10,
	"starting_pool": {
		"starting_room": 1
	},
	"room_pool": {
		"example:room_01": 1,
		"example:room_02": 1,
		"example:room_03": 3,
		"example:3x3/room_04": 1,
		"example:2x2/room_05": 1
	},
	"ending_pool": {
		"example:ending/ending_01": 1
	},
	"level_tags": {
		"level_one": 1
	}
}
```

# Level File Contents
`"type"`: This must be `"level"` for this file type for the pack manager to load it properly
`"id"`: This must be a unique [Resource Location](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) for a level
