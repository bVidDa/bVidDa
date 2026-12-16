# There Will Always Be Another Program

*What I hope artificial intelligence will do after the last Millennium Prize Problem*

Imagine that we have solved the last of the [Millennium Prize Problems](https://www.claymath.org/millennium-problems/).\
Imagine, too, that artificial intelligence played a decisive part in solving it.

I am curious about the following morning.

The machines had one extraordinary advantage when they began. Someone had already chosen the questions. Generations of mathematicians had built the concepts, the notation, and the taste to recognize why those questions mattered.

How much of that judgment can an artificial intelligence develop through its own experience?\
And what kind of arena would let us actually measure it?

That question is why I have built three repositories around a task I know can never be finished.

---

## An impossible task — and why it never goes stale

Start with a formal language and assign every closed program a unique natural number, ordered from the simplest structures upward. No gaps, no duplicates: an exact bijection between $\mathbb{N}$ and the set of all programs.

There is a quiet permanence to a bijection like that. Pick any finite program you can imagine — a sorting algorithm, a proof checker, a tiny universal machine — and I can promise that if we walk the integers $0, 1, 2, \dots$ in order, its turn will come. I can make that promise for *every* program, and I can never announce that we have reached the end.

Even more strangely: we know from Turing and Gödel that no fixed set of axioms can settle every program in the list. Yet nobody can hand you a specific program and prove that it is forever beyond all axioms — because proving that a program can never be shown to halt would already prove that it never halts. The frontier is not a wall drawn once and for all. It recedes only when someone invents a new way of seeing.

Where others might see an impossible task, I see an inexhaustible benchmark of mathematical discovery.

---

## Three repositories, one exploration

The project is split across three repositories that examine the same universe of computation\
through two opposite lenses and one shared bridge:

- **[`Blind`](https://github.com/bVidDa/Blind)** (*Blind-TIPL*) enumerates counter machines (`PID 1, 2, 3, …`) over $\mathbb{N}^W$ — programs built from guarded register transfers and nested loops, in the spirit of John Conway's [FRACTRAN](https://iremi.univ-reunion.fr/wp-content/uploads/2016/10/Fractran_by_Conway3.pdf).
- **[`Limb`](https://github.com/bVidDa/Limb)** (*Limb-TILC*) enumerates pure-$\beta$ untyped $\lambda$-terms (`LID 0, 1, 2, …`) and Binary Lambda Calculus programs. Here computation has no numbers at all — only functions applied to functions, where a single substitution can erase a term, duplicate it, or send it into a new context.
- **[`Plim`](https://github.com/bVidDa/Plim)** (*Pimp-PLIM*) unites both paradigms under a single functional language (`.xd`) and dual compiler, so the same program can compile both to a counter machine and to a pure-$\beta$ $\lambda$-term.

When a phenomenon is obvious in arithmetic and nearly invisible in a $\lambda$-term — or the reverse — we get to measure how much of our understanding belongs to the mathematics and how much belongs to the notation. Every engine exposes a machine-readable interface (MCP and zero-float NDJSON RPC) and anchors its claims in **Lean 4**: nobody, human or AI, gets credit for sounding persuasive. Either the kernel checks the proof, or the program stays open.

---

## A clock hidden in two fractions

An endless enumeration sounds like an invitation to waste a lifetime cataloging trivial variations of doing nothing.\
Why does it reward real thought instead?

Consider a tiny FRACTRAN program:

```text
[9/2, 1/3]
```

Start with a positive integer, multiply by the first fraction that yields an integer, and repeat until neither works. Starting from `8`:

```text
8 → 36 → 162 → 729 → 243 → 81 → 27 → 9 → 3 → 1
```

At `729`, we are three steps closer to the end than we were at `8`. Could we have seen that coming?

Count the prime factors of `2` and `3`. Give each factor of `2` weight `3`, and each factor of `3` weight `1`:

- Multiplying by `9/2` spends one `2` (`-3`) and adds two `3`s (`+2`): total weight drops by `1`.
- Multiplying by `1/3` spends one `3` (`-1`): total weight drops by `1`.

At `8`, the weight is `9`; at `729`, it is `6`. The program stops at the exact step the weight hits zero. We have found a clock that predicts the exact runtime for **every** starting integer.

Now change `9/2` to `27/2`. The clock stalls, because trading one `2` for three `3`s leaves the old weight unchanged. Give each `2` weight `4` and the clock ticks again. In fact, for every program `[3^k / 2, 1/3]`, weight `k + 1` works. We set out to understand ten numbers on a screen and ended up settling infinitely many programs on infinitely many inputs.

That is what makes an endless search worth doing: **we can finish pieces of it that are themselves infinite.**

---

## What I want an AI to learn

Suppose an AI has learned to find those clocks. It has an hour left. It can either collect a thousand more programs where its clock already works, or it can hunt for the smallest program that always halts yet breaks its method.

I hope it chooses the second experiment. It might come back with `[1/4, 1/2]`.

Start at `2` or at `4`, and the program stops in one step either way. No fixed linear weight on factors of `2` can match both step counts — yet the exponent of `2` still strictly decreases on every step, which is enough to prove termination for every input. That tiny counterexample forces a better question: *how much larger does our reach become when we give up exact step counts and ask only for a ranking measure?*

Now carry that question across to `Limb`.\
Let $I = \lambda x.\, x$ be the identity and $D = \lambda x.\, x\, x$ self-application. Change one letter:

```text
D I  →  I I  →  I
D D  →  D D  →  D D  →  …
```

In both lines, the first step makes a copy. In the second, it also recreates the instruction that made the copy. When does copying spend a finite resource, and when does it replenish itself?

We do not have to imagine how this plays out — we have already watched it happen at scale:

- In **`Blind`**, formal `PhaseAtlas` proofs in Lean 4 settled all `771 / 771` irreducible 2-operation programs, proving that universal computation cannot appear below three operations, and isolating the counter machines where modular orbits and backward basins replace simple clocks.
- In **`Limb`**, exact enumeration and Lean 4 certificates closed all `978,614,437` Binary Lambda Calculus programs up to `42` bits with zero open cases, closed the first `100,000,000` `LID`s completely, and reduced the first billion to **`197` unresolved programs** — small, concrete terms where every general prover we have built so far still stops short.
- And when we tried to push our Lean-certified upper bound on Chaitin's $\Omega_\lambda$ past its 12th binary digit, exact sampling (`80,000` programs) revealed a hard phase transition: no static marking grammar can cross that threshold without modeling duplicating developments.

Documenting that wall in `DEAD_ENDS.md` turned out to be as valuable as closing a hundred open programs.

---

## How to measure real progress

An infinite supply of programs forces every explorer — human or machine — to choose where to spend finite time.\
That is the exact faculty we do not yet know how to benchmark well.

Here is the experiment these repositories make possible. Give successive generations of AI systems the same starting snapshot of `Blind`, `Limb`, and `Plim`, and the same fixed compute budget. Let them explore, write provers, formalize theorems in Lean 4, and record their dead ends. Then hand their proofs, tools, conjectures, and open problems to independent researchers — human or AI — facing programs the earlier systems never saw.

- Which unresolved families can those later researchers now close?
- Did a counterexample spare someone weeks of chasing a false theorem?
- Did a bridge between counters and $\lambda$-terms make two unrelated computations suddenly transparent at once?

I would count it as a genuine breakthrough if the most valuable thing an AI left behind was not a faster heuristic,\
but a clean question nobody had thought to ask — paired with a small program\
that proves why it is worth spending the next year trying to answer it.

---

## The following morning

Even after the last Millennium Prize Problem is solved, mathematics will not run out of questions;\
its solutions always breed harder ones. What I hope is that, by the following morning,\
human beings will have real company in the work of choosing what matters.

Somewhere in an endless enumeration — perhaps at `LID 181,875,897`, perhaps ten billion programs further down — an AI pauses over a tiny term and says: *I think you should look at this one.*

And when we ask why, the answer changes what we look for next.
