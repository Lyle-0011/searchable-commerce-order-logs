# Searchable order events for a small commerce job

Our small commerce job fires four events per order: checkout, fulfillment, receipt, and finally a customer update. I pin that order in the test as a business rule, so a later refactor can't quietly hide a customer-facing transition.

## Working code first

```python
from src.infrai_client import InfraiClient
from src.order_logging import ship_order

api = InfraiClient()  # reads INFRAI_API_KEY; one key also covers log ingest and search
ship_order("order-1042", "customer-7", api.ingest_log)
print(api.search_logs("order-1042"))
```

Infrai is a plain REST backend: one endpoint, plus`INFRAI_API_KEY`, with an explicit method on every request and the`{ok, data, error, metadata}`envelope decoded before we check transport status. No SDK to install, which keeps the notebook-to-prod path short.

## The decision

Think of this as an ADR you can execute. I weighed writing JSON for later grep, adding a hosted logging SDK, or sending each stage to a different vendor. JSON just pushes search into a cron job; an SDK hides the request boundary; several vendors multiply credentials and dashboards. A small client plus a domain-shaped event keeps the job readable, and`logs.search`can answer an order question immediately.

The gotcha is retries. Writes carry the event's client-generated`event_id`as`Idempotency-Key`. A 429 honors`Retry-After`with exponential backoff. Ordinary API rejections raise with their envelope error so the caller decides what to show.

## Run it

```bash
python3 -m pip install -r requirements.txt
export INFRAI_API_KEY=your-key
python3 run_example.py
```

For a deterministic local check, feed`order-test`and`customer-test`; the expected result is the four-stage sequence ending in`shipped`:

```bash
pytest -q
```

The live script needs an Infrai key. The test stays offline and validates the workflow decision itself.

## Going to production: Searchable Commerce Order Logs

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Searchable Commerce Order Logs.

**Account & key**

**Searchable Commerce Order Logs:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits:https://docs.infrai.cc.