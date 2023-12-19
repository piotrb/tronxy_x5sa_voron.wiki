# 1. Shopping

## 1. For the Frame

You will need to order a few extrusion pieces:
* 420mm (x2) with m5 tap on both ends
* 360mm (x1) no tap
* 405mm (x1) M5 tap on one side only (both sides is ok, but only need one)

I had good success with this store: https://www.aliexpress.com/store/911747370 they have preset sized extrusions, but they will cut/tap them on request. They did that quite quickly for me and the packaging was great too, good padding, so there little change of damage in transit.

While you're there also pick up:
* (at least 4pcs, they sold them in increments of 5) LM8LUU 8mm High quality Longer Linear Ball Bearing from them

The stock linear bearings can be damaged easily when trying to de-flange them .. so you may as well have spares, and they seemed smoother for me when I replaced them anyways.

# 2. Frame

Assemble the frame as per the Tronxy spec

Have a look over the blind joint information in the Trident Manual (Page 10)
https://github.com/VoronDesign/Voron-Trident/blob/main/Manual/Assembly_Manual_Trident.pdf

> [!IMPORTANT]
> Print out the drill guides for the blind joints as well as the spacing helpers. (you can print this in PLA if that makes it easier, these are disposable helpers)
> 
> You can find them in `STL/Frame` folder of the repo. These are specifically `105mm Y Alignment Spacer x2.stl`, `115mm Extrusion Drill Guide.stl` and `Back Center Drill Guide A.stl` (as well as the `Back Center Drill Guide B.stl` counterpart). You will need the last two in a second.

Drill out the ~4 mm access holes through the wide end of the 2040 extrusions as per the guide.

What this looks like:
![PHOTO-2023-12-11-10-32-34](https://github.com/piotrb/tronxy_x5sa_voron/assets/13251/9716e8e5-70cd-44ae-a9ce-28f93758f804)

> [!NOTE]
> TODO: add some photos/drawings on how to do this

Take off the top pieces of the frame, and slide in the pre-threaded cross-bars (420mm pieces) with M5x16 BHCS screws, and tighten them through the access holes. Use the spacing guides to help align the spacing to be as close a possible to even.

Between the Trident Assembly guide and the Trident Frame Upgrade guide you can find some tips visually on how this is supposed to come together. We're just using slightly different lengths of the drill guides.

https://github.com/VoronDesign/Voron-Trident/blob/main/Manual/Frame_Upgrade_Trident.pdf

> [!IMPORTANT]
> Also print out the bottom drill guides ..  (you can print this in PLA if that makes it easier, these are disposable helpers)

For the bottom access holes, I made a different kind of guide, made up of 2 parts, you slot it into the extrusion, and drill with a 3mm drill in the right spot which should be centered on the extrusion.

> [!NOTE]
> TODO: add some photos/drawings on how to do this

You will need to do a similar thing with the 405mm piece, just with a single screw, take apart as much of the frame as needed (probably just the two bottom screws holding the back bottom extrusion) and slide the vertical piece in. Tighten it using the access hole you made. This being exactly centered is not as big of a deal.

> [!IMPORTANT]
> Print out the back corner braces (ABS) (from the Trident STLs)
> 
> Located: https://github.com/VoronDesign/Voron-Trident/tree/main/STLs/Z_Assembly .. specifically `z_rear_extrusionbracket_left.stl` and `z_rear_extrusionbracket_right.stl`.

Secure them loosely to the frame (why not, take care of the loose piece of extrusion)

