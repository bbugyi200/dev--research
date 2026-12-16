# Optional screenshot annotation and safe export — design decisions

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screenshot_marks_model.lua)
· 2026-12 · Public research edition

## Use the same geometry twice

The picker chooses a rectangle in screen points. Store all marks relative to the
top-left of that rectangle. Resolve the scale from the captured pixel dimensions. A
region 400 points wide represented by an 800-pixel file needs a factor of two. A mark 50
points from the left should start 100 pixels from the left. The screen's global origin
has no role in that conversion.

The preview adds hover feedback and controls. The export consumes committed primitives
only. The
[offline renderer](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_macscrot_render)
accepts a versioned specification, checks bounds and verifies the result. A final PNG
must preserve dimensions and density and have solid fills in the intended redaction
areas. Use a separate output so a failed render cannot silently hand the original to the
delivery step.

## Acceptance cases

Test a rectangle dragged in reverse, a tiny crop, edge marks, several neighboring
badges, undo and redo, cancel during a gesture and changes of scale. Compare exported
pixels against known synthetic input. Invalid specifications, unavailable rendering
tools and a failed verification must leave no deliverable. Fetch the published result in
a test environment to catch a stale or unmarked copy.

[Geometry tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/hammerspoon/screenshot_marks_model_spec.lua)
·
[Renderer tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/macscrot_render_test.sh)
·
[Staging tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/macscrot_stage_ship_test.sh)

![Which pixels leave the screenshot editor?](sshot_annotation__final_flow.png)

_The shared mark model drives both the interactive preview and a clean export that omits
editor controls._

[Vector figure](sshot_annotation__final_flow.svg) ·
[Mermaid source](sshot_annotation__final_flow.mmd)

[Research overview](sshot_annotation.md) ·
[All topics](../../202612/public_repositories.md)
