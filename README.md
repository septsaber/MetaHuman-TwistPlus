# MetaHuman TwistPlus Control Rig

A drop-in enhancement for the native MetaHuman Control Rig, focused on limb twist, FK/IK pose matching, and animation bake round-trips.

**TwistPlus does not replace the native Two Bone IK.** It layers a more stable twist, pole vector matching, and bake-back workflow on top of the existing solve.

---

## Demo

https://github.com/user-attachments/assets/a80acdc3-65ce-4ca9-940c-2e26369173fc

---

## If you've hit any of these, this is for you

- The elbow or knee shifts slightly when you switch from FK to IK
- The arm or leg snaps into a different twist during an FK/IK switch
- Auto twist works on one side and comes out reversed on the other
- Twist behaves incorrectly on IK hands/feet, especially with a Reverse Foot setup
- Scrubbing backwards or skipping frames in Sequencer gives different results than playback
- After baking animation back to the Control Rig, twist is no longer editable
- Toggling between auto and manual twist causes a visible pop

---

## What it fixes

### 1. Elbow and knee drift on FK/IK switch

The native FK→IK match places the pole vector approximately, via a parent-space conversion. It doesn't guarantee the pole lands in the actual bend plane of the current FK pose.

Once IK takes over, the Two Bone IK solver may pick a slightly different bend plane, and the elbow or knee moves.

TwistPlus computes the true FK bend direction by geometric projection from the root, mid, and end joint positions, then re-places the pole vector along that direction. The end effector stays put — and so does the middle joint.

Near full extension, the system falls back to the native pole position, so a degenerate bend direction can't cause a random flip.

### 2. Twist lost or popping on FK/IK switch

Two Bone IK's secondary axis alignment can overwrite whatever roll the limb was carrying before the switch, producing a sudden twist in the arm or leg.

TwistPlus caches the FK pose, waits for the real IK solve to finish, then projects both the FK and IK secondary axes onto the plane perpendicular to the bone's long axis and derives the missing twist with a signed `atan2`.

This matches axial rotation only. Swing from the bend plane is never mistaken for roll.

### 3. No assumption that a fixed local axis is the twist axis

MetaHuman arms, legs, and mirrored left/right bones don't all share one local axis and sign convention.

TwistPlus derives the real bone long axis from neighbouring joint positions, every frame:

```text
TwistAxis = Normalize(NextBonePosition - CurrentBonePosition)
```

Left and right limbs each keep their own mirror and control-direction calibration, so you don't get one side working and the other inverted.

### 4. Correct handling of IK control, bone, and Reverse Foot spaces

Hand and foot IK controls usually carry offsets, parent spaces, mirroring, and Reverse Foot relationships. The control's world rotation is not the target rotation of the end bone — subtracting one from the other produces incorrect twist.

TwistPlus uses the control-to-bone offset captured from the initial pose to bring the control orientation into bone space before computing. For legs, it reads the effector that Reverse Foot actually hands to the IK solver, not just the top-level foot control.

### 5. No second "zero roll IK" pass

Running IK a second time, or setting `SecondaryAxisWeight` to zero, does not give you a unique zero-twist pose. The second solve can also read a different pole vector state, making the result depend on the previous frame or on evaluation order.

TwistPlus only reads the IK result the real forward solve already produced this frame. It does not re-run IK and does not touch the pole vector twice. Playback, scrubbing, frame skipping, and repeated evaluation all agree.

### 6. Hand and foot orientation preserved, upper/lower split supported

Upper arm and forearm — thigh and calf — each get their own twist. Rotations are applied upper-first, with counter-compensation on the next bone down.

You get control over how twist distributes between the two segments without the hand or foot orientation being dragged along by it.

### 7. Auto, manual, and bake workflows all covered

Each limb exposes:

- Auto Compute Twist toggle
- Upper/lower distribution weights
- Manual twist control
- Auto → manual handoff with no pop
- FK/IK twist matching
- Backward solve twist recovery

Auto mode doesn't destroy manual curves an animator has already authored. Turn auto off and you continue editing from the current pose. Baking animation back to the Control Rig restores adjustable twist controls, not just a final baked bone pose.

---

## Known limitations

- Developed and tested against the MetaHuman rig as it shipped in the versions we use in production. Epic iterates on the MetaHuman Control Rig; behaviour on other versions is untested.
- Tested on standard MetaHuman skeletons. Custom or heavily modified rigs are not covered.
- Near-full-extension pole handling falls back to native behaviour by design. If your animation lives in that range, expect native-equivalent results there.
- Edge cases outside our own production needs almost certainly exist.

## Support

Provided as-is. This came out of production on our own project and is shared in case it's useful to someone else. **No support, no issue tracking, no roadmap.** Fork it and take it wherever you need.

If you want to talk about it, our Discord is here: https://discord.com/invite/h3YBzBjTPd — please use the **#technical-exchange** channel, since the server is primarily for the game.

Shared as a learning reference. This builds on Epic's MetaHuman Control Rig and is subject to Epic's licensing terms — check them before using this in a commercial project.

---

## Credits

Built by Shen Haoqing at Zero String Studio while working on *Ripple Lane 101: Moments with You*.

The character in the demo footage is from that project — [Steam page](https://store.steampowered.com/app/4952500/101/?utm_source=github&utm_campaign=twistplus).


## Installation

### Requirements

- **Unreal Engine 5.7+** (the `.uasset` was saved in UE 5.7 and will not load in earlier versions)
- Built-in plugins enabled: **ControlRig** and **ControlRigSpline**

### Setup

1. Place `CR_MetaHuman_TwistPlus.uasset` at this exact path in your project:

   ```text
   <YourProject>/Content/CommunityRig/CR_MetaHuman_TwistPlus.uasset
   ```

   > **Important:** Do not copy the `.uasset` directly into a different `Content/` subfolder via Windows Explorer / Finder. Unreal's RigVM stores the asset's full package path (`/Game/CommunityRig/CR_MetaHuman_TwistPlus`) inside internal function reference nodes and will not auto-remap them on load, causing `missing function` compile errors.

2. Open your project and verify that `CR_MetaHuman_TwistPlus` compiles with no errors.
3. If you want to move the asset to another folder, **move it inside Unreal Editor's Content Browser** and save — the editor will rewrite all internal function references automatically.
4. *(Optional)* In **Preview Scene Settings**, assign your own MetaHuman body Skeletal Mesh if the preview viewport appears without a mesh.

---
