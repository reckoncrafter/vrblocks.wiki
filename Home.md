Welcome to the vrblocks wiki!

This wiki is an aid for additional contributors to understand how the current codebase is organized.

Admittedly, we have not been faithful adherents of the tenets of Object Oriented Programming, and there is a lot of cross cutting between objects, a lot of public variables, and little respect for object hierarchies.

Nothing some good ol' documentation can't fix!

# Overview
This project has the following major parts.
- The UI
  - [[PlayerUIManager]]
  - [[LevelUIManager]]
  - [[HandBoundUIHandler]]
  - [[GameStartMenuManager]]
- The execution logic
  - [[ExecutionDirector]]
  - [[TurtleMovement]]
  - [[TurtleCommand]]
- The interaction
  - [[ControllerModels]]
  - [[SnapTurnDynamicReassignment]]
  - [[ControlTutorialHandler]]
  - [[BlockGrabInteractable]]
  - [[ControlSchemeIndicator]]
- The block snapping mechanism
  - [[BlockSnapping]]
  - [[CollisionForwarding]]
  - [[SnappedForwarding]]


Not included here are Components provided by the Unity XR Interaction Toolkit, like <code>LocomotionSystem</code>, as complete documentation already exists for these Components on the Unity website.
