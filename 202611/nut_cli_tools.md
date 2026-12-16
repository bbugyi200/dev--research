# A command map for Network UPS Tools

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · Public research
edition

Read current state from the server and reconstruct past events from logs. Each answers a
different question.

| Operator question                  | NUT interface                       | Rust CLI view                                |
| ---------------------------------- | ----------------------------------- | -------------------------------------------- |
| Which devices are known?           | `upsc -l`                           | Compare the selected profile with discovery. |
| How is one device doing?           | `upsc <ups>`                        | `nut status`                                 |
| How has load changed?              | `upslog` samples                    | Correlate a series with the event history.   |
| When was utility power lost?       | Monitor and scheduler journal       | `nut events`                                 |
| Which actions are supported?       | `upscmd -l <ups>` lists names       | Check capabilities before offering controls. |
| Which variables can be configured? | `upsrw <ups>` lists writable fields | Review proposed policy separately.           |

## Reading a snapshot

`ups.status` contains a set of flags. `OL` indicates line power, `OB` battery operation,
`LB` low battery and `FSD` a forced shutdown. Preserve combinations. A device can be on
battery and discharging at the same time. The runtime estimate uses seconds, while
charge and load are percentages with different denominators. Do not turn an absent
runtime estimate into a countdown.

A single observation cannot tell you how long an outage has lasted. That needs a
trustworthy transition timestamp or a running observer. For a hardware-free tour use the
public project's scripted `just demo` fixture.
[NUT client manual](https://networkupstools.org/docs/man/upsc.html) ·
[Rust CLI reference](https://github.com/bbugyi200/nut/blob/main/docs/reference/cli/index.md)

[Related research](nut_ups_cli_design/nut_ups_cli_design.md) ·
[All topics](../202612/public_repositories.md)
