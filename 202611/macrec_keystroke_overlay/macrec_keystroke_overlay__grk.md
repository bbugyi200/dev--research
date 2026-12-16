# What the overlay must forget

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast_model.lua)
· 2026-11 · Public research edition

A keyboard event can outlive its intended display through a pending timer, a retained
label or a parallel caption stream. Treat transitions into excluded applications or
secure input as immediate boundaries. Include the already visible trail in the review.

Test with synthetic text that changes application halfway through a chord. Inspect the
next visible token, saved caption events and the first frame after returning. Switching
modes must not resurrect filtered content.

[Research overview](macrec_keystroke_overlay.md) ·
[Design decisions](macrec_keystroke_overlay__final.md) ·
[All topics](../../202612/public_repositories.md)
