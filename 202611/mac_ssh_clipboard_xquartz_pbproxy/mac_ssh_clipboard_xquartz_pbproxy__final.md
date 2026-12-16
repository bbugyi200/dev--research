# Tracing a lost clipboard write through XQuartz — design decisions

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
· 2026-11 · Public research edition

## Reproduce before resetting

Observe from the affected pane. Reconnecting, opening an X client, restarting the proxy
or copying a command from the Mac can destroy the evidence. The
[diagnostic helper](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
separates observation, end-to-end tests and active repair. Its observation mode is the
starting point. An active probe changes the clipboard and text restoration cannot
reconstruct every original clipboard type.

1. Check display reachability and which selection the application uses. Distinguish
   primary selection from clipboard selection.
2. With disposable input, send a different marker along each path and check the actual
   destination. Allow a bounded interval for asynchronous conversion.
3. Compare a direct terminal session with a multiplexed one. Test multiline text,
   non-ASCII characters and a larger payload. Compare exact bytes or digests without
   logging clipboard data.
4. Test immediately after a fresh launch and after activation. A failure confined to the
   first period supports the initialization explanation. A later stall requires
   different evidence.

## What remains uncertain

A wedged bridge is reproducible. The precise action responsible for any individual
historical failure can remain unknown. Attribute the failure only to the last observed
boundary. A helper that polls the X selection and never checks the native pasteboard
cannot establish end-to-end success.

[Regression tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/ssh_clip_doctor_test.sh)
·
[Clipboard helper tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/clipboard_helpers_test.sh)

![Where did a clipboard write stop?](mac_ssh_clipboard_xquartz_pbproxy__final_flow.png)

_A distinct test string at each stage separates transport failure from a stalled
pasteboard bridge._

[Vector figure](mac_ssh_clipboard_xquartz_pbproxy__final_flow.svg) ·
[Mermaid source](mac_ssh_clipboard_xquartz_pbproxy__final_flow.mmd)

[Research overview](mac_ssh_clipboard_xquartz_pbproxy.md) ·
[All topics](../../202612/public_repositories.md)
