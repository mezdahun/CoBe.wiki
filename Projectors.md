# Projectors
Before moving off to Resolume for the mapping, the projectors must first be set up correctly.

## Physical Alignment
Each projector along the truss is relatively immobile, all the adjustments are done with the mirrors themselves. The area covered by a given projector should include some overlap across the arena center boundary, but only as much as would be necessary as the further the projection, the more intense the visual distortion becomes.

Some things to consider:
* The focus dial on the projectors have to be set manually, but with the angle of projection, one must choose where the focus should lay. We can’t have the entire projected surface in perfect focus. For example, should the bottom and top edges of the projection be a bit blurrier while the center band be more in focus?
* The further away the projected surface, the larger the image becomes, but also the larger every pixel becomes upon the projection surface.
  * With Resolume we can bring the projection area of a given projector back to the correct square dimensioning, but what we’re effectively doing is cutting off pixels from the sides, NOT making them denser.
  * Every time we make an adjustment in Resolume to constrain a boundary, we are **losing** resolution since the video feed stays the same but we just constrain it to display across fewer pixels.

### Corners
The corners of a given projector’s projection area should be:
As close to the outer pillars as possible
Cross the midline of the arena 
Have its near corners overlap with its adjacent projectors’ projection areas

Corners will almost certainly be cut during the mapping process (in which only one of the two projectors covering a corner actually cover that area). It is possible to map without any corners being cut, but this significantly reduces the size of the active arena. Given that participants don’t (or shouldn’t) spend so much time in the corners, I deemed it acceptable to allow some corners to not be doubly-covered to the benefit of additional arena size.

Essentially, in this physical alignment phase, wherever the area is covered by a projector, there is flexibility. We are creating the canvas upon which to narrow down during the mapping process.

## Internal Status
Once physically mapped out, one needs to verify the internal display IDs of the projectors and the main screen, and rotate all projectors’ orientations such that they face a single unified direction. For example, have the Windows bottom bar for each projector be on the side of the screen closest to the desk. On Windows, this operation (and the following operations of this sub-section) can be performed be navigating to the “Display Settings” menu (right click on the desktop and the option should be presented)

It then also makes things simpler to arrange the display mappings internally such that they are as close to the real set up as possible. That is to say, for example, that when moving the mouse from the close projector away towards the center, that when crossing the far limit of said projector, the mouse next appears at the close limit of the far projector (and same for left to right).

If this is not done, it becomes a lot more difficult to perform the projection mapping in the later stages.