# Bunty — face refinement QA

## Changes

- Added a packed, high-resolution projected face-detail texture with defined brows, lids and lips.
- Added two domed eye surfaces with glossy iris materials. Gaze controls move the iris texture.
- Added subtle skin micro-bump and localized warmth.
- Aligned the mouth deformation and interior with the refined lips.
- Preserved the original body mesh, outfit, rig and actions.

## Evidence

Before.png shows the original close-up. Neutral.png, Happy.png, Blink.png and Look_Left.png show the revised model under the same studio camera and lighting.

## Limitations

The face retains the source triangulated topology. The eye surfaces and driven texture gaze approximate real eyeballs. Blinks compress the surfaces and eyelid deformation. The character retains a stylized appearance. Close-up lip-sync and extreme expressions still need shot-specific review.

The earlier 16,318 component count was based on raw mesh connectivity. A later position-welded audit found 55 components at six decimal places. This does not establish that every remaining boundary is a hole. No wholesale retopology was performed.

This face pass does not establish full production approval or complete the requested animated body QA.
