# Tracing a lost clipboard write through XQuartz

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
· 2026-11 · Public research edition

Use the pasteboard as the end-to-end check. A successful X selection write can still
leave the Mac showing the previous clipboard contents.

## Two paths, one destination

With X forwarding, the remote application owns an X selection. XQuartz's pasteboard
proxy, `pbproxy`, mediates between that selection and the Mac pasteboard. The terminal
route uses an OSC 52 clipboard write interpreted by the terminal, potentially through
tmux. It does not need the X display.

Two distinct failures explain why restarting XQuartz sometimes appeared to help. A new
proxy could remain unarmed until a local copy and XQuartz activation. A previously
working proxy could also stall during a selection transfer. Restarting replaced the
stalled process but did not guarantee initialization. Opening an X window as part of a
test could change the very state under investigation.

| Observation using synthetic text                     | Next question                                             |
| ---------------------------------------------------- | --------------------------------------------------------- |
| The old pane fails while a new shell works           | Does the pane still point to a usable display?            |
| X sees the marker but the pasteboard does not        | Did the proxy initialize and complete the transfer?       |
| Terminal copying works outside tmux only             | Does the multiplexer relay the write to a capable client? |
| Both routes deliver ASCII but larger content differs | Where is the length, encoding or newline changed?         |

Prefer a terminal write for interactive text where policy permits it. Retain a
deliberate fallback for non-terminal producers and test the reverse direction
separately. Granting clipboard writes and granting clipboard reads are different
choices.

![Where did a clipboard write stop?](mac_ssh_clipboard_xquartz_pbproxy__final_flow.png)

_A distinct test string at each stage separates transport failure from a stalled
pasteboard bridge._

[Vector figure](mac_ssh_clipboard_xquartz_pbproxy__final_flow.svg) ·
[Mermaid source](mac_ssh_clipboard_xquartz_pbproxy__final_flow.mmd)

## Further reading

- [Design decisions and verification](mac_ssh_clipboard_xquartz_pbproxy__final.md)
- [Test the endpoint from the failing pane](mac_ssh_clipboard_xquartz_pbproxy__cdx.md)
- [Initialization and a stalled transfer look alike](mac_ssh_clipboard_xquartz_pbproxy__cld.md)
- [Keep clipboard delivery independent of X11](mac_ssh_clipboard_xquartz_pbproxy__gem.md)
- [Design a probe that can distinguish routes](mac_ssh_clipboard_xquartz_pbproxy__grk.md)
- [Choose a fallback by producer](mac_ssh_clipboard_xquartz_pbproxy__mus.md)
- [Figure notes](mac_ssh_clipboard_xquartz_pbproxy.diagrams.md)

[All topics](../../202612/public_repositories.md)
