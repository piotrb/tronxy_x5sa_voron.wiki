The XY will require a bunch of work .. 

First of all, there is a number of extrusions needed to be ordered .. 4 in total.

First there is the XY sub-level itself. This design is shared between the 1.8 and Trident.

On the Trident spec, this sub-level is ~105mm down from the top of the frame.

Item | Length | Qty | Instructions
--- | --- | --- | ---
Side Gantry Extrusions | 420mm | 2 | M5 Tap Both Ends
Back Motor Extrusion | 360mm | 1 | 

And then I also decided to use Trident's Back Support (and third Z rail) extrusion for extra support. This sets up the frame for being able to try to go Trident style 3 Z motors eventually.

Item | Length | Qty | Instructions
--- | --- | --- | ---
Back Support Extrusion | 405mm | 1 | M5 Tap One Side

## XY/AB assembly

Mechanically this should all work pretty similar to the 1.8/Trident setup .. but there is subtle differences between them and there will need to be more for this.

For one, the AB motor mounts will need to be altered to fit around a 2040 extrusion, this shouldn't be a big change in itself, so I'm not worried.

The placement of the limit switches will be a bit troublesome. I will probably need to custom design some variant of the X gantry attachment.

I'm going with the Trident style single linear rail design, but the Trident depends on mounting the X limit switch on the Frame end of the gantry (it uses a V2 style X/Y unified limit location). The 1.8 still has split limit switches .. anyways since I'm using the X mount from the Trident, I'll have to modify it to include the limit switch in the toolhead (so its back to 1.8/Switchwire style) .. probably anyways .. as I have the CAD closer to where it needs to be I'll see if there is any way I can re-use the v2/trident limit switch design .. but there may just not be room for it .. in those designs it depends on vertical linear rails, so it can put stuff below the rail Y extrusion .. in the linear rod design, those are in the way there .. so I'd have to find a way to literally flip that design and place all thar ABOVE the Y extrusion.

## Further Notes

The X extrusion will have to be cut to by 40mm to make room for the Voron mounting on it.
484mm -> 444mm

I also played with the XY mounts .. and if I kind of rotate and swap them .. they end up seemingly aligning and fitting .. 

This also means that I would be able to use the fancy voron 2 style unified XY endstop board from the look of it.

 
