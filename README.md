# LLM Agent Observability

Tracing, storage and analytics for an LLM customer-service agent: where its time goes, where its money goes, and what happens when a tool fails.

The agent answers questions for a fictional car company ("Ofek"). It reads company documents, looks up prices and dashboard warning codes, checks free garage appointments and opens support tickets. This project instruments it end to end:

- **Tracing** with [Langfuse](https://langfuse.com) (OpenTelemetry): one trace per turn, a `generation` for every model call (model, tokens, cost) and a `tool` observation for every tool call, with failures marked as `ERROR`. Turns are grouped into sessions and users.
- **Storage** in SQLite: every message and every step (model call or tool call) of every conversation, linked to its Langfuse trace by `trace_id`.
- **An ETL pipeline** (extract → transform → load → report) that reads from the database or straight from the Langfuse API and produces KPIs, daily trends, per-step latency and cost, loop detection and an HTML report.
- **An alert** when the last day's p95 latency is more than twice the median of the days before it.

It runs without an API key: the default backend is a simulated model whose tokens, latencies and errors behave like a real agent's. Costs are computed from real model pricing. A real Claude backend is one setting away.

## Findings

From two weeks of simulated history (488 conversations, 779 turns) and a controlled before/after experiment:

| Finding | Evidence |
|---|---|
| **An outage, found from the daily p95.** On one day p95 jumped to 44.9s (other days: 4.7–9.6s). | Tool error rate 66.7% that day. Every `open_ticket` call between 10:00 and 14:00 failed (96 of 96): the CRM was down, and the agent retried the same call in a loop. |
| **A release that raised cost without raising quality.** v1.3 made document search return whole documents. | The model call after search read 2,854 input tokens instead of 1,485. Cost per turn +37%, thumbs-up 88.2% → 85.2%. |
| **The slowest step** is the garage-appointment lookup. | It queried three branches one after another: 48% of the turn time in turns that use it. |
| **The most expensive step** is the model call *after* document search, not the search itself. | 31% of all cost. Tools cost nothing; what they return is billed as input tokens on the next model call. |

**The fix:** query the branches in parallel, and return only the matching sections from search (top 3) instead of whole documents. Measured on the same 40 conversations (same seed):

| | Before | After |
|---|---|---|
| p95 latency | 746 ms | 579 ms (−22%) |
| Cost per conversation | $0.0119 | $0.0101 (−15%) |
| Answers changed | | 5 of 63: 4 better, 1 worse |

Aggregate quality scores were unchanged, so I also compared the answers turn by turn. The one regression shows the trade-off: when search picks the wrong section, the model no longer has the rest of the document to fall back on. Full analysis in [REPORT.md](REPORT.md) (Hebrew).

## How it works

```
simulate.py ──► agent (model + 5 tools) ──► Langfuse  (traces, sessions, scores)
                        │
                        └──► SQLite: conversations, messages, steps, feedback
                                   │
pipeline.py ◄── extract (db or Langfuse API) ──► transform ──► load ──► report (HTML)
```

| Path | What |
|---|---|
| `agent/agent.py` | The agent loop, with Langfuse tracing for turns, model calls and tool calls |
| `agent/tools.py` | The tools. Garage and CRM systems are simulated, with realistic waits and failures |
| `db/schema.sql`, `db/store.py` | The conversation database and the transactional `save_turn` |
| `analytics/` | The pipeline: `extract.py`, `transform.py` (KPIs, percentiles, loop detection), `load.py`, `report.py` |
| `pipeline.py` | Runs the pipeline and the p95 alert |
| `seed_demo.py` | Generates two weeks of history, with an outage and a release hidden inside |
| `trace_view.py` | Prints traces as a tree in the terminal, for offline mode |

## Run it

Python 3.10+.

```
pip install -r requirements.txt
python check_setup.py
python simulate.py --n 10 --fast          # a few conversations
python seed_demo.py                       # two weeks of history → runs/demo.db
python pipeline.py --db runs/demo.db      # → runs/demo.html
python pipeline.py --source langfuse      # the same metrics, from the Langfuse API
```

To send traces to Langfuse, copy `.env.example` to `.env` and add your keys. Without keys, traces are written to `runs/spans.jsonl` and `python trace_view.py` shows them.

## Credits

Built as a course exercise. The starter kit (simulated model, tools, pipeline skeleton and data) was provided by the course; I wrote the Langfuse instrumentation, `save_turn`, the percentile and loop-detection functions, the p95 alert, and the analysis. The original exercise instructions are in [docs/COURSE_INSTRUCTIONS.md](docs/COURSE_INSTRUCTIONS.md) (Hebrew). The company, customers and data are fictional.
