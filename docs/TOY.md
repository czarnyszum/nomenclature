# Toy Model: Coalitions

**One question, two majorities, one concession.**

Working specification for a minimal, implementable test of the coalition component. Not canon. Related documents: [the concept](CONCEPT.md), [the situation grammar](MECH.md).

## 1. What the toy tests

**Question.** Can the same agent rationally help open a meeting, refuse to vote for my text, and become a useful partner again on another matter — with no pre-assigned factions and no "for me" parameter?

**Stronger test.** Does one concrete act change the composition and outcome of a future deal, holding the same people, rules, and interests fixed?

**Deliberately omitted:** history, economy, map, offices, narrative, historical flavour. The toy isolates coalition formation, commitment, defection, and the return of consequences.

## 2. Minimal game

### 2.1 Agents and arenas

Five agents `A, B, C, D, E`. Each can initiate a matter.

- **Bureau** `ABC`, threshold `q = 2`.
- **Plenum** `ABCDE`, threshold `q = 3`.
- All agents are present; no absentees in the first version.

Why these numbers: with a three-person bureau, adding only one member can turn a 2:1 majority into a 2:2 tie, but not into a strict counter-majority. The fifth agent is needed for the "two majorities" test.

### 2.2 Matter and text

A matter has:

- a status quo outcome `0`;
- a project `X`;
- an admissible amendment `X'`.

`X'` changes a substantive condition, not a uniform bonus for everyone. The initiator controls which text is put to the vote, but not the votes of others.

### 2.3 Stage sequence

1. **Initiation.** An agent proposes a matter and chooses the arena.
2. **Convocation / admission.** Agents decide whether to sign or consent to putting the matter on the agenda. Signing concerns procedure, not the final text.
3. **Option value.** After signing but before the text is fixed, agents may learn a fact or obtain a reservation. Beliefs are updated. This keeps "allow the meeting" distinct from "vote for the text."
4. **Text choice.** The initiator chooses `X` or `X'`.
5. **Vote.** Each agent votes yes or no; the threshold is applied; failure leaves the status quo.
6. **Execution.** The winner appoints an executor. The executor may fulfil a promise or breach it at private gain `c`.
7. **Trace.** Record agreed support `C_agreed`, actual votes `Y`, breach events, and witnesses. Update beliefs.

If the text is fixed at convocation and everyone has full information, "allow" and "vote for" often collapse. The toy must either include option value (stage 3) or state the reduction explicitly.

### 2.4 Agreed support `C_agreed` versus votes `Y`

- `C_agreed` — **agreed support**: an explicit request plus consent, on the same text.
- `Y` — **actual yes votes**.
- `C_agreed ∩ Y` — agents who both agreed and voted yes.

A majority is not a coalition. Only mutual, explicit commitments on the same text count. Signing the convocation is not the same as joining `C_agreed`: a signatory may vote against the final text. `C_agreed` may include a supporter who later defects; `Y` may include an independent fellow traveller who never agreed.

The agreed coalition is the maximal connected subset of `C_agreed` whose commitments are mutual and concern the same text. If an agent votes with `Y` but never agreed with anyone, it is not part of the coalition; it is an independent fellow traveller.

### 2.5 Promises and concessions

A promise is a tuple:

`(promiser, beneficiary, action, condition, deadline, witnesses)`.

Promises are **not enforceable**. The beneficiary estimates `P(fulfilment)` from the promiser's history and traces. The promiser decides ex post whether to fulfil or breach.

A promise of "the next vote" without modelled pivotality is often free to break. Prefer one real, costly individual concession or action after appointment:

- breach yields private gain `c > 0`;
- keeping the promise preserves future deal value `V_future`;
- keep only if `δ · (V_future | keep − V_future | break) > c`.

`tempt = c > 0` is recorded as the promiser's current gain with the outcome unchanged. No hard-coded honesty, no karma, no malice points.

### 2.6 Information and traces

- **Public:** rules, texts, votes, witnessed events.
- **Private:** own payoffs, own promises, unwitnessed breaches.
- **Witnessed trace:** known only to specific agents. For example, `E` knows that `D` breached; `B` does not.
- **Beliefs:** `P(fulfilment)` is updated from traces. Local information is the default; full information is a variation.

A trace is a concrete record:

`(who, to whom, type, condition, deadline, witnesses)`.

It is not a general reputation score. `E` may reject a repeated unverified request from `D` because of a specific witnessed event, while `B`'s beliefs remain unchanged.

### 2.7 Repetition

`T` matters. Agents do not know which matter is the last; the world continues with probability `δ`, or the run stops at an unannounced random point.

Finite horizon with symmetric egoists and backward induction makes everyone defect. Do not use a known final round. Robustness checks may use a bounded rollout or heterogeneous types, but heterogeneity must not be a hidden honesty parameter.

## 3. Numerical example

Five agents `A…E`; bureau `ABC`, plenum `ABCDE`; status quo `0`; vote order `A, B, C, D, E`. `D` initiates the matter and controls the text.

| Agent | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| `X` | −2 | −3 | +2 | +4 | −1 |
| `X'` | +1 | −1 | +1 | +1 | −1 |

1. **Bureau.** The bureau rejects `X` 2:1 (`A` for; `B` and `C` against). `X` fails in the narrow arena.
2. **Convocation.** `A` signs the convocation with `D` and advances the matter with `C` and `D`. `A` expects the amendment: `0.8 · 1 + 0.2 · (−2) = +0.4`.
3. **Option value / consultation.** `D`, the initiator, does not choose the amendment. In a closed consultation `D` agrees with `E` on a specific concession `b_E = 3` for `E`'s decisive vote on `X`. Both know the conditions. `E` believes `P(fulfilment) = 0.8`, so `−1 + 0.8 · 3 = +1.4`.
4. **Vote.** `C`, `D`, `E` vote yes; `A`, `B` vote no. `X` passes 3:2.
   - `A` signed the convocation but votes against `X`.
   - `E` is the decisive third vote but was not an original signatory.
   - `C` votes yes because `X` gives `C` `+2`; `C` is an independent fellow traveller. The agreed part is `DE`, not `CDE`, unless `C` explicitly agreed with `D`.
5. **D's choice.** `X'` gives `D` `+1`. `X` gives `+4` minus the expected payment (`0.8 · 3 = 2.4`), i.e. `+1.6`. `X` plus the concession is better for `D`.
6. **Execution.** `D` can breach. The pre-set alternative gain is usually `c = 1`, here `c = 3`. `D` values the future loss through `E` at discounted `2`. Since `3 > 2`, breach is profitable.
7. **Trace.** `E` knows about the breach; `B` does not. On a similar future matter, `E` may reject a repeated unverified request or demand a higher concession. `B`'s beliefs do not change.
8. **Coalition accounting.** `Y = {C, D, E}`. `C_agreed = {D, E}` if only `D` and `E` exchanged an explicit request and consent. `C_agreed ∩ Y = {D, E}`. Agent `C` is a fellow traveller, not a coalition member. Without this distinction, any majority falsely looks like a coalition.

The example is illustrative, not a simulation result.

## 4. Metrics

### 4.1 Coalition formation and attribution

- **`C_agreed ≠ Y` rate:** how often agreed support differs from actual votes.
- **Signatory defection rate:** signatories who vote against the final text.
- **Decisive non-signatory rate:** the pivotal yes vote comes from someone who did not sign the convocation.
- **False majority rate:** `|Y| ≥ q` but `|C_agreed ∩ Y| < q`, or `C_agreed` does not form a connected coalition of size `q`.
- **Minimal winning coalitions:** size distribution; how often `|C_agreed| = q` and removing any member loses the majority.
- **Coalition overlap:** Jaccard similarity between consecutive `C_agreed` sets; number of distinct `C_agreed` sets; pairwise co-support matrix.
- **Alternation:** the same pair on the same side on one matter and on opposite sides on another.
- **Clustering:** do stable blocs emerge without being pre-assigned? Measure pairwise co-support over time.

### 4.2 Promises, breach, and traces

- **Breach rate:** frequency of `c > δ · V_future`; witnessed versus unwitnessed.
- **Trace effect:** difference in future `C_agreed`, `Y`, terms, and outcomes when a prior breach is witnessed versus not, holding agents, rules, and interests fixed.
- **Belief update:** change in `P(fulfilment)` after a witnessed breach; whether it changes the next concession or rejection.
- **Path dependence:** same starting conditions, different history; different outcome distribution.
- **Legibility:** every action has a logged reason (own payoff, promise, trace, option value); no unexplained random vote.

### 4.3 Emergence

- No pre-assigned factions.
- Issue-specific coalitions rather than one fixed majority.
- Non-trivial alternation: the same people can cooperate on one matter and oppose on another.
- Minimal winning coalitions appear without being imposed.
- Consequences return in future deals without a scripted "echo" event.

## 5. Implementation plan

**Language:** Python 3, standard library only. Headless, no UI.

**Core data structures:**

- `Agent`: id, payoff vector, beliefs, `delta`, future value, memory of traces.
- `Arena`: name, members, threshold.
- `Matter`: id, `X`, `X'`, initiator, arena, stage.
- `Promise`: promiser, beneficiary, action, condition, deadline, witnesses, `b`.
- `Vote`: agent, yes/no, reason.
- `Trace`: who, to whom, type, condition, deadline, witnesses, time.
- `World`: agents, matters, traces, RNG.

**Simulation loop:**

```python
for t in range(T):
    matter = generate_matter()
    arena = matter.initiator.choose_arena(matter)
    convocation = collect_signatures(matter, arena)
    if not admitted(convocation, arena):
        continue
    option_value = consult(matter, convocation)   # learn a fact or get a reservation
    text = matter.initiator.choose_text(matter, option_value)
    promises = negotiate(matter, text, agents)
    votes = vote(matter, text, promises)
    if passes(votes, arena):
        execute(matter, text, votes)
    record_traces(matter, convocation, promises, votes)
    update_beliefs()
```

**Agent policy:** utility-based. An agent signs, votes yes, promises, fulfils, or breaches by comparing expected utility under its own information. No `for_me` parameter. Every action records its reason.

**Promise / breach logic:** the beneficiary values a promise at `P(fulfilment) · b − cost`. The promiser breaches when `c > δ · V_future_loss`. `V_future_loss` may be a parameter in the first version and estimated from the remaining matter pool in a later one.

**Information:** public facts are shared; private facts and unwitnessed breaches are not. A trace has an explicit witness set.

**Scale:** 5 agents, 100 matters, 100 seeds. Log JSONL/CSV. First version should be roughly 400–700 lines and run in minutes.

## 6. Experiment design

**Baseline:** homogeneous egoists; `delta = 0.9`; unknown end; local information; `c` drawn from a small distribution; `b` drawn from a small set; `P(fulfilment)` initialized at `0.8`; 100 seeds × 100 matters.

**Variations:**

1. `delta` low / medium / high.
2. Full information versus local information.
3. Option value present versus text fixed at convocation.
4. Witnessed versus unwitnessed breach.
5. High versus low `c`.
6. Bureau/plenum thresholds (for example 2/3 versus 2/4).
7. Heterogeneous types as a robustness check only — not as hidden honesty.

**What would support the coalition concept:**

- `C_agreed ≠ Y` occurs; signatories defect; the decisive voter is sometimes not a signatory.
- Coalitions are issue-specific and change over time; no single fixed majority.
- Minimal winning coalitions appear without being imposed.
- Breach occurs when `c > δ · V_future`; witnessed breach changes later terms or deals; unwitnessed breach does not.
- The same people cooperate on one matter and oppose on another.
- Prior history changes the composition and outcome of a future deal with the same agents, rules, and interests.

**What would count as failure:**

- All votes follow one fixed coalition.
- `C_agreed = Y` always; no gap between agreement and voting.
- Breach always or never happens, regardless of `c`.
- Traces never affect future deals.
- The world degenerates into all-yes or all-no.
- Variation requires a `for_me` parameter, pre-assigned factions, or a hidden honesty parameter.

**Falsification of the concept:** if rational agents under these rules converge to a fixed majority regardless of wording, promises, and traces, or if the only way to obtain interesting coalition dynamics is to add the very parameter the concept is supposed to replace.

## 7. What the toy cannot test

- The full game: history, economy, map, offices, public sphere, shadow economy, narrative.
- Large-scale emergence across thousands of agents and decades.
- Whether LLM-driven agents produce readable reasons at production scale.
- Whether the full game is fun; the toy tests structural possibilities, not player experience.
- The numerical example is illustrative, not evidence.
- Results depend on the policy assumptions. The toy can falsify the coalition mechanism; it cannot prove that the full game will produce the intended experience.
