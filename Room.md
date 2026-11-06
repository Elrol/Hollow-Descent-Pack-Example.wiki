# Description
This is a exact layout of a room to be generated using [Key Sets](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Key-Set)

# Example
```json
{
	"type": "room",
	"id": "example:starting/room_01",
	"dimensions": [1,1],
	"layout": [
		"001222222222300",
		"008         400",
		"129         !23",
		"8      /      4",
		"8             4",
		"8             4",
		"76@         #65",
		"008         400",
		"007666666666500"
	],
	"keys": {},
	"exits": [
		{ "segments": [0,0], "direction": "north"},
		{ "segments": [0,0], "direction": "south"},
		{ "segments": [0,0], "direction": "east"},
		{ "segments": [0,0], "direction": "west"}
	],
	"room_tags": {
		"starting_room": 1
	}
}
```

# File Contents
`"type"`: This must be `"room"` or it won't be read properly

`"id"`: This is the [Resource Location](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) to use as the room id

`"dimensions"`: This is simply how many normal rooms this has in each direction. Using [2,1] would create a room that is two rooms wide and one room tall.

`"footprint"`: This is a Layout of which rooms in the dimensions are actually part of the room. Using `" "` for portions that don't contain a room and a `"O"` for portions that do. 