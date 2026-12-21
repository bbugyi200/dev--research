[Bob SASE](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/plugins/bob-sase/src/070-plugin.js) · 2026-12 · Public research edition

# Opening agent evidence in Obsidian

**Build this for the Evidence list in the agent note.** Leave the reference visible and add a small **Open current file ↗** control beside a resolvable research or plan item. Give it an accessible name that includes the destination repository and path. Keep **Copy reference** available even when the repository is unreachable. A reviewer can then open the report without losing the identifier needed to find it again.

The decisive distinction is between *where to look today* and *what was delivered*. A hosted document link answers the first question. An explicit snapshot can answer the second. A button should say which one it opens.

## What the request actually needs

The example shows a single plain research reference in the editor, in the agent note for a **direct** run. It has no host report pointer. A solution limited to research-mode returns, the Agent Card modal, a recipe fence, or Reading View would miss it. A synthetic note with valid agent frontmatter can reproduce the case with this body.

```markdown
<!-- bob:agent:begin v1 -->
> [!success] ✓ Review
> **Verify:** Compare the two tables.

**Evidence (1)**

- research:202612/comparison.md

**Timeline**
- *2026-12-01 09:30* — review
<!-- bob:agent:end -->
```

In the rendered list, the row could read `research:202612/comparison.md` · **Open current file ↗** · **Copy reference**. Hover or focus should reveal `github.com/example/studies` and the full path. The same line pasted under Notes or in an example fence should acquire no action. The project comes from the recorded run. It cannot be inferred from the path in the bullet.

I checked the attachment and corresponding note through Bob's read-only interfaces. I also classified the *forms* of evidence from earlier, unrelated notes. Both manual and dispatch returns matter. I found plans, research documents, HTTPS links, bare hashes, an explicit snapshot and free-form descriptions. I used this small sample to choose compatibility cases. All examples here are synthetic.

## What exists already

| Owner | Relevant behavior | Implication |
| --- | --- | --- |
| SASE core | [New returns](https://github.com/sase-org/sase-core/blob/8281196d768b0c223cb788e009bfb3e5c7a6d5d7/crates/sase_core/src/bead/mutation/return_record.rs#L113-L167) accept 7–40 lowercase hex characters, a parsed SASE ref, or HTTPS with a host. [Wire limits](https://github.com/sase-org/sase-core/blob/8281196d768b0c223cb788e009bfb3e5c7a6d5d7/crates/sase_core/src/bead/wire.rs#L98-L102) allow 12 items of up to 200 characters, without whitespace. Historic loading is more permissive. | Valid syntax alone cannot establish publication or ownership of a commit. |
| `sase-bob` bridge | [Harvest](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/harvest.py#L2652-L2667) passes evidence through to Bob. The older [manual return parser](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/returns.py#L201-L224) also accepts scalar prose, truncates items to 300 characters, caps at 20, then deduplicates. | Preserve all rows in order. Recognize a whole item conservatively. The manual parser can truncate silently. Leave limit-length manual items as text when completeness is uncertain. |
| Bob CLI | [The writer](https://github.com/bobs-org/bob-cli/blob/8683af735629652259a2c736228df129f64e32a3/src/native/agents/note.rs#L1002-L1058) emits a count in frontmatter and one inert bullet per item in a managed v1 region. [The JSON view](https://github.com/bobs-org/bob-cli/blob/8683af735629652259a2c736228df129f64e32a3/src/native/agents/cli.rs#L762-L811) includes `evidence_items`, `no_evidence`, `report_artifact` and run identity. | The data already exists on old notes. Rewriting a bullet as Markdown would change the item Bob reads back. Keep [escaping](https://github.com/bobs-org/bob-cli/blob/8683af735629652259a2c736228df129f64e32a3/src/native/gmail/body/inert.rs#L358-L375) intact. Never decode arbitrary escaped text back into markup. |
| Bob SASE in `bob-plugins` | [Registration](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/plugins/bob-sase/src/070-plugin.js#L28-L48) targets task-owned recipes. [Runtime](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/plugins/bob-sase/src/010-runtime.js#L36-L67) already calls a JSON helper for preview. | Add an independent note renderer. Use the desktop runtime pattern without starting the language server or sending evidence to it. |
| Bob Ledger Tools | [Agent Card](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/docs/agent-chips.md#L82-L125) separates host facts from agent claims, shows a count, and reads the note once for history. [Tests](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/scripts/test-ledger-tools-agent-card.cjs#L502-L517) protect inert agent content. | Leave the card alone initially. Later, a **Go to evidence** shortcut can open the managed section without making claims actionable in the modal. |

### The URL builder is already in SASE

The important reuse point is [`HostedLinkResolver.artifact_url`](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/sdd/hosted_links.py#L130-L149), which delegates to [`HostedArtifactLinks`](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/sdd/hosted_artifact_links.py#L60-L161). This is the code SASE uses for hosted links in its own artifact tables. It knows about recorded sidecar roles, in-tree storage, providers, branches, and unsupported targets. For a recorded research sidecar it needs only the recorded remote and uses `blob/HEAD`. [Plans and beads](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/sdd/hosted_links.py#L407-L426) need branch information. In-tree plans can have no hosted target even when in-tree research works. The [remote formatter](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/_git_remote.py#L63-L88) handles SSH and HTTPS origins and quotes paths.

I exercised this resolver from SASE revision `f533b0bd82` with `sase-core-rs 0.46.14`. All 15 expectations below passed with two synthetic sidecar stores and a fake Git runner. Neither research directory existed. Only the plan and bead branch lookups reached the fake runner.

| Input or condition | Observed result |
| --- | --- |
| Same research path, two different recorded remotes | Two different repository URLs, each under its own `blob/HEAD` path |
| Missing file in a recorded role | Still got a URL. The resolver does no existence check here |
| Unicode and a space, then a literal `%20` in a filename | UTF-8 escaping and `%20` for the space, `%2520` for literal percent text. Pass the logical path once |
| Valid `#L3-L5`, then invalid `#heading` | Both produced the base URL. A separate full-reference parse rejected the invalid suffix |
| Prompt prefix `@`, traversal, explicit file ID, direct HTTPS, bare SHA, unrecorded document kind | No hosted artifact URL for any of these six inputs |
| Plan with branch `trunk`, bead with no discoverable branch | Plan used `trunk`. Bead returned no URL |

For a separate smoke check I fed the example's actual inert item and recorded remote into an isolated store. Bob's saved project label selected one enabled project and one research remote in the local inventory. The resolver produced an HTTPS GitHub target with the exact expected repository-relative path. I did not request that page, test access, or run an Obsidian build. [SASE's own fixtures](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/tests/sdd/test_hosted_artifact_links.py#L32-L176) cover clone independence, in-tree prefixes, aliases and unavailable hosts.

**Validate before linking.** Parse the complete item with [SASE's Rust-backed parser](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/artifact_ref_operations.py#L136-L140) before asking for a hosted page, because the URL builder removes everything after the first hash. Also, never advertise a branch link as immutable. [GitHub documents the difference between branch links and commit permalinks](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files).

## Alternatives and changes to the brief

| Approach | What it buys | Cost or failure mode |
| --- | --- | --- |
| Require agents to submit URLs or Markdown | Little client work for new links | Older notes stay broken. Agents would have to predict publication paths, and an immutable ID could be displaced by a mutable URL. Bob escapes link syntax. |
| Build GitHub URLs from the project label in JavaScript | Quick, offline demo | Names can be aliases. Owners, custom remotes, branches and storage layouts vary. A plausible link to the wrong repository is worse than plain text. |
| Write links or a companion map when harvesting a return | The writer knows the project key. A synced map could also serve mobile. | Adds persistence, versioning, privacy and stale-target handling. Does little for existing notes without backfill. |
| **Resolve one saved note on demand and decorate it** | Covers historic and new notes using existing contracts. Disabling the plugin restores the original view. | Requires compatible local tools and project metadata. Cache results and discard stale replies. |

**Adjusted requirements**

1. Scope automatic actions to whole, recognized items in Bob's managed Evidence list in **Live Preview and Reading View**. Leave Source mode, arbitrary prose, task recipes, metadata properties, history and modal text alone. A global linkifier would turn untrusted examples into controls.
2. Keep today's agent contract. Prefer one canonical ref per item. Suggest a repository-qualified `stitch:library@abc1234` for work outside the primary repository and a stable HTTPS permalink when one exists. Preserve the existing research delivery rules. No agent must learn Obsidian syntax.
3. Start with hosted research and plan documents on desktop. Include older manual notes when identity is unambiguous. Preserve native web links and copyable text everywhere. Defer automatic commit guesses, file launching, mobile resolution and any vault schema change.
4. Separate **Open current file**, **Copy reference**, and eventually **Open delivered snapshot**. No link, badge or successful network response upgrades an agent's claim to a host-verified outcome.

## Implementation path

### 1. One read-only bridge operation per saved note

Add a small `sase bob evidence --agent <stem> -f json` operation in `sase-bob`. This is a proposed command. Model its JSON and failure handling on [preview](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/commands.py#L453-L480). Use [`BobClient.show_agent`](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/bob_client.py#L404-L407) once. Bob handles the configured agent folder, ambiguous stems and damaged notes. Return one ordered list of targets for this saved generation. Avoid routing the current task again. A later move, recipe edit or redo must not retarget history.

- **Dispatch.** Check that `run` equals `request` and that the dispatch stem matches `bead`. Where the writer's ledger is available, read that exact [request generation](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/ledger/rows.py#L204-L223) via `Ledger.request` using the [read-only connection pattern](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/commands.py#L722-L756). Check its bead ID and use its destination key internally. A disagreement blocks resolution. The [claim writer](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/draft.py#L1155-L1166) stores the *display name* in the note.
- **No local ledger or manual bind.** Use [`find_projects`](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/scan.py#L194-L210) against the enabled catalog. Require a unique match and show the actual destination before navigation. Mark this as a catalog match. It is weaker evidence because names can be reused. A known conflicting identity, missing project or ambiguous label yields copy only. Never use a fixed owner, the bead prefix, the current directory or the task's current project. Do not require the dispatch database on a synced laptop.
- **Resolve.** Obtain the project's registered primary root and [resolve its SDD store without materializing](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/sdd/store.py#L113-L131). Pass the store, project key and explicit primary root to one hosted resolver for the batch. Permit only the selected document kinds after full parsing. Accept `plan` and its supported `plans` alias through the existing parser. For v1 skip fragments, suspicious escaping, truncation and noncanonical input. Return a reason for each miss. Keep syntax and shared behavior in SASE, following `decisions:rust-core-required`, and keep storage keys out of labels per `decisions:project-labels-never-keys`.
- **Keep it local.** No checkout creation, fetch, online visibility check, bulk repository scan per bullet, artifact body read, auditing side effect or generic file opener. Avoid calling `sase artifact show` for each row. Its [resolution and consumption envelope](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/artifact_cli/show.py#L31-L55) serves a different purpose. Leave permissions to the destination on click. If the optional helper is missing, leave plain text and copying available. Show the reason on request, without a notice on every paint.

An example response for the fixture follows. `index` is zero-based. Use typed reasons such as `ambiguous_project`, `no_hosted_target` and `unsupported` with a null target. Return only projection data, omitting verification prose, timeline, credentials, local paths and unrelated inventory.

```json
{
  "schema_version": 1,
  "path": "agents/2026/demo-a1.md",
  "run": "ff3969e2-2700-4c55-91d7-1a24e9e7d447",
  "request": "ff3969e2-2700-4c55-91d7-1a24e9e7d447",
  "project": "demo",
  "basis": "catalog",
  "items": [
    {
      "index": 0,
      "text": "research:202612/comparison.md",
      "kind": "research",
      "target": {
        "version": "current",
        "url": "https://github.com/example/studies/blob/HEAD/202612/comparison.md"
      }
    }
  ]
}
```

### 2. Render the same evidence rows in both views

Add small source fragments in [Bob SASE's build manifest](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/plugins/bob-sase/src/fragments.json). Keep the existing synchronous recipe API intact.

- **Locate.** Prefilter by the configured agent folder (default `agents`), year, stem and agent frontmatter. Allow a folder override. Then match the exact v1 marker pair outside fences and one counted Evidence heading. Accept contiguous top-level bullets, stopping before Requested changes, Timeline or the end marker. Reject mismatched counts, duplicate headers, unclosed fences, unknown markers, missing identities and waived evidence. Follow [Bob's region parser](https://github.com/bobs-org/bob-cli/blob/8683af735629652259a2c736228df129f64e32a3/src/native/agents/note.rs#L424-L527). Use the server's ordered strings to check positions, with no fuzzy matching or generic Markdown unescaping. An ordinal distinguishes duplicate rows.
- **Schedule.** From a trusted installed binary use a fixed argument list, bounded timeout and output, a validated stem and no shell. No evidence text becomes a command argument. Share one in-flight lookup across panes and views. Follow the [preview queue](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/plugins/bob-sase/src/060-documents.js#L43-L113) for cancellation and concurrency. Cache by note identity and revision in memory, with a short expiry for remote or configuration changes. Compare path, run, project, request when present, and ordered items before paint and activation. Drop stale replies on edits, saves, renames, deletion, unload or settings changes. Enable retry on reopening or explicit refresh. Do not invoke the helper for ordinary notes, cursor motion or scrolling. Respect disabled integrations and keep evidence rendering independent of LSP startup.
- **Live Preview.** Use [CodeMirror decorations](https://docs.obsidian.md/Plugins/Editor/Decorations) gated by `editorLivePreviewField`. Append an inline widget after the ref. Leave the text selectable, reveal plain source on edit and avoid taking over normal clicks or Vim keys. Use a real link with a visible focus outline and an accessible label. Support keyboard activation and a command to open the item at the cursor.
- **Reading View.** Register a regular Markdown postprocessor. Locate the matching list item using the source path, validated whole-note index and current section coordinates. [Section information can be null](https://github.com/obsidianmd/obsidian-api/blob/3dd534d82a0bba0cc383657c95d83fa351646d72/obsidian.d.ts#L5890-L5924). Skip ambiguous sections, existing anchors, code and embeds. Section-relative list offsets are a [tested convention in this plugin](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/scripts/test-bob-sase.cjs#L685-L696). Check alignment before relying on them. Mount once and dispose through a render child.
- **Activate.** Treat helper output and synced text as untrusted. Validate the schema and parse the final URL. Require HTTPS, an exact allowed origin (GitHub by default), expected repository and blob path, no credentials or unexpected port. Reject traversal and control characters. Use DOM text and a standard external anchor with an explicit gesture. Display the actual repository even for private targets. Never infer target visibility from the note’s `visibility` field. Never render agent Markdown as HTML or pass arbitrary schemes to a system launcher. [Electron's guidance](https://www.electronjs.org/docs/latest/tutorial/security#15-do-not-use-shellopenexternal-with-untrusted-content) explains why. No automatic previews or requests to private targets.

### 3. Improve usefulness without tightening returns

| Evidence | Next useful behavior | Guardrail |
| --- | --- | --- |
| Report plus explicit snapshot | Show **Current report** and **Delivered snapshot** together when the host actually binds them. Offer copying of either ID. | [Research validation](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/enforcement.py#L398-L418) checks publisher ownership, explicit ID, canonical label and return membership. [Verified completion](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/sase_api.py#L894-L936) can append both refs. Never infer a pair from adjacency, a shared basename or a label alone. Keep the original count and both identities. |
| Explicit file with no hosted page | Initially copy the exact ID. Later offer a user-initiated, read-only viewer for supported content on a host with the snapshot. | Avoid assuming the file is synced or the label maps to current bytes. If unavailable, show that fact. A trusted published commit plus verified path and matching content could warrant an exact permalink. |
| Bead or agent | Use SASE's existing page resolver. Offer a separate **Open run bead** from the note's own bead field when useful. | Label the run shortcut separately from submitted evidence. Never invent an agent path or confuse a Bob note with a SASE archive. |
| Qualified stitch or bare commit | Prefer the qualified repository. Resolve a bare prefix only with unique repository and commit evidence, such as a matching host commit record. | The current [qualified lookup](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/sdd/hosted_artifact_links.py#L138-L178) builds a launch context. Test an explicit project inventory from a vault working directory before enabling it. A commit count cannot disambiguate. |
| HTTPS, prose, file paths, unknown refs | Preserve native links, keep the rest easy to copy. | Skip new links for arbitrary domains, commands, application URIs, shell snippets and partial matches. A return's URL check is too loose for a launcher. |

For clients without local SASE, the first release should leave the text intact and support copying without any Node calls. If full mobile or tool-free desktop navigation is important, reuse the same projection through a paired, authenticated read-only service or a writer-produced, versioned manifest bound to the exact run and items. Choose based on connectivity and privacy. The current [gateway contract for the card](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/docs/agent-chips.md#L127-L147) covers gate actions. Access to a gate conveys no authority to read arbitrary artifacts. Keep URL construction in SASE.

## Verification before rollout

1. **Bridge tests.** Record synthetic Bob JSON for direct, plan, research and manual notes. Test two remotes for the same path, an unmaterialized research clone, non-default plan branch, unknown branch, missing store, duplicate aliases, stale ledger generation, absent ledger and no evidence. A forged suffix must fail full parsing before the URL builder. One unsupported row must leave valid siblings usable.
2. **Plugin tests.** Extend the fake runtime and [Bob SASE harness](https://github.com/bobs-org/bob-plugins/blob/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd/scripts/bob-sase-harness.cjs). Cover duplicate text outside Evidence, marker-like fenced examples, CRLF, Unicode, stale replies, split panes, repeated Reading View passes, malicious targets, missing binary and mobile. Assert zero source mutations, zero LSP startup for evidence alone, zero subprocesses for unrelated notes and one helper invocation for an unchanged open note across panes. Keep the existing Agent Card inertness tests green.
3. **End-to-end check.** Build from fragments, run the plugin unit, performance and documentation checks, then open the direct-run fixture in a disposable Obsidian vault. Verify the visible destination in both views, keyboard navigation, a copied raw reference, and no extra controls in Source mode or Notes. Disable the plugin and byte-compare the file. Repeat on a second desktop without a ledger. Confirm a missing remote gives a useful copy fallback and no surprise writes or browser activity.

## Recommended solution

Ship a read-only, per-note evidence resolver in `sase-bob` backed by SASE's existing hosted links, with **Bob SASE** adding **Open current file** beside research and plan bullets in both Obsidian views. Keep the original reference as the durable fallback. Start with the direct-run fixture, including a machine that lacks the dispatch ledger. Add verified snapshot access next if reviewers need exact historical bytes. This solves the highlighted case without changing Bob's note format, the Agent Card's trust rules or how agents submit evidence.

[All topics](../public_repositories.md)
