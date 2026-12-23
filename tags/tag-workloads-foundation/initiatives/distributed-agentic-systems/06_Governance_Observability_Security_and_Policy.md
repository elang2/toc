# 6. Governance, observability, security and policy

Status: outline. Owner: Elankumaran Srinivasan.

- OpenTelemetry GenAI semantic conventions and spans; metrics, events, logs and traces; baggage
- LLM cost, token and latency tracking. Latency is already named in the OpenTelemetry GenAI conventions, as `gen_ai.server.time_to_first_token` and `gen_ai.server.time_per_output_token`, with `gen_ai.client.inference.time_to_first_chunk` and `gen_ai.client.inference.time_per_output_chunk` on the client side. Token counts are named too, as `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens`. All of those carry `stability: development`, so none is settled, but each has somewhere to go. This chapter points at them and defines nothing new. Cost has no name at all, so cost figures are not comparable across implementations and an operator cannot bound spend from telemetry (see 6b)
- Policy and compliance as code, with OSCAL Compass as one implementation (Anca Sailer)
- 6a. Verifiable per-call evidence (subsection, proposed by Sankalp Gilda): independently verifiable records of gateway behavior that third parties can audit; vendor neutral, anchored on in-toto and the OWASP agent control work
- 6b. Telemetry schema and cost (subsection, proposed by Elankumaran Srinivasan): a cost figure carries its unit and its source, and a declared budget is checked after the run from its record; vendor neutral, anchored on the OpenTelemetry GenAI conventions and the FinOps FOCUS specification

## 6b. Telemetry schema and cost

Status: outline. Author: Elankumaran Srinivasan.

An amount without its unit and its source is not comparable. Budget is a separate question from cost. A limit that was configured is not a limit that was enforced.

Each requirement is a checklist item plus one line on how an implementer checks it.

- [ ] R1. A cost figure carries its unit and its source. A monetary amount sits next to an ISO 4217 currency code, and a token or credit count never goes in a currency-denominated field. The record says where the amount came from. Either the provider that served the call returned it, or something computed it downstream from pricing data. Nobody can tell those apart later if the record does not say. No attribute carries that pricing data today, so a computed amount declares its basis absent rather than defaulting it. The same rule covers compute. A GPU-second or core-hour figure carries its unit and its source the way a currency figure does, which makes it attributable rather than addable to a currency amount. Where two layers record one operation, each record names the instrumentation that emitted it, so a consumer can de-duplicate before summing. Check: adding two providers' costs fails closed when a currency is absent, when a token count occupies a currency field, or when the source of a computed amount is undeclared.
- [ ] R2. A declared budget is checked after the run from its record. The record holds the declared limit with its unit, an observed count of what was used, and the declared mechanism of the enforcer that produced the record. The record declares the vantage that count was observed from (6a R2), and the count comes from a component the enforcer does not control (6a R4). If the enforcer publishes its own counter, the record holds that too with its unit, because a counter without a unit cannot be compared with the limit. The stated mechanism is a claim, and the record has to carry enough for a reader to falsify it. Check: a limit that held is told apart from one that was only requested by the retained record of the requests actually made, never by the enforcer's own counter. A conformance check exercises a server that ignores the stop request, because a server that honours it makes the mechanisms indistinguishable. A mechanism that cannot be determined is unclassifiable (6a R3) and is not scored as a pass.

R1 and R2 are numbered within this subsection only. Counting consumed iterations across frameworks stays out of scope, because the implementations measured here bind their limits to different native units and the counts do not compare.

R2 and the Builds on paragraph refer to 6a R1 through R4. Those land with [#2369](https://github.com/cncf/toc/pull/2369), which is open, so a reader on `main` will not find them yet.

Where the figure comes from, with each record saying which: the provider returns the amount in the response; a gateway works it out against a price table whose revision is recorded; or it is reconciled afterwards against a billing export. Providers do not agree on the shape of what they return, so a recorder normally has to normalise before it can write a conformant figure. The source is easy to lose in the normalising.

Enforcement points: a gateway that meters tokens per caller and model can enforce R2 for the traffic that crosses it, and only that traffic. A direct call from inside the cluster is invisible to it. Its own meter is the enforcer's counter under R2 rather than an independent one, so on its own it does not show that a limit held. [#2378](https://github.com/cncf/toc/pull/2378) covers gateway patterns and routing responsibility; 6b asks only that whatever records the figure says what it is and where it came from.

What implementations emit today, as a snapshot and not a running total. OpenTelemetry's GenAI [conformance report](https://github.com/open-telemetry/semantic-conventions-conformance/blob/6807b1d5e676/docs/data/conformance.json) records which conventions each instrumented project emits. Read at revision `6807b1d5e676`, committed 2026-11-08. A cost name here means an attribute or metric whose name contains `cost`. Counting spend-named attributes as well gives 17 names across four top-level namespaces, on the same three emitters.

| | |
|---|---|
| gen-ai targets covered, of 176 across four domains | 57 |
| targets emitting any cost figure | 3 |
| distinct attribute names used for cost | 12 |
| distinct metric names used for cost | 2 |
| top-level namespaces those names span | 3 |
| cost attributes defined in the registry | 0 |
| of those 3 emitters, how many record a currency or a source beside the amount | 0 |

These counts move whenever an instrumentation ships, so the table is dated evidence and not a running total. It carries two claims. Each implementation picked its own name, because the registry defines none, and one of those names sits inside `gen_ai.usage.*`, a namespace the registry does own. litellm's source says as much in passing, that cost has no semconv instrument so it took the name backends already query for spend. And not one of the three emitters records a currency or a source beside the amount.

Both cost metrics do declare a currency, as the metric instrument's unit, and they spell it differently. litellm 1.106.6 uses `USD` and pydantic-ai 2.65.0 uses `{USD}`. Neither spelling is conventional, because the metric-unit guidance says nothing about currency and uses curly braces to annotate dimensionless counts. The report records no unit for either, so those two are read from the library sources the scenarios pin. An instrument unit is readable, but it is fixed per instrument, so it cannot vary by provider or by request.

Neither requirement binds to an attribute name. The OpenTelemetry GenAI SIG would define any attribute that satisfies them.

Builds on: the [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) and their conformance report, and the [FinOps FOCUS specification](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec/blob/v1.0/specification/columns/billingcurrency.md), whose v1.0 `BillingCurrency` column already shows the shape R1 needs: it is required, non-null and constrained to a currency-code format. FOCUS governs billing exports and not runtime telemetry, so the constraint is borrowed and not inherited. The record a cost points back to is 6a R1; 6b defines no second binding.

Still open:

- Which fields do 6a and 6b share? Neither subsection wants to specify the same value twice.
- Can a consumed-iteration count be compared across frameworks at all if nobody declares a unit?
- When a gateway computes the amount itself, where does the price table it used get stored?
