# Optional screenshot annotation and safe export in diagrams

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screenshot_marks_model.lua)
· 2026-12 · Public research edition

The preview and export have a shared input and different outputs. The delivery boundary
must follow validation. Test it by making the renderer fail and checking that no
fallback publishes the unmarked original.

![Which pixels leave the screenshot editor?](sshot_annotation__final_flow.png)

_The shared mark model drives both the interactive preview and a clean export that omits
editor controls._

[Vector figure](sshot_annotation__final_flow.svg) ·
[Mermaid source](sshot_annotation__final_flow.mmd)

[Research overview](sshot_annotation.md) ·
[Design decisions](sshot_annotation__final.md) ·
[All topics](../../202612/public_repositories.md)
