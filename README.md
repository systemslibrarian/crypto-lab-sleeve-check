# Sleeve Check

Rebuild the Kuznyechik and Streebog S-box from four recovered constants and
watch it match the published table byte for byte.

**Live demo:** https://systemslibrarian.github.io/crypto-lab-sleeve-check/

---

## What It Is

An interactive lab about π, the 256-byte substitution table shared by two
Russian standards: the block cipher **Kuznyechik** (GOST R 34.12-2015, RFC 7801)
and the hash function **Streebog** (GOST R 34.11-2012, RFC 6986). GOST published
that table as a plain list of numbers and gave no account of where it came from.
In 2019 Léo Perrin showed it falls out of four small constants and a few lines
of finite-field arithmetic — a structure he named the **TKlog**.

This lab runs all three parts of that story against real code:

- a complete, standard-compliant **Kuznyechik** implementation whose browser gate
  checks the final RFC 7801 §5.5 encryption and §5.6 decryption results; the
  repository KAT suite separately covers every §5 example;
- the **TKlog generator**, ported line by line from Perrin's SAGE script, which
  rebuilds all 256 bytes from `s`, four λ vectors and `cstt` — and never sees
  the published table;
- the **coset partition** that the rebuild exposes, next to the **AES S-box**
  as a nothing-up-my-sleeve control.

**Security model.** Nothing here is an attack. No key is recovered, no
distinguisher is built, no ciphertext is read. Recovering the structure behind a
table is evidence about a design process, and that is all this lab claims.
Perrin, who recovered the structure, reports finding no attack that leverages
these properties.

**Not production crypto — a teaching demo.** Everything is real: the cipher, the
generator, the field arithmetic and the partition analysis all compute for
actual. But it runs entirely in the browser, has no backend, and is built to be
read rather than deployed.

## Exhibits

1. **The Cipher.** One chained RFC encryption round stepped as
   `state → X[Kᵢ] → S → L`, with changed bytes marked, over any of the nine round
   keys. Later selections start from the previous published round state. A
   separate control compares the final encryption and decryption results with
   the pinned RFC 7801 §5.5 and §5.6 fixtures.
   Panes 2 and 3 stay locked until this passes.
2. **The Table.** Two 16×16 grids. The left is π as RFC 7801 §4.1 prints it; the
   right starts empty and fills from the four constants. Matches settle green;
   mismatches go red, carry a `≠`, and are listed by index.
3. **The reuse claim, executed.** The same generated array is diffed against the
   Streebog S-box of RFC 6986 §6.2 as well. One generator, two standards.
4. **The coset view.** The 255 non-zero inputs split into 17 multiplicative
   cosets of the subfield F₁₆. Select one and watch its 15 members land, as a
   set, on 15 of the 16 points in an affine coset. The offset is the missing point. A running tally counts
   how many *distinct* spaces the 17 cosets use.
5. **The AES control.** The same selector over the AES S-box, built here from
   its FIPS 197 definition: `S(0) = b` and `S(x) = A·x⁻¹ ⊕ b`. π uses 2 landing
   spaces; AES uses 17. See *What Can Go Wrong* for why the naive version of
   that comparison is wrong.
6. **Break it yourself.** Edit `s`, any λ vector or `cstt` and the rebuilt grid
   diverges live, with the broken constraint named. Switch the coset view to
   your version to check whether the structure survived. Malformed fields pause the rebuild.
7. **The Claim.** The sourced record of what the designers have said and when; a
   movable scale that puts 2⁻¹⁶⁰¹ beside a run of lottery wins; and the gap
   between the shape π has and the shape a structural condition of Bannier's
   kind would require.

## When to Use It

- To see what "nothing up my sleeve" means as a *property you can check* rather
  than a slogan.
- To understand why a standard's design rationale is part of the standard.
- To learn how a real S-box is specified, and what a KAT is actually for.
- **Do NOT use this code for anything.** The Kuznyechik implementation is
  written for inspection, not for security: it is not constant-time, it makes no
  attempt to resist side channels, and it handles keys as ordinary arrays in
  browser memory. If you need Kuznyechik, use a reviewed library.
- **Do NOT read this lab as a claim about intent or motive.** It reports what
  the table does and attributes every judgement to whoever made it.

## Live Demo

https://systemslibrarian.github.io/crypto-lab-sleeve-check/

Run the RFC vectors, rebuild the table, sweep the coset selector across π and
then across AES, then edit a constant and compare the byte-match verdict with the structural verdict.

## What Can Go Wrong

- **The naive AES comparison is false.** "Each coset fills all but one point of an affine coset
  of some 4-dimensional space" is true of the AES S-box too — a multiplicative
  coset of F\*₁₆ already *is* a 4-dimensional subspace with zero removed,
  inversion permutes those, and the affine layer preserves affine spaces. All 17 of
  AES's cosets pass that test. The real distinction is how many *distinct*
  spaces the landing sets use: π uses 2, AES uses 17. Both permutations cover every output once
  with the image of zero included. Only π has sixteen parallel completed slices. A lab that shipped the naive test would report a contrast that is
  not there, so the tally is what the page counts.
- **The log of the identity element.** In the port, `log_α(1)` must be taken as
  **255, not 0**. Both name the same field element, but with 0 the x = 1 branch
  hands κ an argument outside its 4-bit domain, π(1) comes out 0xFC instead of
  0xEE, and the "permutation" collides with π(0). This is the single easiest
  thing in the lab to get subtly wrong, and `tklog.test.ts` executes the wrong
  branch to prove it.
- **The a = 1 coset is not like the others.** Coset 0 — the subfield's own
  multiplicative group — lands on a coset of the span of the λ vectors rather
  than of F₁₆, and the f ⊕ g split does not hold there. The exhibit says so
  rather than letting the selector imply uniformity.
- **RFC 7801 §4.2 has a typo.** As published it reads `148*delta(a_15) +
  32*delta(a_15)` — a₁₅ twice, a₁₄ never. Erratum **EID 6928** (Technical,
  status *Verified*) corrects the second to a₁₄, and the RFC's own §5 vectors do
  not reproduce without that correction. A separate verified erratum, EID
  4660, is editorial and unrelated: it fixes "belonging to Z" to "belonging to
  Q" in the §3.2 definition of δ.
- **Two fields, and they are not interchangeable.** π is a TKlog over
  F₂[X]/(X⁸+X⁴+X³+X²+1) — Perrin's representation choice, not GOST's, since GOST
  specified no field at all. Kuznyechik's linear layer lives in the *different*
  field of RFC 7801 §3.2, x⁸+x⁷+x⁶+x+1. AES brings a third. Nothing in
  `src/gost/field.ts` has a default modulus.
- **Byte equality identifies the function, not the history.** Two earlier
  decompositions also reproduce π exactly (EUROCRYPT 2016; ToSC 2016(2)), and
  none of the three carries a signature saying which one was run.

## Real-World Usage

Kuznyechik and Streebog are the Russian Federation's national standards for
block encryption and hashing, and both have been pushed for ISO/IEC
standardization. The S-box question is therefore not academic: it is an argument
about what a standards body should require of a submission. Perrin's own
recommendation is that, until the designers give a detailed account of their
complete design process, these algorithms should not be used or standardized.

The wider pattern — a constant nobody can explain, inside a standard everybody
is asked to trust — is why the "nothing up my sleeve" convention exists at all.
FIPS 197 specifies the AES S-box by inversion and a fixed affine transformation,
and also publishes the resulting values in Table 4; the contrast is that the
derivation and its constants are part of the published specification.

## How to Run Locally

```bash
npm install
npm run verify       # everything: unit, build, all Playwright projects, count check
```

Or piece by piece:

```bash
npm run dev            # http://localhost:5173/crypto-lab-sleeve-check/
npm test               # unit + KAT suite (Vitest)
npm run build          # typecheck, then production build
npm run test:a11y      # axe WCAG 2.1 A/AA gate against the production build
npm run test:claims    # the claims suite
npm run test:verdicts  # marker coverage, and whether its assertions actually ran
                       # (the `coverage` project, which pulls in claims + verdicts)
npm run test:flows     # the critical path in Chromium, Firefox, WebKit, mobile
npm run test:mutation  # re-prove that the tests bite (see below)
npm run check:links    # re-check that every cited source still resolves
```

`test:flows` needs the other engines: `npx playwright install firefox webkit`.

## Build & Verify

**186 tests, all executed in CI: 91 Vitest + 31 Playwright claims + 26 verdict-coverage checks + 36 cross-browser flow runs + 2 axe gates.**
`npm run check:counts` re-derives these numbers from the runners and fails if this sentence drifts.
It is a step in the CI gate as well as in `npm run verify`, so the sentence cannot go stale on
`main` with nothing red.

Known-answer tests and their fixture files:

| Fixture | Source | Checked in |
|---|---|---|
| `src/gost/vectors.ts` | RFC 7801 §5.1–§5.6: S, R and L chains; all 32 round constants' first 8; all 10 round keys; every intermediate encryption state; both test vectors | `src/gost/kuznyechik.test.ts` |
| `src/gost/reference.ts` | RFC 7801 §4.1 (π, π⁻¹) and RFC 6986 §6.2 (π), transcribed separately from each RFC's text | `src/gost/reference.test.ts` |
| `src/gost/aes.ts` | FIPS 197 spot checks | `src/gost/aes.test.ts` |

The invariants the architecture embodies, and where each is enforced:

- **INV-1** — encrypt and decrypt match RFC 7801 §5 → `kuznyechik.test.ts`
- **INV-2** — `tklog(i) === pi[i]` for all 256 i, Hamming distance strictly 0 →
  `tklog.test.ts`
- **INV-3** — the same generated array equals the RFC 6986 S-box, byte for byte
  → `tklog.test.ts`
- **INV-4** — perturbing any entry of `s`, any λ vector or `cstt` makes INV-2
  and INV-3 fail → `tklog.test.ts` and `e2e/claims.spec.ts`
- **INV-5** — the generator and the published table live in separate modules
  that do not import each other → `moduleGraph.test.ts`, which reads the source
  text rather than trusting a comment
- **INV-6** — every negative claim in shipped copy carries a scope test, and the
  no-attack finding is attributed to Perrin → `e2e/claims.spec.ts`
- **INV-7** — the two GOST polynomials are pinned separately and neither has a
  default → `field.test.ts`, `kuznyechik.test.ts`
- **INV-8** — nothing in the UI implies GOST specified a field for π →
  `e2e/claims.spec.ts`

The accessibility gate scans the production build through `vite preview` at 1280
and 380 pixels, driving every state the lab renders — both lock cards, the
stepped round, the passing KAT, the empty and the filled grid, the coset view on
π and on AES, and every failure state reachable by breaking a constant. Zero
WCAG 2.1 A/AA violations, and axe's `incomplete` bucket is asserted too.

### Cross-browser and layout evidence

`e2e/flows.spec.ts` runs the critical path in Chromium, Firefox, WebKit and a
Pixel 5 viewport, and adds the geometry assertions axe cannot make. That
distinction is not theoretical: this lab shipped a mobile hero with **190px of
dead space** under it — the fleet template's `flex: 1 1 22rem` becoming a
*height* once the container turned into a column — and it passed both the axe
gate and the reflow check the whole time. Zero violations and zero horizontal
overflow are necessary and not sufficient.

### Every rendered verdict, and how coverage of them is taken

This lab renders ten outcomes, and each one carries a `data-verdict` marker in
the DOM:

| marker | what it reports | mutation that proves it can go red |
|---|---|---|
| `kat-encrypt` | encrypt reaches the RFC 7801 §5.5 ciphertext | `kat-encrypt-verdict` |
| `kat-decrypt` | decrypt recovers the §5.6 plaintext | `kat-decrypt-verdict` |
| `diff-verdict` | Hamming distance of the rebuild against RFC 7801 §4.1 | `diff-verdict-canned` |
| `reuse-verdict` | the same rebuild against the RFC 6986 S-box | `reuse-verdict-canned` |
| `miss-list` | which inputs differ, by name | `miss-list-canned` |
| `coset-verdict` | whether the selected coset still lands on an additive coset | `coset-verdict-canned` |
| `space-tally` | how many distinct landing spaces the 17 cosets use | `space-tally-threshold` |
| `constraint-msg` | which generator precondition the edited constants broke | `constraint-msg-silenced` |
| `standing-verdict` | the pane 3 summary of panes 1 and 2 | `verdict-retirement` |
| `scale-compare` | whether the lottery run sits above or below the TKlog figure | `scale-compare-branch` |

A rendered **number** is a claim on exactly the same terms, and it is the easier
one to ship unchecked, because a number does not look like a claim. The three
the counting argument turns on carry `data-claim` markers, are in the same
coverage loop, and each has a mutation of its own:

| marker | what it measures | mutation that proves it can lie |
|---|---|---|
| `lottery-runs` | the position the scale is at | `lottery-runs-pinned` |
| `lottery-probability` | the printed one-win figure, scaled to that many runs | `lottery-probability-pinned` |
| `tklog-probability` | the ratio of the two counts the page prints | `tklog-probability-pinned` |

Each of those carries a `data-value` beside the sentence it renders, and the
owning test asserts both. A mutation that pins one while the other keeps moving
is the measurement version of a canned verdict.

**`lottery-probability` claims less than the other two, and says so.** It is one
figure scaled by the run count, and scaling one figure by *n* is the same
arithmetic in the exponent as composing *n* independent wins — so no test written
against this page separates them. That row therefore reads *that run, on the same
scale* rather than *probability of that run*: the scale reading is what the page
can show, and the probability reading stays with Perrin in the attributed note
below the readout rather than being asserted by the page itself. `scale-compare`,
one row down, is a marked verdict and is held to the same rule: it reads *above /
below the TKlog figure on this scale*, not *likelier / rarer*, because one side
of that comparison is a cited figure scaled by a run count and not a measured
probability. The card's lede keeps Perrin's lottery comparison and now attributes
it at the point of use. **If the page cannot
show the difference, it cannot claim it.** Lifting that limit means rendering a
case where composing and scaling disagree, which changes what the pane teaches
and is a design decision, not a harness fix.

**The figure itself is cited, and the oracle is held to the citation rather than
to the page.** `LOG2_LOTTERY` is Perrin's: his FAQ §2.1.3 and its footnote 5 give
both the value and the rule behind it — Loto is won by picking 5 of 49 and one of
10, an event of probability (49 choose 5 × 10)^-1, about 2^-24.2. The constant
carries that citation, the page prints the rule and links the source beside the
number, and `e2e/verdicts.spec.ts` holds its own copy of the cited figure,
recomputes (49 choose 5 × 10)^-1 to check it, and requires the page to match.
The earlier version read the one-win figure off the page and multiplied it up,
which agreed with any figure the page printed, including a wrong one; the
`lottery-figure-uncited` ledger entry is that failure made reproducible.

**Coverage is derived by walking the rendered page, not from those tables.**
`driveEveryState` in `e2e/verdicts.spec.ts` is the DENOMINATOR both coverage
rules enumerate over, so it visits **every option of every control that changes
what renders, each control on its own** — both lock cards, all nine round keys,
the four stages of a stepped round, the passing KAT, the empty and the filled
grid, all three boxes, all seventeen cosets, all three ways the constants can
break a precondition, and all eighty positions of the probability scale. Option
counts are read from the controls, not written down here, so a select that grows
an option grows the walk with it. Anything renderable only at a value the walk
skips would sit outside the set the rules judge, which is the same
discovered-rather-than-declared defect one level up.

Over that walk, the first check collects every `data-verdict` and `data-claim`
it finds and fails if any of them has no mutation in
`scripts/mutation-ledger.json`. It fails in the other direction too, when the
ledger names a marker the page has stopped rendering.

A second check fails on verdict **wording** (`PASS`, `MISMATCH`, `NO COSET` and
the rest, upper case and whole-word), verdict **styling** (`.verdict`,
`.is-pass`, `.is-fail`, `[data-tone]`) or a rendered **measurement** (a
digit-plus-unit, or a bare number in the stats grid) outside a marked subtree.
The first two are scanned across `#app` — hero, panes and footer, not just the
exhibit panes. The third is scanned in result regions only: the page's own
`role="status"` / `aria-live` regions plus the stats grid, the coset detail and
the step caption. Static prose is deliberately out of scope, because "a 16-byte
block" in an explanatory paragraph is not a claim the run produces. Together
they stop the easy way around the first check: bolting a raw banner, or a raw
number, onto the page and simply not marking it. All three detectors are
themselves watched failing — three tests inject the exact defect, an unmarked
banner, an unmarked number and a marker absent from the ledger, and require each
detector to report it.

The ledger is data, in `scripts/mutation-ledger.json`, precisely so the runner
and the coverage check read the same list. Two copies of a list is how a verdict
ends up covered on paper and uncovered in fact.

### Whether the assertions the ledger rests on actually ran

Every marker is asserted through `expectVerdict` / `expectClaim` in
`e2e/verdict-assert.ts` — the helper that checks a marker's text, its
`data-tone`, its pass/fail class and its mark glyph in one call. A text-only
kill is not evidence: the tone, the class and the tick all survive it, so the
marker goes on reporting success in every channel a reader can see except the
sentence.

**That rule used to be enforced by searching the spec source for the call, and a
mention is not an execution.** A substring match is satisfied by a call inside a
`//` comment, by an unrelated call in another test in the same file, and by a
call whose arguments were read off the page in the same test so it cannot fail.
Auditors defeated the identical mechanism all three ways in sibling labs of this
fleet: one shipped a page serving `VALID` with its machine-readable result
saying `fail`, another reported a tampered proof as `ADMITTED`, both with every
gate green and the mutation record asserting that exact case was covered.

So coverage is now taken from what RAN. `expectVerdict` / `expectClaim` append
the `(test title, marker id)` pair of every call they execute — with the finding
that call was making — to a run-scoped sink under `test-results/`, cleared by
`globalSetup` so yesterday's evidence cannot satisfy today's run. A sink rather
than an in-memory set because Playwright runs tests in separate worker
processes, where a module-level `Set` aggregates nothing. `e2e/coverage.spec.ts`
then requires, for every ledger entry, that **the test the ledger's `--grep`
names executed a call on that marker carrying the ledger's own `names`
sentence** — so the mutation record, the assertion message and the failure
output are one string in three places rather than three strings that happen to
agree. A list of states (`['pass','fail']`, which the two searching tests use)
is refused as a kill: the evidence has to name which state it is.

**The tautology needs a second rule, and it is about reading rather than
asserting.** A call fed values read off the page records its pair like any
other, so what is caught is the read: the `Locator` value-extraction methods are
wrapped once per worker, and any extraction from a ledger marker made outside
the helper is recorded and fails the audit. Web-first assertions
(`expect(locator).toHaveAttribute(...)`) are not extractions and are not
recorded — they compare inside the assertion and hand the test no value to build
an expectation out of. The helper returns what it read, so the tests that need a
marker's words for a second check — the hex digests in the KAT verdicts, the
distance the two panes must agree on, the run count the probability is scaled by
— use the reading the helper asserted instead of fetching it again beside it.
The limit, stated: a read that reaches a marker without naming it, by walking up
from a sibling or reading a second element that mirrors the same value, is not
caught.

It is its own Playwright project, with `dependencies: ['claims', 'verdicts']`.
That is what makes "after every test" an ordering guarantee rather than a hope,
and what makes naming this project alone pull both others in. `npm run
test:verdicts` — the command the CI job that branch protection can require runs
— names it for that reason: `standing-verdict`'s kill lives in the claims
project, so a check that ran only `verdicts` could never have judged it. The
audit also fails with `PROJECT-NOT-OBSERVED` when a run produced observations
from only some of the projects the ledger names, because a check that could not
see must not report clean.

The audit is a pure function over `(ledger, observations)` so it can be watched
failing: eight tests hand it a synthetic run containing each offence — the call
that never executed, the call made by another test, the call making the wrong
finding, the list-of-states kill, the value read outside the helper, the
single-project run, and the empty sink — and require it to name that offence.

### Proving the tests bite

`npm run test:mutation` replays the §4.1c mutation ledger in
`scripts/mutation-ledger.json` through the runner in `scripts/mutation.mjs`.
For each entry it inverts one thing in the source, requires the **build to
succeed** and the **bundle hash to change** (so the mutation demonstrably reached
the browser), runs the test that owns it, and requires that test to fail *naming*
the finding — then restores and checks the hash comes back. It refuses to start
on a dirty tree, because a run that dies mid-check otherwise strands an inverted
condition in a file that also holds real work.

A mutation that leaves every test green is reported as a **dead oracle**, and it
is evidence about the source rather than the tests. That is how the redundant
size check in `additiveCosetOf` was found and deleted (`d2ff0ff`) instead of
being given a test that could not fail.

### Source traceability

Every primary source is declared once in `src/ui/sources.ts` and rendered both
beside the sentence it supports and in the on-page bibliography. The claims
suite asserts that every dated record entry carries a link, that each named
technical claim links its source where the claim is made, and that nothing is
cited without appearing in the bibliography. `npm run check:links` re-checks
that all twelve still resolve; it is deliberately outside the CI gate, because a
source going offline is not a reason to stop shipping a correct page.

### Accessibility beyond the gate

`docs/assistive-technology.md` lists what is automated and gating, and carries
the manual screen-reader script. **That manual pass has not been run**, and the
document says so rather than implying coverage automation cannot provide.

## References

- RFC 7801 — GOST R 34.12-2015 "Kuznyechik", Dolmatov ed., March 2016.
- RFC 6986 — GOST R 34.11-2012 "Streebog".
- Léo Perrin, *Partitions in the S-Box of Streebog and Kuznyechik*, IACR ToSC
  2019(1), 302–329 — [eprint 2019/092](https://eprint.iacr.org/2019/092).
- Léo Perrin, *On the S-Box of Streebog and Kuznyechik* — the FAQ and the SAGE
  script this lab ports:
  https://who.paris.inria.fr/Leo.Perrin/pi.html
- Biryukov, Perrin, Udovenko, *Reverse-Engineering the S-box of Streebog,
  Kuznyechik and STRIBOBr1*, EUROCRYPT 2016 —
  [eprint 2016/071](https://eprint.iacr.org/2016/071).
- Perrin, Udovenko, *Exponential S-boxes: a link between the S-boxes of BelT and
  Kuznyechik/Streebog*, IACR ToSC 2016(2), 99–124.
- Bonnetain, Perrin, Tian, *Anomalies and Vector Space Search* —
  [eprint 2019/528](https://eprint.iacr.org/2019/528).
- FIPS 197 — the AES S-box, used here as the control.

## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Streebog specification.** V. Dolmatov (editor), A. Degtyarev. GOST R 34.11-2012: Hash Function. RFC 6986, 2013. [doi:10.17487/RFC6986](https://doi.org/10.17487/RFC6986). The published GOST R 34.11-2012 hash-function specification.
- **Kuznyechik specification.** V. Dolmatov (ed.). GOST R 34.12-2015: Block Cipher "Kuznyechik". RFC 7801, 2016. [doi:10.17487/RFC7801](https://doi.org/10.17487/RFC7801). The published GOST R 34.12-2015 block-cipher specification.
- **TKlog structure of π.** L. Perrin. Partitions in the S-Box of Streebog and Kuznyechik. IACR Transactions on Symmetric Cryptology 2019(1), 302–329, 2019. [doi:10.46586/tosc.v2019.i1.302-329](https://doi.org/10.46586/tosc.v2019.i1.302-329). Shows that π is a TKlog, a small family of permutations closely related to finite-field logarithms that send multiplicative cosets of the subfield to additive cosets; the generator and the coset view in The Table port this result, and the paper reports no attack based on it.
- **First decomposition of π.** A. Biryukov, L. Perrin, A. Udovenko. Reverse-Engineering the S-Box of Streebog, Kuznyechik and STRIBOBr1. Advances in Cryptology – EUROCRYPT 2016, Springer, 372–402, 2016. [doi:10.1007/978-3-662-49890-3_15](https://doi.org/10.1007/978-3-662-49890-3_15). Reverse-engineers π into a Feistel-like structure that uses a finite-field multiplication, hidden between two linear layers, and finds that one of its 4-bit components has a probability-1 differential; the first of the two earlier decompositions The Claim cites.
- **Second decomposition of π.** L. Perrin, A. Udovenko. Exponential S-Boxes: a Link Between the S-Boxes of BelT and Kuznyechik/Streebog. IACR Transactions on Symmetric Cryptology 2016(2), 99–124, 2017. [doi:10.46586/tosc.v2016.i2.99-124](https://doi.org/10.46586/tosc.v2016.i2.99-124). Gives a second, completely different decomposition of π, which links it to the S-box of the block cipher BelT through exponential S-boxes; it is the other earlier decomposition The Claim cites, and one reason this lab says that matching bytes identify the function, not how it was built.
- **Anomalies and vector space search.** X. Bonnetain, L. Perrin, S. Tian. Anomalies and Vector Space Search: Tools for S-Box Analysis. Advances in Cryptology – ASIACRYPT 2019, Springer, 196–223, 2019. [doi:10.1007/978-3-030-34578-5_8](https://doi.org/10.1007/978-3-030-34578-5_8). Presents the S-box analysis tools of its title, anomalies and vector space search; the dated record in The Claim cites it as the paper that answers the argument that the structure of π is a coincidence.
- **Partition-based trapdoor ciphers.** A. Bannier, É. Filiol. Partition-Based Trapdoor Ciphers. IntechOpen, 2017. [doi:10.5772/intechopen.70420](https://doi.org/10.5772/intechopen.70420). A book on substitution-permutation block ciphers built to hide a mathematical weakness that lets whoever knows it break the cipher; the reality check in The Claim compares π with the structural condition this line of work states.
- **AES comparison construction.** National Institute of Standards and Technology (US). Advanced Encryption Standard (AES). FIPS 197, updated 2023. [doi:10.6028/NIST.FIPS.197-upd1](https://doi.org/10.6028/NIST.FIPS.197-upd1). The defining AES standard for the separate comparison.

<!-- END GENERATED FURTHER READING -->

The page and this list share `src/reading.json`. Run `npm run reading:write` in the application directory after editing it; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic metadata and editions. Existing cryptographic code and dated research claims are unchanged.

## Related demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [World Ciphers](https://systemslibrarian.github.io/crypto-lab-world-ciphers/)
- [World Hashes](https://systemslibrarian.github.io/crypto-lab-world-hashes/)
- [AES Anatomy](https://systemslibrarian.github.io/crypto-lab-aes-anatomy/)
- [AES Modes](https://systemslibrarian.github.io/crypto-lab-aes-modes/)

<!-- END GENERATED RELATED DEMOS -->

---

*One of the browser demos in the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*
