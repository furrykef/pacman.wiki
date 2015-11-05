## Mouth flaps
It may not be obvious, but Pac-Man's mouth doesn't open and close arbitrarily. If you look closely -- it helps to slow the game down -- you'll see that Pac-Man's mouth is timed to close over the dots as he passes over them. He will not have his mouth wide open as he consumes a dot, nor will he have it closed when he's halfway between neighboring dots.

This means that Pac-Man's mouth animation is tied to his coordinates. It has nothing to do with time and everything to do with position. It's also why his mouth stops flapping when he hits a wall.