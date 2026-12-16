# Choose a preview and an export renderer separately

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screenshot_marks_model.lua)
· 2026-12 · Public research edition

An interactive canvas is good at immediate feedback. An offline renderer is easier to
run against repeatable fixtures. Making both consume a shared list of geometry
primitives avoids two separate interpretations of each gesture.

Use a versioned representation with bounded coordinates, a fixed vocabulary of
primitives and explicit paint order. Include high-density output and a display with an
offset origin in tests. Compare marks at the edges, where scaling and clipping differ
most visibly.

[Research overview](sshot_annotation.md) ·
[Design decisions](sshot_annotation__final.md) ·
[All topics](../../202612/public_repositories.md)
