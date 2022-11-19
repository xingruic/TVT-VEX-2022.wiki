# flywheel.h
## functions
 - `spinFly(int speed)`
   * spins flywheel at the specified speed (run `spinFly(0)` to stop the flywheel)
 - `fireRing()`
   * I said rings instead of disks for some reason
   * feeds a disk from the storage into the flywheel
 - `tripleFire(int speed)`
   * requires the speed that the flywheel is being spun at
   * it makes the flywheel spin slower after every fire so that it doesn't overshoot
     - if it doesnt do that, the flywheel shoots further after every shot for some reason
