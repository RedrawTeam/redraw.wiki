| Functional Test | Test Passing (Y/N) | Explanation/Comments |
| --- | --- | --- |
| **Canvas Mouse Interaction** | | |
| Drag mouse within MP at empty or final MP state: | Y | Drawing functionality is working as intended currently with the GUI |
| Drag mouse within MP at intermediate state: | Y | Even during intermediate states the drawing functionality can be done using the GUI |
| Drag mouse outside of MP: | Y | The mouse should not draw while dragging outside of the MP, which is working as intended |
| **Seek Forward** | | |
| Click "seek forward" on empty MP with generate toggle off: | Y | Nothing is produced while seeking forward as desired |
| Click "seek forward" on nonempty MP at intermediate state with generate toggle off: | Y | It is passing but won't do anything as intended since generate toggle is off |
| Click "seek forward" on nonempty MP at final state with generate toggle off: | Y | It is passing but again it won't do anything since generate toggle is off, so this works as intended |
| Click "seek forward" on MP at final or empty state with generate toggle on: | Y | This is working but currently our next generation state is random and we are currently working on debugging this issue |
| Click "seek forward" on MP at intermediate state with generate toggle on: | Y | Working accordingly to preliminary prediction model, continuing to integrate with a better learning model |
| **Continuous Play** | | |
| Click the continuous play feature with an empty MP and empty MP state and generate toggle off: | Y | Nothing occurs like desired |
| Click on continuous play with a nonempty MP at intermediate MP State with generate toggle off: | Y | Nothing occurs like desired |
| Click on continuous play with a nonempty MP at a final or intermediate MP State with generate toggle on: | N | Generates lines according to our prelim model but does so all at once not incrementally and in bursts |
| Click on continuous play with an empty MP state with generate toggle on: | Y | Does nothing as desired |
| Click on continuous play during active continuous play: | Y | Stops generation |
| **Seek Backward** | | |
| Click the seek backward button in an empty MP state: | Y | Does nothing as desired|
| Click the seek backward button in a non-empty MP state: | Y | Removes last stroke |
| **Export** | | |
| Click export button on empty MP state: | N | Not implemented |
| Click export button on nonempty MP state: | N | Not implemented |
| Click export button on nonempty MP state and select "SVG.": | N | Not implemented |
| Click export button on nonempty MP state and select "PDF.": | N | Not implemented |
| Click export button on nonempty MP state and select "PNG.": | N | Not implemented |
| **Process Image** | | |
| Click the import button on a empty MP panel with generate toggle on: | Y/N | add |
| On a empty MP panel with the generate toggle off, click the ``Import'' button, invoking processImage(). A nonempty image is submitted via the user's browser: | Y/N | add |
| On a non-empty MP panel with the generate toggle off, click the "Import" button and submit a nonempty image: | Y/N | add |
| **Image Decomposition - Load Model** | | |
| The site is loaded and the image decomposition model is compiled following the loading of the MP: | Y/N | add |
| **Image to Tensor** | | |
| A user imports an image in the PNG, JPEG, GIF (static), TIFF (single-layer), or BMP formats: | Y/N | add |
| A user imports an invalid image. e.g. The image has corrupt data or is of the wrong format for its filetype: | Y/N | add |
| Continuously Click seekForward() on the MP panel: | Y/N | add |
| **Vector Prediction - Load Model** | | |
| The site is loaded, and after the MP state is loaded, the vector prediction model is loaded: | Y/N | add |
| **Next Stroke** | | |
| The vector prediction model is queried via the "seek forward" button as described in seek forward: | Y/N | add |
| The vector prediction model is queried on a nearly completed circle: | Y/N | add |
| The vector prediction model is queried on a completed square: | Y/N | add |
| **Input Domain Boundaries** | | |
| Can we go all the way back until nothing exists: | Y/N | add |
| Can you go forward beyond strokes drawn: | Y/N | add |
| Can you drawn with the min possible line size: | Y/N | add |
| Can you drawn with the max possible line size: | Y/N | add |
| **System Robustness tests** | | |
| Can you draw outside MPP: | Y/N | add |
| Does it prevent you from uploading wrong image type: | Y/N | add |






