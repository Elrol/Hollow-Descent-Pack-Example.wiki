# Description
A Resource Location is simply a string used to identify various things in the pack, that contains either a namespace and an id, or a singular tag string

# IDs
For example, if your pack's id is `example` you would use something like: `"example:id"`
Additionally, the id you use for a Resource Location contains the name of the path to the file and the name of it
So you can have it as: `"example:sub_folder/id"`

Best practice is to include the subfolders for the id but it isn't required, so long as the ids match each other they can be anything you want

# Tags
Now, for the tag option, if there is no colon in the string, it will read it like a tag. Tags pull a pool from whatever type it is trying to read and returns one of results from that pool

For example, using `"starting"` when specifying a starting room, will grab the room pool for the `"starting"` room tag and return a single room for the level to use. 

The same can be done for tiles. Using a tag: `"floor"` will grab the tile pool for the `"floor"` tag and return a random tile from it

So, you can use a tag when making rooms and it will give some variation to the room instead of having to hard code every single tile 