# How to Generate Rooms
To Generate rooms you will need to create a room registry. (I Am using RoomRegistry name as an Example)

## Single Story Generation
This part is mainly for generating rooms that only has a Single Story.
### Room Registering
First create the Room Registry.\
Inside the Room Registry you will need to add these things :
```
import net.erzekawek.veyl.levelgen.chunkgen.rooms.RoomGroup;

public final class RoomRegistry {
    private RoomRegistry() {
    }

    public static void registerRooms() {
        RoomGroup.builder(Identifier.fromNamespaceAndPath(MOD_ID, groupName))
                .guides(blockSingle, blockMulti)

                // single cell rooms
                .single(roomPath, yOffset, weight)

                // multi cell rooms
                .multi(roomPath, cellsX, cellsZ, yOffset, weight)

                // starting
                .start(roomPath, cellsX, cellsZ, yOffset)

                .register();
    }
}
```

- blockSingle : Guide Block for single celled rooms.
- blockMulti : Guide Block for multi celled rooms.
- groupName : The RoomGroup name, has to be a string e.g. `"rooms"`.
- roomPath : The Room's Path. Usually `Identifier.fromNamespaceAndPath(MOD_ID, roomPath)`
- yOffset : How much you want to offset the rooms on the Y Axis.
- weight : How much the rooms generate. $\frac{w}{\sum_w}$.
- cellsX : How many cells the room take up on the X Axis.
- cellsZ : How many cells the room take up on the Z Axis.

## Guide on Making the Rooms

All Rooms must follow these Strict Guidelines.

### Single Cell Rooms

All Single cell room need to have a square shape. (e.g. 6X6)\
They also need to have the blockSingle guide block on top of their openings (i am using Cobblestone as an Example)\
Single Cell Rooms need to have 5 variants : 
1. A Straight Room (I)
2. A Turning Room (L)
3. A Three Way Room (T)
4. A Cross Room (+)
5. A Dead End (nub)

For a more comprehensive guide. See the image below :

![Guide](https://raw.githubusercontent.com/ErzeKawek/Veyl/refs/heads/v1-26.3/img/SingleRoomGuideSM.png)

### Multi Cell Rooms

Multi Cell rooms need to be a multiply of the Cell Size (e.g. 2X3).\
They also must use the blockMulti guide block on their openings (i am using Mossy Cobblestone as an Example).\
For a more comprehensive guide. See the Image Below : 
![Multi](https://raw.githubusercontent.com/ErzeKawek/Veyl/refs/heads/v1-26.3/img/MultiGuideSM.png)

### Generating The Rooms
To actually generate the Rooms in a dimension you need to make a dimension JSON using the `veyl:maze` generator type.

Example :
```
{
  "type": "<your dimension_type>",
  "generator": {
    "type": "veyl:maze",
    "biome_source": {
      "type": "minecraft:fixed",
      "biome": "<biome used>"
    },
    "group": "<your_modid>:<your_groupname>",
    "cell_size": <your cell size>,
    "region_size": 16,
    "base_y": <y value>,
    "seed": <random int>,
    "multi_room_chance": <range from 0 to 1 (0.08 best)>,
    "gate_chance": <0 to 1 (use 0.4 for best)>
  }
}
```

