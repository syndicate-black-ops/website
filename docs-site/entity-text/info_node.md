An `info_node` is a point of the ground path network that monsters use to walk, run and find cover. The game builds
the network from the nodes the first time the map starts and saves it in `maps/graphs/<map>.nod`. List this file in the
map's `.res` file, so players who host your map don't have to wait for it. See
[Custom content](../basics/custom-content.md#the-res-file) for more details.

## See also

- [`env_soundmark`](env_soundmark.md) - a sound that monsters run from, toward hidden nodes
- [info_node on TWHL](https://twhl.info/wiki/page/info_node) - the Half-Life entity
