# Description
A level is just the template that is used to create the actual level in-game.
It contains three different pools, one for the starting room, ending room, and then the remaining rooms

When the level is generated, it will pull a room from the starting pool and use that as the first room. Then it will pull from the room pool until it fills out the floor. Finally it pulls from the ending pool and places the last room

# Example File
```json
{
	"type": "level",
	"id": "hollow_descent:level_one",
	"path_length": 10,
	"starting_pool": {
		"starting_room": 1
	},
	"room_pool": {
		"hollow_descent:test_room_02": 1,
		"hollow_descent:test_room_03": 1,
		"hollow_descent:3x3/test_room_04": 1,
		"hollow_descent:2x2/test_room_05": 1
	},
	"ending_pool": {
		"hollow_descent:ending/test_ending_01": 1
	},
	"level_tags": {
		"level_one": 1
	}
}
```