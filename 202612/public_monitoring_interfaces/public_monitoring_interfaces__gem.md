# Avoid collisions between template languages

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_tmux_roost)
· 2026-12 · Public research edition

Several configuration formats use the same delimiters for expressions. If one renderer
accidentally consumes the next renderer’s expressions, the first stage can succeed while
leaving an invalid result.

Treat generated content as data between stages. Validate each stage with the parser that
will consume it and test a sample containing literal template delimiters. Keep generated
privileged content outside ordinary user preference deployment.

[Research overview](public_monitoring_interfaces.md) ·
[Design decisions](public_monitoring_interfaces__final.md) ·
[All topics](../../202612/public_repositories.md)
