# [ExecutionDirector](/reckoncrafter/vrblocks/blob/main/Assets/Scripts/ExecutionDirector.cs)
ExecutionDirector is a script, generally attached to it's own object in the scene, that manages the interaction between the code blocks, specifically their [[TurtleCommand]] components, and the [[TurtleMovement]] script, attached to the Turtle character.

Its behavior begins at the `StartButtonPressed` function, which is bound to the `StartButton.onSelectEntered` event.

It goes through the following steps.
- Clearing any previous state and initializing empty data structures
- `AssembleScopes()` which reads through the current list of blocks in the stack beneath the "Start Queue" block, and any "Function" blocks, and notes the positions of any control flow code blocks, and checks that their positions are syntactically valid.
- Filling data structures with data necessary for execution.
- Starting the main loop.

## `MainLoop()`
The `MainLoop` function is responsible for the execution logic that actually interprets the code blocks, and causes the turtle character to move in the scene. It checks various properties, and decides what actions to take based on the `TurtleCommand::commandEnum` value of the blocks in the "Queue".

- Control flow statements affect the `instructionPointer`, which is the current index of the assembled list of `GameObject` references to the blocks in the "Queue". The beginnings of control flow statements will push a new `ScopeData` to the `scopes` variable, which contains information about the positions of the code blocks that compose the control flow statment.
- Instruction statements result in a call to one of the various `TurtleMovement` functions.
- Function call blocks push a new `FunctionData` to the `CallStack`, which moves the current state of execution to the new list referenced by the `FunctionCallBlock::FunctionID`.