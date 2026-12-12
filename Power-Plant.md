# Power plant

Every factory design comes with a power plant. You choose the kind under **Summary → Power plant**: Coal, Fuel (from crude oil), Turbofuel, Nuclear (Uranium Fuel Rods), Geothermal (geysers), or no plant. Under **Grid** you choose whether it powers this factory only or everything on one grid.

## What it works out

- **Generators**: enough for the factory's power, the plant's own use (its miners, Water Extractors and refineries) and 10% spare.
- **Fuel**: from the game data's fuel energy, e.g. a Coal-Powered Generator burns 15 coal a minute for 75 MW, a Fuel-Powered Generator 20 m³ of Fuel for 250 MW, a Nuclear Power Plant 0.2 Uranium Fuel Rods for 2,500 MW.
- **Water**: 45 m³/min per coal generator, 240 m³/min per nuclear plant; one Water Extractor per 120 m³/min, and the pipe length from the nearest water.
- **Making the fuel**: Fuel, Turbofuel and fuel rods are made from scratch with the planner's own solver, using the recipes you allowed. The plant's machines are in its building list.
- **Site**: next to its fuel. The planner tries the nodes of the main raw resource nearest the factory and keeps the site with the least hauling, the shortest power line and water close by. The plant's nodes are taken from free nodes only: the factory and your other factories never share them.
- **Power lines**: the shortest tree of lines joining the plant (or each geyser) to the factory, with Power Poles Mk.3 at most 100 m apart.

## Geothermal

A Geothermal Generator stands on a geyser and needs no fuel and no water. It makes about 100 MW on an impure geyser, 200 MW on a normal one and 400 MW on a pure one, on average; the output swings between half and one and a half times that, so keep Power Storage or another plant on the grid for the low points.

The planner takes the free geysers nearest the factory, each step the one with the shortest line per MW, until the average covers the factory and 10% spare. Geysers with a Geothermal Generator in your loaded save are taken. All 31 geysers are on the map (white rings, thicker for purer ones; the plan's are yellow); click one for its card.

## One grid for everything

With **Grid → One grid for everything**, one plant (or set of geysers) powers every factory and, once you have planned it, the world-mining network:

- **Demand**: every factory's power, plus world mining: its miners, every Train Station and Freight Platform (50 MW each), Drone Ports (100 MW each) and locomotives (about 75 MW each on average: 25 MW standing, up to 110 MW at full speed).
- **Railways carry power.** The world-mining hub is one point on the grid; the track powers every train outpost, station and train from there. Drone outposts get a line of their own.
- **Plant site**: next to its fuel, near the weighted middle of the demand. The plant keeps off every node your factories and world mining use.
- **Lines**: the shortest tree joining the plant and every consumer.

Plan world mining in *World mining* mode and the grid takes it in at once. Mining the whole map at 250% needs well over 100 GW; the panel says when there are not enough free nodes for the fuel.

## On the map

The plant is a yellow square with its generator (one smaller square per geyser for geothermal), the power lines dashed yellow with a dot for every pole, the water pipe blue, the plant's nodes ringed in yellow, and on one grid every consumer ringed in yellow too. The grid also shows in World mining mode. Click the plant for its card. **Show on the map** in the Summary frames it.

Numbers are the game's; sites and line routes are estimates, so look at the ground before you build.
