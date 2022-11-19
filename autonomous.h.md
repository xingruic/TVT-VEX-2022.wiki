# autonomous.h
## namespace
 - I was kinda bored when i made this so i decided to put the functions into `namespace auton`
## Modes
 - `Half1()` and `Half1Discs()`
   * `Half1()` expects the robot to be set up so that roller roller faces the roller, i.e. the "short" autonomous
   * `Half1Discs()` continues `Half1()` to attempt to make discs
 - `Half2()`
   * `Half2()` is the "long" autonomous
 - `ProgSklz()`
   * Programming skills:
     - gets two rollers and picks up a disk, and shoots the 3 disks (2 preload + 1 pickup)
## Helper functions
 - `_drive(int lS, int rS)`
   * alias of `drive` function in main.cpp
   * i created this because `#include "main.cpp"` caused too many issues
 - `driveInch(int inches)`
   * drives how many inches, put negative inches to drive backwards
 - `spinInch(int inches)`
   * somehow measures turning with inches
   * positive inches = clockwise, negative = counter-clockwise
   * idk how it works, you just have to guess a number and fine tune it
 - `setVel`
   * sets the velocity for `spinInch` and `driveInch`