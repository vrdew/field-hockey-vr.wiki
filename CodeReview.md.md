# Code Review

## Available Features

### Scripts

1. Ball Spawn and Ball Movement logic are available in the BallSpawner.cs script.
2. Ball Collision logic with Body and Goal is available in BodyCollider.cs and Goal.cs respectively.
3. The data storage and data transfer of the attemps is done by DataManager.cs in the MainScene and then accessed by by SaveLoadManager.cs, HighScoreTable.cs and SummaryData.cs in Scenes 8 and 9.
4. The GoalAttempt.cs contains the goal attempt class
5. We use JSON for transferring and saving the data
6. MultiScript.cs is for transferring the selected goal regions when targetted shots mode is being accessed
7. The SceneTransitionManager.cs is reposnible for the transition between scenes on clicking certain buttons and the FadeScreen.cs is for giving an effect on changing scenes
8. The Mirror Movement is done by the MirrorMovement.cs script but its not being used currently
9. Scripts not talked about here are pretty simple and self explanatory by their name itself like FPS.cs and CountdownTimer.cs

### Unity

1. Basic Interaction with Button in the Canvas

- Make a Collider and Surface in the Canvas due to its size
- Then on the Canvas add a box collider with a collider surface script that has been available in all in one SDK
- On the Surface add a Plane Surface Script which is available in all in One SDK also
- Lastly, on the Canvas, you can see the implementation of the following

![](Images/canvas.png)

Pro tip: Instead of all the bs above, just cpy paste it from one of the existing scenes and start from there.

2. We have idle pose and then walking, walking backwards, left turn and right turn
3. Always keep OVRCameraRigInteraction at 0, 0, 0 and position only the OVRCameraRig in all scenes
4. The Canvas in each scene has the same position, keep it that way.
5. Easy Collider Editor: For adding the colliders to the avatar

   Its quite easy as the name suggests, just select the avatar, got to Window > Easy Collider Editor > Select Child Meshes > Click on    Auto Skinned > Scroll and Click on Generate Colliders. 

   Troubleshooting: if its saying no parts or stuff like that found, repair the Avatar properly.

## Future Feature Requests

### Login and Sign Up Portal for 5 Users

Objective: Create a login and sign-up system to authenticate up to 5 users.
Steps:

1. Design UI for Login and Sign Up:

• Create input fields for username and password.
• Add buttons for login and sign up.
• Display error messages for invalid inputs.

2. Backend Setup:
   • Use a simple local storage solution (e.g., SQL) for storing user credentials.
   • Implement user authentication and validation logic.

### Multi Shooter Mode

#### There is an archived version of the scene available in Assets/Scenes/Archives and you can start from there for building the scene

Objective: Enable multiple shooters to participate in the training session simultaneously.

Steps:

1. Shooter Configuration:

• Add support for multiple shooter objects in the scene.

• Ensure each shooter has independent behavior and shooting logic.

2. Shooting Logic:

• Update the shooting logic to handle multiple shooters.

• Ensure shots are synchronized and do not interfere with each other.

3. UI for Mode Selection:

• Create a menu for selecting multi-shooter mode.

• Allow users to configure the number of shooters.
