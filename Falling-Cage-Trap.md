### Overview:

The Falling Cage Trap is a custom-built trap designed to catch anything that's below it by collapsing a cage structure downward.

Unlike typical traps, this one is entirely player-constructed using specific blocks, making it fully customizable in appearance (within defined limits).

### Building the Trap:

* The structure must have 6 layers as described in the image below.

* All the valid blocks for each layer are interchangeable (e.g. you can mix fences with glass panes), so you have thousands of possible combinations.

* The [Strong Chain](https://github.com/TheDragonSkull/Traps-Mod/wiki/Strong-Chain) serves as the "key trigger" that holds the structure together and must be placed vertically.

* The center of the cage (layers 1-3) must remain empty for the trap to function.

* When the [Strong Chain](https://github.com/TheDragonSkull/Traps-Mod/wiki/Strong-Chain) is placed a message will pop up telling if the trap is correctly detected and set up.

![cage_trap_legend](https://github.com/user-attachments/assets/238b97fb-c30d-4dab-9cb1-eb45a7cbaf7f)

### Behavior:

* As the [Strong Chain](https://github.com/TheDragonSkull/Traps-Mod/wiki/Strong-Chain) is broken, removed or pushed by any means, it will trigger the following:

  * The fence below the chain that acted as a support will break and drop no item.
  * Every ~20 ticks (~1 second), one layer of the structure turns into falling blocks, replicating natural gravity behavior (like sand or gravel).

### Technical limitations:

* When the chain is broken, an invisible block that manages all the falling blocks will be generated at the center of the trap and will disappear when the whole trap is converted to falling blocks.

* For better response, make sure there is enough vertical space below the structure to allow all blocks to fall freely.

### In-Game Footage:

![cage_trap_1](https://github.com/user-attachments/assets/699d6191-9d36-4087-a3f6-d8b2874e43f0)
