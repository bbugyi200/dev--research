# Screenshot handoff from the reader’s perspective

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screenshot_marks_model.lua)
· Public research edition

The acceptance check is the image a reader retrieves, including any scaled-down preview.

A mark drawn above a live application can look right on a large monitor and disappear
when a consumer gets a resized image. Freeze a synthetic scene with a small control
beside a block of text. Add a rectangle, then a pin and a second numbered region.
Compare the result at original resolution and at the typical preview width.

The useful tests span the whole handoff. The downloaded file should have the intended
marks on the intended frame, the old screenshot should never be mistaken for a new one,
and the capture overlay should be absent. A failed render must not deliver the original
as a convenience fallback. A cancelled edit leaves the previous result alone.

[Region picker](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screenshot_region.lua)
·
[Fetch tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/sshot_fetch_test.sh)

[Related research](sshot_annotation/sshot_annotation.md) ·
[All topics](../202612/public_repositories.md)
