# Benchmark results

25 questions · generator = MODEL_STRONG (`openai/gpt-4o-mini`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0.15 / 0.6 · fast 0.15 / 0.6

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 16% | 0% | 2.30 | 1.0 | 52 / 79 | 0.0001 | 0 |
| flat | 90% | 93% | 3.17 | 1.0 | 1000 / 68 | 0.0002 | 0 |
| agentic | 92% | 92% | 5.06 | 2.2 | 1739 / 102 | 0.0003 | 0 |
| wiki | 68% | 92% | 2.40 | 1.0 | 883 / 39 | 0.0002 | 0 |
| graph | 86% | 88% | 7.59 | 1.0 | 2424 / 56 | 0.0004 | 0 |
| hybrid | 88% | 99% | 4.76 | 1.0 | 2599 / 61 | 0.0004 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 100% | 100% | 50% | 75% |
| conflict (n=1) | 0% | 50% | 50% | 50% | 50% | 50% |
| cross_component (n=3) | 0% | 100% | 100% | 0% | 67% | 100% |
| multi_hop (n=4) | 38% | 88% | 88% | 75% | 88% | 88% |
| single_hop (n=13) | 12% | 92% | 92% | 73% | 96% | 88% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 132 | 186259 / 30202 | 655.4 | 0.0461 |
| graph | 110 | 113822 / 59665 | 1040.6 | 0.0529 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q04 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 0.5 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q12 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 0.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 |
| q18 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q19 | single_hop | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
