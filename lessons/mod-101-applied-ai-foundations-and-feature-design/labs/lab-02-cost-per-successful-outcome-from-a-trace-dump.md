# lab-02: Cost per Successful Outcome from a Trace Dump

**Estimated effort:** 60–75 minutes
**Covers:** [chapter 02 — SLOs From Spec to Metrics](../02-slos-from-spec-to-metrics.md), §"Cost per successful outcome"

## Objective

Compute the **cost per successful outcome** SLO from a small synthetic trace dump, by hand, with standard shell tools. Then run a what-if: *if we swapped the primary model for a mid-tier model that is 25 % cheaper and 5 percentage points worse on task success, would the SLO still hold?* The point of the lab is to leave you with a reflex: cost-per-successful-outcome is a ratio, the denominator must come from the same success signal as the task-success SLO, and both the numerator and denominator move when you change the model.

This is a guided numerics drill — different from [exercise-02](../exercises/exercise-02-slo-mapping-from-spec-to-metrics.md), which asks you to design the whole SLO table.

## Prerequisites

- You have read [chapter 02](../02-slos-from-spec-to-metrics.md), especially §"Cost per successful outcome" and §"Writing a target."
- You have a terminal with `jq`, `awk`, and `bc` available (standard on most Linux shells). If `jq` is not installed, see the appendix for a Python one-liner equivalent.
- You have ~60 minutes.

## Expected outputs

- A file `traces.jsonl` with 20 synthetic traces.
- A file `slo.md` with four numbers and a one-paragraph interpretation:
  - cost per successful outcome today,
  - cost per successful outcome if mid-tier swap,
  - whether each hits the `≤ $0.04` target,
  - the kill-criterion trigger from chapter 05 that would fire first.

## Scenario

You are shipping the warranty-Q&A feature from chapter 02's worked example. The one-pager has:

- Task success SLO: `≥ 0.90` on a `rubric LLM-as-judge` (success signal: judge returns `is_correct=true`).
- Cost SLO: `cost per answered question ≤ $0.02` weekly on production, non-trial.
- Kill criterion (from chapter 05's cost-trigger pattern): `cost / success > $0.08` fires the rollback flag.

Pricing (fabricated for the lab — do not treat as real):

- Primary model `frontier-A`: `$3 / 1M input tokens, $15 / 1M output tokens`.
- Mid-tier model `mid-B`: `$0.75 / 1M input tokens, $4 / 1M output tokens` (~25 % of frontier-A on output, ~25 % on input).
- Guardrail + judge calls: each run of the feature triggers one guardrail call at `$0.001` and one judge call at `$0.008`, flat.

## Step 1 — Create the workspace and generate the trace file

```bash
mkdir -p ~/mod-101-lab-02
cd ~/mod-101-lab-02
```

Write `traces.jsonl` with 20 rows. Each row is one answered question. We'll generate it with a small shell script so the numbers are reproducible across you and any teammate running the lab.

Write `gen.sh`:

```bash
cat > gen.sh <<'EOF'
#!/usr/bin/env bash
# 20 warranty-Q&A traces. Columns:
#   id, input_tokens, output_tokens, judge_is_correct (bool), tenant_tier
set -euo pipefail
rows=(
  '1  1800  380  true   paid'
  '2  2200  410  true   paid'
  '3  1500  290  false  paid'
  '4  2100  620  true   paid'
  '5  1700  180  true   paid'
  '6  2900  540  false  trial'
  '7  1600  320  true   paid'
  '8  2000  500  true   paid'
  '9  1400  210  true   paid'
  '10 2300  480  false  paid'
  '11 2500  610  true   paid'
  '12 1800  330  true   paid'
  '13 2700  720  true   paid'
  '14 1900  240  false  paid'
  '15 2100  400  true   paid'
  '16 2400  560  true   paid'
  '17 1600  270  true   paid'
  '18 2000  430  false  trial'
  '19 2200  490  true   paid'
  '20 1800  350  true   paid'
)
: > traces.jsonl
for r in "${rows[@]}"; do
  read -r id input_tokens output_tokens is_correct tier <<<"$r"
  printf '{"id":%s,"input_tokens":%s,"output_tokens":%s,"judge_is_correct":%s,"tenant_tier":"%s"}\n' \
    "$id" "$input_tokens" "$output_tokens" "$is_correct" "$tier" >> traces.jsonl
done
wc -l traces.jsonl
EOF
chmod +x gen.sh
./gen.sh
```

Expected: `20 traces.jsonl`.

Sanity-check:

```bash
head -3 traces.jsonl
```

Expected output (the first three lines):

```
{"id":1,"input_tokens":1800,"output_tokens":380,"judge_is_correct":true,"tenant_tier":"paid"}
{"id":2,"input_tokens":2200,"output_tokens":410,"judge_is_correct":true,"tenant_tier":"paid"}
{"id":3,"input_tokens":1500,"output_tokens":290,"judge_is_correct":false,"tenant_tier":"paid"}
```

## Step 2 — Apply the population filter

The SLO population is `production, non-trial`. Filter `trial` rows out before the arithmetic. This is a chapter-02 point: *population* is one of the six mandatory elements, and if you forget it, a single trial user can poison your numbers.

```bash
jq -c 'select(.tenant_tier != "trial")' traces.jsonl > prod.jsonl
wc -l prod.jsonl
```

Expected: `18 prod.jsonl` (two trial rows dropped — id 6 and id 18).

## Step 3 — Count successes (the denominator)

The success signal is `judge_is_correct == true`. This is the same signal the task-success SLO uses. Chapter 02's definition of cost per successful outcome is explicit: the denominator uses the same success signal.

```bash
successes=$(jq -s '[.[] | select(.judge_is_correct==true)] | length' prod.jsonl)
echo "successes = $successes"

attempts=$(jq -s 'length' prod.jsonl)
echo "attempts  = $attempts"

task_success_rate=$(echo "scale=4; $successes / $attempts" | bc)
echo "task_success_rate = $task_success_rate"
```

Expected:

```
successes = 14
attempts  = 18
task_success_rate = .7777
```

**Interpretation** — task success rate is 0.78, well below the ≥ 0.90 target. This is a fabricated trace; in real traffic a result this low is itself a kill trigger. Note it, but keep going — the point of the lab is the *ratio*, not the task-success number in isolation.

## Step 4 — Compute the primary-model spend (the numerator for frontier-A)

Frontier-A pricing: `$3 / 1M input, $15 / 1M output`.
Add flat `$0.001` guardrail call + flat `$0.008` judge call per attempt.

```bash
jq -s '
  def frontier_cost: (.input_tokens * 3 / 1000000) + (.output_tokens * 15 / 1000000) + 0.001 + 0.008;
  [.[] | frontier_cost] | add
' prod.jsonl
```

Call the result `$spend_frontier`. Capture it:

```bash
spend_frontier=$(jq -s '
  def frontier_cost: (.input_tokens * 3 / 1000000) + (.output_tokens * 15 / 1000000) + 0.001 + 0.008;
  [.[] | frontier_cost] | add
' prod.jsonl)
echo "spend_frontier = \$${spend_frontier}"
```

Expected (to 4 decimal places): `spend_frontier = $0.3792`

Arithmetic check by hand on row 1 (`id=1, input=1800, output=380, judge true`):

```
primary  = 1800 * 3/1e6 + 380 * 15/1e6 = 0.0054 + 0.0057 = 0.0111
guardrail = 0.001
judge     = 0.008
total     = 0.0201
```

So row 1 alone costs about 2 cents on frontier-A. The eighteen production rows sum to about $0.38.

## Step 5 — Compute cost per successful outcome (frontier-A)

```bash
cps_frontier=$(echo "scale=4; $spend_frontier / $successes" | bc)
echo "cost per successful outcome (frontier-A) = \$${cps_frontier}"
```

Expected (to 4 dp): `cost per successful outcome (frontier-A) = $.0271`

**Check against the SLO**: target is `≤ $0.02`. Today's number on frontier-A is `$0.0271`, which is **over budget by ~35 %**. The task-success rate inflates the denominator-side pain: a model with 90 % success on the same spend profile would have `14 → ~16.2 successes` in the denominator and the ratio would slip under budget. The feature is both missing the quality target *and* missing the cost target.

**Check against the kill criterion** (`cost / success > $0.08`): the current number is $0.0271 — nowhere near the kill trigger. The quality SLO is more likely to force a rollback first than the cost-based kill criterion on this trace.

## Step 6 — What-if: swap to mid-tier mid-B

Mid-B pricing: `$0.75 / 1M input, $4 / 1M output`. Keep the flat guardrail and judge calls (they are not model-swap sensitive).

**Model-swap assumption**: mid-B is five percentage points worse on task success. Translate that to the trace: pick *one* row whose primary-model judgement was `true` and flip it to `false`. Any non-trial `true` row will do; pick id 20 to keep the lab reproducible.

```bash
jq -c '
  if .id == 20 then .judge_is_correct = false else . end
' prod.jsonl > prod_midb.jsonl

successes_mid=$(jq -s '[.[] | select(.judge_is_correct==true)] | length' prod_midb.jsonl)
echo "successes_mid = $successes_mid"
```

Expected: `successes_mid = 13`.

Compute mid-B spend:

```bash
spend_mid=$(jq -s '
  def mid_cost: (.input_tokens * 0.75 / 1000000) + (.output_tokens * 4 / 1000000) + 0.001 + 0.008;
  [.[] | mid_cost] | add
' prod_midb.jsonl)
echo "spend_mid = \$${spend_mid}"

cps_mid=$(echo "scale=4; $spend_mid / $successes_mid" | bc)
echo "cost per successful outcome (mid-B) = \$${cps_mid}"
```

Expected (to 4 dp):

```
spend_mid = $.21814
cost per successful outcome (mid-B) = $.0168
```

**Interpretation** — mid-B *passes* the `≤ $0.02` cost SLO. The task-success denominator dropped by one; the numerator dropped from `$0.3792` to `$0.21814` — a larger relative drop than the denominator loss because the token costs dominate the flat guardrail / judge costs. This is the classic "mid-tier wins on cost-per-successful-outcome even when it loses on raw success" pattern that chapter 05 calls out under *unmeasured cost*: the quality delta did not swamp the price delta.

**Caution** — the lab is designed so the trade works out. In real traffic, a 5 pp quality drop on a short-answer surface might be a bad trade regardless of cost; the kill criterion `groundedness < 0.85` from chapter 04 could fire before the cost SLO improves. The point is that **you cannot know which lever wins without computing the ratio** — and the trade-off note in chapter 03 is the artefact where that computation lives.

## Step 7 — Write `slo.md`

Produce the summary file:

```bash
cat > slo.md <<EOF
# Cost per successful outcome — lab-02 result

## Numbers (18 prod traces, trial filtered)

| Variant      | Spend       | Successes | Cost per success | Target (≤ \$0.02) | Kill (> \$0.08) |
|--------------|-------------|-----------|------------------|-------------------|-----------------|
| frontier-A   | \$${spend_frontier} | ${successes}        | \$${cps_frontier}        | MISS              | ok              |
| mid-B swap   | \$${spend_mid}      | ${successes_mid}        | \$${cps_mid}        | HIT               | ok              |

## First trigger that would fire

- Task-success SLO (≥ 0.90) is at 0.78 on both variants — this is the first thing to break.
- Cost-per-successful-outcome is over target on frontier-A, under target on mid-B.
- Cost-based kill criterion (> \$0.08) is not in play at current volume.

## What this says about the trade-off note

- On the *computed* numbers on this trace, mid-B improves cost-per-successful-outcome in spite of the five-pp task-success drop.
- Do **not** swap on this alone — the groundedness, latency, and over-refusal SLOs must also be measured on mid-B before the router bake-off (mod-108) accepts it.
EOF
cat slo.md
```

Expected: `slo.md` prints the table with your computed numbers.

## Step 8 — Verify

Three claims to confirm the lab ran correctly:

1. The population filter dropped exactly 2 rows (ids 6 and 18, the two `trial` rows).

   ```bash
   diff <(jq -r '.id' traces.jsonl | sort -n) <(jq -r '.id' prod.jsonl | sort -n)
   ```

   Expected: a diff showing only `6` and `18` removed.

2. The denominator in both variants matches `judge_is_correct==true`.

   ```bash
   jq -s '[.[] | select(.judge_is_correct==true)] | length' prod.jsonl       # 14
   jq -s '[.[] | select(.judge_is_correct==true)] | length' prod_midb.jsonl  # 13
   ```

3. The cost-per-successful-outcome on frontier-A is above the ≤ $0.02 target and the cost-per-successful-outcome on mid-B is below it.

   ```bash
   awk -v x="$cps_frontier" 'BEGIN { print (x+0 > 0.02 ? "frontier-A misses" : "frontier-A hits") }'
   awk -v x="$cps_mid" 'BEGIN { print (x+0 > 0.02 ? "mid-B misses" : "mid-B hits") }'
   ```

   Expected:

   ```
   frontier-A misses
   mid-B hits
   ```

## Checkpoint

You are done when:

1. `traces.jsonl` has 20 rows, `prod.jsonl` has 18.
2. You can state out loud: *the denominator of cost-per-successful-outcome is the same success signal as the task-success SLO.*
3. `slo.md` names which SLO would fire first (task-success in this trace) and whether the mid-B swap passes the cost target.
4. You can describe one reason — from chapter 03 or chapter 05 — why the mid-B swap might still be rejected even though it wins on cost-per-successful-outcome in isolation.

If you can answer all four, you have the reflex you need before the router bake-off in mod-108.

## Appendix — if you don't have `jq`

Python 3 is on most machines. The equivalent of Step 3's `successes` line:

```bash
successes=$(python3 -c '
import json, sys
n = sum(1 for line in open("prod.jsonl") if json.loads(line)["judge_is_correct"])
print(n)
')
echo "$successes"
```

And Step 4's frontier spend:

```bash
spend_frontier=$(python3 -c '
import json
s = 0.0
for line in open("prod.jsonl"):
    r = json.loads(line)
    s += r["input_tokens"] * 3/1e6 + r["output_tokens"] * 15/1e6 + 0.001 + 0.008
print(f"{s:.4f}")
')
echo "$spend_frontier"
```

Translate the rest the same way.

## Common failure modes to watch

- **Forgetting the population filter.** Running the ratio on `traces.jsonl` instead of `prod.jsonl` includes the two trial rows and changes the answer. Chapter 02 §"Writing a target" lists population among the six mandatory elements for this reason.
- **Using `attempts` in the denominator instead of `successes`.** That gives you `cost per answered question`, which is a *different* metric — closer to a cost-per-call than a cost-per-successful-outcome. The chapter-02 SLO is explicit: the success signal in the denominator.
- **Excluding guardrail and judge calls from the numerator.** Chapter 02 is explicit: "the numerator includes retries, guardrail calls, and every judge / router / rerank call attributable to the feature." Judge-cost inflation is one of the examples in chapter 05 §"Failure mode 4 — Unmeasured cost."
- **Treating the mid-B swap as free money.** Cost-per-successful-outcome is one of many SLOs. Groundedness, latency, over-refusal, and residency are not swayed by this lab's numbers; chapter 03 §"Common shapes of the initial choice" is where the full trade-off lives.
