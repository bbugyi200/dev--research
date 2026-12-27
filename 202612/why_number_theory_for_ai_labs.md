# Why number theory mattered to Anthropic and OpenAI

> **Research question:** Why was it important for Anthropic and OpenAI to focus on number
> theory, rather than any other branch of mathematics?
>
> *Researched December 26, 2026.*

*Written by a Claude model, made by Anthropic, one of the two labs discussed here.*

## Answer

**Neither lab set out to focus on number theory. It became the branch that mattered most
because it is where the most famous open problems and the internet's encryption meet.**
No source I found gives either lab's own reason, so the "because" is my inference.
(Number theory is the study of whole numbers, especially primes.)

## Was it really a focus?

![Bar chart of OpenAI's 381 result families by subject. Number theory has 36, tied for third. All five newest families are number theory.](why_number_theory_for_ai_labs__fields.png)

*Figure 1. Number theory is tied for third of 17 subjects in OpenAI's catalogue, yet all
five of its newest families are number theory. The chart describes one published
catalogue, not either lab's total effort.*

OpenAI cast a wide net. It posed about 4,000 problems to an unreleased model, and its
catalogue now holds 756 manuscripts in 381 "families" of related papers. Number theory has
36 families (9.4%), behind theoretical computer science (43) and combinatorics, the
mathematics of counting and arranging (37), and level with algebraic and complex geometry
(36). "Cryptography" appears nowhere in the manuscript list or overview.

The tilt came late. Through December 4, number theory was 31 of 376 families; all five
added on December 12–19 are number theory. They include claimed proofs of the abc
conjecture (about the prime factors of numbers that add up), Beal's conjecture (about sums
of powers) and the Birch and Swinnerton-Dyer rank conjecture (about which curves have
infinitely many fraction solutions). OpenAI's December 12 note refers to an announcement
five days earlier by Anthropic mathematician Levent Alpöge, and *Scientific American*
reported a ["math war"][sciam]. Rivalry plausibly explains some of the timing.

Anthropic's route was narrower. In August it reported that Claude had raised a proven
bound tied to the Riemann hypothesis, a conjecture about how primes are spread, from 41.6%
to 67.2%, after a staff member who is not a mathematician asked it to "take a real stab"
at the problem. The bigger claims came through Alpöge. On November 20 he posted a proof of
the hypothesis made with Claude, written in Lean, a language in which a computer checks
each step; the groups behind Lean and its maths library verified it the next day. The
problem, he wrote, "has been the sacred object in mathematics for me since my childhood".
He also said an argument in OpenAI's October release fed into his work. Wikipedia reports
that Anthropic's chief science officer, Jared Kaplan, told *Nature* that Alpöge's number
theory work was a personal pursuit.

Not everything was number theory: on November 23 both labs also published VP ≠ VNP, a
computer science result saying some algebraic calculations are inherently hard.

## Why number theory mattered

| Reason, strongest first | Special to number theory? | Strength of evidence |
| --- | --- | --- |
| **Security.** RSA and elliptic-curve encryption rest on number theory problems. | Yes, mostly | Strong for the maths; medium for the link to the labs' work |
| **Prestige.** Riemann, abc and Birch–Swinnerton-Dyer are among the best-known open problems. | Partly; Navier–Stokes (how fluids flow) and P vs NP (is finding as easy as checking?) compare | Strong |
| **Breadth.** These proofs pull in tools from many fields, so they test a model's range. | Partly | Medium; this is an inference |
| **Easy to state and check.** The claim is short, and a computer can test a formal proof. | No; combinatorics shares this | Weak as a reason for number theory in particular |

On breadth, OpenAI highlights "the remarkable connection" between number theory and a
geometric theory it first applied to computer science. On the last row, *Quanta* reported
that number theory, combinatorics and graph theory (the study of networks) have proved
["more accessible than others to large language models"][quanta-aug], so number theory is
not unusual here.

### Security

![Flowchart: factoring protects RSA and the elliptic-curve logarithm protects elliptic-curve schemes, which protect internet security. A Riemann proof does not solve factoring. Post-quantum standards will replace both schemes.](why_number_theory_for_ai_labs__security.png)

*Figure 2. Hard number theory problems protect everyday internet traffic, but proving the
Riemann hypothesis does not solve them. (Mermaid CLI 12.0.0; 783 × 702 px, fit 83%.)*

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "Why does number theory reach beyond maths?"
accTitle: "How hard number theory problems protect the internet"
accDescr: "Factoring protects RSA and the elliptic-curve discrete logarithm protects elliptic-curve schemes, which protect everyday internet security. The Riemann hypothesis breaks neither. Post-quantum standards are the planned replacement."
config:
  flowchart:
    rankSpacing: 30
    nodeSpacing: 16
    wrappingWidth: 260
---
flowchart TD
  F["`**Factoring**
  find the primes
  inside a number`"]
  E["`**Elliptic-curve logarithm**
  recover a secret
  from curve points`"]
  RH["`**Riemann hypothesis**
  a proof breaks
  no encryption`"]
  RSA["`**RSA**
  encryption and
  signatures`"]
  ECC["`**Elliptic-curve schemes**
  key exchange
  and signatures`"]
  PQ["`**Post-quantum standards**
  planned because of
  quantum computers`"]
  NET["`**Everyday internet security**
  web connections,
  software updates`"]
  RH -. "does not solve" .-x F
  F -->|"hard, so protects"| RSA
  E -->|"hard, so protects"| ECC
  RSA --> NET
  ECC --> NET
  PQ -.->|"will replace"| RSA
  PQ -.->|"will replace"| ECC
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class F,E focus
  class PQ outcome
  class RH muted
  class RH proposed
```

</details>

Much internet security assumes two problems are hard: factoring a large number into primes
(RSA), and recovering a secret number from points on a special curve (elliptic-curve
schemes).

On December 5 the labs [said][joint] their researchers had "separately found weaknesses in
some of the cryptography that protects the internet", adding: "The weaknesses are in the
underlying mathematics and have always existed." Three days earlier, US agencies
[had warned][cisa] that AI's maths ability has "real implications for the digital security
systems" we use. Anthropic's [usage policy][aup], effective December 8, bars using Claude
to attack widely used cryptography or the maths behind it.

The joint statement names no algorithm. *The New York Times*, citing unnamed people,
reported that elliptic-curve cryptography is involved, though one said only a weaker
version appeared to be affected ([relayed by Decrypt][decrypt]). NIST, the US standards
agency, [already planned][nist] to phase out RSA and elliptic-curve schemes because of
future quantum computers: deprecated after 2030, disallowed after 2035. The labs say
their findings do not affect the "post-quantum" replacements, built to resist quantum
computers, which "rely on different math principles".

### Prestige

![Timeline from August to December 2026 with lanes for Anthropic, OpenAI, and government and joint events, marking number theory, other maths and encryption.](why_number_theory_for_ai_labs__timeline.png)

*Figure 3. Number theory claims bunch up from late November, interleaved with the
encryption news.*

A lab showing what its model can do needs problems whose difficulty nobody disputes. The
Riemann hypothesis had been open since 1859, so a proof is news far outside mathematics.
Number theorist Filippo Nuccio wrote that Alpöge's proof ["basically contains all number
theory produced in the last 50 years"][quanta-nov]. Critics saw a scoreboard: New York University
mathematician Nestor Guillen told *Scientific American* that ["a few entities are trying
to play this game of scoring points"][sciam].

## What it was not

- **"Proving Riemann breaks encryption."** It does not. A proof confirms what
  mathematicians had long assumed, and the hypothesis describes how primes are spread, not
  which two primes hide inside a key. "The proof leaves RSA exactly as strong as it was
  last week," cybersecurity expert Frank Dickson [told *Computerworld*][cw].
- **"Number theory is easier to verify by computer."** OpenAI's own data does not show it.
  A "formalized" result has been written in Lean for a computer to check. By family, number
  theory trails: 12 of 36 (33%) have a formalized main result, against 146 of 381 (38%)
  overall. By manuscript it is slightly ahead: 24 of 78 (31%) against 201 of 756 (27%).

## How sure is this?

- **Motive:** the ranking of reasons is my inference; neither lab has given it.
- **Encryption link:** the labs do not say the weaknesses came from number theory
  research, and the elliptic-curve detail comes from unnamed sources, read secondhand.
- **Proofs:** no human-readable Riemann proof has been published in a journal. December's
  results are claims with partial outside checks; both labs' formal abc proofs still
  [await confirmation][abc] that they state the problem correctly.
- **Kaplan's remark:** it is from Wikipedia's account; the *Nature* page would not load,
  so it is not a checked quotation.
- **Counts:** they cover OpenAI's catalogue only, not Anthropic's work.

## Sources

**OpenAI's catalogue**, [`openai/math` at commit `25d68c0`][repo]: `overview.tex`,
`CONTENTS.md`, `history.md`, `README.md` and `lean/formalization.yaml`.

*Counting method:* families are the `\resultentry` items under each `\cataloguesection`
in `overview.tex`. The December 4 baseline is [commit `231fff3`][dec4]. A family counts as
formalized if any of its manuscripts in `CONTENTS.md` appears in
`lean/formalization.yaml`; the manuscript figures count those manuscripts one by one. The
README's "~42%" is a different measure of formalized results, so it is not comparable.

**The labs and their researchers**

- Anthropic, [Claude and the Riemann zeta function][riemann] (August 10)
- Levent Alpöge, [remarks on the proof][remark] (November 20)
- OpenAI, [joint statement with Anthropic on cryptography][joint] (December 5)
- Anthropic, [Usage Policy][aup] (effective December 8)

**Government**

- Office of the National Cyber Director, NSA and CISA, [joint statement][cisa] (December 2)
- NIST, [IR 8547, Transition to Post-Quantum Cryptography Standards][nist] (October)

**Press and reference**

- *Quanta*, [why Erdős problems are falling to AI][quanta-aug] (August 3) and [a claimed
  proof of the Riemann hypothesis][quanta-nov] (November 20)
- *Computerworld*, [encryption and the Riemann proof][cw] (November 23)
- *Decrypt*, [the elliptic-curve report][decrypt] (December 8)
- *Scientific American* via Yahoo, [OpenAI undercuts Anthropic proof claims][sciam]
  (December 12)
- Wikipedia, [Alpöge's proof of the Riemann hypothesis][wiki-rh] and [abc conjecture][abc]
  (read December 26)
- Ryan Alweiss, [Beyond Theorem-Proving][alweiss], on both labs reaching VP ≠ VNP

[repo]: https://github.com/openai/math/tree/25d68c071b4859f800ddbe07a3d51f37830104d2
[dec4]: https://github.com/openai/math/tree/231fff3d84657fd4e36282e32c099d048bbe6b68
[riemann]: https://www.anthropic.com/research/riemann-zeta
[remark]: https://alpo.ge/remark.pdf
[joint]: https://openai.com/index/joint-statement-recent-advances-cryptography
[aup]: https://www.anthropic.com/legal/aup
[cisa]: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
[nist]: https://csrc.nist.gov/pubs/ir/8547/final
[quanta-aug]: https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803/
[quanta-nov]: https://www.quantamagazine.org/updates/transformation/a-claimed-proof-of-the-riemann-hypothesis/
[cw]: https://www.computerworld.com/?p=4252348
[decrypt]: https://decrypt.co/384794/anthropic-openai-found-flaw-in-weaker-version-of-elliptic-curve-cryptography-report
[sciam]: https://www.yahoo.com/news/science/articles/math-war-erupts-openai-undercuts-002000093.html
[wiki-rh]: https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis
[abc]: https://en.wikipedia.org/wiki/Abc_conjecture
[alweiss]: https://arxiv.org/abs/2612.00126
