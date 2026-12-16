# Tracing a lost clipboard write through XQuartz in diagrams

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
· 2026-11 · Public research edition

Follow a marker through the X selection and the native pasteboard separately. An
independent terminal path is a useful control. Probing the wrong pane or changing focus
before the first observation can make both routes appear healthy.

![Where did a clipboard write stop?](mac_ssh_clipboard_xquartz_pbproxy__final_flow.png)

_A distinct test string at each stage separates transport failure from a stalled
pasteboard bridge._

[Vector figure](mac_ssh_clipboard_xquartz_pbproxy__final_flow.svg) ·
[Mermaid source](mac_ssh_clipboard_xquartz_pbproxy__final_flow.mmd)

[Research overview](mac_ssh_clipboard_xquartz_pbproxy.md) ·
[Design decisions](mac_ssh_clipboard_xquartz_pbproxy__final.md) ·
[All topics](../../202612/public_repositories.md)
