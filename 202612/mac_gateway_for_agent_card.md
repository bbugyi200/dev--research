# No gateway needed on the MacBook: the Agent Card uses the ones on athena and apollo

> **Research question:** Do I need the SASE gateway running on my MacBook to use the
> Agent Card operations in Obsidian?
>
> *Checked Wed Dec 23, 2026, about 3:50 PM EST, against the installed plugin and config
> on the MacBook and the live gateways on athena and apollo.*

## Answer

**No. Leave the MacBook's gateway off.** Only one card operation uses a gateway at all:
answering a gate, when the card says **Needs you**. That answer goes to the gateway on
the machine that launched the run, which is athena or apollo.

| Operation in Obsidian                                 | What happens on the MacBook                        | Gateway used                                    |
| ----------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------- |
| Open the card, **History**, **Open note**             | Obsidian reads the agent note                      | None                                            |
| **Accept & close**, **Request changes**, **Drop**     | Runs `bob agents accept`, `redo`, or `drop`        | None                                            |
| **Answer a gate**                                     | Obsidian sends an HTTPS request                    | The launching machine's, on athena or apollo    |
| **Delegate** (on the Task Card, not the Agent Card)   | Runs `sase bob preview`                            | None, but [it fails there now](#delegate-fails-on-the-macbook-for-another-reason)       |

![Which Agent Card actions use a gateway, and whose?](mac_gateway_for_agent_card__paths.png)

*Figure 1. Gate answers go straight to the launching machine's gateway. The other actions
change the agent note, and that machine picks up the change after the vault syncs. (Mermaid
CLI 12.0.0; 504 × 1016 px, fit 88%.)*

## What the MacBook does need for gate answers

- **Tailscale connected.** Both gateways are reachable only inside the tailnet.
- **One pairing per gateway.** For athena, then again for apollo:
  1. On that machine, run `sase mobile gateway pair`.
  2. In Obsidian on the MacBook, run **Pair SASE gateway** and choose **Pair** next to
     that machine.
  3. Paste everything the command printed and press Enter. The code works once and
     expires in five minutes.

I could not tell whether the MacBook is already paired, because pairings are stored only
inside Obsidian on that device. **Pair SASE gateway** lists each machine as **Paired** or
**Not paired**.

![The card won't answer a gate. Where is the fix?](mac_gateway_for_agent_card__fix.png)

*Figure 2. Match the card's message to its fix. "There" and "that machine" mean the
machine that launched the run; no fix involves a gateway on the MacBook. (Mermaid CLI
12.0.0; 709 × 526 px, fit 92%.)*

## What I checked

| Check                                                | Result                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------- |
| Gateway service on the MacBook                       | Disabled by default config, and nothing answers on its local port   |
| athena and apollo gateways, requested from the MacBook | Both returned HTTP 200                                            |
| MacBook's `bob/config.yml`                           | Gate answers are on; athena and apollo each have a `gateway_url`    |
| MacBook's `bob-ledger-tools` plugin                  | 1.202.0, the same version as the source I read                      |
| Plugin source                                        | The gateway is chosen by the run's `dispatch_host`, never by the device running Obsidian |

I did not answer a real gate or press an action from the MacBook.

## Delegate fails on the MacBook, for another reason

`sase bob preview` returned `preview_unavailable` on the MacBook, while the same command
worked on apollo. Delegate cannot arm a task without that preview. `sase bob doctor` there
reports that `bob` now answers with contract version 3 and the installed `sase-bob`
understands only 1 and 2. That checkout dates from Dec 20, so updating it is the likely
fix. This is tracked as dev-1w.

## What would change the answer

If the MacBook were added to `agents.machines` and launched runs itself, their gates would
live on the MacBook, and answering those would need a gateway there. Today the list holds
only athena and apollo.

## Sources

- `bobs-org/bob-plugins` at `2c921f90`: `docs/agent-chips.md` (Agent Card, inline gate
  answers), `docs/task-card.md` (Delegate), and in `plugins/bob-ledger-tools/src/`,
  `142o-agent-gateway-model.js` (`agentGatewayTargetFor`),
  `271l-plugin-agent-card.js` (`agentCardVerbArgs`, `agentCardRunAction`), and
  `271m-plugin-agent-gateway.js`.
- `bobs-org/bob-cli` at `0ef190b3`: `docs/agents.md` (accept, drop, redo, machine
  ownership).
- `bobs-org/bob-sase` at `e315fd7`: `docs/dispatch.md` (card reactions).
- `sase-org/sase` at `ef744258fc`: `src/sase/default_config.yml` (gateway off by default)
  and `docs/reference/integrations/mobile-gateway.md` (pairing).
