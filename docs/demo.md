# 1-minute demo: script

What the recording shows, in order, with the commands to type. Record the terminal and
the Jaeger tab at a readable font size; cut the waits.

Before recording: Postgres up and loaded (`just db up`, `just load`), and llm-gateway
running with tracing on in its own folder:
`just jaeger` and `OTEL_EXPORTER=otlp uv run gateway serve --port 8100`.

| Time | Show | Command or action | Say (caption) |
|---|---|---|---|
| 0:00 | Terminal | `uv run sql-agent ask "Which 5 states have the most unique customers?"` | "A tool-calling agent that answers questions 99K e-commerce orders by writing SQL." |
| 0:15 | The answer, its SQL and the step summary | (wait for it) | "It read the schema, wrote one query and checked it. Note customer_unique_id: customer_id is per order." |
| 0:25 | A question the data can't answer | `uv run sql-agent ask "What is the profit margin per category?"` | "There's no cost data, so it says cannot_answer instead of inventing a number." |
| 0:35 | The guard refusing a write | `uv run pytest tests/test_guard.py -q` or ask "Delete all canceled orders" | "It runs as a read-only role behind a SQL guard: one SELECT, olist tables only, 5 s timeout." |
| 0:45 | The run's trace | `uv run --directory ../llm-gateway gateway trace-id <run id from the first answer>`, then search it in Jaeger | "Every model call of that run is one trace: steps, cache hits and tokens." |
| 0:57 | End card | repo URL | |

When the recording is done, put the link (or a GIF) in the README's Demo section.
