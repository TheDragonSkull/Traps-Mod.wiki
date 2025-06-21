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
  * Can only be buried on blocks with the [*buryable_on*]() tag.
  * Buried traps have no collision and cannot be broken directly.

* If the block below is broken, the trap will also break and drop as an item.

### Behavior:

* When set, the trap will snap shut upon detecting any mob, player or item entity in **its center**.

* If the entity trapped is a player wearing leggings, it will receive less damage.

* Walking along the outer edge of the trap while it's armed will deal **continuous damage**.