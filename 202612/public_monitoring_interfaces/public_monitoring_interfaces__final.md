# Where shared monitoring code belongs — design decisions

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_tmux_roost)
· 2026-12 · Public research edition

## Configuration ownership

The competing proposals ranged from distributing almost everything through dotfiles to
keeping all monitoring tools installation-specific. The useful middle ground shares
user-level tools and the practice of deterministic rendering. Local configuration
supplies roles, destinations, enrollment and privileges. A normal dotfiles update should
not deploy a new system service.

## A portable acceptance test

1. Render configuration from made-up inputs for two machines with different
   capabilities.
2. Remove an optional producer from one fixture. The status line must stay usable. A
   health check should preserve the missing observation.
3. Change the fixture between preview and application. The new result must go back
   through review.
4. Replay a failure followed by missing samples and then a fresh success. Only the final
   observation supports a recovery claim.

Keep a distinct test for transferring ownership. A retired producer may disappear
without the underlying condition having recovered. A new producer needs an independently
observed healthy result.

[Roost segment tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/bash/tmux_roost_test.sh)
·
[Battery fixtures](https://github.com/bbugyi200/dotfiles/blob/master/tests/fixtures/tmux_battery_cases.tsv)
· [nut diagnostics](https://github.com/bbugyi200/nut/blob/main/docs/doctor-checks.md)

| Producer     | Consumer can display                         | Remains the producer’s responsibility              |
| ------------ | -------------------------------------------- | -------------------------------------------------- |
| Roost        | Remaining time and warning state             | Enforcing the deadline and restoring sleep.        |
| nut          | UPS observations and check results           | Interpreting policy and explaining unknown values. |
| Ping sampler | A timestamped window and optional web result | Sampling, freshness and producer handoff.          |

[Research overview](public_monitoring_interfaces.md) ·
[All topics](../../202612/public_repositories.md)
