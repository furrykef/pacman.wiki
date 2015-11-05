## Steering
The Dossier describes an algorithm where, when the ghost has to decide which way to turn, it examines the intersection's neighboring squares and picks the one that is closest to the target square. Think back to your high school math class: how do you calculate distances again?

distance = sqrt((x<sub>2</sub> - x<sub>1</sub>)<sup>2</sup> + (y<sub>2</sub> - y<sub>1</sub>)<sup>2</sup>)

That doesn't look easy to do in 6502 ASM, does it? So I tried to figure out if I could solve the problem without actually applying the distance formula. I realized that, for instance, the further south of the ghost Pac-Man is, the more the ghost wants to go south. If Pac-Man is further to the south than to the east or west, then south is the correct direction to go. This was relatively easy to program and works great.

There is, however, one problem that does require distance calculation.

## Distances squared
Clyde's "chase mode" AI is he targets Pac-Man's location, just as Blinky does, but if he's within an 8-tile radius of Pac-Man, his target square changes to the southwest corner. To calculate whether Clyde is within 8 tiles of Pac-Man, it would seem I'd have to code the distance formula after all.

Or not! Instead of calculating the distance, it's easier to calculate its square. It's the same formula except you just leave out the square root calculation. Instead of asking if distance <= 8, we ask if distance<sup>2</sup> <= 64.

But what if Clyde is, say, 20 tiles away? The square of 20 is 400, much too big to fit in an 8-bit integer. Well, we know if the horizontal distance or vertical distance is greater than 8, we know the total distance will also be greater than 8, so we don't actually have to worry about it! If either one is greater than 8, we can safely assume Clyde should chase after Pac-Man without having to finish the distance calculation.

But if both the horizontal distance and vertical distance are within range, we'll need to calculate the square. The 6502 has no multiplication operator, so what do we do? The simplest way is to just use a lookup table. In fact, we can have the assembler generate the table for us:

    SquareTbl:
    .repeat 9, I
            .byte   I*I
    .endrepeat

This will generate entries from 0\*0 to 8\*8. Piece of cake!