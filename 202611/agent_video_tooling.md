# Inspecting video with text and image tools

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screen_recording_model.lua)
· Public research edition

Start with stream metadata and a timestamped contact sheet. Spend decoding and
transcription time where the task needs it.

| Question                       | Tool                                 | Result to check                                                         |
| ------------------------------ | ------------------------------------ | ----------------------------------------------------------------------- |
| What did the recorder produce? | ffprobe or MediaInfo                 | Container, streams, duration, dimensions, time base and audio presence. |
| Where does the scene change?   | FFmpeg sampling or PySceneDetect     | A set of timestamps to inspect more closely.                            |
| What text appeared?            | Full-resolution frames and Tesseract | A reading checked against the original pixels.                          |
| What did the speaker say?      | Whisper on a local audio extract     | Time-aligned phrases reviewed for recognition errors.                   |
| Did an edit work?              | FFmpeg and a second probe            | Decodable frames on both sides of cuts and preserved stream timing.     |

For a short screen recording, sample evenly first. Keep timestamps next to frames, then
inspect a denser window around the action. A contact sheet can miss a one-frame error. A
scene detector can miss a subtle terminal change. Where available, a timed key track
supplies another search index.

Compare performance with the same input, model size and output settings. Measure cold
startup separately from steady processing, and verify output quality before treating
speed as a win. A silent input should skip speech recognition. Keep any transcript and
image samples under the same sharing restrictions as the original.

[Tool installation definitions](https://github.com/bbugyi200/dotfiles/blob/master/home/.chezmoiscripts/run_onchange_install_video_tools.tmpl)
·
[Delivery worker](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_macrec_ship)

[Related research](region_recording_keymap/region_recording_keymap.md) ·
[All topics](../202612/public_repositories.md)
