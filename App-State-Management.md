Although we could let redux manage all state, we will choose for a more separated approach.

In short, DraftJS will manage everything that is actually in the editor. <br>
Redux will manage the rest.

DrafJS:
- editorState
- hoverbar
- mediabar

Redux:
- modal
- api communication
- all things not mentioned here