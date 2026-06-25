# Pre-Print Rulebook Ambiguity Audit — *Regicide* (Public Demo)

**An independent, adversarial edge-case audit of a published rulebook — the kind of read you want *before* the cards go to the printer.**

> This is a free public demonstration of the SURV-2 pre-print ambiguity audit. It shows the method on a real, well-loved rulebook. If you make games, the same lens applied to *your* draft catches the table-arguments, errata, and "wait, what happens if…" threads before they cost you a print run.

---

## Legitimacy & attribution (read first)

- **Subject:** *Regicide* (designers Paul Abrahams, Luke Badger, Andy Richdale; art Sketchgoblin; published by Badgers from Mars). Audited against the official **free A4 rules PDF** the publisher distributes from its own site so anyone can play with a standard 52-card deck.
- **Why this is OK to publish:** the rulebook is **deliberately released free to the public** by its creators, and this document is **independent commentary and criticism**. It quotes only short excerpts, solely to identify and discuss specific wording (fair-use / fair-dealing for review and criticism). It reproduces **no art**, does not republish the rulebook in whole, and is **constructive** — every finding ships with a one-line fix.
- **Not affiliated with or endorsed by** Badgers from Mars. *Regicide* is a genuinely excellent, tightly-designed game; that a 1-page ruleset still yields this many edge cases is exactly the point — **ambiguity is a property of rules text, not of designer skill.**
---

## Method (what an ambiguity audit actually checks)

Not typos or balance. Five failure modes that cause table arguments and post-launch errata:

| Code | Failure mode | The question it answers |
|---|---|---|
| **AMB** | Ambiguity | Can two reasonable players read the same sentence two ways? |
| **EDGE** | Undefined edge case | A legal action whose outcome the rules never state. |
| **MISS** | Missing-case gap | A configuration (player count, empty pile, zero value) the rules forgot. |
| **CONTRA** | Contradiction | Two passages that can't both be obeyed. |
| **SEQ** | Sequencing / timing hole | Order-of-resolution that changes the result but isn't pinned down. |

**Severity:** **High** = produces an *illegal or game-determining* state (no legal play exists, or the outcome swings the win) · **Medium** = recurring table argument / real strategic divergence · **Low** = clarity / editorial.

---

## Executive summary

**13 findings: 4 High · 5 Medium · 4 Low.**

The three I'd fix before *anything* else:

1. **H1 — A flat contradiction:** the rules say the Jester cancels enemy immunity, but the setup table gives **1- and 2-player games zero Jesters**, so at 1–2 players immunity is **permanently uncancellable** — directly against the immunity rule.
2. **H2 — A mandatory power with an undefined outcome:** the **Hearts** heal can be ordered to move *more cards than exist* in the discard pile, and the rules never say what then happens (while the parallel **Diamonds** case *is* defined). Players are forced into a state the rulebook doesn't cover.
3. **H3 — A game-swinging "any player" loophole:** the Jester lets its player "choose **any** player to go next" — with no statement on whether they may choose **themselves** and take consecutive turns.

Several of these are exactly the points that third-party rules resources (e.g., the official Board Game Arena implementation's help text) later had to spell out — i.e., real ambiguities, found in the wild, **after** print.

---

## High-severity findings

### H1 — "The Jester cancels immunity," but 1–2 player games have no Jester · CONTRA
**Quoted rules.** Under *Enemy Immunity*: *"The Jester can be played to cancel an enemy's immunity."* Under *Setup*, the player/Jester table: **1 player → 0 Jesters, 2 players → 0 Jesters,** 3 → 1, 4 → 2.

**The problem.** *Enemy Immunity* presents Jester-cancellation as a **general rule of the game**. But with **zero Jesters in the Tavern deck at 1–2 players**, that option **does not exist** for half the supported player counts. The solo rules then add: *"Flipping the Jesters in this way does not cancel enemy immunity"* — confirming solo **cannot** cancel immunity, in direct tension with the immunity section's blanket statement.

**Table argument.** Two-player group reads "the Jester can be played to cancel immunity," goes looking for a Jester, finds none, and concludes the rules are broken — or worse, **houserules a Jester back in**, changing difficulty.

**Fix (one line).** In *Enemy Immunity*, scope the sentence: *"In 3–4 player games, the Jester can be played to cancel an enemy's immunity; at 1–2 players there is no Jester and immunity cannot be cancelled (this is intended)."*

---

### H2 — Mandatory Hearts heal with an insufficient discard pile is undefined · MISS / EDGE
**Quoted rules.** *Hearts:* *"Shuffle the discard pile then count out a number of cards facedown equal to the attack value played. Place them under the Tavern deck."* And *"Suit powers are mandatory and cannot be skipped."* Compare *Diamonds*, which **does** define its shortfall: *"There is no penalty for failing to draw cards from an empty Tavern deck."*

**The problem.** Play the 9 of Hearts when the discard pile holds **3** cards. The rule orders you to "count out 9," but only 3 exist, and — unlike Diamonds — **no shortfall clause exists for Hearts.** Because the power is *mandatory*, players are pushed into a state the rulebook never resolves. (Intended answer is almost certainly "move as many as are available," but the text doesn't say so, and the **asymmetry with Diamonds** invites the opposite read: "you may not play it.")

**Table argument.** "You can't legally play that Heart, there aren't enough cards" vs. "you just move what's there." Real money on a real turn.

**Fix (one line).** Add to *Hearts*: *"If the discard pile holds fewer cards than the attack value, move all of them; there is no penalty for a shortfall."*

---

### H3 — Jester: may the player choose *themselves* to go next? · AMB
**Quoted rules.** *Jester:* *"instead of play moving to the next player the player of the Jester chooses any player to go next."*

**The problem.** "Any player" **literally includes the Jester-player.** In a co-op, choosing yourself = **two turns in a row** with full hand knowledge — a powerful, game-state-swinging option. The rules never say whether self-selection is allowed or forbidden.

**Table argument.** The strong player wants to chain turns; the rules-lawyer says "next means *someone else*." There is no sentence to settle it, and the choice materially affects win rate.

**Fix (one line).** State it explicitly: either *"…chooses any player to go next, including themselves"* or *"…chooses any **other** player to go next."*

---

### H4 — How long does the Jester's immunity-cancel last? · AMB
**Quoted rules.** *Jester:* *"the suit powers of cards with the same suit as the enemy will now take effect when played."*

**The problem.** "**will now take effect when played**" never states a **duration**. Does immunity stay cancelled for the **rest of this enemy's battle**, or only for the **single next card**? The difference is large (one heal vs. an entire fight's worth of same-suit powers). The intended reading is "for the remainder of this enemy" — but the word *permanently*/*for the rest of this battle* never appears, which is precisely why third-party rules help-text had to add it.

**Table argument.** "Immunity's still down, play your Diamonds" vs. "no, the Jester only opened the door for that one card." Recurs every Jester turn until someone makes a ruling.

**Fix (one line).** *"Immunity is cancelled for the remainder of the battle against this enemy."*

---

## Medium-severity findings

### M1 — Animal Companion "pairing" vs. the ≤10 combo cap · AMB
**Quoted rules.** *Combos:* *"…in sets of 2, 3 or 4 of the same number as long as the combined total of the cards played equals 10 or less."* *Animal Companions:* may be *"paired with one other card (except the Jester)"* and *"cannot be added to a combo or played as a combo."*

**The problem.** The rulebook uses **"combo," "combination,"** and **"paired"** loosely, and AC-pairing is explicitly **not** a combo — so the **≤10 cap should not apply** to it. That makes **Ace + King (= 21 attack, both suit powers at 21)** legal. But many readers, seeing "pair," wrongly apply the 10-cap and ban Ace+10 or Ace+King. The exemption is **inferable but never stated.**

**Table argument.** "You can't pair the Ace with a 10, that's 11, over the cap" — a direct, common misplay that throttles the Ace's whole purpose.

**Fix (one line).** *"An Animal Companion pairing is not a combo and is not subject to the 10-or-less limit."*

### M2 — Does Clubs' doubling count toward the "exact kill" bonus? · AMB / SEQ
**Quoted rules.** *Clubs:* *"During Step 3, damage dealt by clubs counts for double."* *Defeat:* *"If the players have dealt damage exactly equal to the enemy's health, place it facedown on top of the Tavern deck instead."*

**The problem.** Every worked example of the exact-kill bonus is Club-free. So when a King sits at 24/40 and you play the **8 of Clubs**, is "exactly equal to health" measured on the **dealt** damage (16 → 40, **exact**, bonus earned) or the **card value** (8 → 32, no)? Logic says dealt damage, but the text never pairs Clubs with the exact-kill check.

**Table argument.** Whether that boss goes **back on top of the deck** (a real tempo swing) hinges on an unstated reading.

**Fix (one line).** *"'Exactly equal' is measured on damage dealt, after Clubs doubling."*

### M3 — High-value Diamonds draw: does it loop, and does the current player draw again? · AMB
**Quoted rules.** *Diamonds:* *"The current player draws a card. The other players follow in clockwise order drawing one card at a time until a number of cards equal to the attack value played have been drawn."* Plus: *"Players that have reached their maximum hand size are skipped."*

**The problem.** Play a 9 of Diamonds in a 3-player game (or any draw value > number of not-maxed players) and you **must loop the table more than once** to draw 9. The phrase "the other players follow in clockwise order" reads like a **single pass**, and it's unclear whether the **current player draws again** on the second lap. The "until N drawn" clause implies looping, but the sentence structure fights it.

**Table argument.** Big Diamond plays are the engine of the game; "does it come back around to me?" changes how many cards the team nets.

**Fix (one line).** *"Continue clockwise, repeating around the table (including the current player) and skipping anyone at max hand size, until N cards have been drawn."*

### M4 — Yield restriction: what is "their last turn" for 3–4 players? · AMB / SEQ
**Quoted rules.** *Yielding:* *"A player may not yield if every other player has yielded on their last turn."* The only example is the trivial consecutive case (3-player, "two players have yielded in a row").

**The problem.** With 3–4 players and interleaved turns, **"every other player has yielded on their last turn"** doesn't define a **window**. Is it each player's most recent turn regardless of how long ago, or specifically the immediately-preceding consecutive turns? The example doesn't disambiguate. This also feeds the loss condition — *"The players also lose if any player is unable to play a card or yield on their turn"* — so the window can **decide a loss** (empty-handed player forbidden to yield).

**Table argument.** "Everyone's last turn was a yield, so you can't" vs. "my last turn was three turns ago and I attacked" — and the resolution can end the game.

**Fix (one line).** *"You may not yield only if the all-other-players' immediately preceding turns were each a yield (an unbroken run of yields back to you)."*

### M5 — Spades shield: is there a floor at 0, and are immune-suit spades "stored"? · MISS / SEQ
**Quoted rules.** *Spades:* *"reduce the attack value of the current enemy by the attack value played"* (cumulative, "remain in effect until the enemy is defeated"). The Jester clause adds: *"spades played prior to the Jester will begin reducing the attack value of the enemy."*

**The problem (two linked gaps).** (a) **No floor is stated.** If accumulated shields exceed the enemy's attack, is the attack **0** (discard nothing) or could a stray reading go negative / "fizzle"? Players need "reduced to a minimum of 0; take no damage." (b) The Jester clause reveals a deeper unstated rule: spades played **while the enemy was spade-immune** are apparently **stored** and start counting once the Jester cancels immunity — but the base immunity rule never says whether an **immune-suit card's power is banked or lost.** The clarification exists *because* the base text was silent.

**Table argument.** "Attack's down to 0, discard nothing" vs. "you still take 1"; and "those earlier Spades did nothing, they were immune" vs. "the Jester turns them back on."

**Fix (one line).** *"Reduce attack to a minimum of 0. A suit power blocked by immunity is not applied and is not stored — except spade shields, which are retained and apply once immunity is cancelled."*

---

## Low-severity / editorial findings

### L1 — "Activate the suit power" (Step 2) but black suits do nothing until Steps 3–4 · CONTRA(soft)
*Step 2* is titled *"Activate the played card's suit power,"* yet the same page says *"powers from black suits take effect in later steps"* (Clubs in Step 3, Spades in Step 4). So Step 2 "activates" powers that don't *do* anything in Step 2. **Fix:** rename Step 2 *"Note/queue the suit power"* or add *"black-suit powers are activated now but applied in Steps 3–4."*

### L2 — First-player rule has no real fallback · MISS (light)
*"The player to have most recently committed regicide goes first."* A fine joke — but with no real-world tiebreak, every first game stalls for a beat. **Fix:** *"(if no one qualifies, the player who most recently lost a game of cards goes first)."*

### L3 — Solo Jester count contradicts the setup table · CONTRA / inconsistency
The setup table says **1 player → 0 Jesters**, but the solo rules use **two Jesters** as side-powers (*"Since you have two Jesters this can be done twice per game"*). The table's "Jesters" column silently means *"shuffled into the Tavern deck,"* not *"available,"* and the solo exception isn't footnoted there. **Fix:** footnote the table: *"Jesters shuffled into the Tavern deck. Solo uses 2 Jesters as side powers (see Solo Play)."*

### L4 — Strict step-ordering is load-bearing but never stated; one paragraph is duplicated · SEQ / editorial
Multiple findings (and the exact-kill placement, Hearts-before-Diamonds, draw-vs-discard timing) only resolve if **each step is fully completed before the next begins** — yet the rulebook never states this as a rule; it's assumed. Also, the *"After playing the Jester the normal restrictions on player communication are temporarily changed…"* paragraph is **printed twice** (Communication section and Jester section). **Fix:** add one line — *"Fully resolve each step before starting the next"* — and cut the duplicate paragraph.

---

## Why this matters for *your* game

*Regicide* is a tight, award-caliber design on a **single page**, and it still surfaced **4 high-severity** issues — a flat contradiction, a mandatory action with an undefined outcome, and two game-swinging ambiguities — plus nine more. None are about skill; they're about the **gap between what the designer knows and what the page says.** Your draft has its own version of every one of these.

A pre-print audit turns those into a checklist you fix in an afternoon — instead of an errata card, a 40-post BGG thread, and "we'll patch it in the second printing."

→ **First 3 designers: I'll audit your rulebook free. After that, €49.** See the offer for deliverables and turnaround.

*Independent review for commentary and criticism. **Produced with AI assistance under human direction.** Not affiliated with or endorsed by Badgers from Mars. Excerpts quoted for identification and discussion only.*