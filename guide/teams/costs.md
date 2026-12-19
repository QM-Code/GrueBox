# Usage and comparison

Keep three independent measurements. **API equivalent** estimates the price at a chosen rate card. **Billed cost** comes from provider billing or actual local compute expenses. **Subscription usage** measures a shared quota window. Never add the three together.

## Per-call ledger

Create a pending row before dispatch. Record a stable invocation ID, run, identity, role, provider, exact effective model, effort, UTC time, duration and status. Reconcile by provider request ID even if the game rejects a late result. Deduplicate delivery retries. Count separate billed attempts separately. Keep the rate revision, currency, unit and source with the estimate. Never put request bodies, tokens used for authentication or screenshots in usage records.

Normalize provider counts into disjoint buckets. If input already includes cache reads and separately priced writes, subtract both to find ordinary input. If a provider reports them separately, first construct the inclusive total. Output includes billed thinking when the provider reports it that way. Do not add the reasoning subset twice. Image charges may be tokenized or per unit. Account for each once.

```text
ordinary = input_total - cache_read - cache_write
USD = (ordinary × input_rate + cache_read × read_rate
       + cache_write × write_rate + output_total × output_rate) / 1,000,000
```

All four rates here are dollars per million tokens. The [synthetic example](../../examples/usage.json) has 6,000 ordinary, 3,000 read, 1,000 write and 500 output tokens. At rates 2, 0.2, 2.5 and 10, the estimate is **$0.0201**. Use decimal arithmetic and round at display time. Reject negative buckets. Distinguish pending, missing, invalid, unpriced and measured zero. Show the number of covered requests on partial aggregates.

## Quota and real spending

Take before and after samples with provider, scope, tier, reset timestamp and remaining fraction. A drop from 83% to 79% is four percentage points for the account in that window. Do not attribute the whole drop to one seat during overlapping work. Split at resets or mark the interval unknown. Show five-hour and weekly windows independently. Do not infer an API price from subscription burn.

Default to zero new paid spend. For an authorized API cap reserve the worst permitted next request across concurrent seats before dispatch, reconcile on receipt and stop paid work when the cap is reached or price is unknown. Budget the coach and review too. A subscription may still consume limited quota. For local compute track elapsed device time and measured energy or rental cost separately.

## Compare teams

Freeze edition, state, duration, objective, player count, prior experience, memory policy, reasoning mix, coaching and tools. Keep novice and veteran cohorts separate. Count each verified `(run,player,stage)` finish once. A skip earns no intervening clears. Record powered finishes separately. Report first action, paused time, timeouts and active seconds. Cost per clear is the team estimate including coach divided by verified clears. Display a dash for zero clears. Keep projected full-duration costs separate from measured usage.
