# Portability across replacement machines

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

Separate four kinds of information. The software supplies resource templates. Hardware
profiles describe capabilities. An installation supplies policy. Live readings and
supervised observations supply evidence. Changing one should never quietly rewrite the
others.

Try a second fixture with different power delays and no matching firmware profile. A
portable design still reports charge, explains which checks it cannot complete and
avoids inventing a machine-specific recovery procedure. This is also a good test for
accidental defaults embedded in rendering code.

[Research overview](nut_ups_cli_design.md) ·
[Design decisions](nut_ups_cli_design__final.md) ·
[All topics](../../202612/public_repositories.md)
