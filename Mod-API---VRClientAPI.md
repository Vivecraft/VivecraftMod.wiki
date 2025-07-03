You can find the full javadoc for the VRClientAPI [here](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html).

Allows to interact with the local main player side of Vivecraft:
- Check VR states with [`isVRInitialized`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#isVRInitialized()) and [`isVRActive`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#isVRActive()).
- register Trackers/Modules for the Local Player with [`addClientRegistrationHandler`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#addClientRegistrationHandler(java.util.function.Consumer)).
- get the players device/body part data in different spaces:
  - positions relative to the players room can be received with:
    - [`getLatestRoomPose`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getLatestRoomPose()): gets the most up to date poses, updated every frame.
    - [`getPostTickRoomPose`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getPostTickRoomPose()): gets the poses from the last tick, updated every game tick.
  - positions relative to the world can be received with:
    - [`getPreTickWorldPose`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getPreTickWorldPose()): gets the poses from the last tick, updated before every game tick.
    - [`getPostTickWorldPose`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getPostTickWorldPose()): gets the poses from the last tick, updated after every game tick.
    - [`getWorldRenderPose`:](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getWorldRenderPose()) gets the most up to date poses, updated every frame.
- get world poses of previous ticks with [`getHistoricalVRPoses`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getHistoricalVRPoses()), this has built in methods to get the speed and movement direction of body parts.
- trigger haptics with [`triggerHapticPulse`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#triggerHapticPulse(org.vivecraft.api.data.VRBodyPart,float,float,float,float))
- get some information about the players setup, with:
  - [`isSeated`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#isSeated()): If the player plays without controllers, and instead with mouse and keyboard.
  - [`isLeftHanded`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#isLeftHanded()): If the player uses the left hand as the dominant hand.
  - [`getFBTMode`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getFBTMode()): If the player has any Full Body Trackers available.
  - [`getWorldScale`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#getWorldScale()): If the player has scaled the world to be smaller or bigger.
- show hide the VR keyboard with:
  - [`openKeyboard`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#openKeyboard(org.vivecraft.api.client.data.OpenKeyboardContext)): show the keyboard,respecting the players preferences for when it should show, by providing the right[`OpenKeyboardContext`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/data/OpenKeyboardContext.html) for your situation.
  - [`closeKeyboard`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRClientAPI.html#closeKeyboard(org.vivecraft.api.client.data.CloseKeyboardContext)): closes the keyboard,respecting the players preferences for when it should close, by providing the right[`CloseKeyboardContext`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/data/CloseKeyboardContext.html) for your situation.