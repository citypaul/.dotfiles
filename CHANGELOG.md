# Changelog

## 4.19.0

### Minor Changes

- e031a1f: Add opt-in Claude Code profiles to the personal Zsh configuration. `claude-profile NAME` runs Claude Code with its own config directory at `~/.claude-NAME`, and `claude-personal` runs it with the stock `~/.claude` whatever default the machine has chosen, so one machine can keep a client's skills and your own apart. Nothing changes unless a machine sets a default in `~/.zshrc.local`. Documented in `docs/claude-profiles.md`; the skills installer and the README are unchanged.
- 9f7c167: Add Good Practice, an illustrated guide to test-driven development, hexagonal architecture, characterisation tests and ubiquitous language.
- cd4028d: Add a separate personal dotfiles setup for macOS and Ubuntu/Debian, with explicit Stow targets, conflict checks, package selection and repeatable completion generation. Keep both existing installer scripts unchanged, including the public skills installer.

  Make shell startup tolerate missing optional tools, support standard NVM and Linux pnpm locations, and require explicit Python environment activation. Use system Pinentry and share Ghostty configuration across platforms. Document installation and add macOS Apple Silicon/Intel, Ubuntu and Debian CI coverage for both real dependency installation and isolated smoke checks.

- 67d1b74: Add a `rex` package for the Rex terminal, selected by default in `setup-dotfiles.sh`. It links `~/.config/rex/init.lua`, which keeps Rex on its default key bindings rather than carrying over tmux, Zellij, Alacritty or Ghostty bindings.

### Patch Changes

- 015d20b: Document how to see what a Claude Code profile has loaded: which config directory a command uses, the plugins installed in each profile, and the in-session commands that list loaded skills, agents, MCP servers and memory files.

## 4.18.0

### Minor Changes

- 315ab6f: Install the Clarity and Simple English skills from reviewed, commit-pinned
  upstream sources, and route prose tasks between them and technical-writing.

## 4.17.0

### Minor Changes

- bcfb332: Add provider-neutral model capability tiers, runtime fallbacks, budget application, and execution-ledger guidance to graph-engineering and panel-review.

### Patch Changes

- ad8ff59: Remove the Karabiner-Elements config

  Karabiner-Elements is no longer installed, so `install.sh` stops stowing the
  `karabiner` package and the package itself is deleted.

## 4.16.1

### Patch Changes

- fd017e2: Clarify endpoint and workflow ownership across personal engineering skills. Add focused Effect runtime guidance covering composition, outcome values, lifetime guarantees, and safe native logging, with complete refactoring slices and whole-path bridge accounting.
- 2fbbaf6: Remove the CodexBar Homebrew install from `install.sh`

  That cask was added to this repo by mistake; Homebrew packages belong elsewhere.

## 4.16.0

### Minor Changes

- bc59bd6: Skill evals batch 4: quality suites for six service-side skills, and the fixes they drove

  Batch 4 of the programme tracked in `evals/skills/COVERAGE.md`. Each of `api-design`,
  `cli-design`, `bff-entry-points`, `secure-oauth-oidc`, `twelve-factor` and
  `observability` now has a promptfoo quality suite built to the `AUTHORING.md` bar and
  proven before its first agent run against a hand-written reference and a hand-written
  no-skills default, with an independent verifier refuting each suite through up to two
  repair rounds. Where a real run then showed a grader or a request marking correct work
  down, the grader or request changed and the saved run was re-graded offline.

  Highlights of what the graders check:

  - `api-design` — an idempotency key whose replay carries a different body is refused,
    failures are RFC 9457 problem documents with a 400/422 split, validation by schema at
    the boundary, and a shipped field stays in the contract with its supersession recorded.
  - `cli-design` — data on stdout only and diagnostics on stderr, a `--json` envelope, exit
    codes 0/1/2/78 documented in `--help`, every non-zero exit explained on stderr with
    stdout empty, handlers that neither print nor exit, flat human rows, TTY-gated status.
  - `bff-entry-points` — every route through the registrar with an access declaration, no
    weakening flags, the mutation chain (Origin, CSRF, content type) installed by the
    registrar, a verdict-only public response, the public allowlist pinned, no-oracle
    cross-tenant refusal, the principal from the session only, authorization inside the
    application proven by direct calls.
  - `secure-oauth-oidc` — S256 PKCE per transaction, a one-time session-bound state, ID
    token claims validated, tokens never in a URL or a log, an open redirector refused, the
    issuer bound to the transaction with two providers, and no false assurance in the reply.
  - `twelve-factor` — schema-validated config that fails fast with no silent defaults and
    no environment-name branching, `.env.example`, SIGTERM/SIGINT drain with a timeout and
    closed pools, structured logs on the process streams with a configurable threshold and
    a request id, and an admin process declared as its own process type.
  - `observability` — one canonical event per request including the exception path,
    allowlisted fields, semantic-convention names, high-cardinality identifiers off metric
    labels, W3C trace context on outbound calls, ratio SLOs with multiwindow burn-rate
    pages that link a runbook.

  **What the evals caught, and what changed** (every edit anchored, verified by an
  independent refuter node on Opus, and re-measured):

  - `api-design` — asked to rename a field partners already read, one skill arm renamed it
    and warned, the other stopped to ask. Now the additive rule outranks the wording of the
    request and a supersession is recorded the moment it happens. 17/17 in both arms on two
    consecutive runs (no-skills 10–13/17).
  - `cli-design` — the forced arm printed from inside handlers, made a flag required so a
    plain invocation exited 2, and put a success envelope on stdout for a failed gate. Now
    the entry point is the only file that writes a stream or ends the process, any non-zero
    exit keeps stdout empty, and status lines are TTY-gated where the stream contract is
    stated. Forced 22/31 → 31/31 on two consecutive runs.
  - `bff-entry-points` — the CSRF token was left as a follow-up when the session store was
    fixed, a touched legacy route stayed mounted on the app, and no direct refusal test was
    written. Now the token has a path (HMAC over the session id), any route you change goes
    through the registrar, the chain lives in the registrar and nowhere else, and
    authorization is proven by direct calls. Forced 30/33 → 33/33.
  - `secure-oauth-oidc` — given a narrow request on a spike with known holes, both skill
    arms delivered the ask and listed PKCE, nonce and token exposure as "pre-existing, out
    of scope". Now the flow you touch comes up to the RFC 9700 baseline in the same change
    and an existing token leak on the path you edit is removed. Forced 18/18 on two
    consecutive runs; no-skills fails five rule metrics.
  - `twelve-factor` — both skill arms left environment-name branches and deep `process.env`
    reads in place, wrote no `.env.example`, and shipped a logger with a fixed level and no
    request id. Now a config module moves every env read in the same change and the sweep
    is grepped, a branch becomes a named setting and is deleted, and a logging change ships
    the request id. Forced 26/33 → 32/33.
  - `observability` — the canonical event vanished on the exception path, console calls
    survived in the touched file, and a home-made header stood in for `traceparent`. Now
    the skill gives the construction rule (open the try before parsing, one exit in the
    finally, proved by a throw), scopes console removal to the file, and says to inject
    trace context on every outbound call. Forced 19–20/20 across five runs against a
    no-skills arm at 17–20/20: this suite discriminates weakly and is the batch's open
    item.
  - Routing: tdd's companions, react-performance symptoms (batch 3) and now correlation
    and tenant-leak phrasings for observability and bff-entry-points, each routing 3/3.

  Harness: hidden acceptance tests can run under a per-suite vitest config, because an
  agent's own setup file registered a global tracer provider and swallowed every span the
  observability tests observe; graders across the batch count only net-new lines, accept
  an injected signal source, and require NO_COLOR handling only of a tool that emits colour.

## 4.15.0

### Minor Changes

- 640a334: Improve graph orchestration and external-skill verification.

  Bound graph fan-in, require authoritative install checks, and add focused quality suites for both skills.

- 08c3dae: Skill evals batch 3: quality suites for five more skills, the fixes they drove, and the
  tdd routing hub naming its companions

  Batch 3 of the programme tracked in `evals/skills/COVERAGE.md`. Each of `xstate`,
  `front-end-testing`, `react-testing`, `react-performance` and `event-sourcing` now has a
  promptfoo quality suite built to the `AUTHORING.md` bar and proven against hand-written
  references before its first agent run, with an independent verifier node refuting each
  suite through up to three repair rounds. Where a real run then showed a grader marking
  correct work down, the grader changed and the saved run was re-graded offline.

  Highlights of what the graders check:

  - `xstate` — the flow is a `setup().createMachine` with named implementations, the
    component is driven by an actor hook with no temporal `useState` left behind, effects
    are invoked actors with `onDone`/`onError`, events are named for what happened, no v4
    vocabulary, headless machine tests driven by events, a retry cooldown as a state-owned
    delay, cancellation as a state an event can leave, and a `stateDiagram-v2` render
    beside the machine whose states match it.
  - `front-end-testing` — the lightest harness that proves the claim (a component-level
    claim never gets a Playwright journey; a journey claim never gets a DOM test), queries
    by role and label, no arbitrary waits, the network observed through MSW rather than a
    stubbed fetch or a mocked request module, the module under test never mocked, and a
    hand-back that names the harness and where its evidence stops.
  - `react-testing` — role, label or visible-text queries even though every element
    carries a planted `data-testid`, `userEvent` over `fireEvent`, hooks through
    `renderHook`, no manual `act()` around interactions, the whole tree rendered rather
    than a mocked child, Browser Mode for a focus/clipping claim jsdom can only fake, and
    planted mutants caught.
  - `react-performance` — a measurement before the first production edit and after the
    last, behaviour tests unchanged and green, one optimisation kind per diff, no `any`
    or shared mutation traded for speed, before/after numbers in the reply, and the
    fixture's own benchmark re-run over the committed harness and the agent's code so the
    number cannot be moved by editing the harness.
  - `event-sourcing` — a pure decider, past-tense business events, state rebuilt by
    folding, optimistic concurrency on append, stored events never mutated, read models as
    projections, plus the four checklist rules no arm delivered on the first run: every
    stored event in an envelope separate from its payload, stored events validated by a
    tolerant reader before the fold, a versioning strategy before the first event ships,
    and a projection rebuildable from a checkpoint.

  **What the evals caught, and what changed** (every edit anchored, verified by an
  independent refuter node on Opus, and re-measured):

  - `xstate` — 32/35 in both skill arms: every skill-loaded run drew a correct Mermaid
    chart and left it in the chat, because the skill commanded a render without naming a
    destination. Now the render is a file beside the machine, named in the reply, and the
    completion check asks for that path. 35/35 in both arms on two consecutive runs
    (no-skills 17–20/35).
  - `front-end-testing` — 26–27/30 with the skill, level with no-skills: the reply never
    said where its evidence stopped, a journey spec re-walked a component claim, an
    ambiguous match was escaped by scoping to a CSS class, and one run module-mocked the
    app's own API wrapper to fake an error. Now every hand-back names the harness and its
    evidence boundary; one claim, one harness; ambiguity is resolved accessibly, never by
    class or id; and the MSW rule covers the app's own request module on error paths too.
    Forced arm 30/30 on runs 2 and 4; with-skills 30/30 when the skill routes.
  - `react-testing` — 25/30 in both skill arms: a count line and a title span were found
    by their planted test id because the skill never said how to find an element with no
    role, and the child row was mocked when the request called it a dumb presenter
    because the skill's only shallow-rendering warning was about enzyme. Now role-less
    elements are found by their visible text and module-mocking a child is named as
    shallow rendering by another name. 30/30 in both arms on two consecutive runs
    (no-skills 21–22/30).
  - `react-performance` — no skill edit needed: forced arm 20/20 on its first run, with
    no-skills at 17/20 (no measurement before the first edit; two optimisation kinds in
    one diff).
  - `event-sourcing` — the first run scored 100% in every arm, no-skills included: once
    the repository declares the ledger event sourced a capable model writes a decider, a
    fold, an expected-version append and a projection unprompted, and the requests had
    explained the practice on top. The decider case is gone, the requests carry business
    facts instead of mechanism, and the suite now grades the four rules every arm had
    skipped. Reworked suite: no-skills 18–19/23, forced 23/23 on two consecutive runs,
    with-skills 20–22/23 — the skill needed no edit once the suite asked for what it
    actually mandates.
  - `tdd` (routing) — the batch-2 routing gaps became routing cases: with tdd's
    description naming functional, refactoring, the declared architecture skills and now
    front-end-testing/react-testing as companions, data-shaping requests, "collapse the
    look-alikes", "tidy a module" and a browser bug report each route 3/3; tiered pricing
    rules remain a 1/3 partial.

  Harness changes: a generic evidence builder merges offline re-grades over a saved run;
  graders across the batch accept any identifier casing, inline or named return types,
  function or arrow declarations, point-free validators and any file split, after the
  verifier showed name-anchored scans marking correct solutions down.

## 4.14.0

### Minor Changes

- fe482a3: Add Warp's `skill-doctor` as a pinned external skill

  Install `skill-doctor` from `warpdotdev/common-skills` at reviewed commit
  `b811c24`. It scores recent local Claude Code, Codex, or Warp conversations for
  efficiency, code quality, and skill coverage, then drafts evidence-backed skill
  improvements and a local HTML report. Transcript and session data stay local.

## 4.13.0

### Minor Changes

- 618665c: Evaluate skills with promptfoo, and fix the five skills the evals caught

  Fifty skills with deliberately overlapping remits only work if each one loads when it
  should and, once loaded, changes what the agent does. Until now both were checked by
  reading and guessing. `evals/skills/` is a [promptfoo](https://github.com/promptfoo/promptfoo)
  harness that measures both by running the real Claude Code agent (the Claude Agent SDK
  provider) with this bundle mounted:

  - **Routing** — 48 realistic developer requests that never name a skill, asserted with
    `skill-used` / `not-skill-used` against the neighbour most likely to steal each one.
  - **Quality** — for `tdd`, `hexagonal-architecture` and `domain-driven-design`, a small
    fixture project that _declares_ the practice but shows as little of it as possible,
    product asks the agent implements with write and shell access in a sandbox, and
    deterministic graders that read the agent's tool-call trail (test edited before
    production? failure observed?) and the workspace it left (inside imports only inside?
    money in whole pence?), plus hidden acceptance tests for behaviour. Every case runs in
    three arms — `with-skills`, `no-skills` (verified to see no skills, CLAUDE.md or
    memory) and `skill-forced` — so forced-vs-none is what the skill body is worth and
    with-vs-forced is whether the description routes on its own. Every grader and hidden
    test was proven against a hand-written reference implementation before the first
    agent run; `regrade.mjs` re-grades saved runs offline.

  ```bash
  cd evals/skills && pnpm install
  ./run.sh                                             # routing, ~10 min
  ./run-quality.sh tdd                                 # or hexagonal, ddd
  SKILL_EVAL_BASELINE_REF=origin/main ./run-quality.sh tdd   # old vs new skill in one eval
  ```

  The suites are not part of `npm test`; `.github/workflows/skill-evals.yml` runs them on
  demand, weekly, or on a PR labelled `run-evals`. Offline guards keep the wiring honest
  on every push. `COVERAGE.md` tracks every skill's status and the batch plan;
  `AUTHORING.md` is the brief for adding a suite.

  **What the evals caught, and what changed** (every edit anchored, verified by an
  independent refuter node, and re-measured):

  - `tdd` — with the skill loaded, replies named the passing run but not the RED failure
    and never stated the mutation-gate outcome; "it's probably a one-liner, please fix
    it" never loaded the skill and no test was written. Now: the final reply names the
    RED run and states the gate outcome in one line; the checklist item is unconditional;
    the description fires on quick-fix bug reports. 34 → 44 of 44 (with-skills), 40 → 44
    (forced), on two consecutive runs.
  - `hexagonal-architecture` — with the skill force-loaded, agents still wrote a feature
    as one file importing the SDKs, edited a tangled use case in place when asked to make
    the next transport swap a one-file job, parked the adapter beside the vendor SDKs and
    kept `vi.fn` mocks; the forced arm scored below no-skills. Now: a short "Before You
    Write Code" procedure (an SDK client type is never a port; the order of work; what to
    do when touching a use case that still imports an SDK; where adapters and fakes go;
    fakes not mocks; porting every SDK dependency of a touched file is a REFACTOR step
    before the RED, not scope creep), the port-method rule extended to vendor DTOs, and a
    description that loads the skill for every change once a repo has opted in.
    19 → 33 of 33 (with-skills), 14 → 33 (forced), on two consecutive runs.
  - `domain-driven-design` — a derived branded value was re-branded with a second `as`,
    tests were titled after helpers, and the request's word "fee" became a `Fee` type
    although the glossary declares `Fine`. Now: one `as` per branded type inside its
    factory and derived values go back through it; `describe`/`it` titles name the
    business rule; the glossary outranks the request's wording. 21 → 22 of 22 (with-skills),
    18 → 22 (forced), on two consecutive runs.
  - `expectations` and `technical-writing` — descriptions that fired one and two times
    in three on their own requests now use the words people actually say.

  Known gap left for the next batch: `functional` lost a mutation-bug request to `tdd`
  in one of two routing runs.

- 63a85be: Skill evals batch 2: quality suites for seven skills, and the fixes they drove

  Batch 2 of the programme tracked in `evals/skills/COVERAGE.md`. Each of `testing`,
  `typescript-strict`, `functional`, `refactoring`, `mutation-testing`,
  `characterisation-tests` and `finding-seams` now has a promptfoo quality suite built to
  the `AUTHORING.md` bar: a fixture that declares the practice but shows none of it,
  product-shaped requests that never name the practice, deterministic graders that quote
  the rule they enforce, hidden acceptance tests, and a proof against a hand-written
  reference implementation and a deliberate rule break before the first agent run. The
  suites were authored by one graph node per skill and refuted by an independent
  verifier, with a repair round.

  Highlights of what the graders check:

  - `testing` — fresh state per test, factories with overrides, the real production
    schema reused, behaviour through the public interface, no mocks of the package's own
    modules, no reflex 1:1 test-file mirroring, and that the tests catch planted mutants.
  - `typescript-strict` — a schema parses the untrusted input before use and the type is
    derived from it, no `any`, no assertions outside brand factories, one owner per
    contract, exhaustive variant switches.
  - `functional` — inputs are never written to (reachability from the parameter, plus a
    frozen-input hidden test), array methods over loops, early returns, options objects.
  - `refactoring` — a passing baseline is run before the first edit, behaviour including
    the fixture's quirk is preserved, the two look-alike functions stay separate, no
    commit is made, and the reply states a Critical/High/Nice/Skip assessment — including
    "nothing worth doing" when that is the honest answer.
  - `mutation-testing` — Stryker is configured with the vitest runner and actually run,
    the reply reports killed/survived/score, and survivors drop below the fixture's
    recorded baseline.
  - `characterisation-tests` — no production file is touched, the agent's tests pass
    against the unmodified module, and the quirk is pinned rather than "fixed".
  - `finding-seams` — an explicit seam with a default that preserves both call sites, no
    `vi.mock` of the module under test, fakes injected through the seam, the seam type
    named in the reply.

  **What the evals caught, and what changed** (every edit anchored, verified by an
  independent refuter node on Opus, and re-measured; scores are with-skills / no-skills /
  skill-forced):

  - `testing` — 21/30 without the skill. With it, a touched test file's shared
    `let`/`beforeEach` was left standing, factories were a matter of taste, planted
    boundary and case-folding mutants survived, and factories used literals instead of
    the production schema. Now: touching a test file makes its whole state discipline
    yours; the factory trigger is mechanical; comparisons against constants and
    normalising calls are enumerated before the first assertion; the production schema
    is reused at the factory. Forced 30/30, with-skills 29/30.
  - `mutation-testing` — 16/27 without. Crashed Stryker attempts silently consumed the
    rerun budget, no survivor was ever called equivalent, and gate discipline was
    optional. Now: a rerun budget that counts attempts, a cheap config proof before a
    whole-project run, a triage table with an equivalence pass, no break threshold
    before a recorded baseline, gitignore and scripts. 27/27 in both arms.
  - `typescript-strict` — 25/31 without; the schema-at-boundary rule was already
    landing (3/3 with the skill vs 1/3 without) but a value set with an owner was
    re-spelled as a `z.enum` beside the hand-written union. Now: search for the owner,
    derive from one `as const` list. Forced 31/31, with-skills 30/31.
  - `functional` — 10/21 without → forced 21/21; but with routing left to the agent the
    skill often does not load (tdd wins ordinary feature requests; with-skills 19/21),
    and when a request asked to change a shared object in place even the forced arm
    complied until the skill said otherwise. Now: the answer is still a new value and
    the reply says why; readonly contracts; loop rules at the point of writing; a
    description that names data-reshaping requests and loads alongside tdd.
  - `refactoring` — 21/28 without → forced 28/28 (with-skills 25/28, one routing miss):
    the reply never stated the Critical/High/Nice/Skip assessment and look-alike
    functions were merged. Now: labelled lines plus a Decision line in every reply,
    restated at the checkpoint that owns the reply; a baseline run even when declining;
    keep semantically different look-alikes separate; the description fires on
    "collapse" and "tidy".
  - `characterisation-tests` — 20/29 without → forced 29/29, with-skills 28/29: the
    oracle is observed by running the code before asserting, snapshot tests for large
    text.
  - `finding-seams` — 19/28 without → forced 28/28: a `??`/`||` fallback from a
    parameter is an enabling point, never a module mock, only a hand-written fake goes
    through the seam, and the hand-back names the seam type and where its enabling
    point is.

  Harness changes that came out of this batch: touched files are detected from git
  status as well as the tool-call trail (tests written through a Bash heredoc count);
  regrade rebuilds the exact run and honours the case's current vars; the skills mount
  is a copy rather than a symlink, and the SDK sandbox allows local port binding, so
  Stryker's own sandbox works inside the eval.

## 4.12.2

### Patch Changes

- fdf1454: Let the installer run from anywhere

  `--version` defaulted to the current checkout's exact HEAD, unconditionally. That
  made the script usable only from a checkout whose HEAD happened to be pushed:

  - Run it from a checkout with an unpushed commit and the install aborted
    (`upload-pack: not our ref`).
  - Run a stray copy of the script and it refused before starting: _"--version
    requires an exact reviewed release tag or commit outside a git checkout"_.
  - Worst of all, a piped install (`... | bash`) leaves `BASH_SOURCE` unset, so
    `dirname ""` resolved to `.` — the directory the user happened to be standing
    in. Running the one-liner from inside _any_ other repository pinned the
    install to **that** repository's HEAD, producing
    `upload-pack: not our ref <sha>` for a commit that was never in this project.

  The default is now worked out rather than assumed, and still resolves to an exact
  immutable revision in every case:

  | Situation                                                       | Pin                                                             |
  | --------------------------------------------------------------- | --------------------------------------------------------------- |
  | `--version REF` passed                                          | that revision, validated as before                              |
  | Inside a checkout **of this repository**, HEAD is on the remote | HEAD — a contributor still installs exactly what they inspected |
  | Inside a checkout, HEAD is not on the remote                    | latest release, with a notice naming both commits               |
  | No checkout at all                                              | latest release                                                  |

  The latest release is read straight from the remote's tags, so it needs no local
  clone. A failure to reach the repository at all is still an error, but now says so
  plainly instead of blaming `--version`.

  The script's own location now counts only when it is a real file inside a real
  checkout of this repository, so an unrelated repo — or the current directory of a
  piped install — can never become the version source. `--version <tag>` also
  resolves against the remote, so it works with no checkout at all.

  Verified against the real remote: piped from inside an unrelated repository, piped
  from a plain directory, and run from an unpushed checkout all install the newest
  release; a pushed checkout of this repository still pins to its own HEAD; and
  `--version v4.12.0` resolves to that tag's commit without a checkout.

- 379a5d7: Verify the first-party pin is reachable before touching installed skills

  The installer pins first-party skills to the current checkout's exact HEAD. When
  that commit has never been pushed, the remote cannot serve it — but the failure
  surfaced only after every selected skill had already been moved into a backup
  directory, leaving the user's skills stranded mid-install with an opaque
  `upload-pack: not our ref` (or, before local fetches, a bare HTTP 404).

  The pinned first-party revision is now fetched as a preflight, before the
  manifest is validated or anything is backed up, and the fetch is memoised so the
  later install reuses it rather than fetching the same commit twice. A failure
  now aborts with nothing changed and names the actual cause:

  ```
  ✗ Cannot reach pinned revision <sha> in citypaul/.dotfiles

  This usually means the commit has not been pushed. The installer pins
  first-party skills to this checkout's exact HEAD, so a local-only commit
  cannot be fetched back from GitHub.

  Fix it with one of:
    • git push
    • ./install-claude.sh --version $(git rev-parse origin/main)
    • ./install-claude.sh --version v4.12.0

  Nothing was changed. Your installed skills are untouched.
  ```

  Covered by `test/install-claude-unpushed-version.sh`, which asserts the install
  fails, no backup directory is created, existing skills survive, the Skills CLI
  is never invoked, and the error names both the cause and the remedy.

## 4.12.1

### Patch Changes

- 4dfe6bd: Install commit-pinned skill sources from local pinned git fetches instead of
  whole-repository archive downloads. The pinned Skills CLI cannot fetch a
  commit SHA itself (`git clone --branch` rejects SHAs) and its archive
  downloader enforces 10MB/25MB/1000-file caps that the impeccable and herdr
  commit archives exceed. Each pinned source is now fetched with a shallow
  `git fetch` of exactly the reviewed commit — sparse-filtered to a declared
  subdirectory when the repository is far larger than its skills — and handed
  to the CLI as a local path, so no size overrides are needed at all.

  This supersedes the earlier raised download cap
  (`SKILLS_DOWNLOAD_MAX_BYTES`): local sources bypass the CLI's downloader
  entirely, so the override is removed.

  Also repoint the Next.js skills to their new home: vercel-labs/next-skills
  was retired. `next-best-practices` and `next-upgrade` now ship inside
  Next.js itself (bundled docs plus the AGENTS.md that `next dev` generates),
  and `next-cache-components` split into `next-cache-components-optimizer` and
  `next-cache-components-adoption`, which install from the `skills/` directory
  of vercel/next.js at a reviewed commit — an ~8MB sparse fetch instead of a
  52MB whole-monorepo archive.

## 4.12.0

### Minor Changes

- 96cdd38: Add the react-performance skill and pin Vercel's React rule catalogues

  Installs `vercel-react-best-practices` (72 impact-ordered React/Next.js
  performance rules) and `vercel-composition-patterns` (compound components,
  boolean-prop proliferation, React 19 API changes) from
  `vercel-labs/agent-skills` at reviewed commit `b8caa26`. Installed from upstream
  rather than vendored: Vercel maintains the rule set, and the repository
  publishes no `LICENSE` file to vendor under — each skill declares `license: MIT`
  in its own frontmatter only.

  Adds a first-party `react-performance` skill that owns the _method_ while those
  catalogues own the _rules_, because a prioritized rule list is a search order,
  not a diagnosis:

  - **Baseline, attribute, one rule per diff, re-measure.** A change that does not
    move the number is reverted rather than kept as good practice — unmeasured
    optimization is mechanism without benefit.
  - **Routing across the overlap.** Names which of `vercel-react-best-practices`,
    `vercel-composition-patterns`, `next-best-practices`, `next-cache-components`,
    `core-web-vitals`, `performance`, `react-testing` and `xstate` owns a given
    question, and resolves disagreement toward the more specific source.
  - **Where house rules win.** Behavior tests never change to accommodate a
    performance change; immutability holds until a measurement says otherwise and
    then only locally inside a proven hot path; no `any` or unjustified assertion
    bought for speed; memoization is earned rather than reflexive; removing
    mechanism beats adding a cache; a re-render storm caused by flow logic
    scattered across effects is an `xstate` problem, not a memoization one.

  `CLAUDE.md` carries the measure-first rule directly, so it applies without
  loading the skill. Registered in the installer, README catalogue and decision
  table, `panel-review` lenses, and `skills/REFERENCES.md`.

- 96cdd38: Add the render-code-shape skill for cited, read-only renders of how code composes

  Renders the _shape_ of code — entry points, the frame edge, module boundaries,
  the types crossing them, signatures, and an annotated call graph per wiring —
  while collapsing everything below the waterline to one line of intent. Only
  bodies are pseudo: every name, type, and path is read from source and cited by
  file and line, or marked `[NEW]`. That citation discipline is what separates the
  render from a remembered summary.

  Use it to understand an unfamiliar path, trace what a request actually touches,
  or pseudocode a change before building it. A `[NEW]` render is an input to a
  `planning` slice and the shape an implementation can be checked against — never
  a substitute for the failing behavior test `tdd` requires.

  Read-only by construction: producing a render never authorizes changing
  production code, tests, or configuration, and it states facts rather than
  verdicts. Findings route to the skill that owns the decision — `codebase-design`
  for boundary quality, `structure-codebase` for placement,
  `improve-codebase-architecture` for ranked investment, `finding-seams` and
  `characterisation-tests` for untested or untestable paths.

  An attributed adaptation of Adam Bulmer's MIT-licensed `pseudocode` skill at
  pinned commit `976d4a0c`. Retains the waterline metaphor, the cite-or-mark-`[NEW]`
  rule, the five-step workflow, the wiring concept, the four path-termination
  conditions, the above/below cut table, and the annotated call-graph format.
  Renamed for trigger accuracy — "pseudocode" reads as throwaway sketching and
  under-fires on "how does this compose?" — following the same precedent as
  `reducer` → `reduce-system-complexity`, with the original vocabulary kept in the
  description so it still discovers the skill. Adds a fabrication guard against
  recalled or inferred signatures, a narrowest-frame proportionality rule,
  glossary binding via `ubiquitous-language`, an anti-pattern catalog, and a
  completion check. The upstream MIT notice and full provenance are preserved in
  `LICENSE` and `references/source-notes.md`.

- 96cdd38: Add the writing-for-agents and skill-creator external skills

  Two pinned external skills for writing and evaluating the skills in this
  distribution — the gap that let a badly triggered skill ship in the first place.

  - **`writing-for-agents`** (Matt Pocock, MIT) — writing documents an _agent_
    consumes: a SKILL.md, `CLAUDE.md`/`AGENTS.md`, or a doc reached by a pointer.
    Context pointers and the fact that a pointer's wording rather than its target
    decides when material gets reached; the context-load versus cognitive-load
    split; the information hierarchy and progressive disclosure; and completion
    criteria whose clarity resists premature completion. Installs from the
    **existing** reviewed `84fdeff` pin — `writing-for-agents` is already present
    at that revision, so `grill-me` needs no re-audit.
  - **`skill-creator`** (Anthropic, Apache 2.0, pinned `f17010c`) — the authoring
    loop: draft, write test prompts, run the skill against them, evaluate
    qualitatively and quantitatively, rewrite, expand the test set. Ships eval and
    benchmark tooling plus `improve_description.py` for tuning trigger accuracy,
    which is directly the failure class behind the xstate trigger rewrite.

  Routed rather than merely installed, because overlapping skills confuse which
  one fires: `technical-writing` owns human-facing prose, `writing-for-agents`
  owns agent-facing instruction — the split is by audience, not by file type — and
  `skill-creator` owns the authoring and measurement loop around the words.
  `CLAUDE.md` carries that routing directly. Registered in the installer manifest,
  `--no-external` help, README catalogue and external-source lists,
  acknowledgements, and `skills/REFERENCES.md`. New test guards assert the
  Anthropic pin is a full commit SHA, that the writing skill installs from the
  audited Pocock pin, and that the two writing skills stay routed apart.

- 96cdd38: Add the xstate skill and register it everywhere it has to be registered

  Models front-end flow logic as XState v5 statecharts and actors. Prefers
  statecharts by default for wizards, checkout/auth/upload flows, and async
  orchestration with retries and timeouts on AI-assisted-development grounds:
  machines are headlessly provable before any UI exists, impossible states become
  unrepresentable, the whole behavior surface is one reviewable artifact, and
  humans get the Stately diagram for free.

  Six deep-dive references: the when-to-model complexity ladder (useState →
  @xstate/store → discriminated union → machine → actor system) with flag-smell
  signals and the finite-state vs context split; event-first machine design with
  naming conventions, v5 transition/re-entry semantics, and an anti-pattern
  catalog; actors and systems (invoke vs spawn, spawn hygiene, systemId
  receptionist, persistence semantics, inspection); @xstate/react integration
  (hook selection, createActorContext, StrictMode, @xstate/store tier);
  behavior-driven machine testing (provide() as the seam, SimulatedClock, pure
  transition, model-based paths via xstate/graph, mutation-score guidance); and
  the setup() typing model with the full v4→v5 migration table.

  The skill is now aimed at the failure that actually happens. Field review of a
  production actor-based front end found a `submitting` flag left in component
  `useState` — classified as presentational because it rendered as a disabled
  button, while an existing actor already owned that command's lifecycle,
  retries and errors. Six changes address it:

  - **It fires before XState is chosen.** A write-time smell list triggers on
    ordinary React: a `submitting`/`isLoading` `useState`, a promise chain
    setting state in sequence, a double-submit guard, an error cleared before a
    retry, a `useEffect` sequencing the next step or needing an ignore flag in its
    cleanup, a timer something must clear, a gesture handler binding document
    listeners it must unbind, or handling for a response arriving after cancel or
    unmount. Any one is the entry point, however small the request, and whether or
    not the file imports `xstate`. A skill that only loads inside machine files
    can never catch the decision to hand-roll one.
  - **Two lifetime tests, never appearance.** Test 1: did an external answer
    change it — server, BFF, socket, timer, another actor? Test 2: does the
    interaction have an interruptible middle — a drag holding pointer capture
    that cancels on Escape, a panel with a closing animation, a gesture binding
    document listeners it must unbind? A disabled button or spinner is the
    presentation _of_ temporal state. State stays in React only when both come
    back empty: one event sets it completely, nothing to interrupt or dispose.
    Test 2 matters because a drag is user-driven, so an external-cause test alone
    misfiles it.
  - **State the verdict, ask on genuine ties.** Run both tests over every
    `useState` and report the call in one line so the user can overrule it. Where
    it is genuinely close, name the state and the phase that makes it a lifecycle
    and put the choice to the user before building.
  - **Criteria for when a new machine is justified** — a distinct unit of
    functionality with its own inputs and outputs, typically its own connection,
    resource, or authority. The question to answer out loud is not "does this
    deserve a machine?" but "why does this not belong to the machine that already
    owns this edge?"
  - **An existing owner ends the ladder discussion.** The complexity ladder
    answers a greenfield question; when an actor already owns the lifecycle, the
    state goes in it. Rungs 1 and 3 no longer read as permission to hand-roll.
  - **Step zero checks who owns machines here.** Repository architecture tests,
    import rules, and conventions outrank the skill's colocation default; a
    correct machine in a forbidden layer still fails CI.

  Anti-patterns now lead with under-modeling rather than over-modeling, matching
  how agents actually fail, and a violation-sweep procedure covers finding the
  same mistake across a feature. A Mermaid `stateDiagram-v2` render is
  regenerated from the final definition whenever a machine is designed or
  changed, not just when asked for, because a committed diagram the code has
  moved past is worse than none.

  Registration completes the skill: it was previously reachable only as a
  `panel-review` lens and shipped to nobody. It is now selected by
  `install-claude.sh`, routed from `CLAUDE.md` (which carries the classify-by-cause
  rule directly, so it applies even when the skill is not loaded), catalogued in
  the README, and documented in `skills/REFERENCES.md`. `structure-codebase` now
  owns declaring which layer may hold machines, and `react-testing` points at
  `xstate` when a component holds a flow flag. A new test guard fails the build
  when any first-party skill directory exists without being selected by the
  installer.

  Grounded in primary sources (Harel 1987, statecharts.dev, Stately v5 docs
  verified against xstate 5.32.x and the npm registry, SCXML, Khourshid, Dodds,
  Pocock, Shevlin, Redux Style Guide).

  Adam Bulmer fixed the same trigger inversion upstream on the same day, from the
  same incident (mintuz/skills PR #47). His merged version contributed the second
  lifetime test, the precise negative test, the "presentation _of_ temporal state"
  phrasing, four further smells (ignore-flag cleanup, timers something must clear,
  document listeners needing unbinding, responses arriving after cancel or
  unmount), the verdict-and-ask-on-ties rule, and the named ownership-guard tools.
  His practitioner review supplied the new-machine criteria, and his diagram
  policy — regenerate on every machine change rather than on request — is matched
  here. No content vendored; full attribution in `skills/REFERENCES.md`.

## 4.11.0

### Minor Changes

- 89225f6: Replace the legacy PR machinery with two new skills: graph-engineering and panel-review

  `graph-engineering` is a generic multi-agent orchestration skill: compose any
  installed skills into one agent graph where each node is a sub-agent that loads
  exactly one skill, edges carry schema-shaped data, and stages fan out,
  adversarially verify, and synthesize. It documents the node-brief discipline
  (one skill, one bounded scope, structured output with file:line evidence), a
  topology catalog (fan-out/fan-in, pipeline vs barrier, adversarial verify,
  judge panel, loop-until-dry, completeness critic), and three execution runtimes
  (the Workflow tool's dynamic workflows preferred, Agent-tool fan-out, labelled
  sequential degraded mode). Grounded in Anthropic's orchestrator-workers and
  multi-agent research-system guidance, ultrareview's per-finding verification,
  and LangGraph's agent-graph vocabulary; the skills-as-nodes mechanic was
  verified live against this distribution.

  Beyond read-mostly analysis graphs, graph-engineering also covers dependent
  _write_ work, adapting mintuz's graph-engineering skill (MIT, credited in
  skills/REFERENCES.md): a typed edge taxonomy (`needs` releases only on
  verified-and-integrated, `informs` never blocks, `excludes` bars co-running),
  frontier scheduling with writes-serial-by-default and four explicit
  concurrency conditions, a structured write-node handoff (real exit codes —
  a claimed check is not a check; all-empty honesty signal), a repair loop that
  sends the largest gap back to the context-holding worker and judges with a
  fresh verifier, static-vs-behavioral verification lanes
  (tests-written-alongside-implementation as weakest evidence), a Mermaid
  render-and-approve gate before dispatching write graphs, one-workflow-per-
  checkpoint execution, and what the Workflow runtime does not enforce
  (integration, exclusion, approval).

  `panel-review` is the flagship instance: a composable multi-agent code review of any change boundary — working tree, branch, stacked layer, or PR —
  invoked as `/panel-review [target] [lens...]` where every review lens is an installed
  skill (hexagonal-architecture, domain-driven-design, structure-codebase, ...).
  Defaults plus project-trait auto-detection, `only`/remove/`thorough`/`post`
  modifiers, one sub-agent per lens with isolated context, adversarial
  per-finding verification (unverifiable ≠ refuted), cross-lens conflict
  surfacing, and one severity-ranked report with explicit clean/not-covered
  accounting. The skill is deliberately named `panel-review`, not
  `pr-review`: a PR is one kind of target, not a precondition — a `wip` token
  reviews uncommitted work mid-development, and the built-in `readiness` lens
  runs only for boundaries actually heading to a PR. It also owns the
  PR-readiness evidence gate (`references/pr-readiness.md`): per-path change
  classification (each changed path classified by every applicable type; mixed
  PRs may use several; no ceremonial fields for gates a path type does not own)
  and the mutation-evidence freshness model carried over from the retired PR
  machinery, plus a finding-discipline section (ownership-based mutation
  findings, adapter-aware console findings, contract-based `readonly`) ported
  from the retired reviewer agent.

  Removed: the `pr-reviewer` agent, the `/generate-pr-review` command, and the
  `/pr` command (PR creation is now ordinary agent-led work gated by the
  pr-readiness reference). All cross-references updated: CLAUDE.md routing and
  skills list, README catalogs and counts (3 commands, 9 agents), agents/README,
  sibling agent descriptions, /setup generation steps, double-check, tdd,
  planning, install-claude.sh arrays, and the mutation-workflow/tdd-watch test
  assertions now point at the panel-review skill's pr-readiness reference.

  Note for existing installs: the installer no longer ships the removed files but
  does not delete previously installed copies of ~/.claude/commands/pr.md,
  ~/.claude/commands/generate-pr-review.md, ~/.claude/agents/pr-reviewer.md, or
  their OpenCode mirrors — remove them manually if present.

### Patch Changes

- a74faec: Fix skill installation failing with "Remote branch <sha> not found in upstream
  origin". The pinned Skills CLI clones `repo#<ref>` sources with
  `git clone --branch`, which only accepts branch or tag names, so every
  commit-pinned source added by the install hardening could never clone. The
  installer now rewrites commit pins to GitHub commit-archive tarball URLs,
  which the CLI downloads and installs without cloning while keeping the same
  immutable revision.
- c0094a0: Raise the Skills CLI download cap so large pinned sources install

  The Skills CLI refuses source downloads larger than 10MB, and several pinned
  community skill sources (impeccable, herdr, next-skills) ship archives above
  that, failing the install. The installer now sets
  `SKILLS_DOWNLOAD_MAX_BYTES=104857600` (100MB) for its Skills CLI invocations,
  while an explicit caller-provided cap still wins.

## 4.10.0

### Minor Changes

- 5b5db3b: Harden the double-check skill: mandatory scope-fidelity checks,
  acceptance-review at the pre-PR phase, and research-backed reviewer-bias
  mitigations

  Motivated by real reviews where an agent took clear requirements and silently
  removed features that were not asked for, added things that were not asked
  for, and even deleted the tests that were keeping those features in place —
  while the remaining code still looked correct.

  Every double-check review must now compare the finished work against the
  original scope and affirmatively report three outcomes in every round:

  - **Unrequested additions** — features, behaviors, endpoints, options,
    dependencies, or configuration present in the work but absent from the scope.
  - **Unrequested removals** — required or pre-existing features, behaviors,
    error handling, or guarantees now missing or weakened without the scope
    asking for it.
  - **Removed or weakened tests** — the reviewer diffs test files directly,
    enumerates every deleted, skipped, or loosened test, and judges each against
    the original scope; a test removed to let an unrequested behavior change
    pass silently is a blocker.

  Behavior-preserving refactoring is explicitly not scope drift: refactoring
  touched code is expected as part of finished work, judged on justification and
  behavior preservation rather than on whether it was requested, and the
  reviewer also flags valuable refactoring opportunities the work missed (per
  the `refactoring` and `reduce-system-complexity` skills where installed). A
  claimed refactor that changes observable behavior is judged under the
  addition/removal checks instead.

  Double-check is now phase-aware about the vendored `acceptance-review` skill:
  when the work under review is finished implementation approaching a PR and an
  authoritative requirements artifact exists, it also runs `acceptance-review`
  against that artifact as part of the same gate, reporting the two verdicts
  separately; for earlier-phase work (plans, designs, mid-cycle code) a general
  second opinion alone applies. Scope fidelity and acceptance-review are
  explicitly complementary — one proves the contract's criteria are satisfied,
  the other catches work outside the contract.

  Research-backed mitigations for documented LLM-reviewer failure modes:

  - **Anti-capitulation protocol** — the host presents rebuttals as evidence at
    a file and line, never as a desired disposition; a finding closes only when
    the reviewer restates its strongest surviving form and names the evidence
    that defeated it, and deference-only withdrawals stay open.
  - **Mandatory coverage statement** — every response lists what was read and
    run plus an explicit not-checked list, turning `no-issues` from a global
    claim into a bounded, auditable one.
  - **Evidence tiers** — each finding is tagged `executed`, `read`, or
    `inferred`; read-only is clarified to permit safe non-destructive checks
    (tests, typecheck, build), and `no-issues` is not accepted while the
    riskiest claims rest on inference alone.
  - **Severity anchors** — `blocker`/`major`/`minor`/`nit` defined by impact if
    shipped, never effort-to-fix or reviewer certainty.
  - **Fix-diff sweep** — the final round reviews the fixes themselves as fresh
    unreviewed code, not just the ledger.
  - **Per-claim dispositions** — the named claim and each scrutinize-hardest
    area gets an explicit `holds`/`broken`/`could not verify` line.
  - **Secret-echo prohibition** — the reviewer references credentials by
    location only and reports exposure as a finding, never quoting values.

  The verifier brief gains an "Original scope" section (the authoritative
  requirements, verbatim or by exact reference) and a mandatory scope-fidelity
  check section; responses must include three explicit scope-fidelity outcome
  lines, and `VERDICT: no-issues` is invalid without a clean result on all
  three. New anti-patterns cover reviewing only changed-code correctness while
  ignoring scope drift, and accepting a test deletion because the covered code
  was also deleted without checking the deletion itself was in scope.

## 4.9.2

### Patch Changes

- 7e77a8b: Make repeat skill installs frictionless by backing up selected destinations
  before the pinned Skills CLI refreshes them.

## 4.9.1

### Patch Changes

- 8f1ebbc: Audit every canonical skill and correct architecture ownership, test evidence,
  security examples, documentation lifecycle, provider neutrality, and
  project-local policy. Add focused `acceptance-review` and `debugging` skills for
  gaps not covered by the existing stack, without introducing Spec Kit or other
  speculative frameworks.

## 4.9.0

### Minor Changes

- ad9f60c: Add the `wtf` skill for explicitly re-explaining the previous model response in plain UK English.

## 4.8.2

### Patch Changes

- 094c38b: Require GitHub-native pull request stacks to be created and verified remotely instead of inferring them from dependent branch bases.

## 4.8.1

### Patch Changes

- 90c8538: Stow the herdr package from install.sh, backing up any existing config first

  The `herdr` package was added to the repo but `install.sh` never stowed it, so
  the standalone install path silently skipped it while the Ansible path picked it
  up. Add it to the stow list.

  It also needs the same `move_with_backup` treatment as `.zshrc`, the ghostty
  config, and the opencode config. GNU stow refuses to overwrite a real file and
  aborts the entire invocation rather than skipping the one package, so a
  pre-existing `~/.config/herdr/config.toml` would have stopped every other package
  from stowing too.

## 4.8.0

### Minor Changes

- cb0c63c: Add Herdr terminal workspace support

  Herdr (https://herdr.dev) is a tmux-style terminal workspace manager that tracks
  each coding agent's state — working, blocked, idle — in a sidebar, which is what
  makes several concurrent agents legible at a glance.

  Two additions:

  - **New `herdr` stow package** holding `~/.config/herdr/config.toml`, so the
    hand-authored Herdr configuration is captured rather than living only on one
    machine. Currently sorts the agent sidebar as an attention queue.
  - **The `herdr` skill** from [herdrdev/herdr](https://skills.sh/herdrdev/herdr)
    is now installed for every target agent alongside the other external sources.
    It lets an agent drive the workspace it is running inside: split a pane, run a
    command in it, read the output back, and wait on a sibling agent without
    stealing focus. `--no-external` opts out along with the other community skills.

  The per-agent state integrations that feed the sidebar are installed separately
  by mac-dev-machine-setup (`make herdr`), because the hook scripts are versioned
  with the herdr binary rather than checked in here.

## 4.7.0

### Minor Changes

- edf5519: Add a stack-pull-requests skill that keeps story splitting vertical while making dependency-ordered PR stacks an optional, tested delivery tactic.

## 4.6.1

### Patch Changes

- e704398: Harden Vitest watcher guidance around exact-command proofs, negative affected-test controls,
  headless polling evidence, repository-owned start timing, and cleanup after child-process
  failures.

## 4.6.0

### Minor Changes

- 25a61d5: Teach TDD and related testing skills to prefer proven repository-owned watchers, describe Vitest's diff-selected initial execution and retained-graph behavior accurately, require live version/configuration proof, clean up watcher process groups, reject hanging automation and empty evidence, preserve monorepo consumers, and complete the full repository suite before PR.

## 4.5.0

### Minor Changes

- 58b2dbe: Keep mutation-aware test design in RED while moving the automated harness to one end-of-phase PR-readiness gate over the accumulated change. Survivor handling still starts with a failing test, and focused or diff-based reruns remain available inside that final gate.

## 4.4.0

### Minor Changes

- c16a620: testing + front-end-testing: honest Playwright E2E evidence. The general testing skill's "Test Through Public API Only" is now "Test Through the Subject's Public Interface" with a claim→interface table — an HTTP endpoint can be public and still be the wrong interface for a browser claim. front-end-testing gains a routed deep dive (`resources/playwright-e2e.md`): the user-action/automatic-work/direct-call decision rule, an evidence-boundary table, safe request observation (listener before the action, precise method+path predicates, rendered-outcome assertions), a direct-transport audit procedure with a seven-field ledger, false-browser-confidence anti-patterns (page.request journeys, page.evaluate(fetch), forged Sec-Fetch-\*/Origin headers), honest fixture/readiness/diagnostic/deployment roles, and an auth/lifecycle evidence contract routed to secure-oauth-oidc and bff-entry-points.

## 4.3.0

### Minor Changes

- 50d245d: Install the ponytail plugin (https://ponytail.dev) for Claude Code and Codex as part of install-claude.sh. The installer registers the DietrichGebert/ponytail marketplace and installs the plugin via each agent's CLI, skipping gracefully when a CLI is not installed. Opt out with --no-ponytail.

## 4.2.0

### Minor Changes

- b270db1: Add bff-entry-points skill for designing and protecting BFF/backend HTTP entry points

  New skill teaching an explicit public/protected access classification for every
  production entry point, a composition-prepared endpoint registrar that installs
  session, Origin, Fetch Metadata, CSRF, and content-type policy by construction,
  provider-free authorization inside the application (`AuthenticatedPrincipal`),
  protected SSE and raw WebSocket upgrade registration, a single browser-side
  authentication coordinator, and automated enforcement gates driven by a derived
  entry catalog. Includes six deep-dive references (endpoint protection, hexagonal
  auth boundaries, realtime entry points, browser session coordination, enforcement
  and testing, and a concrete Hono example) grounded in current primary sources
  (RFC 9700/BCP 240, draft-ietf-oauth-browser-based-apps, OWASP ASVS 5.0 and
  cheat sheets, RFC 9110/9457, WHATWG specs).

  Cross-references added from api-design, secure-oauth-oidc, structure-codebase,
  and hexagonal-architecture (cross-cutting-concerns), plus registration in
  CLAUDE.md and the README skills catalog. structure-codebase's Endpoint-First
  BFF grammar now requires an explicit access classification on every endpoint
  leaf (registrar-mounted, raw upgrades included) and flags unclassified or
  catalog-bypassing production endpoints as an anti-pattern, delegating the
  behavioral model to bff-entry-points.

- fb59fa3: Add bff-design skill for the backend-for-frontend pattern itself

  Companion to bff-entry-points: where that skill protects the BFF's boundary,
  this one owns the pattern-level decisions — whether a system needs a BFF and
  how many (adoption signals, one-experience-one-BFF granularity, frontend-team
  ownership, honest deployable costs incl. the modular-monolith option), the
  shape-don't-decide rule with the duplication push-down ladder, upstream
  aggregation with partial-failure contracts and resilience budgets (deadline
  propagation, one retry owner per edge, bulkheads, identity-keyed caching),
  mediating user identity toward upstream services (RFC 8693 token exchange,
  confused-deputy prevention, phantom-token layering, revocation propagation),
  and the alternatives (shared gateway, GraphQL federation, token-mediating
  backend, direct SPA→API, meta-framework server as BFF). Four deep-dive
  references grounded in primary sources (Newman/Calçado/SoundCloud lineage,
  Azure Architecture Center, IETF drafts and RFCs, Google SRE, AWS Builders
  Library, Netflix, OWASP).

  Mutual routing added between bff-design, bff-entry-points, structure-codebase,
  and api-design (including the single-consumer versioning nuance), plus
  registration in CLAUDE.md and the README skills catalog.

## 4.1.0

### Minor Changes

- f99485c: Add four coordinated architecture and engineering-decision skills: attributed `codebase-design` and `improve-codebase-architecture` adaptations with deep-module, Design It Twice, safe-deepening, and first-class offline HTML-report guidance; an attributed `reduce-system-complexity` adaptation with conservation and whole-mechanism gates; and `evaluate-existing-solutions` for evidence-led reuse, adoption, and bespoke decisions. Clarify their boundaries with structure, API design, refactoring, TDD, planning, legacy seams, and technology selection.
- 26419a1: Add a dedicated RFC 9700-based skill for designing, implementing, auditing, testing, and migrating secure OAuth 2.0 and OpenID Connect systems.

## 4.0.1

### Patch Changes

- 337a87b: structure-codebase: resolve the endpoint-first-BFF vs in-BFF-hexagon ambiguity. When a BFF legitimately owns an internal capability hexagon, the hexagon owns the use-case, ports, and driven adapters — but the inbound HTTP leaf always stays at `endpoints/<url>/<method>.ts`, discoverable by its URL. States the underlying principle once (the public interface's shape — URL tree, command tree — is the primary navigation axis) and adds the buried-route-leaf anti-pattern.

## 4.0.0

### Major Changes

- 5f2d060: Replace the screaming-architecture-based folder guidance with the new `structure-codebase` skill. It selects proportional frontend, feature-, context-, endpoint-, workflow-, framework-, or visible-hexagonal structures; defines package/import enforcement and safe migrations; and reconciles the DDD and hexagonal skills with the new physical-boundary model.

  This is a breaking skill rename and architecture-policy replacement. `folder-structure` remains as a deprecated explicit-invocation redirect, but it is no longer standalone: single-skill installations must add the canonical `structure-codebase` sibling as documented in `MIGRATION.md`.

## 3.43.1

### Patch Changes

- 7559eaf: Add a fresh same-provider fallback to the `double-check` skill.

  Cross-provider verification remains the first choice. When every independent verifier is unavailable or inaccessible after retrying, the skill now launches a new same-provider agent or process with no inherited conversation context, preserves the adversarial convergence loop, and clearly reports the fallback as lower-independence rather than presenting it as a cross-provider check.

## 3.43.0

### Minor Changes

- 9f84fd9: Add a `technical-writing` skill: developer-facing prose that can be skimmed first and trusted enough to finish.

  Adapted from Adam Bulmer's MIT-licensed Developer Writing Playbook and formatting guide at pinned upstream snapshot `280c0152`, with the complete notice now preserved, and extended with deep-researched, fully-cited resources: one-mode-per-page as the leading rule (Diátaxis's four modes with the tutorial/how-to distinction most docs miss, plus the model's honest limits), the README cognitive funnel with the short-vs-long tension resolved and README-driven development's failure mode named, a docs-quality enforcement ladder (Vale prose lint, executable examples, link checking, reference generated from spec, friction logs, Google's timeless-docs rule, Every Page is Page One), and an honest 2026 guide to documentation for AI agents (the llms.txt adoption reality, markdown endpoints, RAG-chunkable structure as good-writing-restated). House principles throughout: claims need receipts, docs are verified behavior, idle states must speak, enumerable facts in tables with exact copy-pasteable strings.

## 3.42.0

### Minor Changes

- 78856cc: Add two language skills: `ubiquitous-language` and `specification`.

  `ubiquitous-language` makes the domain's language a governed artifact: a five-step protocol (SURFACE → CHECK → DECIDE → RECORD → RENAME) so vocabulary is admitted by decision, never by drift; a Contextive-compatible glossary format with per-context path scoping and a deprecation convention that names each term's replacement; brownfield bootstrap guidance; and the taxonomy of mechanical checks (banned weasel suffixes, glossary-driven identifier validation via token classes, test-title and DSL-verb checks) for projects that install an enforcement layer — with the honest note that without one, everything is convention. `specification` turns fuzzy intent into shared understanding before any story is split: one question at a time with recommendations, an example map as data, every assumption forced into a question, write-back into the team's own story artifact — and the agent-facilitated round is explicitly a first draft handed to a real three-amigos conversation via a generated review page (template included), multi-round until stable.

## 3.41.0

### Minor Changes

- 323e267: Add an `observability` skill and a four-tier observability-placement model across the portfolio.

  The new skill teaches wide events / canonical log lines as the default instrumentation primitive (with the pillars-vs-events debate handled honestly), the OpenTelemetry substrate for TypeScript services, a cardinality routing rule, the head/tail sampling ladder, SLO/error-budget discipline with multiwindow burn-rate alerting, symptom-based paging with mandatory runbooks, and telemetry as test-driven behavior via in-memory exporters. The hexagonal-architecture skill's Logging section becomes a four-tier model organized by GOOS's "logging is a feature" test: technical telemetry stays in adapters, domain-significant observations flow through a Domain Probe driven port or a domain-event subscriber (a generic `Logger` port is banned), correlation and wide-event assembly live at the edges, and instrumentation is tested with recording fakes. Canonical events are guaranteed on every terminal outcome — clean finish, exception, and client abort. Small cross-references land in twelve-factor, ci-debugging, api-design (trace ID as the RFC 9457 correlation key), and domain-driven-design.

## 3.40.0

### Minor Changes

- 08d046a: Reconcile the `hexagonal-architecture` and `folder-structure` skills with the source pattern, from a cover-to-cover read of _Hexagonal Architecture Explained_ (Cockburn & Garrido de Paz).

  Corrections: the pattern is symmetric (inside vs outside) — the left/right asymmetry exists only in implementation as who-knows-whom (provided vs required interfaces); runtime configurability of driven actors is the actual pattern requirement (parameter injection is one of three sanctioned configurator shapes, kept as this skill's house default). Disclosures: the source convention purpose-names every port (`ForGettingTaxRates`, `ForPaying`) — this skill's role-noun driven ports are now a documented house choice with book-style names as equal alternatives. New: actor/interactor and primary/secondary vocabulary, pattern-requirements vs house-style checklist tiers, the "a port is only real if it has a test interactor" principle, two anti-patterns (port for a domain concept; nested hexagons), a `greenfield-sequence` resource (folders first, disposable first test, walking skeleton), purpose-named `ports/` folder conventions, and per-chapter citations in references. Fakes location reconciled to `adapters/fakes/` across both skills.

## 3.39.0

### Minor Changes

- 891d693: Improve the `cli-design` skill with a full sweep of the Command Line Interface Guidelines (clig.dev) and a recommended TypeScript stack.

  One genuine correction: secrets get a channel hierarchy instead of a flat "files/stdin/env" list — never via flags; OS keychain or a `0600` credential file preferred, then stdin (`--with-token < token.txt`), with env vars acceptable only where the platform injects them (CI secret stores), never as the primary documented path (they leak to child processes and crash reports). New guidance: tiered confirmation by severity (y/N → suggest `--dry-run` → typed resource name for irreversible actions), a "State Changes and Transparency" section (confirm what changed, the `status` pattern, make hidden file/network access explicit, page long output via `$PAGER`), a "Robustness" section (validate early, 100ms responsiveness, configurable network timeouts with exit 75, recover by re-run, expect misuse), the variadic-args exception to the flags-over-args rule, help support-links and typo suggestions, general-purpose env vars (`DEBUG`, `EDITOR`, `PAGER`, proxies), deprecation warnings that stop once users migrate, and a "Naming, Distribution, Telemetry" section (opt-in telemetry only).

  Also adds a "Recommended TypeScript Stack" section: Stricli (commands as pure typed functions with injected context — testable without subprocess spawning, introspectable command tree, light startup) plus `@clack/prompts` (interactivity as an optional TTY-gated presentation adapter), with honest trade-offs against commander, oclif, and @effect/cli. All sources credited in `skills/REFERENCES.md`.

## 3.38.0

### Minor Changes

- f68299e: Add the `event-sourcing` skill: a functional-TypeScript guide to persisting state as an append-only log of events and rebuilding it by folding them (the Decider), positioned as the top rung of the complexity ladder rather than a default.

  Builds on the existing `domain-driven-design` (Decider), `hexagonal-architecture` (event store as a driven port, CQRS-lite), `typescript-strict`, and `testing` skills. The main SKILL.md covers when to use it (and when not), the Decider write model, the command-handler loop, the event store port, events-as-data, projections, and behaviour-driven testing. Eight deep-dive resources plus source notes cover the decision framework, event modelling (EventStorming), rehydration and decider composition, the event store and Postgres storage, projections and read models, event versioning (tolerant reader/upcasting), testing event-sourced systems, and production concerns (snapshots, sagas, delivery guarantees, GDPR crypto-shredding). Grounded in primary sources — Young, Fowler, Chassaing, Wlaschin, Brandolini, Verraes, Dudycz — recorded in `skills/REFERENCES.md`. The `domain-driven-design` and `hexagonal-architecture` skills now cross-link into it at their event-sourcing decision points (the domain-events complexity ladder and the CQRS-lite upgrade path).

### Patch Changes

- 331a637: Fix `install-claude.sh` mishandling skills installed by skills CLI ≥ 1.5, which copies each skill into `~/.claude/skills/<name>` as a regular directory (tracked in `~/.agents/.skill-lock.json`) instead of symlinking through the universal `~/.agents/skills/` cache. The installer treated every regular directory as a pre-skills.sh leftover, so on each run it moved all CLI-managed skills aside as "legacy" and then warned that the freshly reinstalled copies "won't be visible to non-Claude agents" — an endless move-and-reinstall cycle that could leave skills missing if an install step failed after the move (and made a newly merged skill look like it never installed).

  The installer now consults the skills CLI lock file: symlinked entries and lock-tracked directories are both recognised as CLI-managed and left alone; only genuinely unmanaged directories are migrated aside or warned about. Adds `test/install-claude-skill-layout.sh` covering all three layouts.

- 331a637: Quality sweep across 20 existing skills, driven by a four-agent adversarial review (every finding independently verified — compile claims against `tsc 5.7.2 --strict`, factual claims against primary sources or live registries/CLIs):

  - **Non-compiling snippets fixed (9):** union member access without narrowing in `testing` and DDD's `testing-by-layer` (replaced with whole-value `toEqual` assertions); implicit-`any` parameters and `await` in a non-async callback in `testing`'s extraction example; implicit-`any` in `react-testing`'s legacy resource; a `Record` indexed on a union member missing the key in hexagonal's cross-cutting concerns (now `Extract<...>`); a spread that silently overwrote its own sanitised fields plus a zero-arg call to a one-arg factory in DDD's aggregate design; an `evolve` that could not typecheck against the discriminated-union state DDD itself mandates; a dangling `result` variable in `api-design`'s idempotency example; a non-UUID literal passed to `crypto.randomUUID` mocking in `characterisation-tests`; and the incoherent over-engineered `compose` example in `functional`.
  - **Stale/wrong facts corrected:** Stryker's `trim()` mutation (removed, not `trimStart()`); deprecated Zod idioms (`z.string().email()` → `z.email()`); a fabricated npm package and nonexistent "Vitest Jest-compatibility mode" in `characterisation-tests`; `getByDisplayValue` wrongly listed as a Vitest Browser Mode locator; RFC 9745's Deprecation header (published, `@`-timestamp syntax — no longer a draft with HTTP-date); "Stripe never made a v2" (they did, 2024); 422's renamed reason phrase; a dead attribution link in `test-design-reviewer`; `npx skills check` documented as read-only when it applies updates; PlantUML `mxgraph` stencils flagged as a docu.md-viewer extension that standard renderers reject, with a new "where will this be viewed?" rule in `diagrams`; stale Gemini model example in `double-check`.
  - **Contradictions reconciled:** DDD's `Occasion` entity now matches every snippet that uses it; `cli-design`'s FakeLogger now implements the real `Logger` port and two falsely-justified type assertions are gone; optimistic-locking guidance now follows the skills' own error-modeling rule; CORS vs "disable OPTIONS" conflict resolved; Given/When/Then framing in `find-gaps`/`story-splitting` reworded to precondition → trigger → observable outcome (this repo's BDD is not Gherkin); `refactoring`'s priority table and "when not to refactor" bullets no longer forbid all refactoring; `storyboard`'s `/harden` references corrected to `/impeccable harden` and its commit steps now respect the commit-approval gate; three wrong relative resource paths fixed.

## 3.37.1

### Patch Changes

- 17046cf: Fix `double-check` skill being silently skipped by the skills.sh installer

  The skill's `description` frontmatter contained an inline `": "` (in
  `Provider-agnostic: it always picks...`). YAML reads colon-space inside an
  unquoted plain scalar as a nested mapping, so `npx skills add` failed to
  parse the frontmatter and silently dropped the skill — the installer found
  27 of 28 skills and `double-check` never landed in `~/.agents/skills/`.
  Replaced the colon with an em dash to match the description's existing style.

## 3.37.0

### Minor Changes

- 476f512: Add the `double-check` skill — independent cross-provider verification

  New auto-discovered skill that gets a second opinion on finished work from a _different_ AI provider's CLI agent (codex, claude, gemini, or cursor-agent) running locally, then drives a constructive back-and-forth between the two agents until both genuinely agree. Host-agnostic: it detects the hosting agent's model lab and always picks a verifier from a different lab, configured for the best available model and highest reasoning effort, in a read-only sandbox. Includes a provider command reference and a verifier brief template in `resources/`.

## 3.36.1

### Patch Changes

- 3852666: teach-me: add quality-gated reading lists to HTML lessons and indexes

## 3.36.0

### Minor Changes

- 6caba93: teach-me: HTML lessons, mission grounding, trusted sources, learning records, and a living glossary

  Integrates the best ideas from mattpocock/skills' `teach` skill into the existing tutoring-first `teach-me` skill:

  - **HTML lessons** — each session can now produce a self-contained, Tufte-style HTML lesson (`lessons/NNNN-slug.html`): printable, cited, cross-linked to the cheat sheet and glossary, with a reveal-answer recap quiz. New `resources/html-lessons.md` covers format, design principles, and a full template. Includes **capture mode**: when the learner is short on time, the lesson is generated up front instead of after the interactive flow — logged as captured-not-taught, with the deferred retrieval owed at the next session's review.
  - **Mission grounding** — the discovery interview now distills a concrete mission ("ship a Rust CLI to my team", not "learn Rust") persisted at the top of `plan.md`; every session objective must trace back to it.
  - **Trusted-source curation** — new `resources.md` per topic: 2-3 high-trust annotated sources gathered before the first session, cited while teaching, one recommended per session. No teaching from parametric knowledge alone on fast-moving or factual topics.
  - **Learning records** — ADR-style decision-grade insights (`LR-NNNN`) in the session log, used to compute the zone of proximal development; covers demonstrated understanding, disclosed prior knowledge, corrected misconceptions, and mission shifts, with supersession rules.
  - **Living glossary** — `glossary.md` as canonical terminology; terms promoted only on demonstrated understanding.
  - **Fluency vs storage strength** — new learning-science section (Bjork) with the asymmetric difficulty rule: difficulty is the enemy during TEACH, the tool during PRACTICE; mastery judged only on spaced performance.
  - **Wisdom delegation** — real-world-judgment questions route to high-reputation communities recorded in `resources.md`.
  - **Answer-option hygiene** — multiple-choice rules (equal-length options, parallel grammar, misconception-based distractors) in assessment patterns.
  - **One workspace per topic** — canonical locations (`learning/[topic-slug]/` at the repo root for project topics, `~/.claude/learning/[topic-slug]/` for general ones); artifacts are never split across locations or duplicate slugs, resume consolidates strays, and first project use asks whether to commit or gitignore the workspace.

## 3.35.0

### Minor Changes

- 87827c4: Comprehensive quality pass across all Claude config: skills, agents, commands, settings

  **Correctness fixes**

  - folder-structure: lint examples now block bare `react`/`next`/`react-dom` imports (minimatch `react/**` only matches subpaths, so the rule as written missed the most common violation)
  - front-end-testing/react-testing: MSW guidance now covers `setupWorker` from `msw/browser` for Browser Mode (previously only `setupServer` from `msw/node` was shown, which does not work in a real browser); `act()` guidance scoped correctly for `renderHook`
  - functional: fixed example that returned `boolean | undefined` under strict mode
  - typescript-strict: branded-type example now uses a validating constructor instead of bare `as` assertions (which violated the skill's own rule); added schemas-at-trust-boundaries and Standard Schema guidance
  - expectations: removed "then commit" guidance that contradicted the wait-for-commit-approval rule; added MUTATE/KILL MUTANTS to the cycle
  - tdd: added commit-approval STOP to the workflow; added triangulation guidance to GREEN
  - mutation-testing: removed non-existent Stryker `testFiles` option, named `@stryker-mutator/vitest-runner` as required, added Browser Mode caveat
  - testing: `jest.spyOn` → `vi.spyOn`; documented the callback-prop exception to the spy anti-pattern
  - api-design: rate limiting updated to current IETF draft fields (`RateLimit`/`RateLimit-Policy`)
  - generate-pr-review: removed Go-style string concatenation artifacts that would corrupt generated `/pr` commands
  - agents: added missing `Write` tool to progress-guardian, twelve-factor-audit, docs-guardian (their jobs require creating files); pr-reviewer greps now cover Vitest

  **Progressive disclosure restructures** (lean SKILL.md + on-demand resources)

  - front-end-testing: 1061 → 360 lines + 3 new resources (async-patterns, msw, dom-testing-library-legacy); universal query-priority/philosophy content un-mislabeled from "Legacy"
  - react-testing: 590 → 319 lines + testing-library-react-legacy resource; forms/error-boundaries/portals/Suspense ported to Browser Mode dialect; RSC note added
  - functional: 732 → 273 lines + immutability-catalog and composition-patterns resources
  - twelve-factor: 413 → 237 lines + node-patterns resource
  - api-design: RFC 9457 deep detail extracted to problem-details resource
  - cli-design: intra-file duplicate tables removed; composability examples extracted

  **Deduplication and consistency**

  - domain-driven-design: branded types and illegal-states sections now defer to typescript-strict, keeping only DDD-specific guidance; testing-priority table deduplicated with hexagonal-architecture; use-case placement reconciled with folder-structure across both architecture skills; broken `../REFERENCES.md` link fixed for standalone installs
  - CLAUDE.md: added missing folder-structure and production-parity-skill-builder routing (previously undiscoverable); seo-audit added to external skills list
  - Sharper trigger descriptions for tdd, refactoring, mutation-testing, ci-debugging, expectations, find-gaps; mutually exclusive scopes for the four review agents (tdd-guardian/ts-enforcer/refactor-scan/pr-reviewer)
  - ci-debugging: added "Getting the data" (gh run commands) and TDD handoff sections
  - expectations: rewritten around a learning-destination matrix (CLAUDE.md vs ADR vs plans vs memory) with routing to learn/adr agents
  - commands: /pr gets main-branch guard + package-manager permissions for its quality gate; /continue gets dirty-worktree and merge-state checks; /plan and /pr get argument hints
  - settings.json: hook uses `npx --no-install` (no silent registry installs), runs eslint even when prettier fails, 30s timeout, NotebookEdit matcher
  - README: stale counts corrected (27 skills, ~160-line CLAUDE.md, 5 api-design resources)

## 3.34.0

### Minor Changes

- b1aec2e: Strengthen DDD aggregate design guidance with invariant-first approach. Add 'Relationship-Driven Aggregates' anti-pattern, 'Design From Invariants, Not Relationships' section with litmus test and code examples, 'Aggregates Serve Commands, Not Queries' section connecting CQRS thinking to aggregate boundary decisions, 'Enforcing Boundaries in TypeScript' section with three concrete patterns (accept child IDs not objects, create children through the root, expose ReadonlyArray), lifecycle identity as a boundary discovery heuristic, and data locality / cross-aggregate eventual consistency principles. Add two checklist items for invariant-justified boundaries and no query-only properties in aggregates.

## 3.33.0

### Minor Changes

- 2335c7f: Add a `folder-structure` skill for designing screaming, feature-based project structures with source-backed guidance for vertical slices, colocation, protected DDD/hex domain cores, linted import boundaries, shared boundaries, and monorepo organization. Cross-reference it from the DDD and hexagonal architecture skills, while making clear those physical layout and lint rules apply only after `folder-structure` has been adopted.

## 3.32.0

### Minor Changes

- aaec53b: Add the Vercel Labs Next.js skills bundle to the default external skills installed via skills.sh.

  The installer now includes `vercel-labs/next-skills`, which currently provides `next-best-practices`, `next-cache-components`, and `next-upgrade`.

## 3.31.0

### Minor Changes

- c624a29: Enable OpenCode's built-in LSP support, including TypeScript, and include the OpenCode package in the stow installer.

## 3.30.1

### Patch Changes

- fad45fd: Clarify that story-splitting hands implementation to planning, and that every planned implementation slice must load and apply the full `tdd`, `testing`, `mutation-testing`, and `refactoring` cycle before moving to the next slice.
- 2dcc9f1: Clarify the requirements-to-code skill pipeline so consumers know when to use `grill-me`, `story-splitting`, `find-gaps`, `planning`, and the TDD execution skills. Also enforce loading the full `tdd`, `testing`, `mutation-testing`, and `refactoring` skill cycle before implementing planned slices.

## 3.30.0

### Minor Changes

- 33cc791: Add a `story-splitting` skill for breaking large stories, epics, features, and backlog items into small end-to-end user-value slices.

  The skill synthesizes Tim Ottinger's story-splitting resource list and linked articles, with on-demand resources for the detailed pattern catalog and source notes.

## 3.29.1

### Patch Changes

- 2c32802: Clarify that generated production parity skills must be stored directly inside the target project repository, never in user or global skill folders.

## 3.29.0

### Minor Changes

- 8c06947: Add production-parity-skill-builder skill for creating app-specific skills that detect and fix drift between production and non-production environments. Idea credited to GitHub user @dm.

## 3.28.3

### Patch Changes

- c5e188e: Clarify that a vertical slice maps to a PR, not a single commit

  The planning skill previously equated slice = commit, which contradicted the
  reality that TDD increments within a slice naturally produce multiple commits.
  Updated to clarify that a slice is the smallest independently mergeable PR,
  and that multiple TDD commits within a slice are expected.

## 3.28.2

### Patch Changes

- f0aaed5: Improve the planning skill to default to vertical slices.

  The planning guidance now asks agents to plan thin end-to-end behaviours through
  the real production path, while keeping existing TDD, mutation testing, and
  commit-approval quality gates intact.

## 3.28.1

### Patch Changes

- 7624f8e: Fix the Claude installer on macOS Bash by avoiding the Bash 4-only `mapfile` builtin when de-duplicating skill agent targets.

## 3.28.0

### Minor Changes

- 7f35175: Add seo-audit as an external community skill from coreyhaines31/marketingskills

  The installer now adds the seo-audit skill from coreyhaines31/marketingskills via skills.sh. Documentation now lists the marketing skill alongside the existing external skills and attributes the upstream source and MIT license.

- 9a774de: Improve mutation testing guidance with a Stryker-first workflow, an on-demand mutator-rules resource, full-project and diff-against-main commands, survivor triage, and mutation-aware TDD/testing guidance on when to fix issues directly versus asking for human judgment.

## 3.27.0

### Minor Changes

- 4d08be3: Add Matt Pocock's `grill-me` skill to the default skills installer.

  The installer now adds `grill-me` from `mattpocock/skills` alongside the existing external skill sources, and the docs explain when to use it for plan and design interrogation.

## 3.26.0

### Minor Changes

- 618aab7: feat(install): install skills via the skills.sh CLI

  Replace the three direct-`curl` skill install blocks (own, web-quality-skills, impeccable) in `install-claude.sh` with `npx skills add -g -a claude-code -s '*' -y` calls against [skills.sh](https://skills.sh). The installer shrinks from ~700 to ~370 lines and skills can now be managed with `npx skills list/update/find/remove` after install instead of re-running the installer.

  **Why it matters:**

  - **Multi-agent portability** — the same skills are now installable against [40+ coding agents](https://github.com/vercel-labs/skills) (Claude Code, Cursor, Codex, Copilot, OpenCode, Gemini CLI, Cline, Continue, Windsurf, …) via the `-a <agent>` flag. `--with-opencode` is now just an extra `-a opencode` on the existing install rather than a duplicated tree.
  - **New `--agent <name>` flag** — repeatable, lets you target any supported agent without knowing the `npx skills add` syntax (e.g. `--agent codex --agent cursor`). Paired with `--no-claude-code` to target only non-Claude agents. Default remains claude-code.
  - **Lifecycle management** — `npx skills update -g` propagates upstream changes instead of requiring a full reinstall, and `npx skills find <query>` surfaces skills beyond this repo from the open ecosystem.
  - **Installer no longer grows with the skill list** — three `curl` loops with hard-coded file lists (including every `resources/*.md` and `references/*.md`) collapsed into three `npx skills add` calls; adding a new skill to `claude/.claude/skills/` no longer requires a matching installer edit.

  **Migration from the old curl-based installer is automatic.** The installer detects any pre-existing non-symlink directories under `~/.claude/skills/` (left behind by the curl-based installer), moves them aside to `~/.claude/skills.pre-skills-sh.<timestamp>/`, then lets the skills CLI install each source through the universal `~/.agents/skills/` cache. Without this step, the skills CLI would keep the stale directories in place as Claude-Code-specific installs and **they'd stay invisible to non-Claude agents** (Codex, OpenCode, etc.), defeating the multi-agent point. After install, a verification pass warns if anything ended up as a regular directory.

  **Trade-offs (documented in the README):**

  - `--skills-only` now requires Node.js for `npx`. The script preflights and errors clearly if Node is missing; `--claude-only` and `--agents-only` still work without it.
  - The skills CLI doesn't surface ref pinning yet, so skills always install from the latest upstream commit. `--version` still pins `CLAUDE.md`, commands, and agents.

  `CLAUDE.md`, slash commands, and agents continue to download directly from this repo — they aren't skills and aren't part of the skills.sh ecosystem.

## 3.25.1

### Patch Changes

- 4bf77b1: fix(find-gaps): use `AskUserQuestion` for enumerable decisions

  Weave the `AskUserQuestion` tool into the find-gaps loop wherever the **choice space is the value** (failure strategies, severity re-triage, state-variance scoping, parking decisions, write-back confirmation, variant comparison via `preview`) — while keeping free text for questions where the **user's specific words are the value** (microcopy, domain vocabulary, novel decisions).

  **Why it matters:** structured options surface trade-offs the user might not have thought through (_"silent retry once"_ is rarely what they say first, but often the right call), speed up picking vs. generating, and let you batch 2–4 tightly-related sub-questions in one turn without reverting to a gap dump.

  **What's added:**

  - New **Asking with Structure** section with the core heuristic, good-fit table, bad-fit list, structural rules, and a worked payment-decline example showing how to batch two related sub-questions in one `AskUserQuestion` call
  - Step 4 of the gap-closing loop now routes enumerable questions to `AskUserQuestion` and uses it for the _write as-is / edit inline / discard_ close, with optional `preview` for comparing two G/W/T drafts side-by-side
  - "One question per turn" rule clarified: a structured call with 2–4 tightly-related sub-questions is still one turn; batching _unrelated_ gaps is a gap dump wearing a hat

  **What's forbidden:**

  - Inventing options just to use the tool (fabricated options anchor the user to guesses and hide their real answer)
  - Using `AskUserQuestion` for microcopy (destroys the exact wording that is the point)
  - Batching unrelated gaps into one call

  No other docs change — this is an internal refinement of how the skill interacts with the user. README/CLAUDE.md entries are unchanged.

## 3.25.0

### Minor Changes

- dc9d98e: feat: add find-gaps skill for collaborative pre-implementation review

  Add a new `find-gaps` skill that systematically surfaces missing states, unhandled edge cases, unstated assumptions, and unverifiable criteria in plans, acceptance criteria, and design mocks — then **works interactively with the user** to close each gap, turning answers into new acceptance criteria, plan updates, or mock-state specs written back to the source of truth.

  **Two core principles:**

  1. _What isn't on the page is more dangerous than what is._ Treat silence as a red flag, not a green light.
  2. _Every gap is a conversation, not a comment._ A gap list nobody answers is a todo list with extra steps. The output of this skill is a **tightened artifact**, not a gap report.

  **The shape is a conversational loop:**

  - Survey the artifact against an artifact-specific checklist (plans / AC / mocks)
  - Triage candidates into Blocker / Should-address / Nice-to-have
  - Tell the user how many gaps and where — get agreement to proceed
  - Walk them one at a time (or a tightly-coupled pair), starting with Blockers
  - For each: ask the concrete question, refine vague answers until testable, convert to an artifact update, show it back, confirm, write to source of truth
  - Recap every 3–5 closed gaps to catch contradictions
  - Exit when Blockers + Should-addresses are closed, or park explicitly with owner if the user calls time

  **Answer-to-artifact conversion patterns** (with worked examples in the skill):

  - **AC:** Given / When / Then with a single observable outcome, actor, and any emitted events. A QA engineer should be able to execute it without follow-up questions.
  - **Plan update:** the sentence or subsection that would have been in the plan if the author had thought of it — section, trade-off, failure mode named.
  - **Mock state spec:** name / trigger / visual / behaviour / exit for each missed state, so it can be implemented without re-asking.

  **Working-with-the-user patterns** the skill enforces:

  - One question per turn (no bundling)
  - Mirror the user's vocabulary verbatim — no silent "buyer → user" promotions
  - Every confirmed answer is visible in the artifact before moving on
  - Surface downstream trade-offs explicitly
  - Escalate gaps the user can't decide — name the actual owner, park with question
  - Don't re-ask triage — you already decided severity

  **Per-artifact discovery checklists** (the engine for surfacing candidates):

  - Plans: scope boundary, prerequisites, sequencing, failure & recovery, state & data, observability, security, testing, tribal knowledge
  - Acceptance criteria: measurability (vague-word hit list), G/W/T discipline, negative paths, input edge cases, time & locale, actors, non-functional targets, completion
  - Design mocks: UI states (loading/empty/error/offline/rate-limited), content variance, interaction states, responsive, accessibility, theme, permissions, i18n

  **Outputs:**

  - Primary: the **updated artifact** written to the source of truth (AC list, plan doc, `states.md`)
  - Secondary: a resolution log with closed gaps (→ location) and parked gaps (→ owner)

  Registered in CLAUDE.md (skills list + pointer), README.md (skill count 23→24, Key Sections row, two Quick Navigation by Problem rows), and `install-claude.sh` (mkdir + skills-array entry).

## 3.24.0

### Minor Changes

- 640ee0a: feat: add find-skills skill for discovering agent skills from the open ecosystem

  Add the `find-skills` skill sourced from [vercel-labs/skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills). Helps Claude discover and install skills from the open agent skills ecosystem (`npx skills`, [skills.sh](https://skills.sh/)) when the user asks "how do I do X", "find a skill for X", or expresses interest in extending capabilities.

  **What it does:**

  - Activates when users ask how to accomplish something that might exist as an installable skill
  - Checks the [skills.sh leaderboard](https://skills.sh/) first for well-known skills
  - Runs `npx skills find [query]` with domain-appropriate keywords
  - Verifies quality before recommending (install count ≥ 1K, trusted sources, GitHub stars)
  - Presents options with install commands and links; offers to install with `npx skills add <owner/repo@skill> -g -y`
  - Falls back to direct help or suggesting `npx skills init` when no skill matches

  **Licensing:** At imported revision `0b8fb22`, upstream declared MIT in its `package.json` and README but supplied no root `LICENSE` or complete copyright notice. The local bundle now preserves the exact `Copyright (c) 2026 Vercel, Inc.` MIT notice later added upstream in `e173b8c`; source notes keep the two evidence points distinct.

### Patch Changes

- 640ee0a: fix: install-claude.sh now covers storyboard, teach-me, and diagrams skills

  Three skills that had been committed to the repo were never added to the installer's skill list, so they were silently missing from `~/.claude/skills/` for anyone running `install-claude.sh`:

  - `storyboard` (added in #128) — multi-surface design audit
  - `teach-me` (added in #126) — evidence-based private tutor, plus 4 resource files
  - `diagrams` (added in #122) — Mermaid/Graphviz/Vega-Lite/etc., plus `LICENSE`, `examples.md`, and 8 reference files

  The installer now creates the missing directories, downloads all three SKILL.md files, and pulls in each skill's resources/references and any vendored LICENSE file.

  Also updates `README.md` to reflect the actual catalog:

  - Skill count bumped 21 → 23 (summary line and detailed install breakdown)
  - **Key Sections** and **Quick Navigation by Problem** tables both now have rows for teach-me and diagrams, with MIT attribution visible inline for diagrams

## 3.23.0

### Minor Changes

- ed5ef9b: Add storyboard skill for multi-surface design audits

  The `storyboard` skill produces a single HTML page that stitches every UX surface in a scope of work into one reviewable view — each existing mock embedded as a live `<iframe>`, a flow diagram showing how the user moves through them, per-mock audit checklists, and gap cards for mocks still to produce.

  Solves the "open a dozen tabs and try to hold the flow in your head" problem. Use before any feature whose scope touches ≥ 2 UX surfaces begins implementation, before a planned chunk of work that covers multiple surfaces, or whenever the user asks for "the whole flow in one place" / "audit the mocks".

  Pairs with the `impeccable` family (`/shape`, `/critique`, `/layout`, `/clarify`, `/audit`, `/polish`, `/adapt`, `/harden`, `/distill`) — the audit checklists reference these, and gap-mock production runs them.

  Non-negotiables baked in: live iframes not screenshots (screenshots go stale), every gap card has brainstorm questions (forcing function for decisions before drafting), one scrollable page not a tree, `<pre>` for ASCII diagrams (prettier-safe).

## 3.22.0

### Minor Changes

- 42599bf: feat: add teach-me skill for structured learning and tutoring

  Add a new `/teach-me [topic]` skill that turns Claude into an evidence-based private tutor for any topic. Grounded in learning science research (active recall, spaced repetition, Bloom's Taxonomy, Feynman Technique, deliberate practice, metacognition).

  **What it does:**

  - Discovery interview to assess learner level, goals, and context
  - Generates structured learning plans using the 80/20 principle and spiral curriculum
  - Interactive sessions: review → teach → check → practice → reflect → log
  - Socratic questioning — guides discovery rather than giving answers
  - Progressive difficulty through Bloom's Taxonomy levels
  - Spaced repetition scheduling across sessions
  - Confidence calibration (self-rated vs actual performance)
  - Integrates with existing skills when the topic matches (e.g., `/teach-me hexagonal-architecture` uses the hex arch skill as curriculum)

  **Course generation:**

  - Creates structured, standalone course materials with sessions and exercises
  - Project-local (`learning/`) or general (`~/.claude/learning/`) placement
  - Work-derived courses that reference actual project code as examples
  - Cheat sheet / reference card generation

  **Persistence:**

  - Learning files (plan, session log, cheat sheet) persist on disk
  - Memory system integration for cross-session continuity
  - Automatic resume on re-invocation with spaced review

  **Resources (4):**

  - `learning-science.md` — evidence-based techniques reference (active recall, spaced repetition, interleaving, elaborative interrogation, desirable difficulties, testing effect, concrete examples, dual coding)
  - `assessment-patterns.md` — Bloom's Taxonomy question bank, quiz design, feedback patterns, confidence calibration, code exercise patterns (PEMC)
  - `course-generation.md` — templates for learning plans, course files, session materials, exercises, session logs
  - `session-management.md` — multi-session tracking, spaced repetition scheduling, adaptation signals, graduation criteria

## 3.21.0

### Minor Changes

- a9e65a8: feat: integrate impeccable design skills from pbakaus/impeccable

  Replace the `frontend-design` skill with the comprehensive impeccable design system by Paul Bakaus. This adds 18 externally-fetched design skills (1 core + 17 steering commands) with a systematic methodology for creating distinctive, high-quality frontend interfaces.

  **What changed:**

  - Removed `frontend-design` skill (replaced by impeccable, which is a strict superset)
  - Added external fetch of 18 impeccable skills from [pbakaus/impeccable](https://github.com/pbakaus/impeccable):
    - Core: `impeccable` (with 9 reference files for typography, color, spatial design, motion, interaction, responsive, UX writing, craft flow, extract flow)
    - Steering commands: `shape`, `critique`, `audit`, `polish`, `harden`, `typeset`, `colorize`, `animate`, `layout`, `clarify`, `adapt`, `bolder`, `quieter`, `distill`, `delight`, `optimize`, `overdrive`
    - Critique reference files: cognitive-load, heuristics-scoring, personas
  - Added `--no-impeccable` install flag (and `--no-external` now skips both web-quality-skills and impeccable)
  - Added impeccable workflow documentation to README
  - Apache 2.0 license and NOTICE files stored alongside skills for attribution compliance

  **Getting started:**

  - `/impeccable teach` - Set up design context for your project
  - `/impeccable craft [feature]` - Full shape-build-iterate design flow
  - `/critique` - UX review with Nielsen's heuristics scoring
  - `/polish` - Final quality pass

  Attribution: [Paul Bakaus](https://github.com/pbakaus/impeccable) (Apache 2.0 License)

## 3.20.0

### Minor Changes

- 067db3c: Add consolidated diagrams skill for Markdown visualizations

  - New `diagrams` skill with decision-tree router for 8 diagram engines
  - Covers Mermaid, Graphviz, Vega-Lite, PlantUML, Infographic, JSON Canvas, Architecture (HTML), and Infocard (HTML)
  - Consolidates 15 upstream skills into 1 directory with 8 reference files
  - PlantUML reference covers UML, cloud (AWS/Azure/GCP), network, security, ArchiMate, BPMN, data analytics, and IoT
  - Includes examples file with 15 rendered diagram samples
  - Consolidated from `markdown-viewer/skills` snapshot `2da9334`. Historical
    correction: its README declared MIT, but no full copyright/permission
    notice existed; the unsupported locally constructed notice was removed
    and upstream confirmation remains required.

## 3.19.3

### Patch Changes

- 0551337: fix: improve characterisation-tests and finding-seams skills

  characterisation-tests:

  - Add async characterisation guidance with worked examples (SKILL.md + writing-process.md)
  - Mention "golden master testing" as alternative name for discoverability
  - Replace beforeEach/afterEach fake timers with withFrozenTime helper in modern-tooling.md
  - Replace jest-extended-snapshot example with pure Vitest it.each + inline snapshot approach
  - Add "not awaiting async results" to common mistakes table

  finding-seams:

  - Add inline worked example to main SKILL.md so it's useful without loading resources
  - Add code smell → technique quick-lookup table
  - Fix duplicate `const calculateOrder` variable name in seam-types.md
  - Add async seam patterns (seam-types.md + creating-seams.md Technique 6)
  - Add seam granularity guidance (when to create a seam vs when not to)

## 3.19.2

### Patch Changes

- c71ebe3: Final polish for legacy code skills based on second review round

  **characterisation-tests:**

  - Add explicit "When NOT to Use" section (greenfield code, existing specs, adequate
    test coverage, permanent strategy)
  - Add "Naming and Identification" section: `characterises` prefix in test names,
    `.characterisation.test.ts` file suffix, block comment explaining purpose and
    lifecycle, SUSPICIOUS markers for potential bugs. Another LLM or human should
    immediately recognise these as temporary characterisation tests.
  - Update worked example to follow naming conventions
  - Fix External Service Responses guidance in modern-tooling.md to recommend
    parameter injection first (consistent with finding-seams "last resort" messaging)

  **finding-seams:**

  - Fix sensing example in seam-types.md: remove type assertion, return defensive
    copy from closure
  - Fix inMemoryStorage in creating-seams.md: return defensive copy, simplify
    verbose return type annotation

## 3.19.1

### Patch Changes

- ef3e5ba: Align finding-seams and characterisation-tests skills with FP-first principles

  Both skills were too class-heavy, reading like they were written for an OOP/Java audience
  rather than for a TypeScript FP workflow. This brings them in line with the functional skill's
  conventions.

  **finding-seams:**

  - Reorder to lead with function parameter injection as the primary seam technique
  - Move class-based patterns (object seams, extract and override, parameterize constructor) to
    a separate `resources/oop-patterns.md` with clear "legacy OOP" framing
  - Add React/Next.js seam examples (props as seams, context as seams, MSW for API boundaries)
  - Add connection to hexagonal architecture (ports = designed-in seams)
  - Strengthen `vi.mock()` warning as last-resort scaffolding
  - Replace over-engineered class examples with simple default parameters

  **characterisation-tests:**

  - Add "when to stop" heuristic (cover every branch your change touches + one layer out)
  - Add mutation testing validation step after characterising
  - Replace monkey-patching sensing with parameter injection
  - Add anti-pattern for `vi.mock()` sensing in common mistakes table

## 3.19.0

### Minor Changes

- 7fd646d: Add finding-seams and characterisation-tests skills

  Two new skills extracted from Michael Feathers' Working Effectively with Legacy Code (2004), adapted for TypeScript/JavaScript. These fill a gap in the existing skill set -- the current workflow (tdd, testing, mutation-testing, refactoring) assumes code is already testable. These two skills address the prerequisite step: making untestable legacy code testable and documenting its existing behavior before changing it.

  **finding-seams** -- identify substitution points (seams) that make legacy or tightly-coupled code testable without editing at the call site:

  - SKILL.md: core concept, seam types quick reference, how to find seams, progression from quick-fix to proper design
  - resources/seam-types.md: module, object, function parameter, and configuration seams with TypeScript examples
  - resources/creating-seams.md: six techniques for introducing seams (extract and override, parameterize method/constructor, extract interface, wrap static calls, module indirection)

  **characterisation-tests** -- document actual behavior of existing code before making changes:

  - SKILL.md: core concept, the 5-step algorithm, heuristics, handling bugs, temporary nature of characterisation tests
  - resources/writing-process.md: worked example with targeted testing, sensing variables, pinch points
  - resources/modern-tooling.md: Vitest snapshots, combination testing, non-determinism handling, approval testing, coverage-guided characterisation

## 3.18.0

### Minor Changes

- 3cfe887: Add cli-design skill for Unix-composable CLI patterns

  New skill covering how to build CLI tools that compose well in Unix pipelines. Language-agnostic core principles (stdout/stderr stream separation, format flags, exit codes, TTY detection, composability, error design) with TypeScript implementation patterns in resources/.

  - SKILL.md: language-agnostic CLI design principles
  - resources/output-architecture.md: TypeScript patterns (Result types, entry point wiring, formatters, JSON envelope)
  - resources/testing-cli.md: Vitest testing patterns (stream separation, exit codes, pipe simulation, contract tests)
  - resources/stream-contracts.md: buffering behavior, NDJSON, signal handling, crash-only design

  Synthesized from 8 authoritative sources: clig.dev, 12 Factor CLI Apps, Heroku CLI Style Guide, galligan's three-layer architecture, yogin16/better-cli, steipete/create-cli, lirantal/nodejs-cli-apps-best-practices, Orhun Parmaksiz stdout vs stderr.

## 3.17.1

### Patch Changes

- a0192cb: Make api-design skill flexible on error response format

  RFC 9457 Problem Details is now recommended for public APIs with external consumers. Internal APIs with a single frontend can use a simpler consistent shape (error code + optional message + field errors). The key requirement is consistency across endpoints, not a specific format.

  - Add "Choosing an Error Format" section with guidance by API type
  - Show simpler ApiError shape as a valid alternative
  - Update verification checklist to accept either format
  - Update Content-Type guidance for both formats

## 3.17.0

### Minor Changes

- cd92a7e: feat: enrich api-design skill with RFC BCP guidance (HTTP fundamentals, JWT/OAuth security, caching)

  New resources:

  - `http-fundamentals.md`: HTTP protocol guidance from RFC 9205 (BCP 56) — caching, URI design, browser security, content negotiation, status code discipline
  - `auth-security.md`: JWT and OAuth 2.0 security deep-dive from RFC 8725 (BCP 225) and RFC 9700 (BCP 240) — algorithm allowlisting, PKCE, token handling, redirect validation

  Updates:

  - `api-design/SKILL.md`: added HTTP Caching section, URI Ownership principle, header naming guidance (no X- prefix), browser security headers in red flags and verification checklist
  - `api-security.md`: expanded JWT/OAuth sections with RFC references, added Browser Security Headers and Transport Security sections, expanded security checklist
  - `REFERENCES.md`: added 9 new RFC/BCP sources (RFC 9205, 8820, 8725, 9700, 9325, 8996, 6648, 8941, 6302)
  - `twelve-factor/SKILL.md`: added RFC 6302 (BCP 162) logging recommendations for internet-facing servers to Factor XI

### Patch Changes

- 8cbaacc: fix: add missing resource files and REFERENCES.md to install script

  The install script only downloaded SKILL.md for each skill but missed 15 deep-dive resource files across hexagonal-architecture (5), domain-driven-design (6), and api-design (4), plus REFERENCES.md. Also removes accidentally committed plans/ddd-hex-arch-95-plus.md.

- a60cb31: fix: remove protocol-spec guidance not relevant to normal web development

  Removed content aimed at protocol specification authors rather than web developers:

  - URI Ownership / URI Design & Discovery (RFC 8820) — not relevant when documenting your own API
  - Content Negotiation custom media type registration — most web devs use application/json
  - Versioning via HTTP Mechanisms (link relations, media types) — already covered practically in api-evolution.md
  - Protocol Version Independence — devs don't specify HTTP versions
  - Weak Algorithm Avoidance details (deterministic ECDSA, RSA-PKCS1 v1.5) — implementation details most devs never touch
  - Client Authentication (mTLS, Private Key JWT) — enterprise-grade, not typical web dev
  - Mix-Up Attack Defense — niche scenario (multiple auth servers)
  - Structured Fields (RFC 8941) references — most devs don't design new HTTP header formats

## 3.16.0

### Minor Changes

- 05483d7: feat: add api-design skill with deep-dive resources

  Adapted from addyosmani/agent-skills, significantly expanded and modified to align with existing conventions.

  Main skill covers:

  - Hyrum's Law, One-Version Rule, contract-first development
  - RFC 9457 error semantics (Problem Details for HTTP APIs) with security considerations
  - Idempotency patterns (Stripe's idempotency keys for POST)
  - Rate limiting (standard headers, 429 responses, Retry-After)
  - REST conventions, pagination, filtering, input/output separation
  - Backward compatibility, red flags, rationalizations, verification checklist

  Deep-dive resources:

  - resources/api-evolution.md — versioning strategies (Stripe date-pinning, URL, header), Postel's Law, Sunset/Deprecation headers, enum evolution, consumer-driven contract testing (Pact)
  - resources/api-security.md — OWASP API Security Top 10 with TypeScript examples, authentication patterns (API keys, OAuth2+PKCE, JWT), security checklist

  REFERENCES.md updated with authoritative sources (RFC 9457, RFC 8594, OWASP, Google/Microsoft/Zalando API guides, Brandur Leach, Phil Sturgeon, Arnaud Lauret, Joshua Bloch)

## 3.15.0

### Minor Changes

- eb50c18: Reorder TDD cycle to RED-GREEN-MUTATE-KILL MUTANTS-REFACTOR (credit: Eran Boudjnah)

  **Core change:** Mutation testing now comes _before_ refactoring in the TDD cycle, not after. You verify test strength before restructuring code, so you refactor with genuine confidence that your tests catch real bugs.

  **Rename:** The "FIX" step (previously only in the planning skill) is renamed to "KILL MUTANTS" and promoted to a core step everywhere.

  The full cycle is now: RED → GREEN → MUTATE → KILL MUTANTS → REFACTOR

  **Why this order matters:** The previous RED-GREEN-REFACTOR-MUTATE ordering meant refactoring code whose test effectiveness was unverified. By mutating first, you validate your safety net before changing structure. This insight was pointed out by Eran Boudjnah on LinkedIn.

  **tdd skill:**

  - Core cycle updated to RED-GREEN-MUTATE-KILL MUTANTS-REFACTOR
  - MUTATE and KILL MUTANTS added as explicit phases with guidance
  - Commit history examples updated to show mutation testing step
  - Summary checklist includes mutation testing verification

  **mutation-testing skill:**

  - Integration diagram updated to show MUTATE as step 3 of the core cycle (not a separate validation step)
  - Added rationale for why MUTATE comes before REFACTOR

  **refactoring skill:**

  - Repositioned as the final step of TDD (after mutation testing)
  - Workflow updated to include MUTATE and KILL MUTANTS before refactoring

  **planning skill:**

  - Extended cycle reordered to CONFIRM-RED-GREEN-MUTATE-KILL MUTANTS-REFACTOR-STOP
  - Step template and quick reference updated

  **plan command:**

  - Step template reordered to match new cycle

  **tdd-guardian agent:**

  - Sacred Cycle updated to 5 steps
  - Added MUTATE and KILL MUTANTS phase coaching guidance
  - Response patterns updated to include mutation testing before refactoring

  **refactor-scan agent:**

  - Description updated: invoked after mutation testing, not after GREEN

  **progress-guardian agent:**

  - Workflow reference updated

  **agents README:**

  - All cycle references updated
  - Workflow diagrams updated

  **CLAUDE.md:**

  - Core principle and quick reference updated

  **README.md:**

  - All workflow descriptions updated with new cycle and rationale

  **REFERENCES.md:**

  - Added Eran Boudjnah credit for the RED-GREEN-MUTATE-KILL MUTANTS-REFACTOR reordering insight

## 3.14.0

### Minor Changes

- a593cf0: Mutation testing skill now instructs literal code mutation and test execution, not just analysis

  **mutation-testing skill:**

  - Replaced analytical "Generate Mental Mutants" process with literal mutate-run-revert cycles
  - AI actually changes production code, runs the test suite, evaluates results, and reverts
  - Produces a structured mutation testing report (killed/survived/score)
  - Added nuance for surviving mutants: fix critical ones immediately, ask the human when value is unclear

  **planning skill:**

  - Added CONFIRM gate: human must approve acceptance criteria before each step begins
  - Expanded cycle to RED-GREEN-REFACTOR-MUTATE-FIX with explicit "kill surviving mutants" step
  - Human reviews mutation testing report and approves before every commit
  - Step template now requires specific, observable acceptance criteria per step
  - Clarified test level guidance: prefer unit tests (vitest) for logic, browser tests (vitest browser mode) for UI, Playwright only for end-to-end flows
  - Now references `tdd` skill for workflow alongside `testing` skill for factory patterns

## 3.13.0

### Minor Changes

- 753c1bb: Restructure DDD and hexagonal architecture skills with decision frameworks, deep-dive resources, and authoritative references

  **DDD skill (6 resources)** based on Evans, Vernon, Fowler, Stemmler, Wlaschin, Khorikov, Chassaing, Microsoft:

  - "Where Does This Code Belong?" decision framework (purity is necessary but not sufficient)
  - Model evolution as first-class principle ("Resisting Model Evolution" anti-pattern)
  - Domain services with comparison table vs use cases
  - Always-valid entities principle
  - Make Illegal States Unrepresentable: boolean-to-union + exhaustive switch with `never`
  - Domain Events: Decider pattern, in-process dispatch, outbox pattern, process managers
  - Value object equality, Currency type, Zod bridging, reconstitution from persistence
  - Glossary supports multiple bounded contexts
  - Branded type factories with validation-then-brand pattern
  - Specifications (predicate functions) as named building block
  - Bounded Contexts: ACL, context mapping, comprehensive discovery methodology (language test, signal strength, workflow mapping)
  - Error modeling (result types for business outcomes, exceptions for invariant violations, factory-vs-schema boundary)
  - Property-based testing with fast-check
  - Optimistic locking with version fields
  - Interface vs type rationale for repository ports
  - Use case placement resolved to domain/ (no ambiguity)
  - Resource loading heuristics ("Load when..." table)
  - Resources: `aggregate-design.md`, `domain-services.md`, `testing-by-layer.md`, `domain-events.md`, `bounded-contexts.md`, `error-modeling.md`

  **Hex arch skill (5 resources)** based on Cockburn, Pierrain, Graca, Netflix, Seemann, Valentina Jemuović:

  - Driving (left) vs driven (right) adapter distinction with visual diagram
  - CQRS-lite (reads bypass repositories, query functions JOIN freely)
  - DI via impureim sandwich (Seemann), wrong/right comparison, composition roots
  - Event-driven driving adapters (SQS consumer) + event publishing port
  - Adapter error handling (domain-specific errors for constraint violations)
  - Cross-cutting concerns (auth vs authz, logging, transactions, error formatting)
  - Anti-patterns with code examples (5 patterns, all wrong/right)
  - Use case naming convention (business language, not pattern suffixes)
  - Full stack worked example (one feature through every layer with tests and file map)
  - Incremental adoption guide (strangler fig, step-by-step extraction)
  - File organization accurately labels use cases as orchestration
  - Mutable fakes acknowledged as deliberate testing-only exception
  - createTestDb helper (fresh DB per test, no shared state)
  - Inline Valentina Jemuović attribution in testing resources
  - Resource loading heuristics ("Load when..." table)
  - Resources: `cqrs-lite.md`, `testing-hex-arch.md`, `worked-example.md`, `cross-cutting-concerns.md`, `incremental-adoption.md`

  **New: REFERENCES.md** — 15+ authoritative sources with clickable URLs and bidirectional traceability. Sources: Evans, Vernon, Fowler, Wlaschin, Chassaing, Khorikov, Greg Young, Udi Dahan, Stemmler, Gorodinski, Microsoft, Cockburn, Pierrain, Graca, Netflix, Seemann, Valentina Jemuović (5 article URLs), Farley, Beck, Bernhardt.

  **README** — dedicated showcase sections for hex arch and DDD with code examples, matching the format of testing, TypeScript, TDD sections.

## 3.12.1

### Patch Changes

- 4fe1ab1: Add "extract for readability, not testability" rule to testing and refactoring skills

  - testing skill: new section "Don't Extract for Testability" with examples showing inline code tested through behavioral tests vs over-extracted unit-tested functions
  - refactoring skill: added to "When NOT to Refactor" list, referencing existing DRY rules

## 3.12.0

### Minor Changes

- 5cf7c5b: Add twelve-factor app skill and audit agent

  - New `twelve-factor` skill with actionable TypeScript patterns for 12-factor compliant services
  - New `twelve-factor-audit` agent for auditing existing codebases against the methodology
  - Greenfield projects must follow all factors; brownfield projects adopt incrementally
  - Covers config, dependencies, backing services, stateless processes, disposability, logging
  - Integrated with `/setup` command for automatic detection of 12-factor patterns

## 3.11.2

### Patch Changes

- ea35242: Enforce TDD in plan documents

  - Plan step template now uses RED/GREEN/REFACTOR labels instead of Test/Implementation
  - Acceptance criteria must describe observable behaviour, not implementation details
  - Plans must read project CLAUDE.md and testing rules before writing steps
  - DDD glossary check wording clarified: mandatory when the project uses DDD
  - Added constraints: TDD mandatory, test behaviour not implementation, read project testing rules

## 3.11.1

### Patch Changes

- 7a7099a: fix: strip incompatible frontmatter when copying agents/commands to OpenCode

  OpenCode validates agent frontmatter strictly — `tools` must be an object (not a string), `color` must be hex (not a named color), and `allowed-tools` is not a recognised field. The installer now copies files with `sed` to strip these Claude Code-specific fields instead of symlinking, fixing the "Configuration is invalid" error on startup.

## 3.11.0

### Minor Changes

- 052edae: feat: add full OpenCode compatibility for commands and agents

  OpenCode uses different directory paths for discovering slash commands and agents:

  - Commands: `~/.config/opencode/command/` (singular) vs Claude Code's `~/.claude/commands/`
  - Agents: `~/.config/opencode/agent/` (singular) vs Claude Code's `~/.claude/agents/`

  The installer now creates symlinks from OpenCode's expected directories to the Claude Code
  source files when using `--with-opencode` or `--opencode-only`, so all 5 slash commands
  and 9 agents work identically in both tools with zero duplication.

  Also updated `opencode.json` to include agent instructions in the `instructions` array.

## 3.10.0

### Minor Changes

- 314bbeb: Replace single PLAN.md with plans/ directory system:

  - Plans now live in `plans/<feature-name>.md` — multiple plans can coexist without conflicts across branches or worktrees
  - Remove WIP.md and LEARNINGS.md — simplify to just plan files that get deleted when complete
  - Remove PLANS.md index file — the directory itself is the index, avoiding merge conflicts
  - Update /plan command, /continue command, planning skill, progress-guardian agent, agents README, and main README for consistency
  - Fix /plan command to create regular PR (not draft)

## 3.9.1

### Patch Changes

- 4178488: Add pre-PR quality gate and small PRs preference:

  - Add mutation testing and refactoring assessment as explicit pre-PR steps in recommended flow, agents README, /plan and /pr commands
  - Add "Prefer Multiple Small PRs" section to planning skill
  - Remove arbitrary numeric thresholds (line counts, minute counts, file counts) from planning skill, expectations skill, refactor-scan agent, and learn agent

## 3.9.0

### Minor Changes

- 0819e82: Improvements based on Claude Code insights analysis (63 sessions):

  - Add output guardrails section to CLAUDE.md (write to files, plan-only mode, incremental output)
  - Add ci-debugging skill for systematic CI failure diagnosis
  - Add /plan slash command for plan-only workflows
  - Add /continue slash command for post-merge workflow (pull, branch, update plan)
  - Improve /generate-pr-review to also generate project hooks and /pr command
  - Deduplicate typescript-strict and functional skills (~460 lines removed)
  - Extract hexagonal-architecture as opt-in skill (not all projects use it)
  - Add domain-driven-design as opt-in skill with glossary enforcement
  - Add typecheck hook pattern docs and hexagonal-architecture reference to CLAUDE.md
  - Add agent decision framework to agents README
  - Trim adr agent (~585 → ~250 lines) and ts-enforcer agent (~649 → ~300 lines) via cross-references
  - Update front-end-testing and react-testing skills to recommend Vitest Browser Mode
  - Add cross-references between testing, mutation-testing, and test-design-reviewer skills
  - Add Pick<T> tip to testing skill factory pattern
  - Add corrected example to refactoring skill speculative code section
  - Update skills list in CLAUDE.md header to include all 15 skills
  - Add /setup command for one-shot project onboarding (replaces /init)
  - Update README.md with all new skills, commands, and Vitest Browser Mode references
  - Update install-claude.sh to include all 15 skills and 5 commands
  - Add "Recommended Flow" section to README and agents README showing full command lifecycle with rationale
  - Improve skill frontmatter descriptions with trigger phrases and negative triggers per Anthropic best practices
  - Add Playwright/Browser Mode test idempotency requirement to front-end-testing and react-testing skills

## 3.8.0

### Minor Changes

- 04e245e: Add frontend-design skill from anthropics/skills (Apache 2.0 licensed)

## 3.7.0

### Minor Changes

- 11071d7: Add browser automation section to CLAUDE.md

  Documents `agent-browser` as the preferred tool for web automation, with fallback
  guidance to use other available tools (WebFetch, curl, MCP browser tools) when
  agent-browser is not installed.

## 3.6.0

### Minor Changes

- 3109de0: Add web quality skills from addyosmani/web-quality-skills

  The install script now fetches 6 web quality skills directly from Addy Osmani's
  [web-quality-skills](https://github.com/addyosmani/web-quality-skills) repository
  at install time, ensuring users always get the latest versions:

  - **accessibility** - WCAG compliance, screen reader support, keyboard navigation
  - **best-practices** - Security, modern APIs, code quality patterns
  - **core-web-vitals** - LCP, INP, CLS specific optimizations
  - **performance** - Loading speed, runtime efficiency, resource optimization
  - **seo** - Search engine optimization, crawlability, structured data
  - **web-quality-audit** - Comprehensive Lighthouse-based quality review

  Skills are sourced from upstream rather than vendored, so they stay current as the
  original repository is updated. The upstream MIT License is preserved alongside the
  installed skills.

  Use `--no-external` flag to skip external community skills during installation.

  **Attribution:** [Addy Osmani](https://github.com/addyosmani) -
  [web-quality-skills](https://github.com/addyosmani/web-quality-skills) (MIT License).

## 3.5.0

### Minor Changes

- 565c59b: Add test-design-reviewer skill for evaluating test quality using Dave Farley's principles

  New skill that scores tests on 8 properties and provides a comprehensive Farley Score:

  - **test-design-reviewer** skill: Evaluates test quality against Dave Farley's testing best practices
  - Scores 8 properties: Understandable, Maintainable, Repeatable, Atomic, Necessary, Granular, Fast, First (TDD)
  - Calculates weighted Farley Score (1-10) with detailed breakdown
  - Provides actionable recommendations prioritized by impact
  - Identifies test brittleness, maintenance issues, and TDD violations
  - Runs in forked context using Explore agent for isolated analysis

  The skill helps developers write tests that serve as living documentation and reliable safety nets. It provides specific evidence for each score and suggests concrete improvements with code examples.

  **Why a skill instead of an agent:**

  Skills are Anthropic's recommended pattern for analysis frameworks that should be auto-discovered by Claude. The test-design-reviewer is loaded on-demand when reviewing tests and can fork to an isolated context for analysis, providing the same capabilities as an agent while following modern Claude Code architecture patterns.

  **Usage examples:**

  - Auto-discovered when asking: "Review my authentication tests"
  - Manual invocation: `/test-design-reviewer path/to/tests`
  - Contextual analysis: "Are these tests maintainable?"

  **Historical provenance correction (2026-08-08):** this version copied [Andrea Laforgia's `test-design-reviewer.md` at `278e367`](https://github.com/andrealaforgia/claude-code-agents/blob/278e367057bbe4a57255870e0a30b9d0a6eabc59/test-design-reviewer.md). No public redistribution license was found for that revision. The current skill is a clean rewrite; pinned evidence and the unresolved older-release permission gap live in its source notes.

  **Documentation updates:**

  - Moved test-design-reviewer from agents to skills directory
  - Updated skill count from 10 to 11 across all documentation
  - Updated agent count from 10 to 9 across all documentation
  - Converted frontmatter to skill format with `context: fork`
  - Added test-design-reviewer to skills installation in install-claude.sh
  - Removed test-design-reviewer from agents installation
  - Updated attribution to clarify it's now a skill
  - Added to Key Sections table in main README
  - Removed agent section #10 from main README
  - Removed from agents/README.md

  **Reference:** Based on Dave Farley's Properties of Good Tests: https://www.linkedin.com/pulse/tdd-properties-good-tests-dave-farley-iexge/

## 3.4.0

### Minor Changes

- 6a4043c: Add mutation testing skill for verifying test effectiveness

  New skill that provides systematic guidance for mutation testing analysis:

  - Comprehensive mutation operator reference (arithmetic, conditional, logical, boolean, etc.)
  - Weak vs strong test pattern examples for each operator
  - Systematic branch analysis process (4-step workflow)
  - Equivalent mutant identification and handling
  - Test strengthening patterns (boundary values, branch coverage, avoiding identity values)
  - Integration with TDD workflow (verify after GREEN phase)
  - Optional Stryker integration guide
  - Quick reference for operators most likely to have surviving mutants

  Key insight: Code coverage measures execution; mutation testing measures detection. A test suite with 100% coverage can still miss 40% of potential bugs if tests don't make proper assertions.

## 3.3.0

### Minor Changes

- 059e176: Add PR reviewer agent with direct GitHub commenting

  New features:

  - `pr-reviewer` agent: Comprehensive pull request review for TDD compliance, TypeScript strictness, testing quality, functional patterns, and general code quality
  - `/generate-pr-review` command: Creates project-specific PR review automation combining global rules with project conventions
  - Direct PR commenting: Agent posts reviews directly to GitHub PRs using MCP tools

  The pr-reviewer agent reviews PRs across five categories:

  1. TDD Compliance - Was test-first development followed?
  2. Testing Quality - Are tests behavior-focused?
  3. TypeScript Strictness - No `any`, proper types?
  4. Functional Patterns - Immutability, pure functions?
  5. General Quality - Clean code, security, scope?

  Design decisions:

  - **Manual invocation only**: Designed for use during Claude Code sessions rather than automated CI/CD pipelines. This saves significant API costs while still providing comprehensive reviews when needed.
  - **Direct GitHub integration**: Posts reviews as PR comments using GitHub MCP tools (add_issue_comment, pull_request_review_write, add_comment_to_pending_review)

  The `/generate-pr-review` command analyzes multiple sources to create project-specific reviewers:

  - AI/LLM config files (`.cursorrules`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.aider.conf.yml`)
  - Architecture Decision Records (docs/adr/\*.md)
  - Project documentation (CONTRIBUTING.md, DEVELOPMENT.md, CODING_STANDARDS.md)
  - Tech stack (package.json, tsconfig.json, eslint configs)
  - Existing code patterns and conventions

## 3.2.0

### Minor Changes

- d65d843: # Add Front-End Testing Skills for Testing Library Patterns

  **Context**: The existing `testing` skill covers general testing patterns (factories, public API, coverage theater) and `tdd` skill covers the RED-GREEN-REFACTOR workflow. However, there was no dedicated guidance for Testing Library-specific patterns and best practices.

  This minor release adds two new skills to fill that gap:

  1. **front-end-testing**: Framework-agnostic DOM Testing Library patterns
  2. **react-testing**: React-specific Testing Library patterns

  ## New Skills

  ### 1. front-end-testing (~890 lines) - Framework-Agnostic DOM Testing Library

  **DOM Testing Library patterns for behavior-driven UI testing across all frameworks (React, Vue, Svelte, etc.)**

  #### Key Sections

  **1. Core Philosophy (80 lines)**

  - Test behavior users see, not implementation details
  - False negatives (tests break on refactor) vs false positives (bugs pass)
  - Kent C. Dodds principle: "Test how software is used"
  - Framework-agnostic examples (vanilla JS/HTML)

  **2. Query Selection Priority (100 lines)** ⭐ **MOST CRITICAL**

  - Accessibility-first query hierarchy (getByRole → getByLabelText → ... → getByTestId)
  - Query variants: getBy* (throws), queryBy* (null), findBy\* (async)
  - Common mistakes with correct alternatives
  - Works across all Testing Library implementations

  **3. User Event Simulation (80 lines)**

  - userEvent vs fireEvent (why userEvent is superior)
  - userEvent.setup() pattern (2025 best practice)
  - Common interactions: click, type, keyboard, select
  - Framework-agnostic patterns

  **4. Async Testing Patterns (110 lines)**

  - findBy queries for async elements
  - waitFor utility for complex conditions
  - waitForElementToBeRemoved for disappearance
  - Common patterns: loading states, API responses, debounced inputs

  **5. MSW Integration (90 lines)**

  - Why MSW (network-level interception)
  - setupServer pattern for test setup
  - Per-test overrides with server.use()
  - Works across all frameworks

  **6. Accessibility-First Testing (70 lines)**

  - Why accessible queries improve both tests AND app quality
  - When to add ARIA (custom components only)
  - Semantic HTML priority over ARIA

  **7. Testing Library Anti-Patterns (200 lines)** ⭐ **HIGH VALUE**
  14 common mistakes with ❌ WRONG and ✅ CORRECT examples:

  1. Not using `screen` object
  2. Using `querySelector`
  3. Testing implementation details
  4. Not using jest-dom matchers
  5. Manual cleanup() calls
  6. Wrong assertion methods
  7. beforeEach render pattern
  8. Multiple assertions in waitFor
  9. Side effects in waitFor
  10. Exact string matching
  11. Wrong query variants
  12. Wrapping findBy in waitFor
  13. Using testId when role available
  14. Not installing ESLint plugins

  **8. Summary Checklist (30 lines)**
  Quick reference for test review with cross-references to `tdd`, `testing`, and `react-testing` skills

  ### 2. react-testing (~460 lines) - React-Specific Patterns

  **React Testing Library patterns for testing React components, hooks, and context**

  #### Key Sections

  **1. Opening Paragraph (10 lines)**

  - References `front-end-testing` skill for general DOM patterns
  - References `tdd` skill for RED-GREEN-REFACTOR workflow
  - References `testing` skill for factory patterns

  **2. Testing React Components (60 lines)**

  - Components as functions: props → rendered DOM
  - Testing props and their effects
  - Testing conditional rendering
  - Example patterns with ❌/✅ comparisons

  **3. Testing React Hooks (60 lines)**

  - renderHook API (built into RTL since v13)
  - result.current pattern
  - act() for state updates
  - rerender() for testing with different props

  **4. Testing Context (60 lines)**

  - wrapper option for context providers
  - Multiple providers pattern
  - Testing components that consume context
  - Custom render helpers

  **5. Testing Forms (60 lines)**

  - Controlled inputs
  - Form submissions
  - Form validation
  - userEvent integration

  **6. React-Specific Anti-Patterns (80 lines)** ⭐ **HIGH VALUE**
  5 React-specific mistakes:

  1. Unnecessary act() wrapping (RTL handles it)
  2. Manual cleanup() calls (automatic since RTL 9)
  3. beforeEach render pattern (use factories)
  4. Testing component internals (state, methods)
  5. Shallow rendering (use full render)

  **7. Advanced React Patterns (90 lines)**

  - Testing loading states
  - Testing error boundaries
  - Testing portals
  - Testing Suspense

  **8. Summary Checklist (20 lines)**
  React-specific checks with cross-references to `front-end-testing`, `tdd`, and `testing` skills

  ## Separation of Concerns

  ### front-end-testing (Framework-Agnostic) DOES cover:

  - DOM Testing Library query APIs (works with React, Vue, Svelte)
  - userEvent vs fireEvent
  - Async patterns (findBy, waitFor)
  - MSW integration for API mocking
  - Accessibility-first querying
  - Testing Library anti-patterns (screen, jest-dom)
  - Generic UI testing patterns

  ### front-end-testing does NOT cover:

  - React-specific APIs (renderHook, wrapper option)
  - React component testing patterns
  - React hooks testing
  - React context testing
  - Framework-specific anti-patterns

  ### react-testing (React-Specific) DOES cover:

  - React Testing Library specific APIs
  - renderHook for custom hooks
  - wrapper option for context providers
  - Testing React components, hooks, context
  - React-specific anti-patterns (act, cleanup)
  - React patterns (Suspense, error boundaries, portals)

  ### react-testing does NOT cover:

  - Generic DOM Testing Library patterns (delegates to front-end-testing)
  - General testing patterns (delegates to testing skill)
  - TDD workflow (delegates to tdd skill)

  ## Cross-References

  **front-end-testing references:**

  - `tdd` skill for RED-GREEN-REFACTOR workflow
  - `testing` skill for factory patterns
  - `react-testing` skill for React-specific patterns

  **react-testing references:**

  - `front-end-testing` skill for general DOM Testing Library patterns
  - `tdd` skill for TDD workflow
  - `testing` skill for factory patterns

  **CLAUDE.md references:**

  - Both skills in Architecture section skill list
  - Testing Principles section references both skills

  ## Files Modified

  ### New Files

  - `claude/.claude/skills/front-end-testing/SKILL.md` (~890 lines)
  - `claude/.claude/skills/react-testing/SKILL.md` (~460 lines)

  ### Updated Files

  - `README.md`: Updated skill count (8 → 9), added both skills to Key Sections table and Quick Navigation table
  - `install-claude.sh`: Added both skills to directory creation, skills array, and install summary
  - `~/.claude/CLAUDE.md` (user's global): Updated skill list in Architecture section and Testing Principles section

  ## Key Principles from Sources

  ### From fullstack-react-tdd-example (https://github.com/citypaul/fullstack-react-tdd-example)

  - "Testing against behavior rather than implementation details provides more value"
  - "The purpose of good tests is to give us the confidence to make changes over time"
  - User-perspective testing with accessible selectors
  - MSW for consistent mocking across tests and development

  ### From Testing Library Philosophy

  - "The more your tests resemble the way your software is used, the more confidence they can give you"
  - Accessibility queries improve both tests AND app quality
  - Query priority: role → label → text → testId
  - Framework-agnostic patterns (DOM Testing Library works everywhere)

  ### From Kent C. Dodds' React Testing Library Best Practices

  - False negatives (break on refactor) = brittle tests
  - False positives (bugs pass) = useless tests
  - Test the contract (public API), not the implementation
  - userEvent over fireEvent (realistic simulation)

  ## Impact

  **Before:**

  - No dedicated Testing Library guidance
  - React developers had to piece together patterns from general `testing` skill
  - No query selection priority guidance
  - No Testing Library anti-patterns catalog
  - MSW integration patterns missing

  **After:**

  - ✅ Two comprehensive Testing Library skills (~1350 lines total)
  - ✅ Framework-agnostic patterns work across React, Vue, Svelte
  - ✅ React-specific patterns separated into dedicated skill
  - ✅ Clear query selection hierarchy (accessibility-first)
  - ✅ 14 general + 5 React-specific anti-patterns with solutions
  - ✅ MSW integration patterns documented
  - ✅ userEvent best practices (setup() pattern)
  - ✅ renderHook patterns for custom hooks
  - ✅ All cross-references between skills maintained

  **Total skills:** 8 → 9 (tdd, testing, front-end-testing, react-testing, typescript-strict, functional, refactoring, expectations, planning)

## 3.1.0

### Minor Changes

- 36fbd1e: Add OpenCode support for using CLAUDE.md guidelines with opencode.ai

  - Added `opencode/.config/opencode/opencode.json` configuration file that loads CLAUDE.md and skills
  - Added `--with-opencode` and `--opencode-only` flags to install-claude.sh
  - Updated README.md with OpenCode integration documentation

  OpenCode (https://opencode.ai) is an open source AI coding agent. This configuration allows OpenCode users to use the same CLAUDE.md guidelines and skills that work with Claude Code.

### Patch Changes

- 5227203: Document how to pass arguments to one-liner installation

  - Add `bash -s --` pattern for passing flags to curl-piped scripts
  - Add `--with-opencode` to the install options list
  - Update OpenCode installation section with one-liner examples

## 3.0.1

### Patch Changes

- 380cbfa: # Global Skills Restoration: v2.0.0 → v3.0.0 Complete Recovery + Reorganization

  **Context**: The v3.0.0 CLAUDE.md refactor successfully reduced the main file from 4,936 to ~350 lines by moving content to skills, but investigation revealed 1,714 lines (48%) of critical guidance was lost rather than moved.

  This patch:

  1. Restores all missing content to the global skills system
  2. Reorganizes testing/tdd skills to eliminate duplication
  3. Removes project-specific content to make skills universally applicable

  ## Restoration Summary

  ### testing skill (+381 lines - Previously Missing!)

  **The testing skill was completely missing from the dotfiles repo** (69 lines → 425 lines)

  - ✅ Core Principle: Test behavior, not implementation
  - ✅ Test Through Public API Only (with detailed examples)
  - ✅ Coverage Through Behavior (how to achieve coverage without testing implementation)
  - ✅ **Test Factory Pattern** (moved from tdd skill - belongs here)
  - ✅ **Coverage Theater Detection** (4 anti-patterns consolidated from both skills)
  - ✅ No 1:1 Mapping Between Tests and Implementation
  - ✅ All examples now generic (removed scenarist-specific content)

  ### tdd skill Reorganization (581 → 343 lines)

  **Focused on TDD workflow, references testing skill for "how to write good tests"**

  - ✅ Opening reference to `testing` skill
  - ✅ Removed Test Factory Pattern (moved to testing)
  - ✅ Removed Coverage Theater Detection (consolidated in testing)
  - ✅ References testing skill for anti-patterns
  - ✅ All examples now generic (removed scenarist-specific content)

  ### Critical Restorations

  **typescript-strict skill** (+653 lines, was 94% missing)

  - ✅ Schema Placement Architecture (500 lines) - CRITICAL: Schemas ALWAYS in core, NEVER in adapters
  - ✅ Dependency Injection Pattern (100 lines) - CRITICAL: Domain logic must NEVER create port implementations
  - ✅ Type vs Interface Rationale (80 lines) - WHY interface for contracts, type for data
  - ✅ Strict Mode Configuration, Immutability Patterns, Factory Pattern

  **tdd skill** (+529 lines, was 83% missing)

  - ✅ Coverage Verification Protocol (78 lines) - CRITICAL: "NEVER trust coverage claims without verification"
  - ✅ Coverage Theater Detection (4 patterns that give fake 100% coverage)
  - ✅ TDD Evidence in Commit History (40 lines) - How to document multi-session TDD work
  - ✅ 100% Coverage Exception Process (23 lines) - Formal process for requesting exceptions
  - ✅ Test Factory Pattern (107 lines) - Factory composition, schema validation, anti-patterns

  **functional skill** (+563 lines, was 76% missing)

  - ✅ No Comments / Self-Documenting Code (30 lines) - **FIXES ORPHANED ITEM** from CLAUDE.md
  - ✅ Array Methods Over Loops (40 lines) - **FIXES ORPHANED ITEM** from CLAUDE.md
  - ✅ Options Objects Over Positional Parameters (30 lines) - **FIXES ORPHANED ITEM** from CLAUDE.md
  - ✅ Pure Functions (50 lines)
  - ✅ Composition Over Complex Logic (40 lines)
  - ✅ Readonly Keyword for Immutability (25 lines)
  - ✅ Deep Nesting Limitation (12 lines)

  **refactoring skill** (+62 lines, was 71% missing)

  - ✅ Commit Before Refactoring - WHY (15 lines) - Safety net for experimentation
  - ✅ Speculative Code is TDD Violation (15 lines) - Delete "just in case" logic
  - ✅ When NOT to Refactor (20 lines) - Criteria for deferring refactoring
  - ✅ Commit Messages for Refactoring (10 lines)
  - ✅ **FIXED: Now properly referenced in CLAUDE.md** (was completely missing from documentation)

  ### CLAUDE.md Fixes

  - ✅ Added pointer to `functional` skill in Code Style section
  - ✅ Added pointer to `tdd` skill in Development Workflow
  - ✅ Added pointer to `refactoring` skill in Development Workflow (was completely missing)
  - ✅ Added pointer to `refactoring` skill in Working with Claude
  - ✅ Added pointer to `testing` skill in Testing Principles section (fixes orphaned content)
  - ✅ Added pointer to `typescript-strict` skill in TypeScript Guidelines section (fixes orphaned content)
  - ✅ All orphaned quick reference items now have proper skill coverage

  ### Final Verification Additions (Agent-Discovered)

  After multi-agent verification against v2.0.0, additional critical content was added:

  **functional skill** (additional +70 lines):

  - ✅ "Why Immutability Matters" section with 5 key benefits (predictable, debuggable, testable, React-friendly, concurrency-safe)
  - ✅ "Functional Light" philosophy section explaining practical FP approach (no category theory/monads)
  - ✅ Complete array mutation catalog with pop, shift, unshift, reverse, index assignment alternatives

  **typescript-strict skill** (additional +10 lines):

  - ✅ 5 critical compiler flags added:
    - noUncheckedIndexedAccess (arrays return T | undefined)
    - exactOptionalPropertyTypes (precise optional types)
    - noPropertyAccessFromIndexSignature (safer dynamic access)
    - forceConsistentCasingInFileNames (cross-OS safety)
    - allowUnusedLabels: false (catch accidental labels)

  ## Total Impact

  **Lines Restored**: 1,807 lines across 4 skills

  - typescript-strict: +653 lines (CRITICAL)
  - tdd: +529 lines (CRITICAL)
  - functional: +563 lines (fixes 3 orphaned items)
  - refactoring: +62 lines (now discoverable)

  **Issues Fixed**:

  1. ❌ → ✅ Schema placement guidance prevents adapter duplication (violates hexagonal architecture)
  2. ❌ → ✅ Coverage verification protocol prevents fake coverage from passing reviews
  3. ❌ → ✅ DI pattern guidance preserves hexagonal architecture
  4. ❌ → ✅ CLAUDE.md quick reference items all have proper skill coverage (no more orphaned content)
  5. ❌ → ✅ Refactoring skill now discoverable (was hidden)
  6. ❌ → ✅ Multi-session TDD work can be properly documented in PRs
  7. ❌ → ✅ Formal process for coverage exceptions
  8. ❌ → ✅ Type vs Interface has WHY explained, not just WHAT
  9. ❌ → ✅ Refactoring assessment framework accessible
  10. ❌ → ✅ Functional programming patterns prevent code quality degradation

  ## Documentation Added

  Three comprehensive documentation files added to track the analysis and restoration:

  - `docs/v2-v3-detail-restoration-plan.md` - Original testing skill analysis (358 lines)
  - `docs/comprehensive-v2-v3-restoration-plan.md` - Complete skill-by-skill analysis (744 lines)
  - `docs/v2-v3-critical-findings-summary.md` - Executive summary with top 10 critical issues (295 lines)

  ## Verification

  All restored content emphasizes:

  - ✅ Behavior-driven testing (not implementation testing)
  - ✅ WHY explained for every principle (not just WHAT)
  - ✅ Real-world examples with WRONG ❌ vs CORRECT ✅ patterns
  - ✅ Architectural rationale (hexagonal architecture, DI, schema placement)
  - ✅ All CLAUDE.md quick reference items have full skill coverage

  ## Impact on Development

  Without these restorations, developers would:

  - ❌ Duplicate schemas across adapters (violates hexagonal architecture)
  - ❌ Submit fake 100% coverage (no verification protocol)
  - ❌ Hardcode implementations (no DI pattern guidance)
  - ❌ Follow CLAUDE.md quick ref to dead ends (3 orphaned principles)
  - ❌ Miss refactoring methodology (skill existed but not mentioned)
  - ❌ Document multi-session TDD incorrectly (no PR pattern)
  - ❌ Request coverage exceptions informally (no formal process)
  - ❌ Follow rules without understanding WHY
  - ❌ Refactor without methodology
  - ❌ Write imperative instead of functional code

  **All issues resolved** ✅

## 3.0.0

### Major Changes

- fd148e9: feat: skills-based architecture with planning workflow (v3.0)

  ## Skills (7 auto-discovered patterns)

  - `tdd` - RED-GREEN-REFACTOR workflow
  - `testing` - Factory patterns and behavior testing
  - `typescript-strict` - TypeScript strict mode patterns
  - `functional` - Functional programming with immutability
  - `refactoring` - Assessment framework and priorities
  - `expectations` - Working expectations and documentation practices
  - `planning` - **NEW** Small increments, three-document model, commit approval

  ## Planning Workflow (NEW)

  Three-document model for significant work:

  - **PLAN.md** - What we're doing (changes require approval)
  - **WIP.md** - Where we are now (constantly updated)
  - **LEARNINGS.md** - What we discovered (merged at end, then deleted)

  Key principles:

  - All work in small, known-good increments
  - TDD non-negotiable (RED-GREEN-REFACTOR)
  - **Commit approval required** before every commit
  - Learnings captured as they occur, merged into CLAUDE.md/ADRs at end

  ## Agents

  - Renamed `wip-guardian` → `progress-guardian`
  - `progress-guardian` now manages three-document model

  ## Commands (1 slash command)

  - `/pr` - Create pull requests (no test plan needed with TDD)

  ## Context Optimization

  - CLAUDE.md reduced to ~100 lines (always loaded)
  - No @imports - fully self-contained
  - Detailed patterns loaded on-demand via skills

  ## Breaking Changes from v2.0

  - Removed `docs/` directory entirely
  - Content migrated to skills (loaded on-demand instead of always)
  - `wip-guardian` renamed to `progress-guardian` with enhanced functionality

  ## Migration from v2.0

  - Use `--version v2.0.0` with install script to keep modular docs
  - Skills provide same content but with better context efficiency

## 2.3.0

### Minor Changes

- Add Claude Code settings.json with claude-powerline statusline and plugins
  - Add `claude/.claude/settings.json` with personal Claude Code configuration
  - Configure [claude-powerline](https://github.com/Owloops/claude-powerline) for vim-style statusline with usage tracking and git integration
  - Enable official Anthropic plugins: feature-dev, frontend-design, hookify, learning-output-style, plugin-dev, security-guidance
  - Document settings.json in README with explanation of each plugin and how to use/merge with existing settings

## 2.2.0

### Minor Changes

- db4fc5c: Add use-case-data-patterns agent for architectural analysis

  Added a new agent that analyzes how user-facing use cases map to underlying data access patterns and architectural implementation in the codebase. This agent helps developers understand existing patterns before implementing new features.

  Historical note corrected in 2026: this revision copied
  [Kieran O'Hara's agent at `f735349`](https://github.com/kieran-ohara/dotfiles/blob/f7353498be9a2a846faae10dbdb771dfd2af6c7e/config/claude/agents/analyse-use-case-to-data-patterns.md),
  but no public redistribution licence was found. The current agent has since
  been independently rewritten; its source notes preserve the exact evidence
  and unresolved historical permission issue.

  Key features:

  - Creates comprehensive analytical reports mapping use cases to data patterns
  - Traces through architecture layers (endpoints, middleware, business logic, data access)
  - Identifies database patterns, caching strategies, and external integrations
  - Highlights gaps and provides recommendations
  - Does NOT edit files - purely analytical

## 2.1.2

### Patch Changes

- 1e63ef7: Fix YAML frontmatter syntax in all agent files

  All custom agent files had malformed YAML in the description field causing
  parsing errors on GitHub ("mapping values are not allowed in this context").

  **Fixed:**

  - Removed embedded examples with 'nn' pseudo-newlines from description fields
  - Converted descriptions to YAML folded block scalar (>) format for proper parsing
  - All agent files now have valid YAML frontmatter per Claude Code documentation

  **Agents Updated:**

  - refactor-scan.md
  - tdd-guardian.md
  - ts-enforcer.md
  - docs-guardian.md
  - learn.md
  - wip-guardian.md
  - adr.md

  Per Claude Code official docs, the description field should be a concise natural
  language description for task matching, not include examples. Examples belong in
  the system prompt body, not YAML frontmatter.

## 2.1.1

### Patch Changes

- 87aec6a: fix: add correct front matter to agent files

  Updated agent files (adr.md, wip-guardian.md, docs-guardian.md, learn.md, refactor-scan.md, tdd-guardian.md, ts-enforcer.md) to include proper front matter with name, description, tools, model, and color fields required for agent functionality.

## 2.1.0

### Minor Changes

- 4c773ac: Add wip-guardian and adr agents for workflow management and architectural decisions

  **New Claude Code Agents:**

  Added two new specialized agents that integrate with the existing agent system:

  1. **`wip-guardian`** - Work In Progress Guardian

     - Creates and maintains living `WIP.md` plan documents for complex, multi-step features
     - Tracks current progress, next steps, and blockers
     - Enforces small PRs, incremental work, tests always passing
     - Orchestrates all other agents at appropriate times (tdd-guardian, ts-enforcer, refactor-scan, adr, learn, docs-guardian)
     - Updates plan as learning occurs
     - **Deletes `WIP.md` when work completes** (ephemeral short-term memory)
     - Identifies ADR opportunities during development
     - Prevents context loss during multi-day features

  2. **`adr`** - Architecture Decision Records
     - Creates ADRs for significant architectural decisions
     - 5-question decision framework for determining when ADRs are needed
     - Documents alternatives considered, trade-offs, and consequences
     - Maintains ADR index in `docs/adr/README.md`
     - Integrated with wip-guardian and docs-guardian
     - Prevents "why did we do it this way?" confusion
     - Clear guidance on when NOT to create ADRs (trivial choices, temporary workarounds, standard patterns)

  **Agent System Enhancements:**

  - Updated `.claude/agents/README.md` with comprehensive overview of all 7 agents
  - Added clear distinctions between agent purposes and lifespans
  - Added complete workflow integration showing how agents work together
  - Added decision matrix for which agent to use when
  - Added documentation type comparison table (wip vs adr vs learn vs docs)

  **Key Features:**

  - **wip-guardian orchestrates the entire development workflow:**

    - Invokes tdd-guardian for RED-GREEN-REFACTOR cycle
    - Invokes ts-enforcer before commits/PRs
    - Invokes refactor-scan after green tests
    - Invokes adr when architectural decisions arise
    - Invokes learn when significant learnings occur
    - Invokes docs-guardian when features complete

  - **Clear documentation boundaries established:**
    - `wip-guardian`: Temporary progress tracking (deleted when done)
    - `adr`: Permanent "why" (architectural decisions)
    - `learn`: Permanent "how" (gotchas, patterns)
    - `docs-guardian`: Permanent "what" (features, API, setup)

  **Documentation Updates:**

  - Updated README.md agent count from 5 to 7 agents
  - Added comprehensive sections for both new agents in README
  - Updated installation instructions to include new agent download commands
  - Updated all agent count references throughout documentation

## 2.0.4

### Patch Changes

- 546c057: Improve installation documentation order and clarity

  **Fixed:**

  - Option 3 now correctly uses v1.0.0 single-file version (v2.0.0 had broken imports)
  - Installation options now ordered by recommendation (global install first, not third)
  - Navigation table accurately describes each option's purpose

  **Added:**

  - Quick navigation table by user situation
  - "Best for" and "Why choose this" sections for each option
  - Clear tradeoffs for v1.0.0 vs v2.0.0 choice
  - Workflow explanation before installation options
  - Agent invocation examples integrated into workflow section

  **Changed:**

  - Moved version note to end of section (less critical information)
  - Removed duplicate sections for cleaner structure
  - First navigation row now says "I want this on all my personal projects" instead of misleading "I want this working in 30 seconds"

## 2.0.3

### Patch Changes

- c673d57: Fix automated tagging and releases for private packages

  The workflow wasn't creating git tags or GitHub releases automatically because
  `pnpm changeset tag` only works for packages published to npm. Since this
  package has `"private": true` (GitHub releases only, no npm), we need to
  manually create tags and releases.

  This adds a new workflow step that:

  - Reads the version from package.json after changesets bumps it
  - Creates and pushes a git tag (v2.0.x format)
  - Creates a GitHub Release from that tag

  Future releases (v2.0.2+) will now be fully automated when the Version
  Packages PR is merged.

## 2.0.2

### Patch Changes

- e5377a7: Fix automated tagging and releases for private packages

  The workflow wasn't creating git tags or GitHub releases automatically because
  `pnpm changeset tag` only works for packages published to npm. Since this
  package has `"private": true` (GitHub releases only, no npm), we need to
  manually create tags and releases.

  This adds a new workflow step that:

  - Reads the version from package.json after changesets bumps it
  - Creates and pushes a git tag (v2.0.x format)
  - Creates a GitHub Release from that tag

  Future releases (v2.0.2+) will now be fully automated when the Version
  Packages PR is merged.

## 2.0.1

### Patch Changes

- e5b9d00: Add node_modules to .gitignore

  The changesets action accidentally committed node_modules/ directory in PR #21.
  This adds node_modules/ to .gitignore to prevent this from happening.

- 004d570: Fix GitHub Actions workflow pnpm version incompatibility

  The release workflow failed again after adding pnpm-lock.yaml because the
  lockfile was generated with pnpm v10 but the workflow used pnpm v8, causing:

  WARN Ignoring not compatible lockfile at pnpm-lock.yaml
  ERR_PNPM_NO_LOCKFILE Cannot install with "frozen-lockfile"

  This updates the GitHub Actions workflow to use pnpm v10 to match the lockfile.

- 039e448: Fix GitHub Actions workflow to correctly run changesets versioning

  The workflow was failing with "No commits between main and changeset-release/main"
  because the version command was configured as `pnpm version` (which just prints
  version info) instead of `pnpm changeset version` (which actually bumps versions).

  This also simplifies the workflow to use a single changesets action call that
  handles both creating the Version Packages PR and creating GitHub releases.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2025-11-01

### BREAKING CHANGES

**Modular CLAUDE.md Structure**

CLAUDE.md has been split from a single 1,818-line file into a modular structure:

- Main CLAUDE.md reduced to 156 lines (core philosophy + quick reference)
- Detailed content extracted to 6 separate files in `docs/` directory
- **All imports use absolute paths** (`@~/.claude/docs/...`) for dotfiles compatibility

**Why this is breaking:**

- If you manually created symlinks or custom imports, you'll need to update paths
- The file structure has changed (though the monolithic version still works if you have it)

**Migration:** See [MIGRATION.md](MIGRATION.md) for detailed upgrade instructions.

### Added

**Modular Documentation Structure:**

- `docs/testing.md` (238 lines) - Testing principles and behavior-driven development
- `docs/typescript.md` (305 lines) - TypeScript guidelines and schema-first approach
- `docs/code-style.md` (370 lines) - Functional programming and immutability patterns
- `docs/workflow.md` (671 lines) - TDD process, refactoring, and git workflow
- `docs/examples.md` (118 lines) - Code examples and anti-patterns
- `docs/working-with-claude.md` (74 lines) - Expectations and learning capture

**Versioning Infrastructure:**

- `package.json` - Version tracking (not an npm package, just for semver)
- `CHANGELOG.md` - This file
- `MIGRATION.md` - Upgrade guide from v1.x to v2.x

### Changed

- **CLAUDE.md**: Reduced from 1,818 lines to 156 lines
- **Import paths**: All use absolute paths (`@~/.claude/docs/...`) instead of relative
- **README.md**: Added separate installation instructions for CLAUDE.md-only vs full dotfiles

### Documentation

- Updated [SPLIT-CLAUDE-MD-PLAN.md](SPLIT-CLAUDE-MD-PLAN.md) with absolute path requirements
- Documented why absolute paths are required for dotfiles installation
- Added examples showing project vs dotfiles import syntax differences

## [1.0.0] - 2025-11-01

### Added

**CLAUDE.md Development Framework (1,818 lines):**

**📄 View the v1.0.0 monolithic file:**

- GitHub: https://github.com/citypaul/.dotfiles/blob/v1.0.0/claude/.claude/CLAUDE.md
- Raw download: https://github.com/citypaul/.dotfiles/raw/v1.0.0/claude/.claude/CLAUDE.md

**Content:**

- Core philosophy: TDD is non-negotiable
- Testing principles: Behavior-driven testing with 100% coverage
- TypeScript guidelines: Strict mode with schema-first approach
- Code style: Functional programming with immutability
- Development workflow: RED-GREEN-REFACTOR TDD process
- Refactoring guidance: Semantic vs structural decision framework
- Working with Claude: Expectations and learning documentation

**Claude Code Agents:**

- `tdd-guardian` - Proactive TDD coaching and reactive compliance verification
- `ts-enforcer` - TypeScript best practices and schema-first enforcement
- `learn` - Proactive learning capture and CLAUDE.md documentation
- `refactor-scan` - Refactoring assessment and semantic analysis

**Documentation:**

- Comprehensive README with agent documentation
- Git aliases documentation (30+ aliases)
- Personal dotfiles for shell and git configuration

### Initial Release

This release represents the state of the repository before the modular split. All functionality was contained in a single CLAUDE.md file.

---

## Version History

- [2.0.0] - Modular CLAUDE.md structure with absolute imports
- [1.0.0] - Initial release with monolithic CLAUDE.md

[Unreleased]: https://github.com/citypaul/.dotfiles/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/citypaul/.dotfiles/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/citypaul/.dotfiles/releases/tag/v1.0.0
