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
| Click the continuous play feature with an empty MP and empty MP state and generate toggle off: | P | Nothing occurs like desired |
| Click on continuous play with a nonempty MP at intermediate MP State with generate toggle off: | P |Steps to final MP State, though too quickly. |
| Click on continuous play with a nonempty MP at a final MP State with generate toggle on: | F | Only steps forward once, rather than continuously |
| Click on continuous play with a nonempty MP at a intermediate MP State with generate toggle on: | F | Does not step towards the final state or generate new lines |
| Click on continuous play with an empty MP state with generate toggle on: | P | Does nothing as desired |
| Click on continuous play during active continuous play: | F | Continuous play occurs immediately, so no active period exists |
| **Seek Backward** | | |
| Click the seek backward button in an empty MP state: | P | Does nothing as desired|
| Click the seek backward button in a non-empty MP state: | P | Removes last stroke |
| **Export** | | |
| Click export button on empty MP state: | F | Not implemented |
| Click export button on nonempty MP state: | F | Not implemented |
| Click export button on nonempty MP state and select "SVG.": | P | Download current state as .png file to /Downloads folder. |
| **Process Image** | | |
| On a non-empty MP panel with the generate toggle off, click the "Import" button and submit a valid nonempty image: | P | Image uploaded, vectorized, and displayed on canvas at final state as desired |
| On a non-empty MP panel with the generate toggle off, click the "Import" button and submit an invalid nonempty image (i.e pdf file): | P | Such files not selectable and therefore not uploaded |

| **Vector Prediction - Load Model** | | |
| The site is loaded, and after the MP state is loaded, the vector prediction model is loaded: | P | Prelim model loded |
| **Next Stroke** | | |
| The vector prediction model is queried via the "seek forward" button as described in seek forward: | P | Gaussian model queried, new line drawn |
| **Input Domain Boundaries** | | |
| Can we go all the way back until nothing exists: | P | Goes until nothing exists |
| Can you go forward beyond strokes drawn: | P| Generative model works |
| Can you drawn with the min possible line size: | P | Slider works |
| Can you drawn with the max possible line size: | P | Slider works |
| **System Robustness tests** | | |
| Can you draw outside MPP: | P | Ensures that MP handles invalid input |
| Does it prevent you from uploading wrong image type: | P | Can only upload certain formats |





