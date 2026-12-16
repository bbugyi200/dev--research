# Where shared monitoring code belongs in diagrams

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_tmux_roost)
· 2026-12 · Public research edition

## Safe activation and recovery

Stage the proposed configuration, validate it with the consumer and retain the last
working version until a fresh observation confirms the replacement. The reporting path
itself can fail. Losing observations closes no evidence gap. An alert that ends because
a source disappeared needs a different explanation from one that ends after a successful
check.

For a portability review, draw the boundary at the data each consumer needs. The table
below replaces installation-specific delivery and activation diagrams.

| Producer     | Consumer can display                         | Remains the producer’s responsibility              |
| ------------ | -------------------------------------------- | -------------------------------------------------- |
| Roost        | Remaining time and warning state             | Enforcing the deadline and restoring sleep.        |
| nut          | UPS observations and check results           | Interpreting policy and explaining unknown values. |
| Ping sampler | A timestamped window and optional web result | Sampling, freshness and producer handoff.          |

[Research overview](public_monitoring_interfaces.md) ·
[Design decisions](public_monitoring_interfaces__final.md) ·
[All topics](../../202612/public_repositories.md)
