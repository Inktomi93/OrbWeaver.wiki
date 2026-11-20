For the freaks. How Orbweaver is built, rather than what it does. If you came for what it does, go back to [[Features]].

I got roasted by a coding agent once for liking systems that can be pure, deterministic and exhaustively typed, "like a hipster who grows their own tree to build their own chair just so they can sit in it and claim they needed a chair." Fair. I find an enforceable system calming, the way some people find brewing their own beer calming. One dude, and the verification system got away from me a bit. Here's the chair.

## Why the rigor

**This is attempt three.** The first was about 1,500 commits in a month that turned into a SillyTavern clone. SillyTavern already exists and is better at being SillyTavern, so I scrapped it. The second was this repo, where I built every program I'd planned all at once and tested basically none of it. That one got its own file called the Shitsfucked Ledger, and I threw all of it away too. Two resets taught me the thing this whole page is about: when your coders are agents that forget everything, nothing is real until something enforces it. So now the structure is enforced wherever a machine can enforce it. Orbweaver is attempt three and it's its own thing.

The code's authors are AI agents with amnesia. When their context compacts they forget everything, so the structure has to be the memory. The mission doc says it flat: "The authors and the readers of this codebase are amnesiac AI agents, not humans." Each one starts cold, with no memory of prior sessions, no relationship to the code, and a standing pull toward the path of least resistance. The constitution's version: "The authors are agents with no memory of earlier sessions. They drift toward the shortest path. The ledger and boundaries preserve shared decisions." The rules, as the mission doc puts it, "are the substitute for the senior judgment a rotating cast of cold agents cannot supply for free."

And it isn't only the agents. I'm one person, and I can only hold so much of a project this size in my head at once. The structure is my memory too: when I come back to a corner I haven't touched in a month, the file header tells me what was decided and why, and the compiler or an import rule tells me if I'm about to break it.

**Small files.** An agent does great work on a small, focused file and loses its mind once a project gets big: it can't see the whole thing, so it guesses, and the guesses compound. So files are meant to stay small enough to read in one go, with one job and a header saying what that job is. Nothing enforces a line count: there used to be size caps that turned a check red, and they went away with the rest of the custom check platform (more on that below). The habit stays. Whoever opens a file, me or an agent with no memory, should be able to read all of it before changing any of it.

The apparatus, then:

- **A decision ledger.** Hundreds of ADRs, one decision per file: the context that forced it, the ruling, the alternatives rejected. An ADR is never edited in meaning; a later one supersedes it. Rejected proposals stay on file as rejected, so a cold agent can't re-pitch a settled call. The ledger wins over every other doc, the agent's instinct, and the task prompt.
- **File headers are law.** A file's header can hold a ruling that your fix would break, so you read it before you touch the file. A header carries the full rationale and the receipts.
- **A session-start hook.** It runs on startup, resume, compact and clear, and hands the main session its first actions and the state of the repo as context, instead of asking the agent to go find them.
- **Banned shortcuts**, from the constitution: "a stubbed return, a swallowed error, a weakened test, an assertion-free test, a sideways import." And no escape hatches: no lint suppression for a real finding, no dep-cruiser exemption, no TODO in place of the work, no `any` to satisfy the compiler. If you can't go green without a hatch, you stop and report.

## What "fully typed" means

In plain words: every value in the code has a declared shape, and the compiler checks every use of it before the app runs. If something doesn't fit, it doesn't build. A few ways this repo pushes that further than most:

- **Branded IDs.** A character's ID and a chat's ID are both just text underneath, but the code gives them different types. Pass a character ID where a chat ID belongs and it won't compile. There is even a separate type for a user ID that a session has actually verified, so code that needs a signed-in user can't be handed one that hasn't been checked.
- **Closed lists that can't be forgotten.** When something can only be one of a few values (a game mode, a trigger type), it is one list, and every place that branches on it has to handle every member. Add a member and every spot that forgot it turns red until it's handled.
- **Checked at the edges.** Anything coming from outside (the browser, an import file, a model's reply) is validated against a schema before the rest of the code trusts it.
- **No escape hatches.** `any` means "trust me". The product code has next to none, and the one that exists says why on its own line.

## What checks it

There used to be a platform of custom gates here: one file per rule, written before the code it governed. I deleted it on purpose (decisions D321 and D333). It was a lot of machinery to keep honest, and most of what it caught the compiler and the standard tools can catch with less. So the page you may have read before, with the gates folder at the bottom, is gone. What replaced it is quieter, and I trust it more:

- **The compiler.** Branded IDs, closed lists with an exhaustiveness check, and typed registries that have to cover every member of the union they index. A new member fails `tsc` until every spot that branches on it is handled. A branded type doesn't announce itself, and an exhaustiveness error reads as a plain compile failure, which is the point.
- **Dependency-cruiser and the retained lint.** Import direction and package boundaries are dependency-cruiser rules. A handful of custom ESLint rules stay where a plain rule can't say it: for example `assumes-single-replica` (module-scope mutable state must sit in a file that says out loud it assumes one process), `commented-code` (parked code in a comment fails), `no-unsafe-cast` and `narrowed-json-brand` (casts and brand minting stay in named homes), and a rule that keeps ambient clock and random reads out of tests.
- **Tests that run the production root.** Instead of a gate that checked a verb was present, the ruling is that every domain verb implementation must execute in the server suite, and the tests build the app the way the composition root does and call the real verbs. Behaviour is the tests' job; repository-wide agreement is the static checks' job.

A few things have no check at all, and the repo says so rather than pretending: a file's line count, and the rule that tests sit at a mirrored path (`AGENTS.md` states the second one itself). Those are conventions, not machinery.

**Import rules.** dependency-cruiser carries a long list of named rules, each saying what it forbids. Inside the server, imports flow down only: a rule named `foundation-reaches-up-to-nothing` means what it says.

```mermaid
flowchart TD
    Entry["entry"] --> Transport["transport"]
    Transport --> Domain["domain"]
    Domain --> Infra["infra"]
    Infra --> Foundation["foundation"]
    Foundation --> Primitives["primitives"]
```

`kit` is a separate package, not the bottom of that chain. It holds the pure, isomorphic pieces and may import nothing of ours, and a package-direction rule (`kit-purity`) keeps it that way. Features never import sideways from each other; a cross-feature need is an injected op typed in a contract and wired at the composition root. The convention: a type-only import declares a shape and is allowed where a rule says so; a value import is real coupling and is blocked.

**Dead code.** knip runs with every issue type on and every one set to error, down to individual members. Deliberate public API is tagged `@public` instead of living on an ignore list, and a production-only run shows what's alive only because a test keeps it alive.

**Copy-paste.** jscpd is there as `pnpm cpd`, configured at a 2 percent threshold. It runs by hand; neither CI nor the push hook calls it.

**The compiler.** One shared base config with `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters`, `noPropertyAccessFromIndexSignature`, `useUnknownInCatchVariables` and `allowUnreachableCode: false`, with `verbatimModuleSyntax` and `erasableSyntaxOnly` so node can run the TypeScript by stripping types. Incremental builds are deliberately off, because a warm incremental run once reported zero errors on a tree with three. `tsc` is an oracle only; it never emits.

**Hooks.** Pre-commit runs Biome and stylelint on the staged files. Commit-msg enforces the message contract. Pre-push is not a mini CI: it runs the static checks (Biome, dependency-cruiser, ESLint one part at a time, knip, knip in production mode and the typecheck) plus a fixed list of repository-integrity tests that keep the repo's own facts true: path citations, dead references, the doc check, the container and workflow security config, and the agreement between the ESLint parts and the CI matrix. It runs no node suite, no component tests and no end-to-end.

**CI.** The behavioural verdict lives in GitHub Actions. The main `ci.yml` workflow runs the static job (lint, typecheck, CSS lint, dependency-cruiser and both knip passes), ESLint split over nine parts on separate runners (one type-aware program over the whole tree outgrew a runner's memory), the node suite, the component tests in three shards with one retry that the summary reports as flaky, and an end-to-end smoke run. One aggregate job, `ci-ok`, requires all of them, and main's branch rule requires that check by name. Other workflows cover the contributor flow on macOS and Windows, the installer, releases and the image, CodeQL, Scorecard, a workflow security audit and image scan, and a submitted dependency graph. Every action is pinned to a commit SHA, and checkouts don't persist credentials.

**The commit contract.** `type(scope): subject`, eleven allowed types, a header under 200 characters, at least one well-formed `Co-Authored-By:` trailer, and an optional `Closes:` line. The rules were derived from the commit history itself.

## Tests

Unit, integration, component (Playwright, real headless browser), contract, type and end-to-end tests all live under `tests/`, and `Spine-Testing` is the law for them. The tests are written to run the production code rather than a stand-in for it: they call the real entry points.

Tests mirror the source path: `tests/<package>/<path>` mirrors `packages/<package>/src/<path>`. That is a convention, not a check; nothing fails a test that sits elsewhere. Time and ids are injected: the clock is a plain frozen object the composition root takes as a dependency, the same way production does, and ids come from a seeded counter minting real id shapes. No fake timers by default, no patched globals. A lint rule refuses ambient `Date.now()` and `Math.random()` under `tests/`. Mutation testing with Stryker is a manual script, `pnpm test:mutation`, that you point at named files; it is not part of CI.

## Snap

"One browser run, many pieces of UI evidence." Snap is the one front door for checking the rendered app. A run drives the real app with `--click`, `--tap`, `--swipe`, `--fill`, `--key`, `--hover`, `--goto`, `--upload` and the rest, in true argv order in one queue. `--tap` is a real touch event through the Chrome DevTools Protocol, and `--mobile` makes the page a touch device. It can throttle the CPU, emulate a network profile, and simulate a vision deficiency, because an unthrottled run misses the layout shifts that real clicks hide.

The evidence arms: aria, map, eval, contrast, cascade, dead-css, assert, lighthouse, requests (HAR), screenshot, app snapshot, motion, interaction performance, CPU profile, boot trace, React profile, heap snapshots, filmstrip, and an overflow probe. Each arm is one file with a required help entry, so an arm cannot ship undocumented. For cascade analysis it vendors the official Chrome DevTools frontend. `--matrix` runs a rated 16-cell appearance matrix derived from a 36-axis contract of themes, devices and media. `--session` keeps one headless browser alive across calls (up to three, with a VNC window if you want to watch), and `--contexts` and `--as` run isolated users for multi-user checks. Every run lands in an immutable slot with a `run.json` you can read back with no browser, and a failed run keeps a Playwright trace.

Two audits ride on it. The **design audit** is a closed table of rules in 8 families at severities P0 to P3: tap targets, obscured targets, contrast, text over art, broken images, text overflow, script errors, z-index escalation, nested cards, text below the type ramp, justified text, off-theme fonts, and so on. The rule table is closed, so a detector cannot mint a rule id nobody has proved. Some rules are accounting-only: they never emit a finding but they name what was withheld, so a census can't silently read zero. The **motion audit** has budgets: 50 ms of blocking, 0.1 cumulative layout shift, 5 percent dropped frames.

## The UI kit

`@orb/ui` is our own UI kit on Base UI's headless parts. Base UI supplies the behavior; the components, tokens and skins are ours. No Radix, no shadcn. We hipstered it. Lint rules police how the sealed wrappers read Base UI state and keep a feature from reaching into the library's internals.

- **Design tokens** in one DTCG file: colors, spacing, dimensions, shadows and the rest. Everything downstream is generated from it, and a test fails when the generated files go stale.
- **3 themes**, Hearth, Mocha and Light, each a token value-set and nothing more. There is no structural theme mode.
- **CSS is legal only in a closed list of paths**: the token file, the generated theme stylesheet, the UI package's own stylesheets, the client's global, platform and generated appearance-channel sheets, and one app-shell stylesheet. The list is in the client architecture lockdown law. A feature is not another home. Ordinary features touch zero CSS, and a `className` or `style` on a raw element anywhere in the client fails lint. A component skin is a `tv()` variant that composes token utilities and may not mint values.
- **The motion law.** Animation is keyed off Base UI's data attributes. Three interaction durations (`fast`, `base`, `layout`) plus a few continuous tokens for shimmer, breathe and the like, and one easing curve. Never a React animation hook, never a second curve.

That's the chair. I grew the tree myself.

**Now go read `AGENTS.md`, `lefthook.yml` and `.github/workflows/`.** That's the whole apparatus.
