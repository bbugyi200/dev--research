# Optional screenshot annotation and safe export

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screenshot_marks_model.lua)
· 2026-12 · Public research edition

Leave the fast capture path alone. For annotation, freeze the selected pixels once, edit
marks in local coordinates and share only the verified result.

## Interaction and scope

A quick screenshot needs no extra question. The region picker can offer Shift-Return as
the entry to annotation while plain Return keeps the normal path. Freezing the image
makes the marks refer to the exact visual state the recipient will see, even if the
application changes behind the editor.

| Tool             | When it earns its place            | Failure to guard against                                    |
| ---------------- | ---------------------------------- | ----------------------------------------------------------- |
| Outline          | Call out a group of controls       | Covering the text inside the target.                        |
| Pin              | Point at a small item              | Hiding the very detail it identifies.                       |
| Numbered badge   | Refer to several findings in prose | Clipped or overlapping badges at edges.                     |
| Opaque redaction | Hide an area that must be excluded | A preview-only mask or accidental delivery of the original. |

A freehand drawing suite adds selection, editing and persistence work without helping
most short explanations. A few reversible marks and a reliable export are more valuable.
Inspect the final image at the scale a reader will actually use.

![Which pixels leave the screenshot editor?](sshot_annotation__final_flow.png)

_The shared mark model drives both the interactive preview and a clean export that omits
editor controls._

[Vector figure](sshot_annotation__final_flow.svg) ·
[Mermaid source](sshot_annotation__final_flow.mmd)

## Further reading

- [Design decisions and verification](sshot_annotation__final.md)
- [Prove export fidelity first](sshot_annotation__cdx.md)
- [Branch at submission](sshot_annotation__cld.md)
- [Choose a preview and an export renderer separately](sshot_annotation__gem.md)
- [Give marks stable names](sshot_annotation__grk.md)
- [Keep the feature narrow](sshot_annotation__mus.md)
- [Figure notes](sshot_annotation.diagrams.md)
- [Additional review of screenshot handoff](../screenshot_annotation__mus.md)

[All topics](../../202612/public_repositories.md)
