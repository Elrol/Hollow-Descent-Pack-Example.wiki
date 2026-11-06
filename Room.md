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