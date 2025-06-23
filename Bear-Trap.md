### Overview:

The Bear Trap is a block designed to immobilize and damage entities that step into it. 

It can be armed, buried, and selectively operated by its owner.

### Usage:

* The trap is placed closed by default, and the player who places the trap becomes the "owner".

* Setting/Closing:

  * Shift + Right-Click (empty handed) to open or close the trap.
  * Only the "owner" of the trap can open it once it's placed but any player can close it.

* Burying:

  * Right-Click with a shovel while the trap is open to bury it.
  * Can only be buried on blocks with the [*buryable_on*](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap#misc) tag.
  * Buried traps have no collision and cannot be broken directly (unless breaking the block below).

* The trap can interact with various items to make [*variants*](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap#misc) of the trap, changing the outcome after triggering.

* If the block below is broken, the trap will also break and drop as an item.

### Behavior:

* When set, the trap will snap shut upon detecting any mob, player or item entity in **its center**.

* Walking along the outer edge of the trap while it's armed will deal **continuous damage**.

* Effects:

  * Deals damage instantly on trigger.
  * If the trapped entity is a player wearing leggings, it will receive less damage.
  * If the trapped entity is a mob, while trapped, will become persistent (won't despawn).
  * The trapped entity won't be able to move and its only way to escape is by breaking the trap or making the owner open it.
  * Tamed animals won't get stuck in the trap but will still trigger it and take damage.

* When opened after triggering, the trapped entity is released, giving it 2 seconds of invulnerability to avoid instant retraps or extra damage.

### Misc:

<details>
  <summary>List of the "buryable_on" blocks:</summary>

  - Any type of sand  
  - Any type of dirt
  - Any type of nylium
  - Soul sand
  - Soul soil
  - Gravel
  - Suspicious gravel
  - Snow block

</details>

<details>
  <summary>List of the trap "variants":</summary>

  * [TNT](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-TNT-variant)
  * [Fireworks](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Fireworks-variant)
  * [Fire Charge](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Fire-Charge-Variant)
  * [Redstone](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Redstone-Variant)
  * [Lightning Rod](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Lightning-Variant)
  * [Bait](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Bait-Variant)
  * [Ender Pearl](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Ender-Pearl-Variant)
  * [Potions](https://github.com/TheDragonSkull/Traps-Mod/wiki/Bear-Trap:-Potion-Variant)

</details>

### Crafting Recipe:

![bear_trap_recipe](https://github.com/user-attachments/assets/fa51fe35-2499-4aed-ba45-e469f6091363)

### In-Game Footage:

![bear_trap_base](https://github.com/user-attachments/assets/069d3a90-427d-40a6-8410-f3bd7948fcef)
