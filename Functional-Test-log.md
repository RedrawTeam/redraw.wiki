| Functional Test | Test Passing (P/F) | Explanation/Comments |
| --- | --- | --- |
| **Canvas Mouse Interaction** | | |
| Drag mouse within MP at empty or final MP state: | P | Drawing functionality is working as intended currently with the GUI |
| Drag mouse within MP at intermediate state: | P | Even during intermediate states the drawing functionality can be done using the GUI |
| Drag mouse outside of MP: | P | The mouse should not draw while dragging outside of the MP, which is working as intended |
| **Seek Forward** | | |
| Click "seek forward" on empty MP with generate toggle off: | P | Nothing is produced while seeking forward as desired |
| Click "seek forward" on nonempty MP at intermediate state with generate toggle off: | P | It is passing but won't do anything as intended since generate toggle is off |
| Click "seek forward" on nonempty MP at final state with generate toggle off: | P | It is passing but again it won't do anything since generate toggle is off, so this works as intended |
| Click "seek forward" on MP at final or empty state with generate toggle on: | P |New state is predicted with a Gaussian mixture model, though new state not as intelligent as desired. |
| Click "seek forward" on MP at intermediate state with generate toggle on: | P | Working accordingly to gaussian prediction model. |
| **Continuous Play** | | |
| Click the continuous play feature with an empty MP and empty MP state and generate toggle off: | P | Nothing occurs as desired. |
| Click on continuous play with a nonempty MP at intermediate MP State with generate toggle off: | P |Steps through to final MP State with 0.5 second intervals. |
| Click on continuous play with a nonempty MP at a final MP State with generate toggle on: | P | Continuously steps forward and generates new vectors |
| Click on continuous play with a nonempty MP at a intermediate MP State with generate toggle on: | P | Continuously steps forward and appends generated vectors |
| Click on continuous play with an empty MP state with generate toggle on: | P | Does nothing as desired |
| Click on continuous play during active continuous play: | P | Continuous play is paused. |
| **Seek Backward** | | |
| Click the seek backward button in an empty MP state: | P | Does nothing as desired|
| Click the seek backward button in a non-empty MP state: | P | Removes last stroke |
| **Export** | | |
| Click export button on empty MP state: | P | Warning issued, no download initiated. |
| Click export SVG button on empty MP state: | P | Warning issued, no download initiated. |
| Click export button on nonempty MP state: | P | Image exported to downloads folder |
| Click export SVG button on nonempty MP state: | P | SVG exported to downloads folder |
| **Process Image** | | |
| On a non-empty MP panel with the generate toggle off, click the "Import" button and submit a valid nonempty image: | P | Image uploaded, vectorized, and displayed on canvas at final state as desired |
| On a non-empty MP panel with the generate toggle off, click the "Import" button and submit an invalid nonempty image (i.e pdf file): | P | Such files are not eligible for selection and therefore not uploaded |
| **Vector Prediction - Load Model** | | |
| The site is loaded, and after the MP state is loaded, the vector prediction model is loaded: | P | JS Prelim model loaded |
| **Next Stroke** | | |
| The vector prediction model is queried via the "seek forward" button as described in seek forward: | P | Gaussian model queried, new line drawn |
| **Input Domain Boundaries** | | |
| Can we go all the way back until nothing exists: | P | Goes until nothing exists |
| Can you go forward beyond strokes drawn: | P| Generative model works |
| Can you drawn with the min possible line size: | P | Slider works |
| Can you drawn with the max possible line size: | P | Slider works |
| **System Robustness tests** | | |
| Disallows drawing outside MP: | P | Ensures that MP handles invalid input |
| Does it prevent you from uploading wrong image type: | P | Can only upload certain formats |
| **Trash** | | |
| Does it erase a drawn line segment: | P | Clears lines drawn into MP |
| Does it erase an uploaded image: | P | Clears the uploaded image |
| **Rotate Mode** | | |
| Does it rotate a drawn image: | P | Rotates drawn image 90 degrees |
| Does it rotate an uploaded image: | P | Rotates uploaded image 90 degrees |	
| Does it rotate an already rotated image: | P | Rotates uploaded image total 180 degrees |
| **Jackson Pollock Mode** | | |
| Does it generate a splatter like art style: | P | Adds iconic splatters|
| **Andy Warhol Mode** | | |
| Does it produce famous different color grid style on drawn lines: | P | Mimics famous soup can image|
| **Color Dripper Mode** | | |
| Does it get the closest clicked color: | P | Updates color slider value to closest clicked color|
| **Mirror Mode** | | |
| Does it mirror an image horizontally: | P | Mirrors it horizontally|
| Does it mirror an image vertically: | P | Mirrors it vertically|
| Does it mirror an image both directions: | P | Mirrors it both|
| **Shape** | | |
| Does it add a square: | P | Adds a square|
| Does it add a circle: | P | Adds a circle|
| Does it add a triangle: | P | Adds a triangle|
| Does it add a rhombus : | P | Adds a rhombus|
| Does it add a star: | P | Adds a star|
| **Line color** | | |
| Does it set line color to red: | P | Sets line color to red|
| Does it set line color to green: | P | Sets line color to green|
| Does it set line color to blue: | P | Sets line color to blue|
| Does it set line color to white: | P | Sets line color to black when all line colors set to min value|
| Does it set line color to yellow: | P | Sets line color to yellow when red and green colors set to max value|
| Does it set line color to teal: | P | Sets line color to teal when blue and green set to max value |
| Does it set line color to purple: | P | Sets line color to purple when red and blue set to max value |
| **Save Image** | | |
| Does it allow two image states to be saved: | P | Allows going back and forth between two image states |
| Does it allow six image states to be saved: | P | Allows going back and forth between six image states |
| Does it allow six image states to be saved and then exported: | P | Allows going back and forth between six image states to download images|
| **Eraser Mode** | | |
| Does it allow removing of line segments | P | Allows removing of line segments |
| Does it allow removing of line segments to be retrieved by going backwards | P | Allows retrieval of line segments |
| **Fill Mode** | | |
| Can it fill a circle we drawn| P | Fills drawn in circle |
| Can it fill a triangle we drawn| P | Fills drawn in triangle |
| Can it fill a square we drawn| P | Fills drawn in square |
| **State** | | |
| Can it go back and forth states drawn| P | Allows user to slide between states |





