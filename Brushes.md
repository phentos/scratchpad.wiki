## Aren't really brushes...
As of v0.5, we have four brushes (8 counting the inverted color state, 2 thinking in terms of similarity): `flat`, `circle`, `dot`, and `fan`. These are actually two brushes with minor changes to become four.  

### `flat`
<img src="https://github.com/phentos/scratchpad/assets/40075433/0c29e461-704a-42e2-b9a4-c9e16793915a" height="150" width="400">  <br><br>


From one position to the next, draw a line `penSize` wide. At very low speeds, this creates a spindly, almost hairy mess, but at high speeds it creates blocks. Coded the same as fan, but the previous stroke updates every event instead of only the initial.  

### `fan`  
<img src="https://github.com/phentos/scratchpad/assets/40075433/b640dfc6-81ff-440f-a3d9-3b9fa5297917" height="150" width="400">  
<br><br>  


From the start position to all subsequent positions, draw a line `penSize` wide. Coded the same as `fan`, but the previous stroke is never updated after start.  

### `dot`
<img src="https://github.com/phentos/scratchpad/assets/40075433/3c9b6552-25b3-4d89-bb69-3f2d5e17a0a3" height="150" width="400">  
<br><br>


At the event position, `fill` an `arc` with radius `penSize` (create a filled `circle`).

### `circle`
<img src="https://github.com/phentos/scratchpad/assets/40075433/33c24407-ea17-488e-bad5-64782fd50cb1" height="150" width="400">  
<br><br>


At the event position, `stroke` an `arc` with radius `penSize` (create a hollow `dot`). Very, very, *very* good at naturally creating 3D-seeming tunnels.  