# BeamBeat

Clamp one end of a ruler, tap the other, and watch it shake. I wanted to know what would happen if I left half as much ruler sticking out. That question became BeamBeat, a desktop lab for exploring vibration.

The steel model predicts 16.31 Hz at 200 mm and 65.23 Hz at 100 mm. Halving the span quadruples the predicted frequency. To check the software, I used C to generate separate 16 Hz and 64 Hz signals. C++ found both tones, and JavaFX put the peaks next to the predictions. Those signals were synthetic, so the demo doesn’t tell me how a real ruler will behave.

I made a Blender model to show where to measure: from the clamp edge to the tip. If you have a ruler and a phone, try my Same Ruler, Different Campus challenge. Record the same ruler at two free lengths, compare your peaks with the predictions, and share one plot.
