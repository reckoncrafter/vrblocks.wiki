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

# Level Design
We have created a Google Doc to define each level's key elements, including a sketch of the level, the level's objective(s), star rating requirements, unlocks upon completion, and other notes. The document can be viewed [here](https://docs.google.com/document/d/1asW-aQzCYENZriPZfZXiuVGHHNoUHwOSYthGAnmwEsk/edit?tab=t.0).

We have also created a dedicated Figma project for sketching out the level layouts using an isometric block-based style, including reusable assets for easier level creation. This project can be viewed [here](https://www.figma.com/design/Kk4WylaqCZOelx06ohDo7q/VR-Blocks-Level-Design-Sketches?node-id=2156-1881&p=f&t=G4WLzqe7nQaKixhH-0).