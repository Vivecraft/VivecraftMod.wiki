You can find the full javadoc for the VRRenderingAPI [here](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRRenderingAPI.html).

Allows to interact with the rendering side of Vivecraft:
- check the render state with:
  - [`isVanillaRenderPass`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRRenderingAPI.html#isVanillaRenderPass()): `true` if Vivecraft is currently inactive, and the game is rendering normally.
  - [`isFirstRenderPass`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRRenderingAPI.html#isFirstRenderPass()): `true` if Vivecraft is currently rendering the world for the first time this frame.
  - [`getCurrentRenderPass`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRRenderingAPI.html#getCurrentRenderPass()): returns more information about which perspective is currently being rendered. See [`RenderPass`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/data/RenderPass.html) for available options.
- helpers for rendering at the hands:
  - [`getHandRenderPos`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRRenderingAPI.html#getHandRenderPos(InteractionHand)): to get the render position of the hand, this also handles the hand position for the seated players.
  - [`setupRenderingAtHand`](https://vivecraft.github.io/javadoc/org/vivecraft/api/client/VRRenderingAPI.html#setupRenderingAtHand(InteractionHand,PoseStack)): sets the given PoseStack/Matrix to render at the hand.