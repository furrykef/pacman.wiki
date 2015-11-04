Scrolling on the NES can be a challenge to the newbie.

## Using an IRQ
An IRQ is not the only way to split the screen, but it's slightly more straightforward than using a sprite zero hit. To use an IRQ for screen splitting, you need to be using a mapper such as the MMC3.

## A race condition
What's that `IrqVScroll` variable doing?

Well, my IRQ handler originally used `VScroll` directly. This led to a minor problem, however: I found that the sprites appeared to be lagging behind the scroll by a frame. Hoizontally-moving ghosts would be perfectly centered in their lanes while there was no scrolling, then be one pixel too high or too low when scrolling. I was baffled by this at first, since I was careful to calculate the scroll position before rendering the sprites to MyOAM. A few minutes of thought revealed the answer: the game logic runs as soon as the vblank handler exits, but VScroll is not written to until the IRQ triggers. If VScroll changes in between the vblank handler and the IRQ, the VScroll value used inside the IRQ will be for the wrong frame!

Intended order of events:
* Vblank begins
* MyOAM (with data for frame 1) is copied to OAM
* Game logic for frame 2 begins
* IRQ begins
* VScroll (for frame 1) is copied to scroll registers
* Game logic updates VScroll for frame 2
* Vblank begins

What was actually happening:
* Vblank begins
* MyOAM (for frame 1) is copied to OAM
* Game logic for frame 2 begins
* Game logic updates VScroll for frame 2
* IRQ begins
* VScroll (for frame 2) is copied to scroll registers
* Vblank begins

So IrqVScroll's job is to remember what VScroll was during vblank. That way the scroll registers will be for the same frame as the sprites in OAM, and the ghosts will stay aligned.

If my game logic code had been significantly slower, then the IRQ might trigger before VScroll gets updated and the issue might never have been apparent. That's why we call this a race condition: it's as though the game logic and IRQ handler are racing to see who gets to handle VScroll first.