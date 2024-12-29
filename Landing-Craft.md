# 🚀 Landing Craft
The Landing Craft is a utility entity in Beyond Planetz that enables travel between space worlds.  

## 📌 Before You Travel
Before you travel you will need to get yourself some Landing Gears. 
Landing Gears when placed on a block will spawn a separate entity that you will need to obtain resources for.

## 🛠 Crafting Process
In order to build your entity you will need to right-click on the entity to see what resources you need. 
There is a total of 16 random items that will need to be obtained before you can move on to the next step.  
  
### How It Works
1. Right-click on the entity with an empty hand to get the name of the item you need to craft with.
2. Right-clcik on the entity with the item in your main-hand to add the item to the landing craft.
3. Keep doing this until the entity is fully built.

### Entity Milestones
Each entity milestone will update the display for the entity.
1. The first state you work with is the landing gears.
2. The next state is the armor panels for the ship.
3. The state after that is the seat.
4. The fourth state is the door.
5. The final state is the engines.

The final state is also the one where the entity changes to the ship type you can travel with.

## 🧰 Inventory
### Accessing The Inventory
To access the inventory.
1. Ensure you are outside of the entity
2. Sneak and right-click on the landing craft to open the inventory.

### Inventory Slots
The entity has a total of 28 slots 
- 27 of the slots are for inventory storage.
- The 28th one is for refueling the entity.
- The slot IDs range from 0 to 27.

## 🚪 Opening/Closing Doors
### Not Riding
To open/close the door while outside of the vehicle:
- Use the action key and right-click on the entity to open the door.
- The action key is by default the TAB key.

### Riding
To open/close the door when ridding the entity:
- Right-click on the entity.
- Click the door icon in the UI menu to open/close the door.

## ⛽ Refueling
Before you can travel ensure you have at least one bar of fuel, or 2 bars for a return trip.
### Refueling
To refuel the ship: 
1. Add an item with the item tag ``beyond_planetz:fuel/biofuel`` to the fuel slot.
2. By default you can use Biofuel to refuel the Landing Craft.

### Default Tank Size
The landing craft has a max fuel tank size of 7, however, leaving fuel in the slot will grant you auto refueling until the stack is empty.
- The entity also has an attribute for [Max Fuel Tank Size](https://github.com/northwesttrees-gaming/BeyondPlanetz/wiki/Attributes) which can control how much the tank can be filled up to.
- Traveling will still use only 1 value.