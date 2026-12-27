# Bunty — Stage 04 technical report

## Deliverable

The master retains the existing character and body rig. It contains 91 rig bones, 63 character shape keys and 53 actions at the time of the final save. The QA scene contains a chair, floor, camera and lighting. Textures and the dialogue WAV are packed. The file was reopened in Blender 5.3.1 and the facial drivers and several acting frames were checked.

## Facial work

Independent brow lowering, upper/lower lid, cheek and mouth-corner controls were added. Expression presets include all requested expressions, with surprised and shocked variants. The 13 viseme controls include Rest and the requested mouth shapes. The expression, eye-control and viseme sheets show rendered tests. The dialogue action combines head motion, blinking, gesture and expression changes with timed mouth shapes.

The dialogue is “Hey. Are you okay?” using a locally synthesized Indian English voice. Word timing was aligned manually to the viseme curves. The WAV is packed in the master and the two dialogue videos include audio.

## Body validation

Walking, running, sitting/standing, turning, shoulder, elbow, wrist, finger, hip, knee, ankle and foot-roll tests are included. The sitting test uses a physical chair in the QA scene. Hip blending and shoulder/clavicle weights were revised after the initial audit. The final metric file samples 42 frames across the actions and records regional edge stretch. All sampled coordinates were finite.

For edges between 0.0005 and 0.025 local units, the final worst sampled hip 99th-percentile length ratio was 1.793. The overhead shoulder test reached 2.656 at the 99th percentile, with 4.866% of sampled shoulder edges above twice their rest length. These measurements flag areas to inspect and do not prove absence of clipping. The body and dialogue videos were rendered before the last small hair polish. The final metric audit and rig views use the saved master.

## Topology and hair

The source remains a dense triangulated mesh. Split vertices and seams account for much of the raw connectivity count. The earlier position-welded audit found 55 components. No whole-character retopology was performed. Regional weight edits reduced hip stretching. Hair was examined in color and clay, lightly smoothed and given an inset dark underlay to reduce visible pinholes. The final hair close-up is included. Some sculpted grooves and small indentations remain.

## Controls

Select Bunty_Rig in Pose Mode. Body controls are grouped in bone collections. CTRL_Root contains the arm and leg IK/FK switches. CTRL_Head contains the facial, expression and viseme properties. Choose actions in the Action Editor. The Stage04 dialogue, body detail, sit/stand, turn and viseme transition actions are retained in the file. The embedded production guide describes the original control workflow.

## Remaining limitations

- The extreme overhead shoulder pose still stretches some jacket and shoulder edges. Review extreme poses and add shot-specific correctives if needed.
- The source facial topology is triangulated and the eye surfaces are approximations. Blink compression, close-up mouth opening and extreme gaze can show artifacts.
- Visemes are manually timed for the example line. New dialogue needs its own phoneme timing and animation review.
- Hair smoothing is conservative. Some indentations remain in the original sculpt.
- The sampled tests do not establish collision-free motion for every possible pose. Foot contact, chair contact and clothing should be checked in each shot.
- No second-character interaction or export validation was performed in this stage. Those belong to the subsequent production integration test.

## Evidence

Rig_Front/Side/Back are rendered views with projected control joints. Body_Deformation_Sheet and Chair_Turn_Sheet show sampled poses. Walking, Running, Sitting_Standing and Turning are rendered clips. Dialogue_Lipsync and Closeup_Face_Animation contain the spoken cue. Facial_Expression_Sheet, Viseme_Sheet and Eye_Control_Sheet document the facial tests. The JSON files contain the measured edge ratios.

## Verdict

Stage 04 provides a reusable working rig and test material. It is suitable for supervised shot development. Extreme shoulder motion and close-up dialogue need review before unrestricted episode use.
