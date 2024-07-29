# FAQs

### How the OVRCameraRig works in the main scene?

The OVR Camera rig is supposed to be kept at the same level as the ground inside the body for it to work accurately so the field is kept at y=0 and so is the camera rig, but the for the body it is somehwre in the middle of the body. Adjust the camera rig to the body and it will work fine.

### How to make the mirror?

The mirror is basically a quad with a render texture and mirror material attached to it. Just check out this tutorial for more info: https://www.youtube.com/watch?v=txF4t1qynyk

### How to retarget movement?

Using the meta movement all in one SDK:

1. Add the T Pose Avatar to the design-assets. Then go to Rig and change it from Generic to Humanoid
2. Then Configure Avatar go to Muscles and Settings and turn on Transaltion DoF in the very end. Click Apply.
3. The click on the avatar. Click on Game Object in the bar above, go to Movement > Setup Character for body tracking > Format using Unity Humanoid.
4. Then select the avatr. Clikc on game Object in the bar above, go to Movement Samples> Body Tracking > Animation Rigging > Retargetting full body constraints.
5. Select full body for the avatar in its settings (Change to full body from upper body)
