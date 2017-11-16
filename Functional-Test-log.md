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
| Click "seek forward" on MP at final or empty state with generate toggle on: | P | This is working but currently our next generation state is random and we are currently working on debugging this issue |
| Click "seek forward" on MP at intermediate state with generate toggle on: | P | Working accordingly to preliminary prediction model, continuing to integrate with a better learning model |
| **Continuous Play** | | |
| Click the continuous play feature with an empty MP and empty MP state and generate toggle off: | P | Nothing occurs like desired |
| Click on continuous play with a nonempty MP at intermediate MP State with generate toggle off: | P | Nothing occurs like desired |
| Click on continuous play with a nonempty MP at a final or intermediate MP State with generate toggle on: | F | Generates lines according to our prelim model but does so all at once not incrementally and in bursts |
| Click on continuous play with an empty MP state with generate toggle on: | P | Does nothing as desired |
| Click on continuous play during active continuous play: | P | Stops generation |
| **Seek Backward** | | |
| Click the seek backward button in an empty MP state: | P | Does nothing as desired|
| Click the seek backward button in a non-empty MP state: | P | Removes last stroke |
| **Export** | | |
| Click export button on empty MP state: | F | Not implemented |
| Click export button on nonempty MP state: | F | Not implemented |
| Click export button on nonempty MP state and select "SVG.": | F | Not implemented |
| Click export button on nonempty MP state and select "PDF.": | F | Not implemented |
| Click export button on nonempty MP state and select "PNG.": | F | Not implemented |
| **Process Image** | | |
| Click the import button on a empty MP panel with generate toggle on: | F | Not implemented |
| On a empty MP panel with the generate toggle off, click the ``Import'' button, invoking processImage(). A nonempty image is submitted via the user's browser: | P | Does nothing as desired |
| On a non-empty MP panel with the generate toggle off, click the "Import" button and submit a nonempty image: | P | Image uploaded as desired |
| **Image Decomposition - Load Model** | | |
| The site is loaded and the image decomposition model is compiled following the loading of the MP: | F | Not implemented |
| **Image to Tensor** | | |
| A user imports an image in the PNG, JPEG, GIF (static), TIFF (single-layer), or BMP formats: | P | uploaded properly |
| A user imports an invalid image. e.g. The image has corrupt data or is of the wrong format for its filetype: | F | Not implemented yet |
| Continuously Click seekForward() on the MP panel: | P | Keeps generating |
| **Vector Prediction - Load Model** | | |
| The site is loaded, and after the MP state is loaded, the vector prediction model is loaded: | P | Prelim model loded |
| **Next Stroke** | | |
| The vector prediction model is queried via the "seek forward" button as described in seek forward: | P | Prelim model queried |
| The vector prediction model is queried on a nearly completed circle: | F | Prelim Model Fails |
| The vector prediction model is queried on a completed square: | F | Prelim Model Fails |
| **Input Domain Boundaries** | | |
| Can we go all the way back until nothing exists: | P | Goes until nothing exists |
| Can you go forward beyond strokes drawn: | P| Generative model works |
| Can you drawn with the min possible line size: | P | Slider works |
| Can you drawn with the max possible line size: | P | Slider works |
| **System Robustness tests** | | |
| Can you draw outside MPP: | P | Ensures that MP handles invalid input |
| Does it prevent you from uploading wrong image type: | P | Can only upload certain formats |






