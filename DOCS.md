# AutoFarm Design Document

This document describes the planned design of AutoFarm. Features may change or not be implemented yet.

## Table of Contents
- [Overview](#overview)
  - [Goal](#goal)
  - [Controls](#controls)
  - [Tile Size](#tile-size)
- [Economy](#economy)
  - [Coins](#coins)
  - [Selling Resources](#selling-resources)
  - [Contracts](#contracts)
- [Resources](#resources)
  - [Resource Sources](#resource-sources)
  - [Construction Materials](#construction-materials)
- [Producers](#producers)
  - [Crop Fields](#crop-fields)
- [Factories](#factories)
- [Logistics](#logistics)
  - [Conveyor Belts](#conveyor-belts)
  - [Transporters](#transporters)
  - [Chests and Delivery Points](#chests-and-delivery-points)
- [Workers](#workers)
  - [Classes](#classes)
  - [Schedule and Salary](#schedule-and-salary)
  - [Orders and Movement](#orders-and-movement)
- [Time](#time)
- [Technology Tree](#technology-tree)
- [Prototype Scope](#prototype-scope)

## Overview

### Goal
The goal of the game is to sell resources to earn coins. The player does not control a character, only the camera.

### Controls
| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move the camera |
| `Space` or `0` | Pause time |
| `1` `2` `3` | Set the game speed |

### Tile Size
Tiles are 16x16 pixels, to match the available assets.

## Economy

### Coins
Coins are earned by selling resources. They are spent on worker salaries and seeds.

### Selling Resources
| Method | Coins | Experience |
|---|---|---|
| Selling Point | Much lower price | Low |
| Contract | Higher price | Higher |
| Shop (coming soon) | To be defined | To be defined |

In shops, people will come to buy products.

### Contracts
Contracts are the quests of the game.

- Each contract asks for a type of resource and an amount.
- Contracts may have a time limit or no limit.
- Experience is awarded when the contract is completed.
- If a contract is not fulfilled, it gives no experience and no coins.

## Resources

### Resource Sources
Resource sources are map elements from which resources are extracted. To collect from one, the player must build a [producer](#producers) on top of it.

| Source | Resource | Example producer |
|---|---|---|
| Forest | Wood | Logging camp |
| Quarry | Stone | To be defined |

### Construction Materials
Wood and stone will be used as construction materials.

## Producers
Producers are buildings that produce resources, either by extracting them from a resource source or by tending crops or animals.

### Crop Fields
Crop fields are producers built directly on the ground. They are 3x3 tiles in size and are tended by `Farmers`.

**Placement:** fields can be built anywhere on the ground, but not on water, for example. The map has a soil fertility map.

**Production cycle:**
1. The player places a field and chooses which crop to grow.
2. Farmers plant the seeds. The seed cost is deducted from the player's coins at planting time.
3. Farmers water the crops.
4. Farmers harvest the crops and leave the harvest in the field.
5. [Transporters](#transporters) remove the harvest. They can take it from any field tile they can reach.

**Storage limit:** a field can only hold a limited amount of harvest. When it is full, it cannot be replanted and production pauses until some of the harvest is removed.

## Factories
Factories turn incoming resources into new ones. The player chooses which recipe each factory follows.

- **Input cells:** where conveyor belts bring resources in. A factory can have several inputs if the recipe needs several resources.
- **Output cells:** where conveyor belts take the product out. In principle, each factory has a single output.
- **Optional outputs:** some factories may also have outputs for waste or optional products.

## Logistics
These structures let the player automate the farm so that it runs by itself.

### Conveyor Belts
Conveyor belts carry resources in the direction they point. They are obstacles for workers.

### Transporters
Transporters take resources from one structure, such as a crop field or a logging camp, and place them in another location, such as a conveyor belt, a chest or the ground.

Each transporter has a source cell, where it picks up the resource, and a destination cell, where it drops it.

| Type | Behavior |
|---|---|
| Standard | Picks up any resource |
| Filter | Picks up only the resource selected by the player |

### Chests and Delivery Points
| Structure | Purpose |
|---|---|
| Chest | Stores resources |
| Selling Point | Automatically sells every resource it receives |
| Contract Chest | Uses every resource it receives to fulfill a contract |
| Shop Chest | Stores resources used only to restock a shop |

## Workers

### Classes
| Class | Job |
|---|---|
| `Farmers` | Tend crops |
| `Lumberjacks` | Cut wood |
| `Quarrymen` | Collect stone |

### Schedule and Salary
Workers receive a monthly salary and have a work schedule. When their shift ends, they leave. They return the next day at their start time.

### Orders and Movement
Workers are not assigned to a specific place. They follow orders from a queue of crop-related orders.

They walk around the map. Conveyor belts and buildings are obstacles for them.

## Time
The game has seasons, and days with hours and minutes. The player can pause time and change its speed (see [Controls](#controls)).

## Technology Tree
Each node of the technology tree unlocks new worker classes, machinery or structures.

Nodes are completed with the experience the player earns. When a node is completed and the player has not chosen another one, the next node is selected automatically.

## Prototype Scope
The prototype will focus on one basic production chain. This chain is tentative:

```
Field -> wheat -> Mill -> flour -> Bakery -> bread
```

Wood and stone are not part of the prototype.
