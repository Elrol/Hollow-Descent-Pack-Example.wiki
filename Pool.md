# Description
A pool is a set consisting of [Resource Locations](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) as the keys and an integer for the weight of the key

The way pools are used, is it adds the total weight up for the full contents of the pool, then grabs a random number to figure out which [Resource Location](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) it will use

# Example
```json
{
    "example:floors/clean": 2
    "example:floors/cracked": 1
    "floor": 5
    "example:floors/mossy": 1
    "example:floors/burnt": 1
}
```

For this example, there would be a 2/10 (20%) chance for it to pull the clean floor, 1/10 (10%) chance for it to pull the cracked, mossy, and burnt floors, and 5/10 (50%) chance for it to be a tile that has the `"floor"` tag on it