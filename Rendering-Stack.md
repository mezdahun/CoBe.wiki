# CoBe Rendering Stack
## 0 - Introduction
This section details the practical guide to setting up and running the rendering stack. The stack is composed of three principal elements, which in order of data flow are:

1. Unity: creates the render
2. Resolume: maps the render from simulated to real space
3. Projectors: projects the render in real space

Given that Resolume is the bridging software and the most nuanced, this guide will cover it last.

## 1 - Unity
Given the extensive coverage of Unity in the other documentation source, it suffices to state that Unity interprets the data being output to the PModule target folder and renders this data locally in the Unity app window.

You can find the Unity repository here: https://github.com/Aerius01/CoBe-Unity.git

## 2 - Projectors
Before moving off to Resolume for the mapping, the projectors must first be set up correctly.

### 2.1 - Physical Alignment
Each projector along the truss is relatively immobile, all the adjustments are done with the mirrors themselves. The area covered by a given projector should include some overlap across the arena center boundary, but only as much as would be necessary as the further the projection, the more intense the visual distortion becomes.

Some things to consider:
* The focus dial on the projectors have to be set manually, but with the angle of projection, one must choose where the focus should lay. We can’t have the entire projected surface in perfect focus. For example, should the bottom and top edges of the projection be a bit blurrier while the center band be more in focus?
* The further away the projected surface, the larger the image becomes, but also the larger every pixel becomes upon the projection surface.
  * With Resolume we can bring the projection area of a given projector back to the correct square dimensioning, but what we’re effectively doing is cutting off pixels from the sides, NOT making them denser.
  * Every time we make an adjustment in Resolume to constrain a boundary, we are **losing** resolution since the video feed stays the same but we just constrain it to display across fewer pixels.

#### 2.1.1 - Corners
The corners of a given projector’s projection area should be:
As close to the outer pillars as possible
Cross the midline of the arena 
Have its near corners overlap with its adjacent projectors’ projection areas

Corners will almost certainly be cut during the mapping process (in which only one of the two projectors covering a corner actually cover that area). It is possible to map without any corners being cut, but this significantly reduces the size of the active arena. Given that participants don’t (or shouldn’t) spend so much time in the corners, I deemed it acceptable to allow some corners to not be doubly-covered to the benefit of additional arena size.

Essentially, in this physical alignment phase, wherever the area is covered by a projector, there is flexibility. We are creating the canvas upon which to narrow down during the mapping process.

### 2.2 - Internal Status
Once physically mapped out, one needs to verify the internal display IDs of the projectors and the main screen, and rotate all projectors’ orientations such that they face a single unified direction. For example, have the Windows bottom bar for each projector be on the side of the screen closest to the desk. On Windows, this operation (and the following operations of this sub-section) can be performed be navigating to the “Display Settings” menu (right click on the desktop and the option should be presented)

It then also makes things simpler to arrange the display mappings internally such that they are as close to the real set up as possible. That is to say, for example, that when moving the mouse from the close projector away towards the center, that when crossing the far limit of said projector, the mouse next appears at the close limit of the far projector (and same for left to right).

If this is not done, it becomes a lot more difficult to perform the projection mapping in the later stages.

## 3 - Resolume
The question then becomes how to send the Unity window through the projectors and onto the floor. The software we chose for this is Resolume Arena, which is a paid projection mapping software.

The serial number for the SCIoI purchase is: RSLM-2EEX-XHM9-6Y95-K9DN

### 3.1 - Interface
Resolume works just like a DJ’ing set-up would, as the software’s principal market is VJ’ing (visual DJ’ing). Accordingly, there are layered channels which are structured such that channels higher up in the hierarchy dominate those below. That is to say, a video at 100% opacity at a higher level will ensure that all channels below, even if active, are not visible since that channel is taking up 100% of the video feed. Audio, given that the sense is not a zero-sum game, will still mix with all layers below.

Each channel then has columns, in which each clip is housed. Clips, when finished, will default to the channel behaviour for what to do when a clip terminates. This is usually set to replay the clip. It can be overridden in the clip interface itself to play the next clip, or to loop “x” times and then play the next clip, etc.

### 3.2 - Channel Inputs
Resolume supports many different kinds of inputs. It supports video and audio directly via drag-and-drop into the appropriate channel column, but also more nuanced forms, such as NDI (network device interface), Spout (Windows only) and Syphon (Mac only).

Currently, given that CoBe operates on Windows, the bridge between Unity and Resolume is formed via Spout. The main camera object in Unity has upon it a “Spout Sender” component. This component broadcasts the main camera’s feed into Spout. Resolume in turn has a Spout receiver, which receives the feed. Once in Resolume, and if the channel and column are selected, the feed will be sent through the projectors.

OBS Studio (a separate software) also has a NewTek NDI plugin which allows for content in OBS to be broadcast via NDI. Resolume contains an NDI receiver and can accordingly capture specific NDI feeds (if there are multiple) and then relay these through the projectors. To display powerpoints for example, one can set OBS to capture the main display window, and then rig the NDI output to the main display window input. This can then be caught by Resolume.

### 3.3 - Mapping
By far the most tricky part, mapping is both time-intensive and detail-oriented. To initiate a mapping process, navigate to the top bar → Output → Show Test Card. This will replace the Resolume inputs with a test card which yields clear orientational information and a grid that highlights mapping incongruities. To move on to the actual mapping interface, navigate to the top bar → Output → Advanced.

#### 3.3.1 - Mapping Basics
The menu you see before you is the root in which the entire mapping process takes place. The entire process works on the basis of slices.

##### 3.3.1.1 - Input Selection
The channels in the default Resolume interface allows the user to build a composition by controlling the layering, but this composition now needs to be parceled out to the outputs. The Input Selection tab accordingly allows the user to define what segments of the composition (or other input) each output device should receive.

This process is simple: every screen in the inputs section represents either an output device (a physical screen) or a routing for further capture by software (NDI or Spout). When a screen is initiated, it defaults to a “virtual screen”, but should be swapped to represent the actual target screen. The slices under each screen is how the user parcels out what that given screen should see from the available sources. Each slice is mapped to an input source (the composition by default). By controlling the dimension and placement of the slice, the user defines the segment of that source that will be sent to the output device.

Note that this step simply involves selecting the inputs to be worked with, and the arrangement of how and where these inputs should show up on the corresponding screen happens in the next step.

For CoBe, there are four screens corresponding to each of the projectors around the arena. These screens are labeled according to their position, taking on the name of “Close”, “Far”, “Right” and “Left”. Each screen has only a single slice as each projector only requires a single rectangular portion of the composition.

However, while Resolume offers an edge-blending option for slices (soft-edge check box), the process is quite complicated. If all four screens were to sample from the same composition with overlap, Resolume miscalculates the blended edges resulting in a dark spot in the middle of the arena. This would also then void the extra brightness from having four projectors since anywhere there is overlap, the edge-blending would reduce the brightness to that of a single projector. To handle this situation there are two additional screens: CF-Mirror and RL-Mirror.

Each mirror corresponds to a virtual output, and the input for the single slice of each mirror is the entire composition, essentially replicating the composition in full. The slices for the “Close” and “Far” Screens then use the CF-Mirror as their source, while the slices for the “Right” and “Left” screens use the RL-Mirror as their source. Since each complement now draws on a different source (even though the root source is unchanged), the edge-blending only applies to each set of projectors rather than to all four together. What this implies is that the right and left projectors have an edge-blended seam running along their middle, and they are completely independent from the far and close projectors which also share an edge-blended seam along their middle. This arrangement means that the composition is fully projected twice across the entire arena, which has several implications:

* The arena will be double the brightness of the joint edge-blended set-up.
* The edge-blending isn’t miscalculated since it’s only along a single seam for each pair.
* Mapping misalignments are much more visible if one complement doesn’t line up perfectly with the other since the composition is projected twice and there is no edge-blending between complements.

##### 3.3.1.2 - Output
The Output Transformation tab is where the actual mapping takes place, in which the user decides where on the output device screen the slices should appear. The actual mapping process will follow in the next section, and so this section serves mainly as an introduction to the menu and options available. 

When navigating to this tab, one will note that the screens and slices arrangement is unchanged. To begin mapping an output, the input slice must be selected. By default, the “Transform” tab is selected which allows the user to make more large-scale changes to the mapping. However, for more detailed mapping, the user will need to move on to the “Edit Points” tab, which allows for much more detailed changes.

Once selected, the “Edit Points” menu allows the user to manipulate the four corner points of the input slice. The large squares indicate the boundaries of the rectangular space, whereas the small squares represent the points themselves. When modifying the corner points in the early phase of the mapping, it is better to move the larger square since this will actually restrict the field. At the later stages of mapping, modifying the larger square for a corner point could throw off the entire mapping, and the small square should instead be moved.

When clicking on a slice, under the “Warping” menu one can add additional subdivisions to the grid to make more fine-tuned adjustments. The point mode can also be changed to Bezier if curves are needed.

When clicking on a point while “Edit Points” is active, the coordinate pixels for that point will appear in the slice menu. One can manually modify the pixel coordinates using the “+” and “-” icons in the menu, or simply use the keyboard directional keys.

#### 3.3.2 - Physical Mapping
This phase is the longest phase, and the most detailed. The entire phase is conducted from the “Edit Points” menu of the Output Transform tab. The steps are as follows:

##### 3.3.2.1 - Step 1. Map a 90-Degree Angle
This is by far one of the most important steps. With a corner as close to 90-degrees as you can make it, you will save yourself a lot of spot-corrections later. 

Choose a root projector - I usually choose the closest - and get the bottom edge of said projector to line up straight. I usually use a reference for this, like a line on the floor. Choose a second projector - I usually choose the left since it’s closer to the desk - and bring its bottom edge into perpendicular alignment with the root projector to form the first corner. As per the previous point on cutting corners, don’t feel the need to double-cover the corner. Perform the same alignment exercise with the right projector, followed by the far projector. It is not so important for the arena to be square as it is to have right angles at its corners (a rectangular arena is perfectly fine).

##### 3.3.2.2 - Step 2.  Align Center Lines
The next step is to align the center lines of all the projectors. I usually do this by introducing a rule: the center line of each given projector represents the “true” line for that side of the arena. That is to say, the center line of the “Close” projector is the line that the left and right projectors need to be aligned to.

Regardless as to the method chosen, once finished, **save your progress**. Save & Close the advanced window, and close Resolume (and choose save on closing).

###### 3.3.2.2.1 - Method: Round Robin
Start with a rough alignment and then become increasingly fine, working in a circular fashion. The process is inexact and iterative: lining up the close projector to the center line of the right projector will move the center line of the close projector. Realigning the right projector to the close will then move its own center line and the close projector will need to be again recalibrated. Because of this circular dependency, I’ve found it better to adjust all projectors in a continuous circulating fashion. Adjust each in turn to the best you can in that adjustment round and then move on to the next projector. As a collective, they will all become more tuned more quickly than focusing on a single pairing and then realizing some other projector is far off, throwing off all the fine-detailed work you just did.

###### 3.3.2.2.2 - (FAILED) Method: Fix the Center Line
This method was attempted during the workshop session and produced excessive warping.

Original method description:
_As an alternative, an idea I’ve just thought of (but have not tested): one can fix the center point by creating a subdivision along the axis that runs to the arena centerpoint. In doing so, the center point will not move when adjusting the corners of a given projector to another projector’s center line._

##### 3.3.2.3 - Step 3.  Align Centers
In this step, the user aligns the center point of the arena as projected by each projector. I usually do this by choosing a reference projector’s center, and then aligning all the other projectors to that reference. This would incorporate some error, but having the mapping map the exact center doesn’t bear much weight if the error is minor.

If the method used in the last step was to fix the center line, then choosing a reference projector would not be reliable since the center point would, like the centerline, not have moved while adjusting the bounds. Instead an arbitrary point would need to be selected for the arena center and all projectors mapped to that point.

When finished, **save again**.

##### 3.3.2.4 - Step 4.  Choose the Dependent Complement (DC)
The dependent complement refers to the projector pair that will bear the entire warping burden, conforming to the arena projected by the independent complement. I usually select the close and far complement.

##### 3.3.2.5 - Step 5.  Align the Independent Complement (IC) Seam
** **A note on alignment:** The mapper should only ever concern themselves with the mapping point itself and not with interstitial zones between mapping points. If these zones need to be addressed, add more mapping points. Once placed, mapping points are only manually alterable, unlike interstitial points which will move when adjacent points are changed. Finding a golden middle in an early mapping stage between a mapping point and interstitial zone will effectively “lock” a mapping point out of synch, whereas that interstitial zone may later be corrected during the mapping process and void this initial compromise.

The only mapping to be done for the IC is along its seam to make sure that the lines meet up nicely. If the lines along the seam are irregular, then no amount of mapping with the DC will create a uniform image.

##### 3.3.2.6 - Step 6.  DC Perpendicular Alignment
Begin aligning the DC with increasing granularity in the direction perpendicular to the DC’s seam axis.

The procedure for doing so is to subsequently add subdivisions (I usually stop at 3), mapping the new division lines each time. Note that in this phase the mapper should only concern themselves with the alignment at the points themselves (which are at the extremities), not with the middle of the projection area - these middle points will be handled in the next phase.

As always, **save** when finished.

##### 3.3.2.7 - Step 7.  DC Parallel Alignment
Begin aligning DC with increasing granularity in the direction parallel to the DC’s seam axis.

The procedure is the same as with the perpendicular alignment, though I usually stop at 2 subdivisions in this direction. The addition of each subdivision in this orientation creates many more adjustment points as there are already many perpendicular subdivision lines to intersect with. Every time a subdivision is added, pass over all new points one at a time and adjust the mapping.

When finished with the operation, save and review the full arena with all projectors active. The mapping process is now complete.

