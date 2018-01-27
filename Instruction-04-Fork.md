## Control Code
0x4

## Color Structure
0bCCCC000000444X333Y222111
* C = Control Code (Instruction) [4 bits]
* 0 = Free bit [14 bits]
* 1 = Direction 1 [3 bits] (See Direction::DIRECTIONS for order)
* 2 = Direction 2 [3 bits] (See Direction::DIRECTIONS for order)
* Y = Toggle 3rd direction [1 bits]
* 3 = Direction 3 [3 bits] (See Direction::DIRECTIONS for order)
* X = Toggle 4th direction [1 bits]    
* 4 = Direction 4 [3 bits] (See Direction::DIRECTIONS for order)

### Directions
0. up
1. right
2. down
3. left
4. turn_left
5. turn_right
6. reverse
7. random

## Description
Forks a piston into multiple readers with different directions