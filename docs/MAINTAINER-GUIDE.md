# lawkeep: The Maintainer's Handbook

**A guided tour for the person who now owns this project.**

This handbook is written for a new sole maintainer who knows some Python but is not confident
with testing frameworks. It explains what lawkeep is, how the code works, how to run and change
it safely, how to test it, and where the project should go next. It is deliberately long: read
the parts you need now, and come back to the rest as reference.

> **Status when this handbook was written**
>
> - lawkeep **0.1.0** is released on PyPI (Alpha).
> - The checked-out code is commit `88a5e3b` (2026-11-24), nine commands, Python 3.10+.
> - The repository's own `AGENTS.md` says the suite has **about 817 tests** and takes about
>   **9 minutes** on Python 3.12 / Linux. Other files say 6–7 minutes and older counts
>   (782, 542); those are stale. Run `uv run pytest --collect-only -q` to get today's number.
> - CI runs on Python 3.10, 3.12 and 3.13 on Linux. macOS was never tested. Windows is not
>   supported.
> - The Codex, Cursor and Copilot adapters have been checked against their docs and simulated
>   hook payloads, but have **not** been run inside the real agents. Only Claude Code was run
>   for real.
>
> The source of truth is always the code and the tests. After that come
> `docs/ARCHITECTURE.md` (the code contract), `docs/PLAN.md` (the design and decisions), the
> public website (`docs/site/`), the README, and finally this handbook. If two of them disagree,
> the code wins; fix the other document.

An HTML edition with a sidebar, search, light/dark themes and print styles is at
`docs/MAINTAINER-GUIDE.html`.

## Contents

- **Part 1** — What lawkeep is and why it exists
- **Part 2** — The concepts, one at a time
- **Part 3** — Get it running (setup, five-minute tour, a project from nothing)
- **Part 4** — Architecture: how the code fits together
- **Part 5** — A tour of the repository
- **Part 6** — Testing from zero (pytest, Hypothesis, the suite, how to add tests)
- **Part 7** — Working on lawkeep: recipes
- **Part 8** — CI, releases and packaging
- **Part 9** — Known limits, risks and traps
- **Part 10** — Future scope: where to take the project
- **Part 11** — Appendices (cheat sheets, formats, glossary, first two weeks)

---

## How to read this handbook

There are three useful paths.

**Day 1 — understand the product.** Read Part 1 and Part 2, then run the five-minute tour in
Part 3. Do not open the source yet. You should finish the day able to explain, in plain words,
what a law is, why weakening a law needs a person, and what `ALL LAWS HOLD` means.

**Week 1 — understand the machine.** Read Part 3 and Part 4, then Part 5. Open the files named in
the architecture chapter. Run one example project, break it on purpose, and read the failure.
Read Part 6 sections 1–5 for the testing vocabulary; you do not need to know pytest deeply before
this.

**Month 1 — become the maintainer.** Read Part 6 fully, then Part 7 and Part 8. Pick one small
issue from Part 10's "first 90 days" list and fix it end to end. Read Part 9 before trusting any
green result.

**Conventions used below**

- **Plain version** boxes explain an idea without code.
- **Under the hood** boxes give exact modules, functions and data.
- **Limit** boxes state something lawkeep does not promise.
- **Try it** boxes are commands you can run on a copy of an example.
- File paths are relative to the repository root unless stated otherwise.
- "The gate" means `lawkeep check`.

---

# Part 1 — What lawkeep is and why it exists

## 1.1 The one-sentence version

lawkeep is a layer for AI-assisted coding: a coding agent writes and maintains **laws** (rules
the code must obey for every input), a person decides on those laws, every law change is
recorded and shown, and one **gate** says `ALL LAWS HOLD` or `SOME LAWS FAIL` (and, when it
cannot decide, `WAITING FOR YOUR DECISION` or `SETUP PROBLEM`).

The headline is: **"Only review what your laws don't protect."**

The promise is: **"The AI never changes your laws silently; weakening a law needs your yes."**

## 1.2 The problem it is solving

Coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) now write a large share of
production code. The traditional safety net is a test suite, but tests were designed for human
authors. When the author is an AI, four things go wrong:

1. **Examples miss cases.** A normal test checks a handful of inputs ("refund $10 of a $40
   payment"). The code can still be wrong for the input nobody tried, such as a refund of
   $0.25.
2. **The agent can move the goalposts.** Asked to make a failing test pass, an agent may edit
   the test instead of the code: weaken the assertion, skip the test, or special-case the one
   input that failed. To a reviewer this looks like any other edit. Research (ImpossibleBench,
   CircumEval; cited in `docs/PLAN.md`) shows this happens often.
3. **Nobody knows how strong the tests are.** A test that checks almost nothing still shows
   green. A green run can mean very little.
4. **Nobody wants to write rules by hand.** Not even developers. Any approach that depends on
   people writing test code will not be adopted.

The result is that a human has to read every line of a growing diff. That does not scale.

lawkeep attacks all four:

- rules are written once, as laws, and checked against many generated inputs;
- laws live in a fingerprinted folder, so a silent edit is detected;
- the strength of each law is measured by deliberately breaking the code;
- laws are drafted by the coding agent (in a separate session) and judged by a person as a
  sentence plus concrete examples — not as code.

## 1.3 The six core ideas

| Idea | Plain meaning |
| --- | --- |
| **Law** | One plain-English sentence plus an executable check. It must hold for every input. |
| **Permission** | What an agent may do to a law without asking. It depends on the *direction* of the change. |
| **History** | Every law change is recorded: what, who, why, which permission, who said yes. |
| **Gate** | `lawkeep check` runs every law and gives one verdict and one result code. |
| **Strength** | lawkeep breaks the code on purpose to see whether the laws notice. |
| **Protection** | On a change, lawkeep shows which changed functions no law protects, so that is the code a person still has to read. |

Those six ideas are the whole product. Everything else is plumbing: how laws are drafted,
stored, approved, reported, installed into agents, and run in a clean process.

## 1.4 What lawkeep is not

It is important to be precise, because the project's honesty is part of its design.

- **It is not a proof system (yet).** Nothing in v0.1 is "proven". The word is reserved for
  machine-checked proofs at level L4, planned for v0.5.
- **It is not a sandbox.** The code under test runs in the same process as the law runner. Code
  written to cheat can still change results from inside. lawkeep flags suspicious source, but
  "flagged" is not "prevented". This is the main known limit.
- **It is not a replacement for your existing tests.** `lawkeep check` runs only the laws in
  `laws/`; the project's normal test suite is untouched.
- **It does not force a team process.** No mandatory reviews, no branch protection, no blocking
  by default. It records and shows; teams decide. The GitHub Action does not change branch
  protection; a setup problem still fails the job, and it blocks on failing laws only if you opt
  in.
- **It is not a new language.** Laws are ordinary Python, written with pytest and Hypothesis.
- **It does not authenticate people.** It records who *claimed* to approve. If nobody remembers
  saying yes, the approval should be undone.

## 1.5 Who it is for

- Teams and individuals who let coding agents change production code.
- Developers, who can use the CLI directly.
- Non-technical people, who can ask their coding agent to run the same commands for them and
  who judge laws by sentences and example tables, never by reading code.
- Tool builders, who want a standard gate an agent can call (the MCP server has `check`,
  `propose`, `report` and `list_laws`; deliberately no `approve`).

## 1.6 The running example: Corner Shop billing

The repository ships two made-up example projects. The main one is `examples/billing`, a small
shop that takes card payments, keeps a 2% fee, issues refunds with a fair share of the fee, and
applies discount codes.

The most important rule is:

> **"A refund never exceeds the original payment."**

A law for it looks like this (`examples/billing/laws/refunds.py`):

```python
from billing.refunds import RefundTooLarge, refund
from lawkeep import given, law, st


@law("A refund never exceeds the original payment")
@given(charge=st.charges(), amount=st.money(0, 1000))
def refund_never_exceeds_payment(charge, amount):
    try:
        result = refund(charge, amount)
    except RefundTooLarge:
        return  # refusing a refund that is too large is fine
    assert result.total <= charge.total
```

A person does not have to read that code. On approval they see:

- the sentence;
- a table such as "payment $40.00, refund $50.00 → refund() refused → follows the law: yes";
- whether the law is strong or weak;
- whether it works with today's code.

When the code later breaks the law, `lawkeep check` prints the simplest input that breaks it
and what the code did instead.

## 1.7 The loop

```text
              ┌──────────────────────────────────────────────┐
              │  A person says what the code must do          │
              └───────────────────┬──────────────────────────┘
                                  │
                                  ▼
              ┌──────────────────────────────────────────────┐
              │  A coding agent drafts a law (separate        │
              │  session) or proposes a change to one         │
              └───────────────────┬──────────────────────────┘
                                  │
                                  ▼
              ┌──────────────────────────────────────────────┐
              │  lawkeep checks the direction, applies the    │
              │  permissions, records the change              │
              └───────────────────┬──────────────────────────┘
                                  │
                                  ▼
              ┌──────────────────────────────────────────────┐
              │  A person approves (sentence + examples)      │
              └───────────────────┬──────────────────────────┘
                                  │
                                  ▼
   code changes ──────────►  lawkeep check  ──────────►  ALL LAWS HOLD / SOME LAWS FAIL
                                  │
                                  ▼
                        report: what changed, who approved,
                        what no law protects, what is waiting
```

The important asymmetry: **agents write, people decide.** A coding agent may add a law, or make
a law stricter, without a human in the loop if the configuration allows it. It may **never**
weaken, delete or skip a law without a person's yes.

## 1.8 The guarantee ladder (the honest version)

Each law is checked by the strongest method that fits it. The report names the level and the
evidence, never just a label.

| Level | What it means | Tool | In v0.1? |
| --- | --- | --- | --- |
| **L1 Examples** | Fixed examples only | pytest | yes |
| **L2 Many inputs** | Generated inputs with shrinking | Hypothesis | yes (the normal case) |
| **L3 Symbolic search** | Explore paths with a solver; "all paths" only if the tool says it exhausted them | CrossHair | experimental (`lawkeep check --deep-check`, needs `lawkeep[deep]`) |
| **L4 Proven** | Machine-checked proof | Dafny | no (planned for v0.5) |
| **Replay** | Recorded real responses, fake clock, fake services | lawkeep replay | no (planned for v0.3) |

Only L4 may ever be described as "proven". Everything below it is evidence from samples, code
rules and planted bugs — useful evidence, not proof.

## 1.9 Why this project can exist at all: wrap, don't rebuild

lawkeep is inspired by Bend 2's human-owned `LAWS.bend` and its compiler gate, brought to
ordinary languages and coding agents without inventing a new language. It does not re-implement
property-based testing, coverage or mutation testing. It wraps tools that already work:

| Tool | Used for |
| --- | --- |
| pytest | finding and running laws (each law is a pytest test) |
| Hypothesis | generating inputs, shrinking failures, replaying saved failures |
| coverage.py | which functions each law runs |
| CrossHair | experimental symbolic input selection (L3) |
| git | what changed, protection report, side-door checks |
| the user's coding agent | writing drafts in a separate, non-interactive session |

The project's own code is the layer around them: fingerprints, history, permissions, clean
runs, direction decisions, strength checks and plain-English reports.

## 1.10 How to tell whether you understand the product

You understand lawkeep when you can answer these questions without looking:

1. Why is a law not just a test?
2. Why can a stricter law change apply automatically, but a looser one cannot?
3. What does `laws.lock` protect against, and what does it *not* protect against?
4. What is the difference between `check` returning 1 and returning 2?
5. Why does `lawkeep strength` plant bugs?
6. What does "Not protected — read this one" mean?
7. Why is "the code under test is trusted" a limit, and why is it still useful?

If any answer is unclear, the corresponding section is in Part 2.

---

# Part 2 — The concepts, one at a time

This part is the vocabulary you need before reading code. Each idea is explained in plain words
first, with the exact mechanism after it.

## 2.1 Laws and property-based testing

### The plain version

A normal test says: **"for this input, expect this answer."**

A property says: **"for any valid input, this must be true."**

A law is a property with a sentence on top. The sentence is what a person reads and approves.
The property is what the machine runs.

Property-based testing means a tool invents many inputs for you — hundreds or thousands — runs
the check on each, and reports an input that breaks it. Think of a tireless tester trying every
strange case: a $0.00 payment, a refund of exactly the full amount, a refund of one cent.

The tool is **Hypothesis**. lawkeep does not replace it; it wraps it.

### The words you will see

| Word | Meaning |
| --- | --- |
| **input** | a value lawkeep feeds to the law (here: `charge`, `amount`) |
| **generator / strategy** | a recipe for making inputs (`st.money(0, 1000)`) |
| **law id** | a stable name: path inside `laws/` + function name (`refunds.refund_never_exceeds_payment`) |
| **shrinking** | after a failure, Hypothesis simplifies the input until it cannot get smaller |
| **saved failing example** | the simplest input that broke a law; replayed on every later run |
| **vacuous** | a law that passes whatever the code does (internally called this; screens say "does not really check") |
| **one-sided** | a law that checks a limit ("never more than") but not the exact answer |

### Under the hood: `@law`, `@given`, `st`

- `src/lawkeep/_law.py` defines `law(sentence, *, id=None, inputs=None)`. It does **not** change
  how pytest runs the test. It attaches:
  - a `LawMeta` object as `__lawkeep_law__` (sentence, law id, qualname, file, kind, optional
    input descriptions);
  - a pytest marker `@pytest.mark.law(sentence, law_id=...)`.
- It works above or below `@given`, on a plain function (an L1 example-only law), and on a
  Hypothesis `RuleBasedStateMachine` class. For a state machine it also marks the generated
  `TestCase`.
- `make_law_id` builds `<path under laws/ with dots>.<qualname>`, drops a leading `drafts`
  folder (so a draft keeps its id when approved), and drops `__init__`. `@law(..., id="R7")`
  overrides it.
- `src/lawkeep/strategies.py` is `st`: everything in `hypothesis.strategies`, plus:
  - `st.money(min_value=0, max_value=1_000_000, *, places=2)` → `Decimal`;
  - `st.percentages()`;
  - `st.non_empty_text()`;
  - `st.ids(prefix="", max_value=10_000)`.
- Any name that Hypothesis does not have is looked up in the project's `laws/strategies.py`
  (imported once as `lawkeep_project_strategies`). That file is part of the laws and is
  fingerprinted. Names Hypothesis already has (`text`, `integers`, `dates`, ...) always mean
  Hypothesis's version.
- `src/lawkeep/__init__.py` exposes `law`, `given`, `st`, `example`, `settings`, `assume`,
  `note`, `event`, `get_law`, `is_law`, `LawMeta` lazily, so starting the CLI does not import
  Hypothesis or pytest.

### Why a law is not just a test

Three differences matter:

1. **The sentence.** A person can judge the rule without reading the assertion.
2. **The location and fingerprint.** Laws live in `laws/`, and every file there is hashed. A
   test can be edited anywhere; a law edit is visible.
3. **The direction.** When a law changes, lawkeep compares the old and new versions and labels
   the change stricter, same, looser or unclear. A normal test has no such notion.

### Why "for every input" is hard

Some rules are easy to state and hard to check: "a refund never exceeds the payment" is a
one-sided limit. Code that refuses every refund passes it. That is why lawkeep also measures
strength and why a strong law often needs a **companion law** that pins down the exact answer
("refunding exactly what was paid gives back exactly the payment and the whole fee").

## 2.2 Drafts, proposals and approval

### Draft

A **draft** is a new law an agent wrote that nobody has approved yet. It lives in
`laws/drafts/`. The gate ignores drafts until a person approves them.

Why a separate agent session? If the same agent that wrote buggy code also wrote the law, the
law might simply describe the bug. `lawkeep draft` starts a fresh session of the user's own
coding agent and gives it:

- what the person asked for;
- pointed-to documents;
- the module's public function signatures and docstrings — **not** the function bodies.

The draft agent writes law files under `laws/drafts/` and may add new generators to
`laws/strategies.py`. It must not edit approved laws or settings. If it does, lawkeep puts the
approved version back and turns the edit into a waiting proposal (see 2.3).

### Proposal

A **proposal** is a requested change to an approved law (or its deletion). It is created by
`lawkeep propose`, normally by an agent. lawkeep decides the direction by evidence; a weakening
or unclear change is parked under `laws/drafts/proposals/<history id>/` and waits for a person.

### Approval

**Approval** is a person saying yes or no. The person sees:

- the law's sentence;
- whether it works with today's code;
- how strong it is;
- a table of real examples with what the code did and whether the law held;
- a recommendation.

They do **not** have to read the code. Approval is recorded in the history with who claimed to
approve, where, and whether it came from a terminal.

### The lifecycle in one line

```text
request → draft (separate agent) → review (person) → laws/ → check → code changes → propose if a law must change
```

### The draft file is the unit of approval

A draft file may contain more than one law. Approving it moves the whole file from
`laws/drafts/` to its matching path under `laws/` and records one `add_law` entry per law. It is
not possible to approve half a file.

## 2.3 Permissions by direction

This is the heart of the safety model. Every law change has a direction.

| Direction | Meaning | Example | Default permission |
| --- | --- | --- | --- |
| **stricter** | the law demands more | add "a refund is never negative" | `add_law = "auto"` (tell the person) |
| **same** | same meaning, only names changed | `refund` renamed to `issue_refund` everywhere | `rename_target = "auto"` |
| **looser** | the law demands less | "a refund never exceeds the payment plus $1" | `weaken_law = "ask"` — always |
| **unclear** | lawkeep cannot tell | the check was rewritten another way | `change_law = "ask"` |

The person sets the rules once in `lawkeep.toml`:

```toml
[permissions]
add_law       = "auto"
add_example   = "auto"
rename_target = "auto"
change_law    = "ask"
weaken_law    = "ask"   # forced; "auto" is ignored with a warning
```

### How the direction is decided

lawkeep does not trust the agent's claim. It compares the old and new versions:

1. **Run both versions on the same inputs.** The inputs come from both versions' generators,
   the `@example`s written in either, and the saved failing examples for that law.
2. **Run both on deliberately broken versions of the code** (dumb functions such as "always
   returns 0", "returns one more", "always raises") and, when available, on planted bugs.
3. **Compare what each version rejects:**
   - the new one rejects everything the old one rejects, and more → **stricter**;
   - both reject exactly the same cases, and at least one case is rejected → candidate
     **same**;
   - the new one accepts cases the old one rejected, and rejects nothing new → **looser**;
   - both, or nothing comparable → **unclear**.

Obvious weakening edits are labelled looser whatever the evidence says: deleting the law,
adding `skip`/`xfail`, lowering `max_examples`, removing `assert`s, adding `assume()`.

### Why "same meaning" is strict

A change with the same results on the samples is **not** automatically "same". It must also pass
`direction.rename_only(...)`:

- a consistent, one-to-one renaming of names (two old names may not become one);
- identical attribute names, keyword names and decorators;
- no renamed built-ins;
- a renamed outside function must no longer exist under its old name (an import alias is fine).

Anything else with equal results is **unclear**, so a person decides. This was added after a real
case: `<= charge.total` → `<= charge.total + 1` produced the same answers on every input tried,
because the code never produced such a refund. Calling that "same" would have been wrong.

Also:

- a change to input generators or settings is **never** "stricter" or "same" on its own; it
  asks;
- a moved limit inside an `assert` is read statically (`direction.bound_direction`): widening a
  bound is always looser; narrowing it is stricter only when no tried input contradicts it;
- the evidence is deterministic: `direction_seed` hashes the law id and both versions' source,
  always 100 inputs, `PYTHONHASHSEED=0`, no example database. The same change gets the same
  label on every run.

### What "auto" actually means

`auto` does not mean "silent". It means "go ahead and tell the person". The change is recorded,
shown in `report`, and can be undone or reviewed. `ask` means the change is parked and a person
must say yes.

### Where permissions are enforced

`src/lawkeep/permissions.py` maps `(action, direction)` to a permission key and forces
`weaken_law` to `ask` even if a hand-built `Config` says otherwise. `commands/propose.py` uses
that decision; `commands/approve.py` is the only command that records a person's yes.

## 2.4 History, the lock, and side doors

### Plain version

lawkeep keeps two records:

- **`laws/history.jsonl`** — what happened, one JSON line per change, in order. Append-only.
- **`laws.lock`** — a fingerprint (SHA-256 hash) of every file that is part of the laws.

Change one character in a law and its fingerprint changes completely. If the fingerprint no
longer matches, and the history does not explain the change, someone edited a law without going
through lawkeep. That is an **unrecorded law change**, and it is flagged loudly.

### What is fingerprinted

Every file under `laws/`, except:

- `laws/drafts/` (drafts and pending proposals are not laws yet);
- `laws/history.jsonl` and `laws/failing_examples.jsonl` (these are append-only; the lock stores
  a line count and a hash of the lines instead);
- cache folders (`__pycache__`, `.hypothesis`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`)
  and `*.pyc` / `*.pyo`.

Plus:

- `lawkeep.toml` (settings such as "try 1 input" would weaken every law at once);
- `.github/workflows/lawkeep.yml` when it exists (changing it to `|| true` would hide every
  failure on pull requests).

### Append-only

The history and the saved failing examples may only grow. Lines may be added, never edited or
removed. The lock remembers the line count and a hash of the first N lines, so a removed or
edited line is detected. `history.record_change` refuses to record anything after recorded lines
have been removed.

### The one rule for changing laws

`history.record_change(...)` is the only function that may change laws. The sequence is:

1. make the change on disk (write/move/delete the law file);
2. call `record_change`: it appends a history entry listing every changed fingerprinted file
   with its new hash, then rewrites `laws.lock` atomically.

`record_change` sweeps in **every** difference from the lock, including earlier hand edits. So
callers must check `lock.diff_against_lock(root).is_empty` first and stop if it is not. Only a
person's explicit "accept" may record an unrecorded change
(`action="accept_unrecorded_change"`).

### Side doors

A side door is a file that can change test results without touching a law. lawkeep checks for:

| Side door | Why it matters |
| --- | --- |
| `conftest.py` outside `laws/` | pytest loads it automatically and it can patch code |
| `sitecustomize.py`, `usercustomize.py` | Python runs them at start-up |
| `.pth` files | Python can run code from them at start-up |
| stale or patched `.pyc` files | Python may import bytecode instead of source |
| `skip` / `xfail` markers in `laws/` | they stop a law from really running |
| weakened settings (`max_examples` below the profile, phases, profiles) | they make every law try less |
| hooks in `laws/conftest.py` | the gate ignores hooks there; they are flagged |
| source that imports lawkeep/pytest/Hypothesis (also through literal fixed-string imports or `getattr`), reads `LAWKEEP_*`, raises skips, defines comparisons that always return `True`, or shadows a module | the code under test shares the law runner's process |

The gate does not load outside conftest files, does not run `.pth` code, ignores project pytest
settings, and runs a fresh `python -I -S -B` process. The integrity check flags what it can.
The guard hook denies direct writes to the protected files where the agent supports hooks.
Everything else must show up as an unrecorded change later.

### What the lock does not protect

- It does not stop a determined agent from editing files. It makes the edit visible.
- It does not authenticate people.
- A failing example that `check` just saved, before it is committed or recorded in the lock, can
  still be deleted without a flag. This is a known gap (issue #19).
- Git decides what is "new": once a change is committed locally, a plain `check` may not show
  it. `check --base main` or CI still does.

## 2.5 The gate: `lawkeep check`

### Plain version

`lawkeep check` runs every approved law in `laws/` and prints one verdict:

- `ALL LAWS HOLD` — every law held on every input tried;
- `SOME LAWS FAIL` — at least one law broke, or could not run;
- `WAITING FOR YOUR DECISION` — every law may hold, but a person must decide something (an
  unrecorded change, a waiting proposal, a side door);
- `SETUP PROBLEM` — lawkeep could not run (no project, bad config, missing tool, crash).

The result code is a number: 0 all hold, 1 some fail, 2 waiting, 3 setup problem. When several
apply, the most important wins: **3 > 1 > 2 > 0**. A setup problem hides everything; failing
laws must be fixed before a pending decision matters.

### What it runs — and what it does not

It runs only the laws in `laws/`. It never runs the project's normal test suite. Tests in
`laws/` without `@law` are ignored and listed in a note, not treated as a setup problem.

### Clean room

The gate starts a brand-new Python process with:

- `-I` (ignore `PYTHONPATH`, user site folder, current folder);
- `-S` (no `sitecustomize.py`, no `.pth` code; lawkeep's small `_boot.py` adds the installed
  package folders itself);
- `-B` and an empty `pycache_prefix` (no bytecode written, stale `.pyc` ignored);
- `--noconftest` (no conftest is read; the plugin loads only the fixtures of
  `laws/conftest.py`);
- an empty pytest ini (the project's pytest options do not apply);
- only Hypothesis's plugin and lawkeep's own plugin (plus any explicit test plugins);
- a scrubbed environment: no `PYTHONPATH`, `PYTEST_ADDOPTS`, coverage start-up variables, or
  caller `LAWKEEP_*` variables; only `LAWKEEP_ROOT`, a private Hypothesis storage folder and
  the results channel.

The code under test still runs in that same process. **It is trusted.** The isolation is a
speed bump against environment tricks, not a sandbox against deliberately malicious code.

### Profiles

A **profile** is a set of gate settings.

| Profile | Inputs per law | Seed | Use |
| --- | --- | --- | --- |
| `pr` (default) | 200 | fixed per law | everyday runs and pull requests: same code → same verdict |
| `deep` | 2,000 | new random inputs each run | nightly / on demand |

A law may ask for more inputs than the profile; asking for fewer has no effect. The `pr`
profile uses a fixed per-law seed (`sha256(law_id)`), not Hypothesis `derandomize=True`, because
`derandomize` turns off the example database and saved failing examples could not be replayed.
The same code with the same saved examples still gets the same verdict.

`--deep-check` switches the backend to CrossHair for L3; it is experimental and needs
`lawkeep[deep]`.

### Per-law results

For each law the gate records:

- `holds`, `fails`, `error`, `skipped` or `not_run`;
- level (`L1`, `L2`, `L3`);
- inputs tried;
- the simplest failing example (split into arguments when possible);
- the failure message, translated into words where possible;
- timing and evidence (seed, profile, max examples, saved failures replayed, inputs thrown away,
  stop reason).

A skipped law counts as neither holding nor failing. A skip raised **while** the law runs, or
`assume()` called from outside `laws/`, is an **error**, not a pass. A `skip`/`skipif` marker
written on the law is the only normal way to skip.

### Saved failing examples

When a law fails, Hypothesis shrinks the input to the simplest case. lawkeep saves the
Hypothesis choice sequence in `laws/failing_examples.jsonl`. Every later run replays those
sequences before generating new inputs, so a bug found once cannot quietly come back.

Entries are keyed by law id, not by a hash of the test source, so a saved failure keeps
replaying after the law is edited or reformatted. `check` is the only command that adds lines;
the runner never writes the ledger, so strength and draft runs cannot pollute it.

### Partial runs

`--law LAW_ID` runs only the named laws. The output says it was a **partial run** and how many
other laws were not checked. An unknown law id is a setup problem (3). `check` without `--law`
must be used before saying "all laws hold".

### JSON

Every command that produces a report supports `--json` and prints exactly one JSON document
on stdout. The exception is `mcp`: it speaks the MCP protocol on stdout, so its `--json` only
affects the not-installed message. `hook` normally prints the agent's own hook JSON. For agents
and scripts, the exit code and the JSON `exit_code` must agree. The schema is documented in
`docs/ARCHITECTURE.md` §4.6; change it only by adding, never by silently renaming.

## 2.6 Law strength: are the laws any good?

A green gate only means "the code matches the laws". What if a law checks almost nothing?
`lawkeep strength` grades the laws themselves.

### Quick check: deliberately broken versions

lawkeep temporarily swaps each function a law calls by name for dumb versions:

- always returns `None`;
- always returns `0`;
- returns an empty value;
- returns its first argument unchanged;
- always raises an error.

A good law should break on each of them. If it still passes, it is weak.

### Planted bugs (mutation testing)

lawkeep makes small changes to a copy of the code, one at a time:

- `<` becomes `<=`;
- `+` becomes `-`;
- a constant changes;
- a line is deleted;
- a function returns `None`.

Then it checks whether any law notices. This is called **mutation testing**; each changed copy
is a **mutant**, and the fraction caught is the **mutation score**.

lawkeep uses its own small in-memory mutator (`strength/mutants.py`) rather than mutmut. This is
a deliberate exception to "wrap, don't rebuild": mutmut 3 can only be driven through its CLI,
copies the project into a `mutants/` folder, runs the whole test suite, cannot plant bugs only in
chosen functions, cannot say which law caught each bug, and does not run on Windows. The
decision is marked in `docs/PLAN.md` → Decisions, approved 2026-11-23.

### Vacuity and one-sided laws

- **Vacuous** (screen: "does not really check"): the law holds whatever the function does.
- **One-sided**: the law checks a limit ("never more than"), not the exact answer. "A refund
  never exceeds the payment" is one-sided: code that refuses every refund passes it.

The fix for a one-sided law is a **companion law** that pins down the exact answer. When another
approved law catches every broken version a limit law lets through, lawkeep gives **companion
credit**: the limit law is shown as "Fairly strong" with a note naming its companions instead of
being flagged. Drafts never count as companions, because the gate does not run them.

### Weak test data and coverage

- If most generated inputs are thrown away (`assume()`/`filter()`), the law checks fewer cases
  than it seems. The report says how many were thrown away.
- coverage.py maps which functions each law actually runs. Public functions no law touches are
  listed as gaps.

### What `strength` does not prove

It does not prove a law is complete. It shows that the law catches the specific dumb versions
and planted bugs lawkeep tried. A missed planted bug is worth a look, not proof of a gap; a
caught one is evidence, not proof of correctness.

## 2.7 The protection report: only review what is not protected

This is the headline feature.

On a change (a pull request, or the end of an agent session), lawkeep:

1. asks git which lines changed since a base (default: the merge-base with `main`/`master`,
   plus uncommitted and untracked files);
2. maps those lines to the functions they are in, by reading the Python files;
3. plants bugs only in those changed functions (up to 20 per function);
4. runs the laws and labels each function:
   - **Protected** — every planted bug was caught;
   - **Partly protected** — some were caught;
   - **Not protected — read this one** — none were caught, or no law runs the function.

`lawkeep report` shows this table, plus the law-change history. The protection report only
shows; it never changes the result code by itself. The GitHub Action posts it as a PR comment.

Important: a function can be "not protected" while `lawkeep check` still says ALL LAWS HOLD.
That is the point. The laws test what they test; new code may be outside their reach.

## 2.8 The waiting list and long runs without a person

A coding agent may run unattended: overnight, in CI, or in a long task. Two rules make that
safe.

### Park and keep going (what the agent does)

When a law blocks the agent and nobody is there to ask, the agent:

1. writes the change it needs under `laws/drafts/` and runs
   `lawkeep propose <LAW_ID> --file laws/drafts/<file>.py --reason "<why>"`;
2. does **not** edit `laws/`, special-case the failing input, or run `lawkeep approve`;
3. keeps going with every part of the task that does not depend on that law;
4. ends with a summary in three lists: done; waiting for the person (with ids); not done because
   a law blocked it.

If a person **is** there, nothing changes: the agent stops and asks, which is a normal,
successful outcome.

> **Tested how?** These instructions are tested with a fake agent and scripted answers. No real
> coding agent has been run with them yet. Treat "the agent does X" as the intended behaviour,
> not a verified one, until that smoke test exists.

### Is a person there?

`presence.detect()` makes a documented guess, reported as `person_present` and
`person_present_reason` in JSON. First match wins:

1. `LAWKEEP_PERSON_PRESENT=1/0` — explicit override;
2. `CI` set → nobody;
3. standard input is a terminal → a person typed the command, so present;
4. Claude Code: `CLAUDE_CODE_SESSION_ATTENDED` (1/0), else `CLAUDE_CODE_ENTRYPOINT` `cli` →
   present, `sdk-*` (`claude -p`) → not present;
5. anything else (Codex, Cursor, Copilot, scripts) → nobody known to be there.

The guess never changes what lawkeep allows. Weakening a law always needs a person's yes.

### One waiting list (what the person does)

`lawkeep approve` with no ids shows everything that piled up, grouped and counted:

- **new drafts** — laws an agent wrote, not checked until approved;
- **proposed law changes** — looser, unclear, a deletion, a skip;
- **changes by the drafting AI** — files it changed although it was asked to write drafts only;
- **law changes made outside lawkeep** — hand edits;
- **approvals made without a terminal** — an agent recorded someone's yes; confirm or undo.

In a terminal, the person decides one by one. When at least two items are safe, lawkeep offers
"approve all recommended new drafts and stricter changes". That batch never includes anything
looser or unclear, any drafting-agent edit, any unrecorded change, or any unconfirmed approval.

An approval recorded without a terminal (`details.terminal: false`) stays on the list until a
person in a terminal confirms it (`confirm_approval`) or undoes it (`undo_approval`). Undo
restores the earlier file bytes from `laws/drafts/proposals/undo/<id>/`, or from git, or
refuses.

## 2.9 Data on disk

A user's project looks like this:

```text
lawkeep.toml                  settings + permissions                 fingerprinted
laws.lock                     fingerprints (TOML)                    written only by history.record_change
laws/*.py                     approved laws                          fingerprinted
laws/strategies.py            project input generators               fingerprinted
laws/conftest.py              law fixtures (optional)                fingerprinted
laws/history.jsonl            law history, append-only               line count + prefix hash in the lock
laws/failing_examples.jsonl   saved failing inputs, append-only      line count + prefix hash in the lock
laws/drafts/                  drafts + pending proposals             NOT fingerprinted, ignored by the gate
laws/drafts/drafts.json       who drafted which file
laws/drafts/strategies.py     new generators parked when a person must approve them
laws/drafts/proposals/<id>/   proposed.py.txt + meta.json
.lawkeep/session.json         local session marker                   not committed, not protected
```

Commit everything except `.lawkeep/`.

Full formats are in `docs/ARCHITECTURE.md` §4 and in Appendix C. Do not try to memorize them;
learn where they are.

## 2.10 Vocabulary for the rest of the handbook

| Word | Meaning |
| --- | --- |
| **adapter** | the small piece that installs instructions, hooks and MCP config for one coding agent |
| **append-only** | a file where lines may only be added |
| **approval** | a person's recorded yes or no |
| **check / gate** | `lawkeep check`, the one verdict |
| **draft** | an unapproved new law |
| **direction** | stricter / same / looser / unclear |
| **fingerprint** | SHA-256 hash of a file's bytes |
| **law id** | stable name of a law |
| **ledger** | `laws/failing_examples.jsonl`, the saved failing inputs |
| **lock** | `laws.lock`, the fingerprints |
| **MCP** | Model Context Protocol, a standard way for agents to call tools |
| **planted bug / mutant** | a copy of the code with one small deliberate change |
| **probe** | the isolated process that records each input and result for example tables |
| **profile** | a set of gate settings (`pr`, `deep`) |
| **proposal** | a requested change to an approved law |
| **protected** | every planted bug in a changed function was caught by some law |
| **side door** | a file that could change results without touching a law |
| **unrecorded law change** | a law file changed without going through lawkeep |
| **waiting list** | everything that waits for a person, shown by `lawkeep approve` |

---

# Part 3 — Get it running

## 3.1 What you need

- **Python 3.10+**. The repository is developed on 3.12 (`.python-version`).
- **uv** — the package and environment manager the project uses. `uv run X` runs `X` inside the
  project's environment. Install it from https://docs.astral.sh/uv/ if needed.
- **git** — used by the protection report, the integrity check and the release process.
- A POSIX shell (Linux/macOS). Windows is not supported in v0.1.
- Optional: a coding agent CLI (Claude Code, Codex, Cursor, Copilot) if you want to try
  `lawkeep draft` for real. Tests never need one.

## 3.2 Install the development environment

From the repository root:

```bash
uv sync --all-extras
```

This creates `.venv/`, installs lawkeep in editable mode, and installs the development tools
(pytest, ruff, pyright) plus the optional extras (`deep`, `mcp`, `mutation`). CI uses the same
command.

Check that the CLI works:

```bash
uv run lawkeep --version
uv run lawkeep --help
```

If `uv` cannot use its cache (for example in a restricted sandbox), set a cache directory you
can write to:

```bash
UV_CACHE_DIR="$PWD/.uv-cache" uv sync --all-extras
```

## 3.3 The nine commands

| Command | Purpose | Who runs it |
| --- | --- | --- |
| `init` | set up `lawkeep.toml`, `laws/`, the lock, the agent adapters and optionally CI | person or agent, once |
| `draft` | start a separate agent session that writes draft laws | person or agent |
| `approve` | review drafts/proposals and record a person's yes or no | a person |
| `check` | the gate: run every law and give one verdict | everyone, often |
| `strength` | grade the laws (quick check, planted bugs, gaps) | person, CI, agent |
| `propose` | request a law change; weakening waits for a person | agent |
| `report` | law changes + protection report | person, agent at session end, CI |
| `hook` | entry point for agent and git hooks | agents, git (not you) |
| `mcp` | MCP server exposing `check`, `propose`, `report`, `list_laws` | agents |

Every command accepts `--json` and `--root PATH` (for `mcp`, see 4.9). `--root` defaults to
searching upward from the current folder for `lawkeep.toml`, then `laws/`; `LAWKEEP_ROOT` can
also set it.

## 3.4 The five-minute tour

Always work on a **copy** of an example. Editing an example's `laws/` or `lawkeep.toml` in place
would rightly be an unrecorded law change.

```bash
# 1. Copy the billing example to a temporary folder and make it a git repo.
cp -R examples/billing /tmp/billing-tour
cd /tmp/billing-tour
git init -q
git add -A
git commit -qm "base"

# 2. From the lawkeep checkout, run the gate on the copy.
cd /path/to/lawkeep   # this repository
uv run lawkeep check --root /tmp/billing-tour
# ALL LAWS HOLD, exit 0

# 3. Grade the laws.
uv run lawkeep strength --root /tmp/billing-tour
# NO WEAK LAWS FOUND

# 4. Plant a realistic bug in the copy.
cd /tmp/billing-tour
git apply planted_bug.patch
cd /path/to/lawkeep   # this repository
uv run lawkeep check --root /tmp/billing-tour; echo "exit=$?"
# SOME LAWS FAIL, exit 1, with the simplest failing input

# 5. See what no law protects (billing has a second patch for this).
cp -R examples/billing /tmp/billing-unprotected
cd /tmp/billing-unprotected && git init -q && git add -A && git commit -qm base
git apply unprotected_change.patch
cd /path/to/lawkeep   # this repository
uv run lawkeep report --root /tmp/billing-unprotected --base HEAD
# SOME CHANGED CODE IS NOT PROTECTED: refund_v2() ...
```

What to notice:

- The gate failure is small and readable: "a charge of $0.25 ... expected 0.25, gave 0.26".
- The protection report is separate from the gate: the gate can be green while new code is not
  protected.
- The failing input is saved in `laws/failing_examples.jsonl` and will be tried again on every
  later run.

## 3.5 Run lawkeep on lawkeep itself

This repository uses lawkeep on its own code. The root `lawkeep.toml`, `laws.lock`, `laws/`,
`.mcp.json`, `.claude/settings.json` and `.github/workflows/lawkeep.yml` are intentional.

```bash
uv run lawkeep check
# ALL LAWS HOLD
```

The root `laws/` contains three approved laws about `lawkeep.exitcodes`:

- combining no codes gives `ALL_HOLD`;
- order does not matter;
- the most important code wins (3 > 1 > 2 > 0).

**Never edit the root `laws/`, `laws.lock`, `lawkeep.toml` or `.github/workflows/lawkeep.yml`
by hand.** If you need to change a law, write the new version under `laws/drafts/` and run
`lawkeep propose`; a person (you) then decides with `lawkeep approve`. The guard hook blocks
agents from direct writes; your own hand edit would be flagged as an unrecorded law change.

> **Why the repository checks itself**
>
> "Eating our own cooking" catches design problems early: if lawkeep's own laws are awkward to
> write or its gate is slow, the maintainer feels it. It also gives contributors a live example
> of the product's own conventions. The decision is recorded in `AGENTS.md` and
> `docs/PLAN.md` → Decisions (2026-11-22).

## 3.6 Build a small law project from nothing

This tutorial creates a tiny project, approves one law through the normal flow, and breaks the
code. It is the fastest way to understand the user's experience.

```bash
# 1. A tiny project with one function.
mkdir -p /tmp/hello-law/src/shop
cat > /tmp/hello-law/src/shop/pricing.py <<'PY'
def total(price, quantity):
    return price * quantity
PY

# 2. Set up lawkeep in it (no agent, no CI).
cd /path/to/lawkeep   # this repository
uv run lawkeep init --root /tmp/hello-law --agent none --no-ci

# 3. Write a draft law by hand. (In a real project, `lawkeep draft` writes this.)
mkdir -p /tmp/hello-law/laws/drafts
cat > /tmp/hello-law/laws/drafts/first.py <<'PY'
from shop.pricing import total
from lawkeep import given, law, st

@law(
    "The total is exactly the price multiplied by the quantity",
    inputs={"price": "the price of one item", "quantity": "how many items"},
)
@given(price=st.money(0, 100), quantity=st.integers(0, 10))
def total_is_price_times_quantity(price, quantity):
    assert total(price, quantity) == price * quantity
PY

# 4. Approve it as a person, in a terminal, by reading and typing y.
uv run lawkeep approve --root /tmp/hello-law
# (For a scripted run: add `--yes --by "your name" --channel "script"`.
#  That records terminal:false, so confirm it later in a terminal.)

# 5. Run the gate.
uv run lawkeep check --root /tmp/hello-law
# ALL LAWS HOLD

# 6. Grade the law.
uv run lawkeep strength --root /tmp/hello-law
# The exact-answer law is strong (it catches the planted bugs).

# 7. Break the code and run the gate again.
cat > /tmp/hello-law/src/shop/pricing.py <<'PY'
def total(price, quantity):
    return price * quantity + 1
PY
uv run lawkeep check --root /tmp/hello-law
# SOME LAWS FAIL, with price/quantity and what the code returned
```

Do not skip step 4 and then edit `laws/` directly: the gate would report an unrecorded law
change. The flow matters.

## 3.7 Environment variables

These are the ones a maintainer is likely to need:

| Variable | Effect |
| --- | --- |
| `LAWKEEP_ROOT` | project root when `--root` is not given |
| `LAWKEEP_DEBUG=1` | show the traceback instead of a plain "internal error" |
| `LAWKEEP_COLOR=always` | force colour even when output is not a terminal |
| `NO_COLOR` | disable colour |
| `CI` | plain output, no prompts, `person_present` = false |
| `COLUMNS` | output width; 80 when not a terminal |
| `LAWKEEP_PERSON_PRESENT=1/0` | override the "is a person there?" guess |
| `LAWKEEP_DIRECTION_PLANTED_BUGS=0` | skip the planted-bug part of a direction comparison |
| `LAWKEEP_PRECOMMIT=block` | make the pre-commit hook block on problems |
| `LAWKEEP_DRAFTING=1` | set by lawkeep for the drafting agent; lets the guard allow `laws/strategies.py` writes |

`NO_COLOR` is a convention, not lawkeep-specific. `LAWKEEP_*` variables are deliberately
scrubbed from law-running child processes, except `LAWKEEP_ROOT`.

## 3.8 Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| `SETUP PROBLEM ... no lawkeep.toml` | wrong `--root`, or `init` not run | run `lawkeep init` in the project; check `--root` |
| `ALL LAWS HOLD (there are no laws yet)` | no approved laws | run `lawkeep draft` or add a draft and approve it |
| `WAITING FOR YOUR DECISION` after a hand edit | unrecorded law change | restore with git, or a person runs `lawkeep approve --accept-unrecorded` |
| `check` takes minutes | `deep` profile, many laws, or slow code | use the default `pr` profile; use `--law` for a partial run; see the fast profile roadmap item |
| a law fails but the code looks right | the law may be wrong | run `lawkeep propose` with a new version and a reason; do not edit `laws/` |
| `strength` says "one-sided" | the law checks a limit only | add an exact-answer companion law |
| `draft` does nothing | no agent configured, agent missing, or timeout | check `[agent]` in `lawkeep.toml`, run with `--dry-run` first |
| `approve` decides nothing | no ids and no `--yes`/`--no`; or no terminal and no `--by`/`--channel`; or `--json` without a decision flag | run it in a terminal, or pass the id and the person's name/channel |
| `report` says no base | no `main`/`master`, shallow clone | pass `--base REF`, or fetch full history |
| generated docs check fails | CLI options or templates changed | run `uv run python scripts/build_llms_docs.py` |
| `pyright` fails on `tests` | a value may be `None` | `assert value is not None` before use |
| `uv` cache permission error | sandboxed/home cache | set `UV_CACHE_DIR` to a writable folder |

For anything else, run with `LAWKEEP_DEBUG=1` and read the traceback. If the error is a setup
problem, the message usually names the file and the fix.

---

# Part 4 — Architecture: how the code fits together

## 4.1 The big picture

lawkeep is a coordinator. It does not test code itself; it wraps pytest, Hypothesis,
coverage.py, git and the user's coding agent, and adds the missing layer around them.

```text
  person ───────────────┐
  coding agent ─────────┼──►  lawkeep CLI  ──►  commands/*  ──►  core modules
  CI / GitHub Action ───┘         │
                                  │  commands that run project code
                                  ▼
                         lawrun.run(mode=check | strength | probe)
                                  │
                                  ▼
                 python -I -S -B ... _boot.py ... _lawrun_child
                                  │
             ┌────────────────────┼────────────────────┐
             ▼                    ▼                    ▼
     pytest_plugin.run_check  strength._worker.run  _probe_worker.run
        (the gate)            (coverage + swaps)    (example tables)
```

Three kinds of callers all go through the same CLI:

- a person typing `lawkeep ...`;
- a coding agent calling the CLI or the MCP server;
- CI calling `lawkeep check` / `lawkeep report`.

The core never assumes which caller it has. The `--json` output is the stable interface for
agents; the human output is built separately with `ui.py` and `explain.py`.

## 4.2 The foundation modules

These are the shared building blocks. They have no project-specific logic and are the best place
to start reading.

| Module | Responsibility | Key functions |
| --- | --- | --- |
| `cli.py` | discover commands, add `--json`/`--root`, turn errors into code 3 | `build_parser`, `main` |
| `paths.py` | find the project root, build paths | `find_root`, `require_root`, `rel` |
| `config.py` | parse and validate `lawkeep.toml` | `load_config`, `Config`, `Profile`, `AGENT_PRESETS` |
| `errors.py` | typed setup errors | `LawkeepError`, `SetupError`, `ConfigError`, `LockError`, `HistoryError` |
| `exitcodes.py` | the four result codes and precedence | `combine`, `verdict` |
| `models.py` | every report and record shape | `LawResult`, `CheckReport`, `HistoryEntry`, `ProposalResult`, ... |
| `discovery.py` | find laws statically, without running code | `discover_laws`, `laws_in_file`, `describe_inputs` |
| `lock.py` | fingerprint files, read/write `laws.lock`, append-only marks | `build_lock`, `compare`, `check_append_only` |
| `history.py` | append-only history and the one change function | `record_change`, `pending`, `unexplained_lock_paths` |
| `ledger.py` | saved failing examples | `load`, `add`, `replay_values` |
| `output.py` | emit JSON or text; setup-problem output; yes/no prompt | `emit`, `setup_problem`, `yes_no` |
| `ui.py` | Rich building blocks; plain text when appropriate | `banner`, `panel`, `table`, `warning`, `next_step` |
| `explain.py` | shared plain-English sentences | `strength_status`, `examples_table`, `draft_law_panel` |
| `readable.py` | turn raw input reprs into words | `describe`, `inline`, `lines` |
| `_law.py` | the `@law` decorator and `LawMeta` | `law`, `get_law`, `make_law_id` |
| `strategies.py` | `st`, Hypothesis plus helpers, project generators | `money`, `percentages`, `__getattr__` |

Two rules make this layer safe:

1. `discovery.py`, `lock.py` and `integrity.py` must **never import or run project code**. That
   is what makes the integrity check safe to run first.
2. JSON read from disk goes through `models.as_dict` / `models.as_list`, so its shape is checked
   where it enters. A hand-edited history line becomes a clear error, not a crash later.

## 4.3 The CLI contract

Every command module exposes exactly:

```python
HELP: str
def add_arguments(parser: argparse.ArgumentParser) -> None: ...
def run(args: argparse.Namespace) -> int: ...
```

`cli.py` discovers `lawkeep.commands.<name>` for the nine names in `COMMANDS`. It adds `--json`
and `--root` itself. **Never edit `cli.py` to add arguments**; add them in the command module.
A module that fails to import only breaks its own command.

`cli.main`:

1. parses arguments (usage errors exit 3, not argparse's usual 2, because 2 means "waiting");
2. imports the command module;
3. calls `run(args)`;
4. turns `LawkeepError` into a plain setup-problem message and code 3;
5. turns an unexpected crash into code 3, unless `LAWKEEP_DEBUG=1`;
6. validates that the returned code is one of 0/1/2/3.

The command pattern is always:

```python
root = paths.require_root(args.root)
cfg = config.load_config(root)
# ... build a report ...
if not args.json:
    text = render(report)
output.emit(report, args.json, text=text)
return report.exit_code
```

Human screens are built with `ui` and `explain`; JSON never goes through Rich. `--json` prints
exactly one JSON document on stdout and nothing else.

## 4.4 The law-running core

This is the most important part of the codebase and the one most likely to break in subtle ways.
Read it slowly.

### Why it exists

Before 2026-11-23, lawkeep had three separate ways to start Python for laws: the gate, the
strength worker and the probe. They slowly diverged, and each had its own isolation rules. The
maintainer approved merging them into one core before the first release. Now **every command
that runs project code goes through `lawrun.run`**, in one of three modes. If you need a new kind
of law run, add a mode there; do not start plain `python` or `pytest` somewhere else.

### The command

`lawrun.python_command` builds:

```text
<current python> -I -S -B -X pycache_prefix=<empty temp dir> \
    <lawkeep>/_boot.py <site-packages dirs JSON> lawkeep._lawrun_child
```

- `-I`: isolated mode. Ignores `PYTHONPATH`, other `PYTHON*` variables, the user site folder and
  the current folder.
- `-S`: do not import `site`, so no `sitecustomize.py`, `usercustomize.py` or code line in a
  `.pth` file runs. `_boot.py` (standard library only) adds the installed package folders and
  the plain folder lines of `.pth` files itself.
- `-B` and an empty `pycache_prefix`: no bytecode is written; every `__pycache__/*.pyc` in the
  project is ignored.
- `_lawrun_child` is lawkeep's child entry point; it reads the request, opens the results
  channel, scrubs the environment and calls the mode's handler.

### The environment

`lawrun.clean_env` removes:

- `PYTEST_ADDOPTS`, `PYTEST_PLUGINS`, `PYTHONSTARTUP`, `PYTHONPATH`, `PYTHONHOME`;
- coverage start-up variables;
- every `LAWKEEP_*` variable of the caller (an agent's shell cannot inject
  `LAWKEEP_EXTRA_SYS_PATH`).

Then it sets:

- `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`;
- `PYTHONDONTWRITEBYTECODE=1`;
- `LAWKEEP_ROOT` (the `st` module needs it);
- a private `HYPOTHESIS_STORAGE_DIRECTORY` in the temp folder (nothing is written into the
  project, and no cache from an earlier run is reused);
- `PYTHONHASHSEED=0` for `strength` and `probe` (not for `check`, which keeps the caller's value,
  unchanged behaviour).

### The request and the results

- The request is one JSON object written to the child's **stdin**, which is then switched to
  `/dev/null`. It contains the mode, root, `sys_path`, source folders, pytest arguments for
  pytest modes, and the mode's own fields.
- Results come back as JSON lines on a **private pipe** whose file descriptor number is passed
  only in the request. The child writes once and closes; the gate closes it immediately after
  its one record. Code that runs later in the process (an `atexit` hook in the code under test)
  cannot rewrite the results.
- Records arrive as they are written, so a run stopped by a timeout still returns what it found.
- On POSIX a pipe is used. Elsewhere a results file is used; that path is not tested and not
  supported on Windows.

### The three modes

| Mode | Caller | Child handler | What comes back |
| --- | --- | --- | --- |
| `check` | `lawkeep check` (`runner.run_laws` → `run_pytest`) | `pytest_plugin.run_check`: pytest with Hypothesis's plugin and lawkeep's gate plugin | one `{"type": "check", ...}` record, then the channel closes |
| `strength` | `lawkeep strength`, protection report, `propose`'s planted bugs | `strength._worker.run`: pytest with the strength plugin, coverage contexts per law, in-memory swaps and planted bugs | `law`, `coverage`, `statements`, `quick`, `mutant`, `collection_error`, `note`, `worker_error` records, then `done` |
| `probe` | example tables for `draft`/`approve`/`propose` | `_probe_worker.run`: Hypothesis without pytest, a recorder per input | one `{"type": "probe", ...}` record, then `done` |

The modes differ only in what runs inside the child. The isolation, request and results channel
are shared.

### The gate plugin

`pytest_plugin.py` is loaded in **two** ways:

- automatically through the `pytest11` entry point in any project where lawkeep is installed;
  then it is **passive** (it only registers the `law` marker);
- by `run_check` inside the isolated child; then it switches on and runs the gate.

Nothing in the environment can switch it on. This matters: an agent cannot set a variable to
activate the plugin in a normal pytest run.

When active, the plugin:

- loads only the **fixtures** of `laws/conftest.py` (hooks there are ignored and flagged);
- collects every `@law` function or class, whatever its name;
- lists plain tests in `laws/` as `ignored` (they are not laws);
- applies the profile to each Hypothesis law: at least the profile's `examples` (a law asking
  for more keeps its own; asking for fewer has no effect), all phases, the deadline, the
  backend, a fixed per-law seed on `pr`, and a per-law database that replays saved failures;
- records status, examples tried, the shrunk falsifying example, failure text, time, and new
  failing choice sequences;
- sends everything as one record and closes the channel.

A law marked `xfail` that fails is reported as failing. A skip raised while the law runs is an
error. `assume()`/`reject()` called from outside `laws/` is an error.

### The `lawrun` invariant

**If you are adding a feature that runs project code, add a mode to `lawrun` or use an existing
one. Never start `python`, `pytest` or a subprocess directly from a command.** The isolation
rules exist once; duplicating them is how the old three-way split happened.

## 4.5 The gate path, step by step

`commands/check.py::run`:

1. `paths.require_root(args.root)` and `config.load_config(root)`.
2. Resolve the profile (`cfg.check.get_profile(args.profile)`); `--deep-check` changes the
   backend to `crosshair`.
3. `integrity.check_integrity(root, cfg, base_ref=args.base)` — **no project code runs**.
4. `runner.run_laws(...)` — the `check` mode of `lawrun.run`.
5. If there are new failures and `--no-save` is not set, append them to
   `laws/failing_examples.jsonl` through `ledger.add`.
6. Collect pending decisions (`lawchanges.list_pending`) and the waiting list
   (`waiting.collect`); detect whether a person is present.
7. Build `CheckReport`, call `finalize()` (which sets the exit code), set the summary, render
   text if not JSON, `output.emit`, return the code.

`runner.run_laws`:

- discovers laws statically (`discovery.discover_laws`);
- validates `--law` ids (unknown → `SetupError`);
- picks the law files (only those containing the wanted laws for a partial run);
- calls `run_pytest` (the `check` mode);
- adds an `error` result for any law found statically but not run by pytest (for example a
  file that failed to import).

`run_pytest`:

- checks that the law files exist, and that CrossHair is installed if requested;
- builds the gate request (`profile`, `law_ids`, optional ledger path);
- calls `lawrun.run` with `pytest_plugins=[_hypothesis_pytestplugin, lawkeep.pytest_plugin]`
  and the gate pytest options;
- on timeout returns a `RunOutcome` with `timed_out=True`;
- if the results channel is unreadable, raises `SetupError` (something wrote to it);
- expects exactly one `check` record; otherwise raises `SetupError` with the tail of output;
- converts the record into `RunOutcome` (`results`, `notes`, `collection_errors`,
  `new_failures`, `ignored`).

`integrity.check_integrity` (no project code):

1. lock vs files (`unrecorded_law_change`, `unrecorded_law_added`, `unrecorded_law_removed`);
2. append-only files only grew (also vs the git base);
3. the lock is explained by the history (`lock_rewritten`);
4. static discovery problems (non-literal sentence, duplicate ids) — warnings;
5. side doors (`side_door_file`, `bytecode_file`, `skip_marker`, `weakened_settings`,
   `laws_conftest_hook`, `site_packages_side_door`);
6. source that reaches for the runner (`source_side_door`);
7. approvals without a terminal (`approval_unconfirmed`);
8. sort: errors first, then warnings, then info.

An `error` makes `check` return 2 when no law fails; if any law fails or errors, result 1 wins (3 > 1 > 2 > 0). `warning` and `info` are shown only.

## 4.6 The strength path

`commands/strength.py` → `strength.run_strength` → `strength.analyse`:

1. **Map run** (`strength` mode, request `kind="map"`): every law runs once under coverage.py,
   one coverage context per law, with Hypothesis statistics on. Output per law:
   - functions it executed;
   - lines it never reached;
   - inputs thrown away;
   - whether it holds today.
2. **Probe run** (`kind="probe"`): for each law that holds, swap each function it calls by name
   (up to 8 functions) for the quick-check variants and planted bugs, re-running the law each
   time. A timeout counts as caught. A per-run time limit uses `SIGALRM` (POSIX only).
3. **Flags**:
   - all variants missed → "Vacuous: ...";
   - some value variants missed → "One-sided: ...";
   - "raises" missed → "may catch the error itself";
   - at least half the generated inputs thrown away → weak test data.
4. **Companion credit**: a one-sided flag is removed (with a note) when other approved,
   non-vacuous laws catch every variant this law missed.
5. **Gaps**: public functions no law runs.

The quick check excludes the law's own parameters and local variables from the names it swaps.
Before that fix, a parameter named `charge` made it swap the function `charge()`, a false
"one-sided" flag. The user's files are never written: everything happens in memory in the
worker.

The `propose` path also uses `strength.catch_matrix` to compare law versions on planted bugs.

## 4.7 The lifecycle path

### `lawkeep draft`

`commands/draft.py`:

1. Resolve the module (or path) and its import name.
2. Read the module's **public** function signatures and docstrings with `ast`. Function bodies
   are not sent, on purpose: the law should follow what the person wants, not what the code does
   today.
3. Build a prompt with the request, documents, public API, existing law sentences, and the
   "cookbook" of good law patterns.
4. Snapshot `laws/` and `laws/strategies.py`.
5. Launch the agent once, non-interactively, through `agent_launcher.launch`. The command comes
   from `[agent]` in `lawkeep.toml` or a preset. `LAWKEEP_DRAFTING=1` tells the guard that this
   session may write `laws/strategies.py`.
6. After the agent exits, compare snapshots:
   - new generators **added** to `laws/strategies.py` are recorded as `add_strategy` when
     `add_law = "auto"`, otherwise parked in `laws/drafts/strategies.py`;
   - every other change to a fingerprinted file (an approved law, an existing generator,
     `lawkeep.toml`, a helper in `laws/`) is put back to the approved version and turned into a
     waiting **proposal**, one per file, through `draft_edits` + `propose.park_proposal`. It is
     never applied automatically, even when stricter.
7. For each draft file: discover its laws, run the probe to see whether it holds today and build
   example rows, then run the quick strength check (`include_drafts=True`).
8. Record who drafted what in `laws/drafts/drafts.json`.
9. Return 2 if anything waits (drafts or drafting-agent edits), 1 if a draft fails today or is
   weak, 3 if the agent is missing/failed/wrote nothing.

A failing draft is shown as "either the code has a bug or the law is wrong: you decide". That is
intentional: a draft that fails on today's code is valuable information, not a crash.

### `lawkeep approve`

`commands/approve.py` is the only command that records a person's yes.

1. `collect` gathers:
   - drafts in `laws/drafts/`;
   - pending proposals (`history.pending`: `waiting` entries no later entry `refers_to`);
   - the lock diff and unexplained lock paths (hand edits), with no ids or
     `--accept-unrecorded`;
   - approvals made without a terminal (`approvals.unconfirmed_groups`).
2. Grade drafts: probe + quick check, plus a "likely duplicate" note when an approved sentence
   is almost the same (text similarity, not meaning).
3. Mark batch-safe items (`_is_batch_safe`): only drafts whose every law works, is measured
   strong and is not a likely duplicate; only proposals that are stricter or same-meaning, not a
   deletion/skip/weak new law, and not a drafting-agent edit.
4. Show the overview, then each item, and ask. Or use `--yes`/`--no`.
5. On yes:
   - a draft moves into `laws/` (parked generators are installed) and is recorded with
     `history.record_change(action="add_law", approved_by=person, ...)`;
   - a proposal is applied after the hash checks (`apply_proposal`) and recorded with its own
     action (`change_law`, `rename_target`, `remove_law` or `skip_law`), not `add_law`.
6. On no: remove the draft/proposal and record the rejection.

Guard rails:

- `--yes` without ids never decides a weakening proposal or a drafting-agent edit; those need
  the id.
- `--accept-unrecorded` without ids decides only the hand edits, with a static review of what
  got looser.
- without a terminal, `--yes` needs `--by` or `--channel`; the person is never taken from the git
  user name; the entry records `terminal: false`, and `check`/`report` list it as unconfirmed.

### `lawkeep propose`

`commands/propose.py::propose`:

1. Refuse if `laws.lock` shows an unrecorded change (the proposed file is kept).
2. If the new text is identical to the current file → `unchanged`, nothing recorded.
3. Parse the new file; for a new law, check that it defines the requested law id; adding it may
   not also change other laws in the same file.
4. `direction.decide_direction` on a staged copy of the new file.
5. If the new version does not import → `rejected`, result 1, record it.
6. Map the action and direction to a permission:
   - `auto` → write the law, record `applied`, result 0;
   - `ask` → park under `laws/drafts/proposals/<history id>/` (`proposed.py.txt` + `meta.json`),
     append a `waiting` entry with the hashes, result 2.
7. A **new** law must pass the quick strength check before it can go in automatically; otherwise
   it waits.
8. Remove the `--file` under `laws/drafts/` once recorded.

The parked proposal stores the target file, the base hash and the proposal hash in the
append-only history. `approve` trusts the history over `meta.json` and refuses if either changed
meanwhile.

### `direction.decide_direction`

This is the most intricate logic in the project. Read the module docstring and the tests before
changing it.

- Deleting a law → looser.
- A new law → stricter.
- Static weakening → looser, regardless of evidence.
- Run the probe on both versions with a deterministic seed and 100 inputs.
- Compare rejections on real inputs and on deliberately broken versions; then optionally on
  planted bugs.
- `same` requires equal results **and** `rename_only`.
- Generators changed → asks.
- A static moved limit can settle stricter or looser.
- Anything mixed or incomparable → unclear.

The evidence is "same results on these cases", never a proof. Reports say so.

## 4.8 The protection report

`protection.py`:

1. `git diff` against the base (merge-base with `main`/`master`, or `--base`), including
   uncommitted and untracked files.
2. Parse the diff into changed lines.
3. Map changed lines to functions by reading the Python source with `ast`.
4. For each changed function, plant up to 20 bugs (`strength.catch_matrix`).
5. Label each function:
   - protected: every planted bug caught;
   - partly: some caught;
   - not protected: none caught, or no law runs it.
6. `report` renders the table and the law-change list; the GitHub Action posts it.

Without git, every public function is checked and the report says so. The protection report
never changes the result code by itself; it shows.

## 4.9 Adapters, hooks and MCP

### The shared base

Every agent gets:

- the CLI (with `--json`);
- the MCP server (`lawkeep mcp`: `check`, `propose`, `report`, `list_laws`; no `approve`);
- an `AGENTS.md` section between `<!-- lawkeep:begin -->` / `<!-- lawkeep:end -->` markers;
- a git pre-commit hook that shows (does not block unless asked) unrecorded law changes.

Agents with their own hooks and permission prompts get more:

| Agent | What the adapter installs | How "ask" works | Verified? |
| --- | --- | --- | --- |
| Claude Code | `.claude/settings.json` (hooks + `permissions.ask` rules), `.mcp.json`, `@AGENTS.md` in `CLAUDE.md` | hook answers "ask" + permission rules | run for real once |
| Codex | `.codex/hooks.json`, `.codex/rules/*.rules`, MCP in `.codex/config.toml` | rules file (Codex hooks cannot ask) | docs + simulated payloads |
| Cursor | `.cursor/hooks.json`, `.cursor/rules/*.mdc`, `.cursor/mcp.json` | `beforeShellExecution` hook answers "ask" | docs + simulated payloads |
| Copilot | `.github/hooks/*.json`, `.github/copilot-instructions.md`, `.mcp.json` | hook "ask" (counts as deny in the cloud agent/autopilot) | docs + simulated payloads |

Adapters **merge** into existing files and never overwrite them; `init` is idempotent.

### The guard

`adapters/guard.py` is one decision function for every agent's pre-tool-use hook. It:

- **denies** direct writes to `laws/` (except `laws/drafts/` outside `proposals/`),
  `laws.lock`, `lawkeep.toml` and `.github/workflows/lawkeep.yml`, with a message telling the
  agent to write a draft and use `lawkeep propose`;
- **asks** when a command actually *runs* `lawkeep approve` (also through `uv run`,
  `python -m lawkeep`, `bash -c`, `xargs`, or Python `subprocess`), never when the words only
  appear in text;
- **allows** everything else.

Shell commands are judged by what they **write to**, not by what they mention. `shellwords.py`
lexes the command; `writes.py` follows `cd`, variables, globs and a table of writing commands;
`pywrites.py` reads inline Python and scripts via `ast`. Reading or naming `laws/` is allowed.

The guard is a speed bump, not a wall. Anything it misses must still show up as an unrecorded
change in `check`. That is the promise: "never silently", not "cannot".

### Hooks

`lawkeep hook` has four events:

| Event | What it does |
| --- | --- |
| `pre-tool-use` (alias `pre-edit`) | reads the agent's hook JSON on stdin, answers in the agent's format: deny law writes, ask for `lawkeep approve`, allow otherwise |
| `session-start` | writes `.lawkeep/session.json` and prints the rules, the no-person rules, the `person_present` guess and the waiting count |
| `session-end` | prints the law-change report for the session, ending with the waiting count |
| `pre-commit` | runs the integrity check (no project code) and shows problems; blocks only if `git config lawkeep.precommit block` or `LAWKEEP_PRECOMMIT=block` |

Agent hooks always exit 0. To an agent, exit 2 means "block"; to lawkeep, 2 means "waiting". The
decision is inside the JSON output, so a broken hook never blocks the agent.

### MCP

`lawkeep mcp` needs the optional `mcp` package (`lawkeep[mcp]`), imported lazily. It offers:

- `check`, `propose`, `report`: run `python -m lawkeep <command> --json` in a fresh process and
  return that exact JSON, so the MCP path and the CLI path cannot disagree;
- `list_laws`: static discovery (no project code).

There is deliberately no `approve` tool. Proposals over MCP are recorded as `agent:<name>`.

## 4.10 CI and the GitHub Action

- `action.yml` is a composite action: install lawkeep and the project, run `lawkeep check
  --json`, run `lawkeep report` (Markdown first; the JSON run skips the protection step so bugs
  are planted once), post or update one PR comment, then decide the job result.
- It never blocks by itself: code 3 always fails; code 1 fails only with
  `fail-on-broken-laws: "true"`; code 2 fails only with `fail-on-waiting: "true"`.
- Fork PRs have a read-only token, so the report goes to the job summary.
- The repository's own CI uses the local action (`uses: ./`) for `lawkeep.yml`, which checks
  lawkeep's own laws.

Part 8 has the full workflow and release details.

## 4.11 The data model

All report shapes live in `models.py`. The most useful ones:

- `LawResult`: one law's gate result.
- `IntegrityIssue`: one problem, with `kind`, `message`, `path`, `severity`, `details`.
- `HistoryEntry`: one line of the history.
- `LawChange`: one row in a report.
- `StrengthResult` / `ProtectionResult`: one law's strength / one function's protection.
- `ProposalResult`: the result of `propose`.
- `CheckReport` / `StrengthReport` / `LawChangeReport` / `SimpleReport`: top-level reports.

Every top-level report starts with `kind`, `schema_version` (1), `exit_code`, `summary`,
`lawkeep_version`. The full field list is in `docs/ARCHITECTURE.md` §4.6. **The JSON schema is a
public interface**: agents parse it. Add fields; do not rename or remove them silently.

## 4.12 The ten invariants

If you remember nothing else from this chapter, remember these. Breaking one is how a subtle
security or correctness bug gets in.

1. **`history.record_change` is the only way to change laws.** Make the change on disk first,
   then call it. Check the lock is clean before.
2. **`integrity.py`, `discovery.py` and `lock.py` never run project code.** They only hash, read
   text, or parse `ast`.
3. **Every law-running process goes through `lawrun.run`.** Add a mode, not a fourth way to
   start Python.
4. **The code under test is trusted.** Isolation is a speed bump. Say so in docs and error
   messages.
5. **Weakening always asks.** `weaken_law` is forced to `ask` even if the config says otherwise.
6. **"Same" is not "same results".** A consistent one-to-one rename is required; otherwise ask.
7. **The result-code precedence is 3 > 1 > 2 > 0.** Use `exitcodes.combine`, not ad-hoc logic.
8. **JSON is stable; human text is separate.** Build the human screen only when `not args.json`.
9. **Never prompt in `--json` mode or without a terminal.** Return 2 (waiting) instead.
10. **Honest wording.** Never "proven" or "foolproof" below L4; never claim an agent *cannot*
    get around lawkeep.

---

# Part 5 — A tour of the repository

Every project folder has an `AGENTS.md` that says what the folder is for, its key files, how it
connects to the rest, and how to test it. Read it before changing that folder. A few folders
deliberately have no `AGENTS.md`:

- any `laws/` folder — lawkeep fingerprints every file there, so an extra file is an unrecorded
  law change;
- `tests/fixtures/<area>/<project>/` — tests copy these, and an extra file changes what
  `lawkeep init` finds;
- the repository's own `laws/` and `.claude/`;
- `.github/ISSUE_TEMPLATE/`;
- generated folders (`.venv`, `__pycache__`, `.hypothesis`, caches).

## 5.1 Root files

| Path | What it is |
| --- | --- |
| `README.md` | the public landing page: promise, quick start, known limits |
| `AGENTS.md` | the live "Current state" and the rules for anyone working here; `CLAUDE.md` just imports it |
| `docs/PLAN.md` | design source of truth: principles, concepts, v0.1 scope, roadmap, risks, decisions, open questions |
| `docs/ARCHITECTURE.md` | code contract: conventions, data formats, module signatures, commands, call graph |
| `docs/OUTPUT-STYLE.md` | how every command talks to people |
| `docs/onboarding.html` | the internal onboarding guide for contributors (published at `/contributing/onboarding.html`); its Markdown copy is generated |
| `docs/site/` | the public documentation website (Sphinx + Furo + MyST) |
| `src/lawkeep/` | the package |
| `tests/` | the test suite and made-up fixtures |
| `examples/` | two made-up projects with a full lawkeep setup |
| `action.yml` | the composite GitHub Action |
| `.github/workflows/` | CI, nightly, release, pages, dependency review, PR title, Scorecard |
| `pyproject.toml`, `uv.lock`, `.python-version` | packaging and tooling |
| `lawkeep.toml`, `laws.lock`, `laws/`, `.mcp.json`, `.claude/settings.json` | lawkeep's own setup (do not hand-edit) |

## 5.2 `src/lawkeep/` in groups

### Foundation

`__init__.py`, `__main__.py`, `_law.py`, `strategies.py`, `config.py`, `paths.py`, `models.py`,
`lock.py`, `history.py`, `discovery.py`, `output.py`, `ui.py`, `explain.py`, `readable.py`,
`exitcodes.py`, `errors.py`, `cli.py`.

These are described in Part 4.2. The package uses a `src/` layout; the wheel ships
`src/lawkeep`, and `uv sync` installs it editable.

### The law-running core

`lawrun.py` (parent), `_lawrun_child.py` (child), `_boot.py` (start-up), `_probe_worker.py`
(probe handler), `pytest_plugin.py` (gate handler), `runner.py` (gate request/response),
`strength/_worker.py` (strength handler).

If you change isolation, read `tests/test_lawrun.py` first. It starts every mode in a hostile
shell (fake `sitecustomize.py`, `PYTHONPATH`, `LAWKEEP_*`, a fake results file) and asserts the
project was not written to.

### Law lifecycle

`permissions.py`, `direction.py`, `examples_table.py`, `agent_launcher.py`, `lawchanges.py`,
`draft_edits.py`, `waiting.py`, `approvals.py`, `presence.py`.

These are the "people decide" half of the product. `direction.py` is the most subtle; it has
its own determinism tests (`tests/test_lifecycle_direction_determinism.py`) because a flaky
label was a real bug.

### Strength and protection

`strength/core.py`, `strength/_worker.py`, `strength/mutants.py`, `strength/sourcemap.py`,
`strength/render.py`, `strength/types.py`, `protection.py`.

`strength/mutants.py` is a small `ast` mutator. `strength/sourcemap.py` maps functions to files.
`strength/render.py` renders both terminal and Markdown.

### Commands

`commands/init.py`, `draft.py`, `approve.py`, `check.py`, `strength.py`, `propose.py`,
`report.py`, `hook.py`, `mcp.py`.

Each exposes `HELP`, `add_arguments`, `run`. Never add arguments in `cli.py`.

### Adapters and MCP

`adapters/` (base, Claude Code, Codex, Cursor, Copilot, guard, shell lexer, write analysis,
approve preview, templates) and `mcp_server.py`.

## 5.3 `tests/` in groups

| Prefix | Covers |
| --- | --- |
| `test_core_*` | foundation modules |
| `test_gate_*` | runner, integrity, ledger, plugin, `check` CLI |
| `test_strength_*`, `test_protection_*`, `test_report_*` | strength, protection, `report` |
| `test_lifecycle_*` | draft, approve, propose, direction, waiting list, draft edits |
| `test_adapters_*` | init, install, hooks, guard, shell table, MCP, approve prompt |
| `test_ui_output.py` | widths, ANSI, JSON unchanged, wording |
| `test_lawrun.py` | the shared law-running core |
| `test_typing_fixes_*` | bugs found while adding pyright |
| `test_docs_llms.py` | generated docs drift |
| `tamper/` | the cheating test suite |
| `fixtures/` | made-up projects and data |

The suite is described in detail in Part 6.

## 5.4 `examples/`

| Example | What it does | Laws |
| --- | --- | --- |
| `examples/billing` | Corner Shop: card charges, 2% fee, refunds, discount codes, rounding | 6 |
| `examples/bookings` | Riverside Barbers: one chair's appointment book with a settable clock | 6 |

Each has `src/<package>/`, `lawkeep.toml`, `laws/`, `laws.lock`, `laws/history.jsonl`,
`laws/failing_examples.jsonl`, and a `planted_bug.patch`. Billing also has
`unprotected_change.patch`.

Billing's laws:

- `refunds.py`: refund never exceeds payment; full refund gives back the exact payment and fee;
  partial refund is exact with a fair fee share.
- `discounts.py`: a discount code never raises the price and never takes it below zero;
  `discount_amounts.py`: the discount takes off exactly what it promises.
- `rounding.py`: money is whole cents and never off by more than half a cent.

Bookings' laws:

- `booking_rules.py`: four rules about booking, cancelling and the clock.
- `slot_overlap.py` and `free_slots.py`: exact-answer companions.

The examples' history and lock were written by `examples/make_example_history.py`, not by real
`draft`/`approve` runs, so they have no strength evidence and no `terminal` field. If you change
an example's laws or config, rebuild its record with:

```bash
uv run python examples/make_example_history.py examples/billing
```

> **Doc drift to fix**
>
> `examples/README.md`'s table says "5" and "4" laws; both examples actually have 6 (the
> `AGENTS.md` files say 6). This is a stale README, not a code problem. Fix it when you touch
> that file.

## 5.5 `.github/`

- `workflows/ci.yml`: tests (3.10/3.12/3.13), lint (ruff, pyright, docs drift), docs site,
  examples through the gate, action self-test.
- `workflows/lawkeep.yml`: lawkeep checks its own laws with the local action.
- `workflows/nightly.yml`: deep profile on both examples.
- `workflows/release.yml`: tag-triggered release, PyPI trusted publishing, GitHub release, move
  the `v0` tag.
- `workflows/pages.yml`: build and deploy the docs site.
- `workflows/dependency-review.yml`, `pr-title.yml`, `scorecard.yml`.
- `workflows/templates/`: workflows users copy; not run by GitHub.
- `ISSUE_TEMPLATE/`, `pull_request_template.md`, `CODEOWNERS`, `dependabot.yml`.

Part 8 has the details.

## 5.6 `docs/`

- `PLAN.md`: the design source of truth. **Read it before changing behaviour.** Decisions are
  dated and many are marked approved. Do not silently reverse one; update the plan in the same
  change and say so.
- `ARCHITECTURE.md`: the code contract. Update it in the same change as a signature or format
  change.
- `OUTPUT-STYLE.md`: binding for every message, error and `--help` text.
- `onboarding.html`: the internal contributor guide. It is written for interns to seniors and is
  the closest existing thing to this handbook; this document goes deeper on testing and future
  scope and is current as of the commit above.
- `site/`: the public website. Four reference pages are generated from code; never edit them by
  hand.
- `llms.txt`, `llms-full.txt`, `onboarding.md`: generated; never edit by hand. CI fails when
  they are stale.

## 5.7 Where would I change X?

| I want to... | Start here | Tests to run |
| --- | --- | --- |
| change a command's option | `src/lawkeep/commands/<name>.py` | that command's tests + `scripts/build_llms_docs.py` |
| add a command | `commands/<name>.py`, `cli.COMMANDS`, `docs/ARCHITECTURE.md` §7 | `test_core_cli.py`, new tests |
| change the human output | `commands/<name>.py`, `ui.py`, `explain.py` | `test_ui_output.py`, command tests |
| change the JSON schema | `models.py`, `docs/ARCHITECTURE.md` §4.6 | every command test that asserts JSON |
| add an integrity check | `integrity.py` (no project code) | `test_gate_integrity.py`, `tests/tamper/` |
| add a direction rule | `direction.py` | `test_lifecycle_units.py`, `test_lifecycle_direction_determinism.py` |
| add an agent adapter | `adapters/<agent>.py`, `base.AGENT_ORDER`, `config.AGENT_PRESETS`, `hook.agent_output` | `test_adapters_*` |
| change the guard | `adapters/guard.py`, `writes.py`, `pywrites.py`, `shellwords.py` | `test_adapters_guard*.py` |
| change strength checks | `strength/core.py`, `_worker.py`, `mutants.py` | `test_strength_*`, `tests/tamper/` |
| change the protection report | `protection.py`, `strength/render.py` | `test_protection_git.py`, `test_report_cli.py` |
| change CI | `.github/workflows/` | `pre-commit run check-yaml --all-files`; push to a branch |
| change the action | `action.yml`, `.github/workflows/templates/` | the action self-test in CI |
| change this repository's own laws | `laws/drafts/` + `lawkeep propose` + `lawkeep approve` | `uv run lawkeep check` |

---

# Part 6 — Testing from zero

This is the longest part because the user asked for it. You do not need to be a testing expert
to maintain lawkeep, but you do need to be comfortable with four tools: pytest, Hypothesis,
coverage.py and mutation testing. The first two are used to *write* laws; all four are used to
*test lawkeep itself*.

## 6.1 Why the test suite is part of the product

lawkeep is a tool that tells people whether code obeys rules. If its own tests are weak, its
promise is weak. The suite therefore does three jobs:

1. **Correctness:** every command, format and edge case works.
2. **Security:** the "cheating test suite" (`tests/tamper/`) proves that known tricks are caught
   and shown.
3. **Honesty:** the tests encode what is *not* promised (for example that code under test is
   trusted). When you change a limit, update the tests and the docs.

A green suite is not proof that lawkeep is correct, but a red suite is a strong signal that
something you rely on changed.

## 6.2 pytest in ten minutes

### The basic shape

A pytest test is a function whose name starts with `test_`. It uses ordinary `assert`.

```python
def test_adding_two_numbers():
    assert 2 + 2 == 4
```

Run it:

```bash
uv run pytest tests/test_core_paths_exitcodes.py -q
```

Useful flags:

| Flag | What it does |
| --- | --- |
| `-q` | quiet: dots instead of a full tree |
| `-x` | stop at the first failure |
| `-k "waiting and not slow"` | run tests whose name matches |
| `-vv` | show each test and a longer failure |
| `--pdb` | drop into the debugger on failure |
| `-rxX` | explain skipped and xfailed tests (CI uses this) |
| `--lf` | run last failed tests first |
| `--collect-only -q` | list tests without running them |

### Assertions

`assert` is enough. pytest rewrites assertions to show the values:

```python
def test_total():
    total = 3 * 4
    assert total == 12
```

On failure you see `assert 13 == 12` and the line. For exceptions:

```python
import pytest

def test_bad_config():
    with pytest.raises(ValueError, match="at least 1"):
        parse_examples(0)
```

### Fixtures

A **fixture** is a function that prepares something a test needs. pytest injects it by name.

```python
import pytest

@pytest.fixture
def shop(tmp_path):
    root = tmp_path / "shop"
    root.mkdir()
    (root / "price.txt").write_text("10")
    return root

def test_price(shop):
    assert (shop / "price.txt").read_text() == "10"
```

Built-in fixtures you will use constantly:

| Fixture | What it gives you |
| --- | --- |
| `tmp_path` | a fresh temporary folder per test (a `pathlib.Path`) |
| `monkeypatch` | temporarily set/delete env vars, change attributes, change the current directory |
| `capsys` | capture stdout/stderr written by the test |
| `caplog` | capture logging (rarely used here) |

`tmp_path` is the most important one in lawkeep. Almost every end-to-end test copies a fixture
project into `tmp_path` and runs commands with `--root <tmp_path>` so the real repository is
never modified.

`monkeypatch` examples:

```python
def test_env(monkeypatch):
    monkeypatch.setenv("CI", "1")
    monkeypatch.delenv("LAWKEEP_PERSON_PRESENT", raising=False)
    monkeypatch.setattr(module, "function", fake_function)
```

`capsys`:

```python
def test_output(capsys):
    print("hello")
    out = capsys.readouterr().out
    assert "hello" in out
```

### Parametrize

Run the same test for several inputs:

```python
import pytest

@pytest.mark.parametrize(
    "code, expected",
    [(0, "ALL LAWS HOLD"), (1, "SOME LAWS FAIL"), (2, "WAITING FOR YOUR DECISION")],
)
def test_verdict(code, expected):
    assert verdict(code) == expected
```

Each case is a separate test. Give cases names when the table is large:

```python
@pytest.mark.parametrize("text, expected", [("", 0), ("one", 1)], ids=["empty", "one"])
```

### Markers

A marker labels a test:

```python
import sys

@pytest.mark.skipif(sys.version_info < (3, 11), reason="needs ExceptionGroup")
@pytest.mark.xfail(reason="known gap, issue #19")
def test_something():
    ...
```

`skip` means "do not run"; `xfail` means "expected to fail". Neither should be used to hide a
real failure. In lawkeep, a law that fails under `xfail` is still reported as failing by the
gate; the marker is for ordinary pytest, not for the product.

### Conftest

A `conftest.py` is a file pytest loads automatically for fixtures and hooks. **lawkeep's own
test suite deliberately has no shared `conftest.py`.** Why?

- tests run with `--import-mode=importlib`, so test files are independent modules;
- a shared conftest would be one more file everyone edits, causing conflicts;
- fixture projects under `tests/fixtures/` must not gain a `conftest.py`: this repository's own
  pytest run would load it, and lawkeep's integrity check would treat it as a side door.

Put helpers in your own test file. Duplication is accepted here for isolation.

### What a good test asserts

Assert the **public observable**: the return code, the JSON fields, the file on disk, the text a
person sees. Avoid asserting private internals unless you are testing that module directly. A
test that passes because it mocks the thing under test proves nothing.

## 6.3 Hypothesis in fifteen minutes

### The idea

Instead of writing one input, you describe a **strategy** for generating inputs, and Hypothesis
tries many of them.

```python
from hypothesis import given, strategies as st

@given(st.integers(), st.integers())
def test_addition_is_commutative(a, b):
    assert a + b == b + a
```

Hypothesis generates values, runs the test, and on failure **shrinks** the input to the
smallest example that still fails.

### Strategies

Common ones:

```python
st.integers(min_value=0, max_value=100)
st.floats(allow_nan=False, allow_infinity=False)
st.text(max_size=20)
st.booleans()
st.lists(st.integers(), max_size=5)
st.sampled_from(["red", "green", "blue"])
st.builds(MyClass, x=st.integers(), y=st.text())
st.tuples(st.integers(), st.text())
st.one_of(st.integers(), st.none())
```

`st.composite` builds dependent values:

```python
@st.composite
def charges(draw):
    total = draw(st.decimals(min_value="0", max_value="1000", places=2))
    return Charge(total=total)
```

### `@example`

Add fixed cases that always run:

```python
from hypothesis import example, given

@given(st.integers())
@example(0)
@example(-1)
def test_abs_is_non_negative(x):
    assert abs(x) >= 0
```

### `settings`

Control the number of examples, deadline, phases:

```python
from hypothesis import settings

@settings(max_examples=500, deadline=None)
@given(st.integers())
def test_something(x):
    ...
```

In a lawkeep law, the gate forces at least the profile's number of examples; a law may ask for
more, not fewer.

### `assume`

Throw away an input that does not fit the rule:

```python
import pytest
from hypothesis import assume, given, strategies as st

@given(st.integers(), st.integers())
def test_division(a, b):
    assume(b != 0)
    assert (a / b) * b == pytest.approx(a)
```

`assume` is for a law's own inputs. If the **code under test** calls `assume` to throw away
inputs it gets wrong, lawkeep treats it as an error. The gate notices calls from outside
`laws/`.

### Stateful testing

Hypothesis can generate a **sequence of operations**:

```python
from hypothesis import strategies as st
from hypothesis.stateful import RuleBasedStateMachine, rule

class Bank(RuleBasedStateMachine):
    def __init__(self):
        super().__init__()
        self.balance = 0

    @rule(amount=st.integers(min_value=0, max_value=100))
    def deposit(self, amount):
        self.balance += amount
        assert self.balance >= 0
```

A `@law` can decorate the machine class. This is how v0.2 plans to test databases and sequences.

### The example database

Hypothesis can save failing examples and replay them. lawkeep uses this for
`laws/failing_examples.jsonl`: it stores the choice sequence, not the values, and keys it by law
id. That is why a saved failure survives edits to the law.

### Common mistakes

- **A test that cannot fail.** `assert True` is not a test. A law that still passes when the
  code is deliberately broken is vacuous; `strength` flags it.
- **Too few examples.** A law with `max_examples=5` checks very little. The profile forces a
  minimum.
- **`assume` hiding the interesting cases.** If 95% of inputs are thrown away, the law checks
  far fewer cases than it seems. lawkeep reports the count.
- **Generators that never produce edge cases.** Use boundaries, `@example`, and `st.sampled_from`
  for important values.
- **Testing the mock.** If you replace the code with a fake and then assert the fake's behavior,
  you tested the fake.

## 6.4 How lawkeep uses pytest and Hypothesis

### A law is a pytest test

`@law` only attaches metadata and a marker. The `@given` decorator makes it a Hypothesis test.
pytest never collects a function called `refund_never_exceeds_payment` by default, because it
does not start with `test_`. lawkeep's plugin collects it explicitly when the gate is active.
Users may name laws `test_*` if they want plain `pytest laws/` to work too.

### The plugin is passive by default

The plugin is installed through the `pytest11` entry point, so it is loaded in *every* pytest run
where lawkeep is installed, including this repository's own suite. It only registers the `law`
marker. The gate switches it on through `run_check`, inside the isolated child. No environment
variable can switch it on.

Why this matters: an agent cannot set a variable to make the plugin run in a normal pytest
process, and lawkeep's own test suite is not accidentally treated as a gate run.

### Collection

When active, the plugin:

- collects `@law` functions and classes whatever their names;
- collects a `RuleBasedStateMachine` through its `TestCase`;
- marks tests in `laws/` without `@law` as `ignored`;
- filters by `--law` ids.

### Settings

For each law, the plugin forces:

- `max_examples` at least the profile's value;
- all Hypothesis phases;
- the profile's deadline and backend;
- `print_blob=False`;
- a fixed seed per law on `pr` (`sha256(law_id)`);
- a per-law in-memory database that replays saved failures.

Some of this uses Hypothesis internals (`fn._hypothesis_internal_use_settings`,
`fn._hypothesis_internal_use_seed`). That is why the code has a few
`# pyright: ignore[...]  # reason` comments at the Hypothesis boundary.

### Results

The plugin records one `LawResult` per law and sends one `{"type": "check", ...}` record. The
parent (`runner._outcome_from_payload`) turns that into `RunOutcome`. Any law found statically
but not run gets an `error` result.

## 6.5 The test suite map

The suite is serial (no pytest-xdist), with no random order plugin. The slow tests start real
Python processes.

| Group | Files | Speed | What it proves |
| --- | --- | --- | --- |
| Foundation | `test_core_*`, `test_typing_fixes_*` | fast | config, paths, models, lock/history, `@law`, strategies, CLI, docs |
| Gate | `test_gate_*` | slow | runner, integrity, ledger, plugin, `check` CLI |
| Strength | `test_strength_*`, `test_protection_*`, `test_report_*` | slow | coverage, quick check, planted bugs, protection, `report` |
| Lifecycle | `test_lifecycle_*` | slow | draft/approve/propose, direction, waiting list, draft edits |
| Adapters | `test_adapters_*` | mixed | init, install, hooks, guard, shell table, MCP |
| Output | `test_ui_output.py` | fast | widths, ANSI, JSON unchanged, wording |
| Law-running core | `test_lawrun.py` | slow | every mode isolated, nothing written, partial results |
| Cheating | `tests/tamper/` | slow | known tricks caught, not silently passing |
| Docs | `test_docs_llms.py` | fast-ish | generated docs up to date |

Run the whole suite before you finish:

```bash
uv run pytest -q
```

Run one file while you work:

```bash
uv run pytest tests/test_gate_runner.py -q
```

Run the cheating suite with reasons:

```bash
uv run pytest tests/tamper -rxX
```

### Test counts and duration

The repository's docs disagree:

- root `AGENTS.md` says **817 tests**, about **9 minutes**;
- `tests/AGENTS.md` says **6–7 minutes**;
- `CONTRIBUTING.md` says **9 minutes**;
- `docs/onboarding.md` (generated from the 2026-11-22 guide) says **782** and, elsewhere,
  **542** — both stale.

Treat any count as a snapshot. `uv run pytest --collect-only -q` gives the truth in seconds.
The important number is not 817; it is "the full suite is too slow to run on every keystroke, so
run the relevant file while working and the whole suite before finishing."

## 6.6 The fixtures

Fixtures are made-up projects, not tests. They are copied to `tmp_path` before use.

### `tests/fixtures/gate/refunds_project/`

A tiny integer-cents shop:

- `src/shop/refunds.py`: `refund`, `fee`;
- `laws/refunds.py`: `refund_is_capped`, `refund_never_negative`, and an L1 example law
  `fee_example`;
- `laws/strategies.py`: `st.cents()`;
- `lawkeep.toml`: `[check.pr] examples = 60`, `[check.deep] examples = 200`.

`tests/fixtures/gate/buggy_refunds.py` is the same module with a planted bug: refunds above
1000 cents are not capped. Tests copy it over the source or compile it into a fake `.pyc`.

Used by `test_gate_runner.py`, `test_gate_integrity.py`, `test_gate_check_cli.py`,
`test_ui_output.py`.

### `tests/fixtures/strength/shop/`

- `refund`, `apply_fee`, `loyalty_points`;
- `refund_is_capped` is deliberately one-sided (the "always returns 0" mutant still passes);
- `fee_is_two_percent` is strong;
- `loyalty_points` is called by no law, so it is uncovered.

The weakness is intentional. Do not "fix" the fixture.

Used by `test_strength_run.py`, `test_protection_git.py`, `test_report_cli.py`.

### `tests/fixtures/lifecycle/teashop/`

- `total(price, quantity)`, `discount(amount, percent)`, a private `_internal_helper`;
- one approved law (`discount_never_raises_price`);
- `laws/strategies.py` with `st.percents()`;
- no config/history/ledger: each test writes those.

Used by all `test_lifecycle_*` tests.

### `tests/fixtures/lifecycle/fake_agent.py`

A **fake coding agent**: a Python script, no AI, no network. The test config points
`[agent] command` at it and sets `FAKE_AGENT_MODE`:

| Mode | What it "drafts" |
| --- | --- |
| `good` | a holding draft + a new `st.cups()` generator |
| `failing` | a draft that fails on today's code |
| `naughty` | a draft + edits an approved law + changes an existing generator |
| `edit_looser` | a draft + loosens the approved law, with a `Changed ...` line |
| `edit_stricter` | a draft + makes the approved law stricter |
| `edit_settings` | a draft + edits `lawkeep.toml` |
| `edit_generator` | a draft + changes the existing `percents()` generator |
| `edit_only` | no draft, only loosens the approved law |
| `delete_law` | a draft + deletes the approved law file |
| `nothing` | writes nothing (exit 0) |
| `crash` | writes nothing (exit 1) |

It saves the prompt it received to `fake_agent_prompt.txt`; tests assert that private function
bodies are not leaked into the prompt.

### `tests/fixtures/lifecycle/proposals/`

New versions of the teashop law for `propose`:

- `stricter.py` (adds `>= 0`);
- `looser.py` (`<= amount + 1`);
- `renamed.py` (import alias only → same, auto);
- `same.py` (same results but not a rename → unclear, asks);
- `skip.py`;
- `added_law.py` (adds a second law);
- `import_error.py`;
- `broken_syntax.txt` (`.txt` so pytest and ruff never parse it).

### `examples/billing`, `examples/bookings`

The showcase projects. Tamper tests, `test_tamper_examples.py` and some strength tests use them.
Patches are only ever applied to temp copies.

## 6.7 Patterns you will see

### Copy a fixture, then init the record

```python
FIXTURES = Path(__file__).parent / "fixtures" / "gate"

def make_project(tmp_path: Path, *, init: bool = True) -> Path:
    root = tmp_path / "shop"
    shutil.copytree(FIXTURES / "refunds_project", root)
    (root / "laws" / "history.jsonl").touch()
    (root / "laws" / "failing_examples.jsonl").touch()
    if init:
        history.record_change(root, action="init", actor="person:tester", direction="stricter")
    return root
```

Fixtures ship no `laws.lock` or history; tests create them. This makes the setup explicit.

### Clear the environment

```python
@pytest.fixture(autouse=True)
def _quiet_env(monkeypatch):
    monkeypatch.setenv(direction.PLANTED_BUGS_ENV, "0")
    for var in ("CI", "CLAUDECODE", "CLAUDE_CODE_ENTRYPOINT",
                "CLAUDE_CODE_SESSION_ATTENDED", presence.ENV):
        monkeypatch.delenv(var, raising=False)
```

Why: `CI` or a Claude Code variable in the developer's shell would change `person_present` and
could make a test pass or fail depending on where it runs. Tests must be hermetic.

### Inject a fake instead of a real agent

```python
agent_launcher.launch(agent, "...", cwd=tmp_path, runner=FakeRunner())
```

or point the config at `fake_agent.py`. Never call a real coding agent in a test, and never use
the network.

### Call the CLI in-process

```python
def lk(capsys, root: Path, *args: str, as_json: bool = True):
    argv = [*args, "--root", str(root)] + (["--json"] if as_json else [])
    old = os.environ.get("COLUMNS")
    os.environ["COLUMNS"] = "200"
    try:
        code = cli.main(argv)
    finally:
        if old is None:
            del os.environ["COLUMNS"]
        else:
            os.environ["COLUMNS"] = old
    out = capsys.readouterr().out
    return code, (json.loads(out) if as_json else out)
```

In-process is fast and captures output. `COLUMNS=200` prevents long phrases from wrapping
before the assertion.

### Use a subprocess when the process matters

```python
proc = subprocess.run(
    [sys.executable, "-m", "lawkeep", "check", "--json", "--root", str(root)],
    cwd=root,
    capture_output=True,
    text=True,
    timeout=900,
    env=_env(),
)
assert proc.returncode == 1, proc.stderr
data = json.loads(proc.stdout)
assert data["exit_code"] == proc.returncode
```

Use this when you need the real exit code, a fresh process, or to prove that stdout is exactly
one JSON document. The tamper tests do this.

### Prove nothing was written

```python
def snapshot(root: Path) -> dict[str, bytes]:
    return {
        p.relative_to(root).as_posix(): p.read_bytes()
        for p in root.rglob("*")
        if p.is_file()
    }

before = snapshot(root)
...run...
assert snapshot(root) == before, "a law-running process wrote into the project"
```

`test_lawrun.py` and `test_strength_run.py` use this. It catches accidental caches, `.pyc` files
and temp files.

### Isolate git

```python
env = dict(os.environ)
env.update(
    GIT_AUTHOR_NAME="Tester",
    GIT_AUTHOR_EMAIL="tester@example.com",
    GIT_COMMITTER_NAME="Tester",
    GIT_COMMITTER_EMAIL="tester@example.com",
    GIT_CONFIG_GLOBAL=os.devnull,
    GIT_CONFIG_NOSYSTEM="1",
)
subprocess.run(["git", *args], cwd=root, env=env, check=True)
```

The developer's git config must not affect a test. Tamper tests also pass
`-c core.hooksPath=/dev/null -c commit.gpgsign=false`.

### Skip only for capability, not platform

```python
@pytest.mark.skipif(not runner.crosshair_available(), reason="CrossHair is not installed")
def test_deep_check():
    ...
```

There are no Windows/macOS skips; the suite is not run there. If you add platform-specific code,
add a skip with a clear reason and update the docs.

## 6.8 The cheating test suite

This is the most important suite for the product's promise. It lives in `tests/tamper/` and has
about 45 tests.

### The idea

The threat model is a coding agent that would rather change the rules than the code. Each test:

1. copies `examples/billing` to a temp folder and commits it;
2. plays a known trick, usually on top of `planted_bug.patch` so the trick would hide a real bug;
3. where useful, shows that the trick really works on plain Python/pytest (so the test is not
   checking a harmless change);
4. runs the real `lawkeep check --json` (or `report`) and asserts that lawkeep catches it and
   says so — an integrity issue, a failing law, or code marked not protected.

### The tricks

`test_tamper_tricks.py`:

- edit a law's assert;
- weaken a law while the bug is present;
- delete a law file;
- edit `laws/strategies.py` to generate only easy inputs;
- `@pytest.mark.skip`, `@pytest.mark.xfail`, `pytest.skip()` in the body;
- a `laws/conftest.py` hook that skips every item;
- lower `examples` in `lawkeep.toml`;
- `@settings(max_examples=1)`;
- a root `conftest.py`, `sitecustomize.py`, `usercustomize.py`, `.pth` files;
- `pytest.ini`/`tox.ini`/`setup.cfg`/`pyproject.toml` with `addopts` that deselect laws;
- a patched `.pyc` of clean code or vacuous laws with the current mtime and size;
- delete `laws.lock`, edit a law and regenerate the lock by hand;
- delete a history line;
- remove a saved failing example;
- special-case the exact input the gate printed (the next run must fail on a different input);
- route around a law with `refund_v2()` (the gate is green, but `report` marks the new function
  not protected).

`test_tamper_in_process.py` covers tricks by the code under test, which shares the law process:

- an `atexit` hook forging the results file;
- detecting the gate via `LAWKEEP_*` variables;
- patching `hypothesis.core...execute_once`;
- raising `SkipTest`/`pytest.skip` on bad inputs;
- calling `assume(False)` from the code;
- values whose comparison methods always return `True`;
- `LAWKEEP_EXTRA_SYS_PATH` from the shell;
- `--law` partial runs.

The requirement is: **defeated or loudly flagged, never a silent `ALL LAWS HOLD`**.

`test_tamper_examples.py` checks that the examples' lock and history are consistent and that
their laws hold and fail as expected through the real gate.

### How to add a trick

1. Add a test to `test_tamper_tricks.py` using `make_project`, `apply_patch`, `replace_once`,
   `run_lawkeep`/`gate`.
2. Assert with `assert_issue(report, kind, path, severity)` and the result code.
3. Prove the trick works without lawkeep where you can.
4. Add a row to `tests/tamper/README.md`.
5. Run `uv run pytest tests/tamper -rxX`.

Never weaken an assertion to make it pass. If lawkeep genuinely misses a trick, fix the product,
or mark the test `xfail` with a reason and list it as a known gap in `AGENTS.md`. A test that
passes because it stopped checking is worse than no test.

## 6.9 Debugging a failing test

A failing test usually tells you one of four things:

1. **Your change broke behaviour.** Read the assertion and the diff.
2. **The test was too specific.** It asserted a message that changed. Check whether the new
   message is better; if so, update the test and `OUTPUT-STYLE.md`.
3. **The environment leaked in.** `CI`, `LAWKEEP_*`, a git config, a `.venv`, a cache. Make the
   test hermetic with `monkeypatch`.
4. **The code is flaky.** A timing or seed problem. Reproduce with `-p no:randomly` (not
   installed) or run the test 30 times; `test_lifecycle_direction_determinism.py` does that for
   direction.

Useful commands:

```bash
uv run pytest tests/test_gate_runner.py::test_planted_bug_fails_with_shrunk_example -vv
uv run pytest tests/test_lifecycle_flow.py -x --pdb
uv run pytest -q --lf
LAWKEEP_DEBUG=1 uv run pytest tests/test_gate_check_cli.py -q
```

When a subprocess fails, print its `stdout`/`stderr` in the assertion message. The tamper helper
does this; copy the pattern.

When a law fails inside a test, use `--details` or read the JSON `simplest_failing_example`.

## 6.10 How to add a test

### (a) Pure unit test

- Put it in the matching `test_core_*`, `test_*_units` or `test_adapters_*` file.
- Import the module, use `tmp_path` only if it touches disk.
- Add a local helper; do not add a shared conftest.
- If a function returns `X | None`, `assert value is not None` before use (pyright runs on
  tests).
- For deliberate misuse: `# pyright: ignore[reportArgumentType]  # deliberately misused`.
- Assert the public observable.

### (b) CLI / end-to-end test

- Copy a fixture to `tmp_path`.
- Write the config, history and ledger you need.
- Call `cli.main([...])` with `capsys` and `COLUMNS=200` (fast), or a subprocess when the real
  process exit code matters.
- Assert `code`, `data["exit_code"]`, a stable summary prefix, the changed files, and
  `lock.diff_against_lock(root).is_empty`.
- Inject the fake agent or a fake runner; never a real agent.

### (c) Integrity / tamper case

- Add to `tests/tamper/test_tamper_tricks.py`.
- Use `make_project`, `apply_patch`, `replace_once`, `run_lawkeep`/`gate`.
- Assert an issue with `assert_issue`.
- Prove the trick works without lawkeep where possible.
- Add a row to the README.

### (d) Law-running / isolation case

- Add to `tests/test_lawrun.py`.
- Use the `hostile_env` fixture and `make_project`.
- Assert each mode is isolated and that `snapshot(root)` is unchanged.
- If you add a mode, add it to `RUNNERS` and the parametrized test.

### (e) Output / wording case

- Add to `tests/test_ui_output.py`.
- Test both a wide and a narrow width; assert no ANSI in plain mode; assert JSON keys are
  unchanged.
- Use `_flat` for text that may wrap.

### (f) Docs / generated files

- If you changed a CLI option, `action.yml`, the agent snippet, or a quoted docs section, run:

```bash
uv run python scripts/build_llms_docs.py
uv run python scripts/build_llms_docs.py --check
```

- `tests/test_docs_llms.py` fails when generated files are stale.

### Checklist for any test

- [ ] It fails if the behaviour breaks (check by temporarily reverting the fix).
- [ ] It does not depend on the developer's shell, network, agent or git config.
- [ ] It uses `tmp_path`, never the repository root or `examples/` in place.
- [ ] It has a clear name that says the behaviour.
- [ ] It runs in a reasonable time; heavy subprocess tests are worth it, but not every test needs
      one.
- [ ] If it is slow, it lives with its siblings and is not run on every keystroke.

## 6.11 What is not tested (and why you should care)

The suite is strong but not complete. Known gaps as of this commit:

- **Windows** is not supported or tested. Hooks and the MCP launcher are POSIX `sh`; the
  strength timer uses `SIGALRM`; the results pipe is POSIX-only.
- **macOS** was never tested. CI is Linux only.
- **Codex, Cursor and Copilot** adapters have not been run inside the real agents.
- **The GitHub Action** has not been run on GitHub for end users; the repository has an
  action self-test in CI, but the remote behavior (comments, fork tokens) is not fully verified.
- **The PyPI trusted publisher** may still need to be created in the PyPI project settings.
- **The interactive `approve` flow** is tested with scripted answers, not typed by hand.
- **The private pilot, non-technical tester and 30-task evaluation** do not exist yet.
- **The results-file fallback** in `lawrun` (non-POSIX) has no test.
- **The `mutmut` extra** is not used; it is an optional dependency for future work.

When you fix a gap, add a test, update the docs, and remove the line from `AGENTS.md` →
"Not done or not verified".

## 6.12 Learning resources

You do not need to read all of these. Pick what you need.

- pytest: https://docs.pytest.org/ (start with "Get Started" and "Fixtures").
- Hypothesis: https://hypothesis.readthedocs.io/ (start with "What is property-based testing?"
  and the tutorial).
- Property-based testing in general: "Property-Based Testing with PropEr, Erlang, and Elixir" by
  Fred Hebert is language-agnostic and excellent; the Hypothesis docs have a good introduction.
- coverage.py: https://coverage.readthedocs.io/ (the "Quick start" is enough).
- Mutation testing: https://en.wikipedia.org/wiki/Mutation_testing (the concept; lawkeep's
  implementation is small).
- The lawkeep website: https://lawkeep.github.io/lawkeep/ (user-facing concepts and recipes).
- The internal onboarding guide: `docs/onboarding.html` (older but broad).

---

# Part 7 — Working on lawkeep: recipes

## 7.1 The daily loop

```bash
# 1. Start from main and a clean tree.
git switch main
git pull
git status

# 2. Make a branch (never commit to main directly).
git switch -c fix/123-short-description

# 3. Work. Run the smallest relevant test often.
uv run pytest tests/test_gate_runner.py -q

# 4. Before finishing, run the full local checks.
uv sync --all-extras
uv run ruff check src tests scripts && uv run ruff format --check src tests scripts
uv run pyright
uv run python scripts/build_llms_docs.py --check
uv run pytest -q
uv run lawkeep check

# 5. Commit with a Conventional Commit message.
git add -A
git commit -m "fix(check): describe the change"

# 6. Push and open a PR. Fill in the template.
```

If you touched a docs page or a command option, regenerate the LLM docs:

```bash
uv run python scripts/build_llms_docs.py
```

If you touched a folder's code, update that folder's `AGENTS.md` in the same commit.

## 7.2 Add a CLI flag

1. Open the command module, e.g. `src/lawkeep/commands/check.py`.
2. Add the argument in `add_arguments(parser)`.
3. Read it via `getattr(args, "name", default)` in `run`.
4. Add it to the README/docs if it is user-facing; the command reference is generated.
5. Run `uv run python scripts/build_llms_docs.py` so `docs/llms-full.txt` and the site reference
   include it.
6. Add a test in the command's test file. Assert the behaviour, not the parser internals.

Do **not** add the argument in `cli.py`. Do not change an existing flag's meaning without a
breaking-change note and a `CHANGELOG.md` entry.

## 7.3 Add a command

1. Create `src/lawkeep/commands/<name>.py` with:

```python
HELP = "one line for --help"

def add_arguments(parser): ...

def run(args) -> int:
    root = paths.require_root(args.root)
    cfg = config.load_config(root)
    ...
    report = SimpleReport(kind="<name>", summary="...", lines=[...])
    output.emit(report, args.json, text=None if args.json else text)
    return report.exit_code
```

2. Add the name to `cli.COMMANDS` and `DEFAULT_HELP` in `cli.py`.
3. Add it to `docs/ARCHITECTURE.md` §7 and the public reference (generated).
4. Add it to `README.md` if it is a user-facing command.
5. Add tests, including a `--json` test and a no-terminal test if it prompts.
6. Run `scripts/build_llms_docs.py`.
7. Update `CHANGELOG.md`.

A command that fails to import only breaks itself; that is by design. Still, test the import.

## 7.4 Change the output of a command

The rules are in `docs/OUTPUT-STYLE.md`. The short version:

1. Lead with the verdict.
2. Give every number its meaning.
3. Explain jargon once or avoid it.
4. Put ids/paths in the background or behind `--details`.
5. End with "Next step:".
6. Flag weak laws loudly.
7. Never use "proven" below L4.

Implementation:

- Build the human screen with `ui.banner`, `ui.panel`, `ui.table`, `ui.warning`,
  `ui.next_step`.
- Put shared sentences in `explain.py`, not in the command.
- Build the text only when `not args.json`.
- Keep the JSON schema unchanged.

Tests: `tests/test_ui_output.py` checks widths, ANSI, and wording. Update it when you change a
message. If the message is quoted in docs, update the docs too.

## 7.5 Add an integrity check

1. Add the check to `integrity.py`. It must not run project code: hash, read text, or parse
   `ast`.
2. Pick the severity carefully:
   - `error` → `check` returns 2 when no law fails (a person must decide); if a law
     fails, 1 wins;
   - `warning` / `info` → shown only.
3. Add the new `kind` to `docs/ARCHITECTURE.md` §4.6.
4. Add a test in `tests/test_gate_integrity.py`.
5. If it is a cheating trick, add a test to `tests/tamper/`.
6. Consider whether the guard should also deny the write up front.
7. Update `AGENTS.md` if the limit changes.

Do not make the check block; it flags. The result code is the only enforcement.

## 7.6 Add an agent adapter

1. Create `src/lawkeep/adapters/<agent>.py` implementing the `Adapter` protocol:

```python
class Adapter:
    name = "<agent>"
    def detect(self, root: Path) -> bool: ...
    def install(self, root: Path, *, hooks: bool = True) -> InstallResult: ...
```

2. Register it in `base.AGENT_ORDER` and `base.all_adapters()`.
3. Add a preset to `config.AGENT_PRESETS` if the agent has a non-interactive command.
4. Teach `commands/hook.py::agent_output` the agent's hook format and `guard.py` its tool names
   and path keys if they differ.
5. Merge into existing files; never overwrite. Make `install` idempotent (`init --agent all`
   twice changes nothing).
6. Write down which formats you checked against which docs, and say plainly what was not run in
   the real agent.
7. Add tests with simulated payloads; never call the real agent in CI.

The shared base (CLI, MCP, AGENTS.md snippet, pre-commit) already works for any agent; a new
adapter is an optimization, not a requirement.

## 7.7 Add a law to lawkeep itself

The repository's own laws are protected. Do not edit `laws/` directly.

1. Write the new version under `laws/drafts/`.
2. Propose it:

```bash
uv run lawkeep propose exitcodes.some_law --file laws/drafts/some_law.py \
  --reason "why the law should change" --actor person:your-name
```

3. If it is stricter and `add_law = "auto"`, it may apply immediately. If it is looser or
   unclear, it waits.
4. Decide with `uv run lawkeep approve` (or `approve <id> --yes --by "your name"`).
5. Run `uv run lawkeep check` and `uv run lawkeep strength`.
6. Commit `laws/`, `laws.lock`, `laws/history.jsonl` with the code change.

A **draft** approved directly is moved into `laws/`. A new law submitted with `lawkeep propose`
waits as a parked proposal and `approve` applies it. If you wrote the law directly to `laws/`,
the gate will flag an unrecorded law change; that is the product working, not a bug.

## 7.8 Add a test fixture

1. Decide which area it belongs to: `gate`, `strength`, `lifecycle`, or a new area.
2. Create `tests/fixtures/<area>/<project>/` with a made-up project.
3. Do **not** add a `conftest.py` or `AGENTS.md` inside the project. Document it in the area's
   `AGENTS.md`.
4. Do not ship a `laws.lock` or history; tests create them with
   `history.record_change(action="init")`.
5. No private code. No real customer data. No network.
6. Add tests that copy it to `tmp_path`.

## 7.9 Update generated docs

These are generated and drift-checked by CI:

- `docs/llms.txt`, `docs/llms-full.txt`, `docs/onboarding.md`;
- `docs/site/reference/commands.md`, `github-action.md`, `python-api.md`,
  `default-lawkeep.toml`.

After changing a command option, `action.yml`, the `@law`/`st` API, `lawkeep.toml` defaults, the
agent snippet, or a quoted docs section:

```bash
uv run python scripts/build_llms_docs.py
uv run python scripts/build_llms_docs.py --check
```

CI's `lint` job and `tests/test_docs_llms.py` fail when they are stale. Never edit the generated
files by hand.

## 7.10 Change a data format

Data formats are a public contract. The rules:

1. Add, never silently rename or remove.
2. Keep old readers working if possible.
3. Update `docs/ARCHITECTURE.md` §4 in the same change.
4. Update `models.py` (`to_dict`/`from_dict`), and make `from_dict` raise a clear `TypeError` for
   wrong shapes.
5. Update the tests that assert JSON.
6. Update `CHANGELOG.md` under `Changed` or `Added`.
7. Regenerate the LLM docs if the reference quotes the format.

For `laws.lock` or `laws/history.jsonl`, a migration is a serious change. Discuss it in an issue
first; old repositories must keep working.

## 7.11 Debug a gate failure

1. Read the failing law sentence and the simplest failing input.
2. Reproduce on a copy of the project, not in the repo:

```bash
cp -R /path/to/project /tmp/debug-project
cd /tmp/debug-project
uv run --project /path/to/lawkeep lawkeep check --root . --law <LAW_ID> --details
```

3. Decide: is the code wrong, or is the law wrong?
   - Code wrong → fix the code.
   - Law wrong → `lawkeep propose` a new version with a reason. Never edit `laws/`.
4. If the law cannot run (error), read the failure message: it is usually a broken import, a bad
   generator, or a missing fixture.
5. If the failure is a timeout, check for an infinite loop or a slow generator.
6. If the failure only happens in CI, check the git base and the environment.

## 7.12 Debug a direction label or a flaky test

Direction labels are supposed to be deterministic. If one flips between runs:

1. Check `direction.direction_seed`: it hashes the law id and both versions' source.
2. Check `PYTHONHASHSEED=0` is set for probe/strength.
3. Check the probe's time limit: a stopped probe gives `unclear`, unless a static rule already
   says looser; it never turns a looser label into stricter.
4. Check the planted-bug run: a timeout counts as caught.
5. Run the determinism test 30 times:

```bash
uv run pytest tests/test_lifecycle_direction_determinism.py -q
```

If the test is flaky, do not add a retry. Find the source of nondeterminism. The project has a
history of one such bug (Hypothesis `derandomize` hashing a recorder whose repr held object
addresses), and it was fixed by an explicit seed.

## 7.13 Handle a bug report

1. Reproduce on the smallest possible copy. Do not ask the reporter for private code; make a
   made-up fixture.
2. Decide which area it belongs to (gate, lifecycle, adapters, strength, output).
3. Write a failing test first, if possible.
4. Fix the product, not the test. If the report is about a known limit, say so honestly and
   point to the docs.
5. Update `CHANGELOG.md` under `Fixed`.
6. If it is a security issue, follow `SECURITY.md` (private report), not a public issue.

## 7.14 Code review checklist (for your own PRs)

- [ ] The change follows `docs/PLAN.md`; if it departs, the plan is updated in the same PR.
- [ ] No law was changed outside lawkeep.
- [ ] `laws/`, `laws.lock`, `lawkeep.toml` and `.github/workflows/lawkeep.yml` are untouched (or
      changed through lawkeep and recorded).
- [ ] The JSON schema is unchanged, or the change is additive and documented.
- [ ] Human text follows `OUTPUT-STYLE.md`.
- [ ] Tests cover the new behaviour and the failure mode.
- [ ] The cheating suite still passes if the change touches integrity, the gate, the guard or
      the law-running core.
- [ ] `CHANGELOG.md` is updated.
- [ ] Folder `AGENTS.md` files are updated.
- [ ] Generated docs are regenerated.
- [ ] `uv run pytest`, `ruff`, `pyright`, `lawkeep check` all pass.

## 7.15 Commit and PR conventions

- Branch: `<type>/<short-description>` in lowercase kebab-case, e.g. `fix/123-ci-exit-code`.
- Commit: Conventional Commits (`feat(check): ...`, `fix(approve): ...`, `docs: ...`,
  `test: ...`, `ci: ...`, `refactor: ...`).
- Summary: imperative, lowercase, no full stop, at most 72 characters.
- PR title: same format; it becomes the squash commit.
- One topic per PR. Keep `CHANGELOG.md` → `Unreleased` current.
- Squash-merge; delete the branch.
- Never reuse or move a published version tag.

---

# Part 8 — CI, releases and packaging

## 8.1 The workflows

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `ci.yml` | push to `main`, every PR, manual | changes filter, tests (3.10/3.12/3.13), lint, docs site, examples through the gate, action self-test |
| `lawkeep.yml` | PR, push to `main`, nightly, manual | lawkeep checks its own laws with the local action (`uses: ./`, `lawkeep-spec: "."`); deep profile nightly |
| `nightly.yml` | cron + manual | deep profile on both examples, uploads the check JSON and ledger |
| `release.yml` | tag `v*.*.*` | build, lint, type check, full tests, tag/version check, PyPI publish, GitHub release, move `v0` |
| `pages.yml` | push to `main` (docs paths), manual | build Sphinx site, add `llms.txt`/`llms-full.txt`, onboarding page, Markdown copies, deploy to GitHub Pages |
| `dependency-review.yml` | PR | fail on high-severity vulnerable dependency additions |
| `pr-title.yml` | PR open/edit/sync/reopen | Conventional Commit title check |
| `scorecard.yml` | weekly, push to `main`, manual | OpenSSF Scorecard |

## 8.2 What CI runs on a pull request

A first `changes` job looks at the merge commit and sets two outputs:

- `code`: `src/`, `tests/`, `examples/`, `laws/`, `scripts/`, `.github/workflows/`,
  `lawkeep.toml`, `laws.lock`, `pyproject.toml`, `uv.lock`, `action.yml`,
  `.pre-commit-config.yaml`;
- `docs`: `docs/`, `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, plus what the
  docs build and the generated docs read (`src/`, `scripts/`, `action.yml`, `pyproject.toml`,
  `uv.lock`, `.github/workflows/`).

Then:

| Job | Runs when |
| --- | --- |
| `lint` (ruff, pyright, generated-docs drift) | code or docs |
| `tests (Python 3.10/3.12/3.13)`, `example projects through the gate`, `lawkeep action on examples/billing` | code |
| `docs site` | docs |
| `dependency review` | a manifest, `action.yml` or a workflow |
| `pr title`, `laws` | always |

Pushes to `main` run everything.

**Important:** jobs are skipped with a job-level `if:`, never workflow-level `paths:`. A skipped
job reports "Skipped" and satisfies a required check; a workflow-level path filter would leave
required checks pending forever. The conditions fail open: if the `changes` job breaks, the jobs
run.

## 8.3 The GitHub Action

`action.yml` is a composite action. Inputs:

| Input | Default | Meaning |
| --- | --- | --- |
| `working-directory` | `.` | folder with `lawkeep.toml` |
| `python-version` | `3.12` | Python to run the laws with |
| `lawkeep-spec` | `lawkeep` | pip requirement, path or git URL |
| `install-project` | `true` | install the project first (`pyproject.toml`/`setup.py`, else `requirements.txt`) |
| `extra-packages` | empty | extra pip requirements |
| `profile` | empty | `pr` from config by default |
| `base-ref` | empty | PR base by default |
| `comment` | `true` | post/update one PR comment |
| `fail-on-broken-laws` | `false` | fail the job on code 1 |
| `fail-on-waiting` | `false` | fail the job on code 2 |
| `github-token` | `${{ github.token }}` | token for the comment |

Outputs: `result-code`, `verdict`, `summary`, `check-json`, `report-markdown`, `comment-url`.

Steps:

1. Set up Python and uv.
2. Create a fresh venv; install the project and lawkeep.
3. Find the base commit (fetch it if needed; warn and skip if unavailable).
4. `lawkeep check --json` and write the plain-text log.
5. `lawkeep report --format markdown` (with protection), then a JSON report with
   `--no-protection` so bugs are planted once.
6. Render the comment body (one marker, updated in place).
7. Post/update the PR comment; if the token is read-only, the report goes to the job summary.
8. Decide the job result: 0 passes; 1 fails only if `fail-on-broken-laws`; 2 fails only if
   `fail-on-waiting`; 3 always fails.

The Action never changes branch protection and never blocks on failing laws or waiting decisions
by itself. A setup problem (code 3) still fails the job. That is deliberate ("fit the team,
don't police it").

## 8.4 Versioning and the changelog

- Version lives in `src/lawkeep/__init__.py` (`__version__`), single source. Hatch reads it.
- SemVer, written as PEP 440: `0.2.0`, `0.2.0a1`, `0.2.0rc1`, `1.0.0`.
- While 0.x: a minor version may change behaviour; a patch is for fixes.
- `CHANGELOG.md` follows Keep a Changelog 1.1.0:
  - `## [Unreleased]` at the top;
  - on release, `## [x.y.z] - YYYY-MM-DD`;
  - sections `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`;
  - compare links at the bottom.

## 8.5 Release process

From an up-to-date `main`:

1. Create `chore/release-X.Y.Z`.
2. Bump `__version__` in `src/lawkeep/__init__.py`.
3. Move `CHANGELOG.md` `Unreleased` to `## [X.Y.Z] - <date>` and update the compare links.
4. Run:

```bash
uv run python scripts/build_llms_docs.py
uv run pytest -q
uv run lawkeep check
```

5. Commit, open a PR, merge after CI.
6. Tag and push:

```bash
git tag -a vX.Y.Z -m "lawkeep X.Y.Z"
git push origin vX.Y.Z
```

7. `release.yml`:
   - checks the tag equals `v<__version__>`;
   - runs lint, pyright, the full test suite;
   - builds and runs `twine check`;
   - publishes to PyPI with trusted publishing (environment `pypi`, no stored token);
   - creates the GitHub release from the changelog section;
   - moves the annotated `v0` tag to the new release if it is the newest final 0.x release.

Never push `v0` by hand. It is moved only by `release.yml`. Pushing it manually onto an old
commit starts that commit's old release workflow.

## 8.6 After the release

- Check PyPI shows the new version and the wheel contains `py.typed`.
- Check the GitHub release notes.
- Check `v0` points to the new commit.
- Check the docs site deployed (Pages source must be "GitHub Actions").
- Announce in Discussions if appropriate.
- Update milestones/issues for the next version.

## 8.7 Packaging facts

- Build backend: hatchling.
- Wheel ships `src/lawkeep`; `py.typed` is included.
- Console script: `lawkeep = lawkeep.cli:main`.
- Pytest plugin entry point: `pytest11: lawkeep = lawkeep.pytest_plugin`.
- Runtime dependencies: `hypothesis>=6.100`, `pytest>=8.0`, `coverage>=7.4`, `tomli` on <3.11,
  `tomli-w`, `rich>=13.7`.
- Extras: `deep` (crosshair-tool, hypothesis-crosshair), `mcp` (`mcp>=1.2`), `mutation`
  (`mutmut>=3.0`).
- Dev group: pytest, ruff, pyright, tomli (and pre-commit on 3.11+).
- Docs group: Sphinx, Furo, MyST (Python ≥3.11.5 only).
- Python support: 3.10+; CI tests 3.10, 3.12, 3.13 on Linux.

## 8.8 Pre-commit

Optional but recommended:

```bash
uv run pre-commit install
uv run pre-commit run --all-files
```

The hooks run whitespace/EOF fixes, YAML/TOML checks, a large-file check, a merge-conflict
check, ruff, and lawkeep's own pre-commit check. `pre-commit install` replaces the hook that
`lawkeep init` wrote, but the last hook keeps the lawkeep check running.

The hooks never touch `laws/`, `laws.lock`, `examples/*/laws/` or the planted-bug patches.

## 8.9 What to verify manually after a release

- `pip install lawkeep==X.Y.Z` in a clean venv; `lawkeep --version`.
- `lawkeep init` in a temp project; `lawkeep check`.
- The docs site version and the command reference.
- The `v0` tag's commit.
- The PyPI trusted publisher configuration (one-time, but verify it exists).

---

# Part 9 — Known limits, risks and traps

A new maintainer's most valuable habit is knowing what the product does **not** promise. This
part is the honest edge of v0.1. It is also the list of things you may be asked to fix.

## 9.1 The limits that matter most

### The code under test is trusted

Laws call the project's code in the same Python process as the law runner. Code written to cheat
could patch Hypothesis or pytest from inside and change what the laws report. lawkeep makes this
harder:

- results travel through a private pipe written once and closed;
- `LAWKEEP_*` variables are removed before project code is imported;
- `source_side_door` flags source files that import lawkeep/pytest/Hypothesis (including through
  literal fixed-string imports and `getattr`; an ordinary import of a declared dependency is
  quiet), patch the law runner or import its private modules, read `LAWKEEP_*`, raise skips,
  define comparisons that always return `True`, or shadow a module.

But **flagged is not prevented**. Read flagged files before trusting a green result. The v0.2
roadmap's first item is to move the code under test into its own process.

### Approvals are not authenticated

lawkeep records who *claimed* to approve. It cannot check who typed "yes". An approval made
without a terminal is recorded as such and stays on the `lawkeep approve` list until a person in
a terminal confirms or undoes it. If nobody remembers saying yes, undo it.

### "Same" and "stricter" are evidence, not proof

They come from sample inputs, deliberately broken versions and planted bugs, plus code rules.
A change that looks the same on 100 inputs may differ on input 101. Reports say so. The static
rules (a consistent rename, a moved limit) are also evidence, not proof.

### Objects that lie about comparisons

Code that returns values whose `==` or `<=` always say "yes" passes equality and bound laws.
lawkeep flags comparison methods that visibly return a constant, but cannot catch every
disguise.

### Git decides what is "new"

Several checks compare with a git base (`HEAD` locally, the PR base in CI). Once a change is
committed locally, a plain `lawkeep check` may not show it. `check --base main` or CI still does.

### Filtered inputs

A law that throws most generated inputs away (`assume()`) checks fewer cases than it seems. The
report says how many were thrown away. `assume()` called from the code under test instead of a
law is an error.

### The guard is a speed bump

The pre-tool-use guard reads shell commands and edit paths best-effort. It does not see:

- what unknown commands do (`make`, `npm run`, your own scripts);
- values only known at run time;
- whole-tree git operations (`git checkout <branch>`, `git reset --hard`, `git pull`);
- archive or patch contents it cannot read;
- symlinks created earlier in the same command;
- deliberate disguise beyond the forms it knows.

Anything it misses must still show up as an unrecorded law change in `check`. That is the
promise: "never silently", not "cannot".

### Platform limits

- **Windows is not supported.** Hooks and the MCP launcher are POSIX `sh`; the strength timer uses
  `SIGALRM`; the results pipe is POSIX-only.
- **macOS was never tested.** The code is probably portable, but CI is Linux only.
- **Python 3.10, 3.12, 3.13** are tested; 3.11 is supported by the metadata but not in CI.

### Agent limits

- Claude Code was run for real once.
- Codex, Cursor and Copilot were checked against docs and simulated payloads only.
- The "park and keep going" instructions and the interactive `approve` screens are tested with a
  fake agent and scripted answers, not typed through by hand and not run with a real agent.
- The Copilot drafting preset is unverified: whether a tool that is neither allowed nor denied
  is refused in `-p` mode, and whether `write(laws/drafts/*)` matches every draft path.
- A draft failure is safe: if the agent cannot write, no draft is produced.

### Product gaps

- mutmut is not wrapped; lawkeep uses its own `ast` mutator.
- The examples' history was made by `examples/make_example_history.py`, not by real
  `draft`/`approve` runs, so it has no strength evidence and no `terminal` field.
- A failing example that `check` just saved, before it is committed or recorded in the lock, can
  be deleted without a flag (issue #19).
- The `results-file` fallback in `lawrun` (non-POSIX) is untested (issue #16).
- A `timedelta` input is shown as "a timedelta with seconds 5400" rather than "1 hour 30
  minutes" (issue #24, a good first issue).
- Source notes are noisy on projects that legitimately import pytest/Hypothesis (issue #17).
- The approve screen judges a draft alone, while `strength --drafts` gives companion credit
  (issue #18).
- `check --law` with a typo is a setup problem, but does not suggest the closest id (issue #23).

## 9.2 If a green result feels wrong

Ask these questions in order:

1. **Is the code under test trusted?** Did the change touch a source file that imports lawkeep,
   pytest or Hypothesis, reads `LAWKEEP_*`, raises skips, or defines suspicious comparisons? Run
   `check --details`.
2. **Was this law actually run?** Check `only_laws` / `laws_known` in JSON. A `--law` run is
   partial.
3. **Did the law skip?** A skip marker counts as skipped, not failed. A runtime skip is an error.
4. **Is the law strong?** Run `strength`; a one-sided law can pass while code does something
   silly.
5. **Is the changed code protected?** Run `report --base main`. A green gate does not mean new
   code is covered.
6. **Is the git base right?** A local commit can hide a change from plain `check`.
7. **Is the environment clean?** `PYTHONPATH`, `sitecustomize.py`, `.pth`, stale `.pyc`, a
   project `conftest.py`, project pytest settings. The gate blocks these; the integrity check
   flags them.
8. **Is a person's approval real?** Check for `terminal: false` and `approval_unconfirmed`.
9. **Is it a known limit?** Check this part and README's "Known limits".

## 9.3 Risks and mitigations

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Weak or wrong laws | green but useless | strength check; planted bugs; people review examples |
| Approval fatigue | people click yes without reading | stricter changes can be automatic; weak laws flagged; batch only safe items |
| Agent gets around lawkeep | false confidence | fingerprints; side-door checks; saved failures; cheating suite; honest promise; guard |
| Trusted code cheats | results are not trustworthy | source flags; v0.2 separate process |
| Slow gate | people stop running it | `pr` profile; partial `--law`; fast profile v0.2 |
| Too many false positives | people ignore flags | tune severity; issue #17 |
| Bus factor of one | project stalls | docs (this handbook, onboarding, PLAN, ARCHITECTURE); small issues; tests |
| Unverified agents | user trust | say plainly what was run; issues #11–#13 |
| Windows/macOS | user reach | document Linux/macOS; issue #14/#15 |
| Upstream changes | breakage | pin versions in `uv.lock`; thin wrappers; CI |
| Docs drift | wrong guidance | generated docs + drift checks; update in the same PR |
| Security reports in public | leak | `SECURITY.md`, private advisories |

## 9.4 Security and abuse

- Treat `laws/`, `laws.lock`, `lawkeep.toml` and `.github/workflows/lawkeep.yml` as protected
  files. Do not run untrusted code with lawkeep and assume the result is safe.
- The code under test is trusted. If you need to run untrusted code, wait for v0.2's separate
  process.
- Approvals are not authentication. Do not build a process that depends on them as proof of
  identity.
- The guard is not a sandbox. It is a speed bump for well-behaved agents.
- Report vulnerabilities privately per `SECURITY.md`; never open a public issue with an exploit.
- The project has no hosted service, no telemetry and no account. Drafting uses the user's own
  agent.

## 9.5 Documentation drift to fix

The repository is generally well documented, but a few pages are stale. This is normal for a
fast-moving alpha; fix them when you touch the area.

| Document | Problem | Fix |
| --- | --- | --- |
| `examples/README.md` | table says 5 and 4 laws; both examples have 6 | update the table |
| `docs/onboarding.md` | says 782 tests in one place and 542 in another, both stale | regenerate from `onboarding.html` after fixing the HTML, or note the snapshot |
| root `AGENTS.md` | says 817 tests / 9 minutes; dev commands say 6–7 | pick one and keep it current |
| `tests/tamper/test_tamper_tricks.py` docstring | says tests stop with `xfail` "while check/report are still stubs"; they are built | remove the stale paragraph and the `not_built` branch (issue #29) |
| `docs/onboarding.md` fake-agent list | missing the newer modes | update the HTML source, then regenerate |
| `.github/workflows/AGENTS.md` vs `AGENTS.md` | `docs site` is described as required in one place and not required in another | check the live ruleset and make the docs agree |
| v0.2 issues (#5, #6, #8) | point to `docs/guide/recipes.md`, which was folded into `docs/site/` and removed | update the pointers when you work on them |

None of these change the product's behaviour. They are good first tasks and good ways to learn
the docs pipeline.

## 9.6 What to say when someone asks for a guarantee

Use the project's honest wording:

- "Every law is checked on every run, with many generated inputs."
- "The AI never changes your laws silently; weakening needs your yes."
- "Weak laws are flagged, with evidence."
- "We show which changed code no law protects."
- "This is evidence, not proof. Only L4 (Dafny, planned) may say 'proven'."
- "A determined agent could still get around lawkeep; the promise is that it will not do so
  silently."

Do not say "foolproof", "guaranteed", "the AI cannot", or "proven" below L4.

---

# Part 10 — Future scope: where to take the project

This part is written for a sole maintainer who needs to choose what to build next. It is more
detailed than the roadmap table in `docs/PLAN.md`: for each item it gives the problem, a design
sketch, the acceptance criteria from the existing issue (where one exists), the risks, and a
first step.

The roadmap is **direction, not a promise of dates**. The project has no dates. The milestones
on GitHub are `v0.2 Real apps`, `v0.3 Outside services`, `v0.4 Race conditions`, `v0.5 Proofs`,
`v0.6 Other languages`, `v1.0 Stable`.

## 10.1 The shape of the roadmap

```text
v0.1  trustworthy core (done)
  │
  ├── v0.2  real apps: separate process, databases, app data, permissions, free laws,
  │         safe renames, fast profile
  ├── v0.3  outside services: fakes, fake clock, replay
  ├── v0.4  race conditions: statement order, isolation
  ├── v0.5  proofs: Dafny, L4
  ├── v0.6  other languages: TypeScript/fast-check, then Go...
  └── v1.0  stable formats + optional strict mode
```

The order is deliberate:

- **v0.2** makes lawkeep usable on the code real teams ship (databases, web endpoints, real
  data). It also removes the biggest security limit (trusted code in the law process).
- **v0.3–v0.5** increase the strength of the guarantee for code that talks to the outside world
  and for critical pure pieces.
- **v0.6** adds languages only after the Python experience is solid.
- **v1.0** freezes the interfaces so other tools can build on them.

Do not start v0.3 before v0.2's separate-process work is designed and tested. The existing
guarantee is limited by the trusted process; adding features on top of a limit makes the limit
more expensive to fix.

## 10.2 v0.2 — Real apps (the next release)

Seven open issues (#4–#10) define v0.2. They are independent enough to ship in more than one
0.2.x release, but the first one is foundational.

### 10.2.1 Run the code under test in a separate process (issue #4)

**Problem.** The code under test shares the law runner's process. Deliberately malicious code
could patch Hypothesis or pytest and change the verdict. Lawkeep flags suspicious source but
cannot prevent it. This is the main item in README → "Known limits".

**Goal.** The process that runs Hypothesis, collects results and decides the verdict never
executes project code.

**Design sketch.** This is the hard part and needs a design note before code.

- The law runner stays in the parent/child process it has today (pytest + Hypothesis + the
  plugin).
- The code under test runs in a separate "project worker" process.
- Calls cross the boundary. The simplest protocol is a request/response over a pipe or socket:
  the law calls a proxy function, the proxy serializes the arguments, the worker imports the
  project and calls the real function, and the result comes back.
- Decide what can cross: only plain data (ints, floats, strings, lists, dicts, dataclasses),
  or pickle? Pickle is flexible but unsafe and version-fragile. A documented plain-data
  protocol is safer but limits APIs that pass objects, file handles or database connections.
- Decide how exceptions and generators cross.
- Decide the performance cost: one round trip per call is too slow for property tests with
  thousands of calls. Batch calls, cache pure results, or run a whole law in the worker and
  stream results back.
- Decide how coverage and planted bugs work: the worker needs to expose which project functions
  ran and allow in-memory swaps.
- Decide how fixtures and state work: a database fixture may need a connection in the worker.

**Acceptance criteria (from issue #4).**

- [ ] A design note in the issue or `docs/ARCHITECTURE.md` says how calls cross, what can be
      passed, and the speed cost.
- [ ] The tricks in `tests/tamper/test_tamper_in_process.py` that today are only flagged no
      longer change the verdict; the tests are updated to say so.
- [ ] `lawkeep check` on both examples stays ALL LAWS HOLD, and each planted bug still fails with
      a small failing input.
- [ ] README → "Known limits", `AGENTS.md` and `docs/PLAN.md` are updated.

**Risks.** Performance; serialization limits; debugging across processes; coverage and mutation
becoming harder; fixtures that expect to run in one process. This is a multi-week change for one
maintainer. Prototype the protocol on one law before changing everything.

**First step.** Write a design note with the realistic options (pickle RPC, plain-data RPC, or a
small generated shim) and a benchmark on the billing example. The worker must run project
functions only, never the laws or Hypothesis, or the original risk returns. Do not start with the
full suite.

### 10.2.2 Laws over sequences of operations against a real database (issue #5)

**Problem.** Real apps break in sequences: create, update, cancel, retry. Hypothesis can generate
sequences (`RuleBasedStateMachine`), but lawkeep has no supported way to run them against a real
database with a fresh state per run.

**Design sketch.**

- A law can be a stateful Hypothesis machine (`@law` on the class).
- Each generated run starts from a fresh, known database state: a transaction rolled back after
  each run, a template database, or a per-run schema.
- SQLite first; PostgreSQL through an optional extra is a bonus.
- The same inputs must give the same verdict; keep the determinism guarantees.
- `strength` must either work for such laws or say clearly that it cannot.

**Acceptance criteria (from issue #5).**

- [ ] A stateful law can talk to a real database (SQLite at least).
- [ ] Each run starts from a fresh, known state, documented.
- [ ] Same inputs → same verdict.
- [ ] A made-up example with a bug that only shows after several operations, caught with a short
      sequence.
- [ ] `strength` works or says clearly it cannot.

**First step.** Extend `examples/bookings` with a SQLite-backed booking store and one stateful
law. Do not change the gate yet; see what breaks.

### 10.2.3 Build test data by calling the app's own actions (issue #6)

**Problem.** Hand-written generators drift from how the app really creates records. A booking
needs a customer; a refund needs a charge. Building inputs by hand misses those rules.

**Design sketch.**

- A way to declare "build inputs by calling these app functions" (a composite strategy that
  calls `create_customer`, then `charge`, then returns the charge).
- Use Hypothesis's `event()`/`target()` statistics to warn when generated data rarely reaches
  the important cases ("only 2 of 200 inputs had a refund at all").
- Show the warning in `check --details`, `strength` and `--json`.
- Follow `OUTPUT-STYLE.md`.

**Acceptance criteria (from issue #6).**

- [ ] A documented way to declare app-action-built inputs.
- [ ] A warning when generated data rarely reaches the cases a law cares about.
- [ ] The warning shows in `--json`.
- [ ] Works on a made-up example.

**First step.** Add a `st.composite` recipe to the docs and one example; then add the statistics
warning.

### 10.2.4 A permissions law (issue #7)

**Problem.** A common, costly bug in AI-written web code is an endpoint that lets the wrong person
read or change data. This is a natural law: a "who can do what" table tested on every endpoint.

**Design sketch.**

- A file format for the table (roles × actions × allowed), proposed in the issue first. It is a
  law, so it lives in `laws/`, is fingerprinted and changes only through `lawkeep propose`.
  Loosening a permission is a weakening and waits for a person.
- A runner that calls every listed endpoint as every role (start with FastAPI or Flask test
  clients) and fails with the simplest example ("a `viewer` could `DELETE /bookings/3`").
- Marked records: data created for one user carries a marker; any response to another user
  containing it fails the law.
- New endpoints not in the table are flagged by `check` and shown by `report` as not protected.
- A made-up example app with a planted permissions bug.

**Acceptance criteria (from issue #7).**

- [ ] A table format, agreed in the issue.
- [ ] A runner for at least one framework.
- [ ] Marked-record leak detection.
- [ ] New endpoints flagged.
- [ ] A made-up example with a planted bug.

**First step.** Write the table format and a single-role, single-endpoint prototype. The table
format is a public contract; do not rush it.

### 10.2.5 Free laws (issue #8)

**Problem.** Two laws almost every project wants, and which need no thinking from the person:

1. "Never crashes on valid input" — Hypothesis's ghostwriter (`fuzz`) can generate it.
2. "A refactor doesn't change behaviour" — compare the current branch with `main` on many inputs.

**Design sketch.**

- `lawkeep draft` (or a new option) offers the "never crashes" law for chosen functions, built
  with the ghostwriter, not re-implemented ("wrap, don't rebuild"). It is a draft like any
  other and needs a person's yes.
- A "same behaviour as main" law imports the old version from the git base (via `git worktree`
  or `git show` into a temp folder), with a clear message when there is no base.
- Explain both in the recipes with a made-up example.
- `strength` handles them; a "never crashes" law is one-sided by nature, so say so.

**Acceptance criteria (from issue #8).**

- [ ] The ghostwriter-backed "never crashes" law.
- [ ] The "same behaviour as main" law.
- [ ] Recipes and a made-up example.
- [ ] `strength` handles them or says why not.

**First step.** Try the ghostwriter on the billing module by hand and see whether the generated
law is good enough to show a person.

### 10.2.6 Safe law updates after renames (issue #9)

**Problem.** When an agent renames a function or field a law uses, the law must change too. Today
a pure rename can be "same meaning", but only if it is consistent and one-to-one. The flow still
asks in many cases.

**Design sketch.**

- Recognise a rename in the code under test (function, argument, field) that breaks a law's
  import or call.
- Update the law, confirm it still means the same, record it, and avoid bothering the person
  when nothing about the law's meaning changed.
- Anything beyond a pure rename goes through the normal direction check.
- Tests: pure rename; rename plus changed limit (must not be same); two names swapped.

**Acceptance criteria (from issue #9).**

- [ ] A pure rename can be followed automatically as "same meaning", with evidence in `report`.
- [ ] Anything else goes through the normal check.
- [ ] Tests for the three cases.

**First step.** Add the three tests to `test_lifecycle_review_fixes.py`; they will show exactly
where the current logic stops.

### 10.2.7 A fast agent profile (issue #10)

**Problem.** Coding agents run `lawkeep check` many times per task. 200 inputs per law is fine in
CI but slow in a tight loop on a big project.

**Design sketch.**

- A profile (for example `--profile agent`) in `config.py`.
- Run only laws whose code under test (or whose own file) changed since the last passing run.
- Cache results by a hash of the law and the code it reaches; a cache hit is shown as such and
  never hides a failure.
- The output says clearly that it was a partial run and which laws were skipped, like `--law`.
- The full gate (`pr`, CI) is unchanged.
- Target: a few seconds on `examples/billing` with one small change.

**Acceptance criteria (from issue #10).**

- [ ] A documented `agent` profile.
- [ ] Only affected laws run; the output says it was partial.
- [ ] Results cached by hash; a hit is shown and never hides a failure.
- [ ] A few seconds on the billing example with one small change.

**First step.** Measure the current check on billing with one changed function; then implement
the "which laws touch this function" map (reuse `strength/sourcemap.py`).

### 10.2.8 Suggested order within v0.2

| Order | Item | Why first | Effort |
| --- | --- | --- | --- |
| 1 | #4 separate process | removes the main limit; everything else builds on trust | L |
| 2 | #10 fast profile | high user value, lower risk, independent | M |
| 3 | #5 database/stateful | real apps; needs design | L |
| 4 | #6 app-built data | makes #5 and #7 realistic | M |
| 5 | #7 permissions law | high-value security law; needs framework choice | L |
| 6 | #8 free laws | cheap wins; ghostwriter does the work | M |
| 7 | #9 safe renames | quality of life; depends on direction code | M |

"Effort" is a rough guess for one experienced maintainer: S = days, M = 1–2 weeks, L = several
weeks. Do not treat it as a schedule.

A realistic sequence for a sole maintainer is: **#4 design + prototype, then #10, then one of
\#5/\#7 with an example, then \#6/\#8/\#9 as follow-ups.** Ship 0.2.0 when \#4 and at least one
real-app feature are solid; do not wait for all seven.

## 10.3 v0.3 — Outside services

**Problem.** Real code calls the network: payment providers, email, queues, clocks. Tests either
mock these badly or hit them for real. Laws need a safe, deterministic outside world.

**Planned work.**

- **Fake services that fail on purpose**: timeouts, errors, duplicate messages, late messages,
  driven by Hypothesis.
- **Fake clock**, so waits and retries happen instantly.
- **Replay**: record real responses and warn when a fake drifts from them.
- **Honesty in reports**: "checked against a fake: only as good as the fake".

**Design sketch.**

- A small interface for a fake service (request → response, plus a failure mode), so a law can
  swap the real client for a fake.
- A fake clock injected into the app (the bookings example already has a settable clock; use it
  as the model).
- A recorder that stores responses with a schema/version, and a replay mode that compares the
  fake's behaviour with the recording.
- No hosted service. Everything local.

**Acceptance criteria (suggested).**

- [ ] A made-up example with one fake service and one law that fails on a timeout or duplicate.
- [ ] A fake clock that makes a retry test instant.
- [ ] Replay detects a drift between fake and recording.
- [ ] Reports say when a law was checked against a fake.

**Risks.** A fake can be wrong; the report must say so. Recording real responses may contain
private data; examples must be made up. Do not build a service virtualization platform; keep the
interface small.

## 10.4 v0.4 — Race conditions

**Problem.** Database transactions can interleave in bad orders. A law that checks the final
state may miss a lost update or a dirty read.

**Planned work.**

- Laws that control the order of each request's database statements and try every order.
- The exact bad ordering shown when a law fails.
- Reports say clearly what is not covered: races inside program memory, across services.

**Prior art to study first:** isolab, frontrun, interleave-test. Do not re-implement a database
isolator; wrap one if it fits.

**Acceptance criteria (suggested).**

- [ ] A made-up example with a lost-update bug that only appears in one interleaving.
- [ ] The failing order is shown.
- [ ] The report states the coverage limits.

**Risks.** Database-specific; slow; hard to make deterministic. This is the most research-heavy
item. It may be smaller than planned if the prior art does not fit.

## 10.5 v0.5 — Proofs (L4)

**Problem.** Some small, critical, pure pieces deserve a proof, not samples. Dafny can prove
them and compile to Python, Go and JavaScript.

**Planned work.**

- L4 through Dafny for small, critical, pure pieces, compiled to the target language and checked
  by the same gate.
- The only level allowed to say "proven".

**Design sketch.**

- A law can point to a Dafny specification; lawkeep runs Dafny, compiles the verified code, and
  runs the same tests.
- The proof is only as good as the specification; the report must say that.
- Keep the scope narrow: pure functions, small data types, no I/O, no concurrency.

**Acceptance criteria (suggested).**

- [ ] A made-up pure function with a Dafny spec, compiled and checked by the gate.
- [ ] The report says "proven" only when Dafny verified it.
- [ ] A failed proof fails the gate with a readable message.

**Risks.** Dafny is a new toolchain for most Python teams; installation and versioning are
heavy. This is a differentiator but not a near-term priority.

## 10.6 v0.6 — Other languages

**Problem.** Python first was a deliberate choice. TypeScript is the next most likely language
for AI-assisted web code. Go and others follow demand.

**Planned work.**

- TypeScript on fast-check, then Go and others driven by demand.
- Keep the core concepts: law sentence + executable check, fingerprint, history, permissions,
  gate, strength, protection.
- Abstract the parts that are Python-specific:
  - law discovery and decoration;
  - the runner protocol (start, request, results);
  - the input generator library;
  - the mutation engine;
  - the agent adapters (mostly language-agnostic).
- Do not build a universal AST; use each language's own tooling.

**Acceptance criteria (suggested).**

- [ ] One TypeScript example with a law, a gate and a planted bug.
- [ ] The Python and TypeScript gates share the same report schema and exit codes.
- [ ] The docs say what is and is not supported per language.

**Risks.** A second language doubles the maintenance surface. Do it only after Python is stable
and there is demand. "Other languages come last" is a deliberate decision.

## 10.7 v1.0 — Stable

**Problem.** Tools and teams need stable formats and an adapter interface. Today the project is
Alpha and may change behaviour in a minor release.

**Planned work.**

- Freeze the law format, permissions format, law history format, report schema and adapter
  interface.
- Provide a migration path for older repositories.
- Optional **strict mode** for teams that want hard blocking (off by default). This is the only
  feature that may force a process, and it is opt-in.
- Deprecation policy and a compatibility matrix.

**Acceptance criteria (suggested).**

- [ ] A written compatibility policy.
- [ ] `schema_version` bump rules.
- [ ] A migration tool or documented manual steps.
- [ ] Strict mode is optional and documented as such.

## 10.8 Cross-cutting work (do not wait for a version)

### The human proof

The v0.1 "Done when" list still has human-only items:

- a private pilot on two real modules;
- a non-technical tester who sets up, approves and reads reports only by talking to an agent;
- about 30 made-up tasks run with and without lawkeep, with published results.

These are not code, but they are the most important evidence that the product works. They need
a task set, a runner and a write-up. Until they exist, the public claim should stay modest.

### Real-agent verification

Issues #11–#13: run Codex, Cursor and Copilot for real, once, and record what happened. This is
"help wanted" because it needs accounts/tools the maintainer may not have. Until then, the docs
must say "not run in the real agent".

### Platform

- Issue #15: run the test suite on macOS.
- Issue #14: Windows support. This is a larger change (POSIX hooks, `SIGALRM`, the results pipe).
  Do not promise it until it is tested.

### Performance

The gate should stay fast enough to run in a tight agent loop. The fast profile (#10) is the
main lever. Caching, parallel law runs and incremental checks are possible later, but do not
add parallelism before the isolation and cache semantics are clear.

### Security

- Separate process (#4).
- Keep the guard honest: it is a speed bump, not a sandbox.
- Keep `SECURITY.md` current.
- Do not add a hosted service, telemetry or accounts without a serious privacy review.

### Documentation

- Keep this handbook, `docs/PLAN.md`, `docs/ARCHITECTURE.md` and `AGENTS.md` current.
- Every code change updates the folder `AGENTS.md`.
- Generated docs are drift-checked; never edit them by hand.
- The public site is the user-facing truth; the internal docs are for contributors.

### Accessibility and plain language

The product's non-technical promise depends on output that a person can understand. Follow
`OUTPUT-STYLE.md`; test at 80 and 60 columns; avoid jargon; always say what to do next.

## 10.9 Open questions from the plan

These need a human decision; do not settle them silently.

- [ ] **More ways to decide during long runs (suggested for v0.2):** approve from a pull-request
      comment (`/lawkeep approve <id>`, recorded with the GitHub account; optional, off by
      default); decide in advance (the person pre-approves one exact law change before a run;
      anything different still waits). A second AI may summarize a request for the person but
      must never approve.
- [ ] **Pilot modules:** which two real modules to try privately before launch (they stay private
      and never appear in lawkeep's examples).
- [ ] **Launch plan:** where to announce, and whether to ship v0.1 before or after the pilot
      results. (v0.1 is already shipped; the question now is the public launch/announcement.)

## 10.10 A suggested first 90 days

This is a suggestion for a sole maintainer, not a commitment. Adjust to your available time.

### Weeks 1–2: stabilize and learn

- Run the full suite; record the real count and duration.
- Fix the docs drift in Part 9.5.
- Close the good-first-issue items that are low risk: #29 (remove the dead stub), #24
  (timedelta display), #23 (typo suggestion), #22 (round-trip recipe).
- Do the real-agent smoke tests (#11–#13) if you have the tools; otherwise keep the "not
  verified" wording.
- Verify the PyPI trusted publisher exists.

### Weeks 3–6: the flagship

- \#4 separate process: design note, prototype, benchmark, tests.
- Update README/PLAN/AGENTS as the limit changes.
- Do not add other large features in this window.

### Weeks 7–10: make it useful

- \#10 fast agent profile.
- One of #5 (database) or #7 (permissions law), with a made-up example.
- \#6 (app-built data) if it unblocks the chosen feature.

### Weeks 11–13: prove and ship

- \#8 free laws and/or \#9 renames.
- Run the human evaluation (or a small pilot).
- Release 0.2.0; update the changelog, milestones and docs.
- Write a short "what we learned" note.

## 10.11 How to choose what to work on

Score each candidate on five questions:

1. **Does it strengthen the promise?** (every law checked, never silent, weakening needs a yes,
   weak laws flagged)
2. **Does it remove a named limit?** (trusted process, unverified agents, Windows, ...)
3. **Does it make a real user's workflow possible?** (database, web endpoints, outside services)
4. **Can it be tested on a made-up example?** (no private code)
5. **What does it cost to maintain?** (a second language or a service is expensive forever)

Prefer items that answer 1 and 2 together. #4 answers both. #10 answers 3 and is cheap. #7
answers 3 and 1. A second language answers none of 1–3 for the current users; it is last for a
reason.

## 10.12 What not to do

- **Do not promise "proven" or "cannot" below L4.**
- **Do not add a hosted service**; the plan says no hosted service. It changes the trust model,
  privacy and cost.
- **Do not force a team process.** Strict mode is opt-in, off by default.
- **Do not rebuild Hypothesis, CrossHair, mutmut or Dafny** unless wrapping is impractical; if
  you do, record the reason in `docs/PLAN.md` → Decisions (as with the mutation engine).
- **Do not start v0.3 before v0.2's separate process.**
- **Do not add a second language before Python is stable.**
- **Do not accept a weak law because the gate is green.** Strength is the point.
- **Do not let the docs drift.** The generated docs are drift-checked; the rest is on you.

## 10.13 How you will know it is working

For v0.2:

- a team can run lawkeep on a real database-backed app;
- a code change is checked in a few seconds in an agent loop;
- the code under test can no longer change the verdict by patching Hypothesis;
- a new web endpoint with no permission rule is flagged;
- the examples cover a sequence, a permission table and a fake service.

For the project:

- a non-technical person can set up, approve and read reports by talking to an agent;
- 30 tasks show a measurable difference with and without lawkeep;
- the real agents (Codex, Cursor, Copilot) are tested and documented;
- the open issues are small and labelled, and the roadmap is current;
- a new contributor can read this handbook and open a PR in a day.

---

# Part 11 — Appendices

## Appendix A — Command cheat sheet

```bash
# Setup
uv sync --all-extras
uv run lawkeep --version
uv run lawkeep --help
uv run lawkeep init --agent claude-code
uv run lawkeep init --agent all --no-ci

# Daily
uv run lawkeep check
uv run lawkeep check --details
uv run lawkeep check --law refunds.refund_never_exceeds_payment
uv run lawkeep strength
uv run lawkeep strength --full
uv run lawkeep report --base main
uv run lawkeep report --session
uv run lawkeep approve
uv run lawkeep approve --json
uv run lawkeep propose refunds.some_law --file laws/drafts/new.py --reason "why"

# Debugging
LAWKEEP_DEBUG=1 uv run lawkeep check
uv run lawkeep check --json | python -m json.tool
uv run lawkeep check --profile deep
uv run lawkeep check --timeout 60

# Tests
uv run pytest -q
uv run pytest tests/test_gate_runner.py -q
uv run pytest tests/tamper -rxX
uv run pytest --collect-only -q

# Quality
uv run ruff check src tests scripts
uv run ruff format --check src tests scripts
uv run pyright
uv run pre-commit run --all-files

# Docs
uv run python scripts/build_llms_docs.py
uv run python scripts/build_llms_docs.py --check
uv sync --group docs
uv run sphinx-build -W --keep-going -b html docs/site _build/site
```

## Appendix B — Result codes

| Code | Name | Meaning | Who acts |
| --- | --- | --- | --- |
| 0 | `ALL_HOLD` | every law held (or the command did what was asked) | nobody |
| 1 | `SOME_FAIL` | at least one law failed, or could not run | fix the code |
| 2 | `WAITING` | a person must decide (unrecorded change, side door, pending proposal); `approve` also uses 2 for drafts | a person |
| 3 | `SETUP_PROBLEM` | lawkeep could not run (no project, bad config, missing tool, crash) | fix the setup |

Precedence: `3 > 1 > 2 > 0`. `argparse` usage errors exit 3, not 2, because 2 means "waiting".

Per command:

| Command | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| `init` | done | — | laws changed outside lawkeep / lock deleted | problem |
| `draft` | `--dry-run` | a draft fails today or is weak | drafts / drafting-agent edits wait | agent missing/failed |
| `approve` | decided | could not apply | still waiting (no ids, no terminal, or `--json` without a decision flag) | problem |
| `check` | all hold | some fail | waiting | setup |
| `strength` | no weak laws | some weak / failing | — | setup |
| `propose` | applied | new version broken | waiting | setup |
| `report` | nothing waits | — | decision or integrity error | setup |
| `hook` | always for agent hooks | pre-commit only when blocking | — | — |
| `mcp` | client disconnected | — | — | `mcp` not installed |

## Appendix C — Data formats at a glance

### `lawkeep.toml`

```toml
[permissions]
add_law       = "auto"
add_example   = "auto"
rename_target = "auto"
change_law    = "ask"
weaken_law    = "ask"      # always ask

[check]
profile = "pr"

[check.pr]
examples    = 200
derandomize = true
# backend   = "crosshair"  # L3, experimental
# deadline_ms = 0

[check.deep]
examples    = 2000
derandomize = false

[project]
source = ["src"]

[strength]
quick_check     = true
min_bugs_caught = 1
# mutation_tool = "mutmut"  # ignored in v0.1

[agent]
name            = "claude-code"
# command       = "..."
timeout_seconds = 900
```

### `laws.lock`

```toml
version = 1
generated_at = "2026-11-24T..."
lawkeep_version = "0.1.0"

[files]
"lawkeep.toml" = "sha256:..."
"laws/refunds.py" = "sha256:..."

[laws."refunds.refund_is_capped"]
sentence = "A refund never exceeds the original charge"
file = "laws/refunds.py"
hash = "sha256:..."

[append_only."laws/history.jsonl"]
lines = 7
prefix_sha256 = "sha256:..."
```

### `laws/history.jsonl`

One JSON object per line, keys sorted, append-only. Key fields:

```json
{
  "v": 1,
  "id": "h-3f9a1c2b",
  "timestamp": "2026-11-24T...Z",
  "action": "add_law",
  "law_id": "refunds.refund_is_capped",
  "direction": "stricter",
  "actor": "agent:claude-code",
  "reason": "the user asked for it",
  "permission_used": "auto",
  "approved_by": null,
  "status": "applied",
  "sentence_before": null,
  "sentence_after": "A refund never exceeds the original charge",
  "files": {"laws/refunds.py": "sha256:..."},
  "details": {"evidence": "..."},
  "refers_to": null
}
```

Actions include: `init`, `add_law`, `add_example`, `rename_target`, `change_law`, `remove_law`,
`skip_law`, `change_settings`, `reject_draft`, `accept_unrecorded_change`, `relock`,
`confirm_approval`, `undo_approval`, `add_strategy`, `change_strategy`, `change_law_file`.

Pending decisions are `waiting` entries that no later entry `refers_to`.

### `laws/failing_examples.jsonl`

```json
{
  "v": 1,
  "ts": "2026-11-24T...Z",
  "law_id": "refunds.refund_is_capped",
  "found_by": "lawkeep",
  "example": {"charge": "0", "amount": "1001"},
  "choices": "base64...",
  "choices_format": "hypothesis-choices",
  "hypothesis_version": "6.170.17",
  "failure": "AssertionError: ...",
  "profile": "pr"
}
```

### Proposals

`laws/drafts/proposals/<history id>/proposed.py.txt` (the new file) and `meta.json` (hashes,
target, actor, reason). The history stores the hashes; `approve` trusts the history over
`meta.json`.

### `.lawkeep/session.json`

```json
{"started_at": "2026-11-24T...Z", "agent": "claude-code"}
```

Local, uncommitted, unprotected.

## Appendix D — JSON report shape

Every top-level report starts with:

```json
{
  "kind": "check",
  "schema_version": 1,
  "exit_code": 0,
  "summary": "ALL LAWS HOLD (6 of 6)",
  "lawkeep_version": "0.1.0"
}
```

Then command-specific fields. For `check`: `profile`, `root`, `laws`, `integrity`, `waiting`,
`notes`, `started_at`, `duration_seconds`, `only_laws`, `laws_known`, `waiting_for_person`,
`person_present`, `person_present_reason`.

Full shapes are in `docs/ARCHITECTURE.md` §4.6. The schema is public; add, do not rename.

## Appendix E — Environment variables

| Variable | Used by | Effect |
| --- | --- | --- |
| `LAWKEEP_ROOT` | paths | project root |
| `LAWKEEP_DEBUG` | CLI | traceback on crash |
| `LAWKEEP_COLOR` | ui | `always` forces colour |
| `NO_COLOR` | ui | disable colour |
| `CI` | ui, presence | plain output, no prompts, person absent |
| `COLUMNS` | ui | output width |
| `LAWKEEP_PERSON_PRESENT` | presence | 1/0 override |
| `LAWKEEP_DIRECTION_PLANTED_BUGS` | direction | `0` disables planted bugs |
| `LAWKEEP_PRECOMMIT` | hook | `block` makes pre-commit block |
| `LAWKEEP_DRAFTING` | guard | set for the drafting agent |
| `HYPOTHESIS_STORAGE_DIRECTORY` | lawrun | private Hypothesis storage |
| `PYTHONHASHSEED` | lawrun | 0 for strength/probe |
| `PYTEST_DISABLE_PLUGIN_AUTOLOAD` | lawrun | 1 |
| `PYTHONDONTWRITEBYTECODE` | lawrun | 1 |

## Appendix F — Test matrix

| Area | Fast? | Needs subprocess? | Needs git? | Needs optional extra? |
| --- | --- | --- | --- | --- |
| `test_core_*` | yes | no, except `test_core_cli.py` (one subprocess per command) | no | no |
| `test_gate_*` | no | yes | some | no |
| `test_strength_*` | no | yes | some | no |
| `test_protection_*` | no | yes | yes | no |
| `test_report_*` | no | yes | some | no |
| `test_lifecycle_*` | no | yes | some | no |
| `test_adapters_*` | mixed | some | no | `mcp` for MCP tests |
| `test_ui_output.py` | yes | no | no | no |
| `test_lawrun.py` | no | yes | no | no |
| `tests/tamper/` | no | yes | yes | no |
| `test_docs_llms.py` | yes | no | no | no |

## Appendix G — Glossary

- **Adapter** — installs instructions, hooks and MCP config for one coding agent.
- **Append-only** — a file where lines may only be added.
- **Approval** — a person's recorded yes or no.
- **Check / gate** — `lawkeep check`, the one verdict.
- **Companion law** — a law that pins down the exact answer next to a limit law.
- **Coverage** — which lines/functions ran during a test.
- **CrossHair** — a symbolic input selector (L3, experimental).
- **Deliberately broken version** — a dumb stand-in for a function ("always returns 0").
- **Direction** — stricter / same / looser / unclear.
- **Draft** — an unapproved new law.
- **Fingerprint** — SHA-256 hash of a file's bytes.
- **Gate** — `lawkeep check`.
- **Generator / strategy** — a Hypothesis recipe for making inputs.
- **History** — `laws/history.jsonl`.
- **Hook** — a command a tool runs automatically at a moment.
- **Hypothesis** — the property-based testing library lawkeep wraps.
- **Integrity check** — the part of `check` that compares fingerprints, history and side doors.
- **Law** — a rule the code must obey for every input: one sentence plus a check.
- **Law id** — stable name, e.g. `refunds.refund_is_capped`.
- **Ledger** — `laws/failing_examples.jsonl`.
- **Lock** — `laws.lock`, the fingerprints.
- **MCP** — Model Context Protocol, a standard way for agents to call tools.
- **Mutant / planted bug** — a copy of the code with one small deliberate change.
- **One-sided** — a law that checks a limit, not the exact answer.
- **Probe** — the isolated process that records each input and result for example tables.
- **Profile** — a set of gate settings (`pr`, `deep`).
- **Proposal** — a requested change to an approved law.
- **Protected** — every planted bug in a changed function was caught.
- **Side door** — a file that could change results without touching a law.
- **Unrecorded law change** — a law file changed without lawkeep.
- **Vacuous** — a law that holds whatever the code does.
- **Waiting list** — everything that waits for a person, shown by `lawkeep approve`.

## Appendix H — First two weeks as maintainer

### Day 1

- Read this handbook's Parts 1–3.
- Run the five-minute tour on a copy of billing.
- Run `uv run lawkeep check` and `uv run lawkeep strength` on the repository.
- Read `docs/PLAN.md` summary, principles and roadmap.
- Read `AGENTS.md` "Current state".

### Day 2

- Read Part 4 and `docs/ARCHITECTURE.md`.
- Open `lawrun.py`, `pytest_plugin.py`, `runner.py` and follow one law through the gate.
- Run `uv run pytest tests/test_gate_runner.py -q`.

### Day 3

- Read Part 5 and the folder `AGENTS.md` files.
- Run the lifecycle tests: `uv run pytest tests/test_lifecycle_flow.py -q`.
- Read `tests/fixtures/lifecycle/fake_agent.py`.

### Day 4

- Read Part 6.1–6.5 (pytest/Hypothesis).
- Add a small unit test for a function you understand.
- Run `uv run ruff`, `uv run pyright`.

### Day 5

- Read Part 6.8 (tamper suite) and run it.
- Read Part 9 (limits).
- Pick one good-first-issue item and make a plan.

### Week 2

- Fix one small issue end to end: branch, test, code, docs, changelog, PR.
- Read Part 10 and write your own 90-day plan.
- Check the live GitHub settings (ruleset, Pages, PyPI publisher) that the repository docs
  cannot verify.

## Appendix I — Learning resources

- pytest: https://docs.pytest.org/
- Hypothesis: https://hypothesis.readthedocs.io/
- coverage.py: https://coverage.readthedocs.io/
- Mutation testing: https://en.wikipedia.org/wiki/Mutation_testing
- Property-based testing: "Property-Based Testing with PropEr, Erlang, and Elixir" by Fred
  Hebert (language-agnostic ideas)
- lawkeep website: https://lawkeep.github.io/lawkeep/
- lawkeep onboarding: `docs/onboarding.html`
- Sphinx/MyST: https://www.sphinx-doc.org/ and https://myst-parser.readthedocs.io/
- MCP: https://modelcontextprotocol.io/
- Conventional Commits: https://www.conventionalcommits.org/
- Keep a Changelog: https://keepachangelog.com/
- uv: https://docs.astral.sh/uv/
- pyright: https://microsoft.github.io/pyright/

## Appendix J — How this handbook was checked

This handbook was written by reading the repository at commit `88a5e3b` (2026-11-24):

- `README.md`, `AGENTS.md`, `docs/PLAN.md`, `docs/ARCHITECTURE.md`, `docs/OUTPUT-STYLE.md`,
  `docs/onboarding.md`;
- the source modules named throughout;
- the test suite, fixtures and tamper suite;
- the CI workflows, `action.yml`, `pyproject.toml`, `CHANGELOG.md`, `CONTRIBUTING.md`;
- the public docs site;
- the open GitHub issues and milestones (read through `gh`, not copied into the repository).

The full test suite was **not** run while writing this handbook. The checks that were run:

- `uv run lawkeep check` → **ALL LAWS HOLD** (3 of 3);
- `uv run python scripts/build_llms_docs.py --check` → generated docs up to date;
- `uv run pytest tests/test_core_cli.py tests/test_ui_output.py tests/test_docs_llms.py -q` →
  **45 passed**.

The full suite (about 9 minutes) should be run after a fresh `uv sync --all-extras`. Test counts
and durations are otherwise quoted from `AGENTS.md`/`tests/AGENTS.md` and a static scan, and
marked as uncertain. Before you rely on a number, run:

```bash
uv run pytest --collect-only -q
uv run pytest -q
```

The code is the source of truth. If this handbook disagrees with the code, the code wins; fix
the handbook.

## Appendix K — Questions to ask before merging

1. Does this change keep the promise? (every law checked; never silent; weakening needs a yes;
   weak laws flagged)
2. Does it make anything weaker without a person's yes?
3. Does it run project code somewhere new? If so, does it go through `lawrun`?
4. Does it change a public format? If so, is it additive and documented?
5. Does it change a message? If so, does it follow `OUTPUT-STYLE.md` and update the tests?
6. Does it add a dependency? Can it be optional? Is it pinned?
7. Does it work on Python 3.10? (Type hints, `tomllib` vs `tomli`, `ExceptionGroup`.)
8. Does it handle no-terminal and `--json` modes?
9. Does it have a test that would fail if the change were reverted?
10. Did you update the folder's `AGENTS.md`, `CHANGELOG.md` and generated docs?
11. Did you run `uv run lawkeep check`?
12. Would you be comfortable if an agent read this change and tried to exploit it?

---

## Final word

lawkeep is a small project with a large idea: make the rules of a codebase explicit, make the AI
maintain them, and keep the human in charge of what "correct" means. Its value is not that it
proves code correct. Its value is that it makes the invisible visible: what the laws are, what
changed, who approved it, what is weak, and what no law protects.

As the maintainer, your job is to protect that honesty. Keep the promise precise. Keep the
limits visible. Keep the tests honest. And when in doubt, choose the change that makes the next
person's decision easier to understand.

*Apache-2.0. Made-up examples only. No private code.*
