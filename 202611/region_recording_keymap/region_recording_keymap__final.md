# Region recording from a single shortcut — design decisions

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screen_recording_model.lua)
· 2026-11 · Public research edition

## Independent lifetimes

Hammerspoon handles selection, elapsed time and user commands. The detached
[macrec wrapper](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_macrec)
owns a single writer and a durable session record. A restart can rediscover a recording.
A process identifier alone is insufficient evidence of ownership. Validate the expected
process and session before targeting a stop.

The implementation uses a graceful interrupt for both manual and capped stops. An early
interrupt of a capture using the native duration option had produced an invalid movie.
Moving the cap into the wrapper lets both cases follow the same finalization path.

The
[delivery worker](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_macrec_ship)
validates the raw movie and tries software encoding, hardware encoding, remuxing and the
original movie as fallbacks. Keep the suffix honest when falling back. A poster and a
readable key track are useful derivatives. Their failure should never destroy the only
playable source.

## Test boundaries

Check an immediate stop, stop at the cap, two rapid stop requests, UI reload during
recording, interruption during finalization, an offline destination and a retry after a
second clip starts. A discarded session must stay discarded through recovery. A late
callback must carry its own session identity. A completed background transfer should
respect any newer clipboard change.

[Wrapper tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/macrec_test.sh)
·
[Delivery tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/macrec_ship_test.sh)

![When is a recording ready to share?](region_recording_keymap__final_flow.png)

_Stopping capture starts finalization, and a separate delivery failure leaves a valid
local recording available for retry._

[Vector figure](region_recording_keymap__final_flow.svg) ·
[Mermaid source](region_recording_keymap__final_flow.mmd)

[Research overview](region_recording_keymap.md) ·
[All topics](../../202612/public_repositories.md)
