# Description
A pool is a set consisting of [Resource Locations](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) as the keys and an integer for the weight of the key

The way pools are used, is it adds the total weight up for the full contents of the pool, then grabs a random number to figure out which [Resource Locations](https://github.com/Elrol/Hollow-Descent-Pack-Example/wiki/Resource-Location) it will use

# Example
```json
{
    "example:floors/clean": 1
    "example:floors/cracked": 1
    "floor": 1
    "example:floors/mossy": 1
    "example:floors/burnt": 1
}
```