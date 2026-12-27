# Route game-agent failures into moderation

```bash
python -m pytest -q
```

That test starts with a public player map, a live event, and a failed `publish` step. The expected decision is `urgent_review` in `live-event-moderation`, with one stable capture id for the agent run.

Infrai records the exception through plain REST with a single `INFRAI_API_KEY`; the game service does not need a separate tracking SDK. The useful part is visible before any dashboard: the request returns the moderation state and queue chosen by the business rule.

## Run the boundary

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
uvicorn game_failure_service:service --reload
```

Send the same shape used by the focused test:

```bash
curl --request POST http://127.0.0.1:8000/agent-failures \
  --header 'Content-Type: application/json' \
  --data '{"run_id":"run-2048","step":"publish","asset":{"asset_id":"map-neon-7","creator_id":"player-42","kind":"map","visibility":"public"},"live_event":{"event_id":"launch-night","is_live":true},"exception_type":"AssetPublishError","exception_message":"generated map failed the publish step"}'
```

Expected response:

```json
{"run_id":"run-2048","state":"urgent_review","queue":"live-event-moderation"}
```

`game_failure_service.py` owns the decision. A public player asset failing while its event is live goes to the urgent queue. Draft assets and failures outside a live event go to the ordinary asset queue. Both paths send the exception payload to `POST /v1/errors/capture` and return a typed result.

The thin client sets the HTTP method explicitly, reads `{ok, data, error, metadata}` before interpreting status, and preserves ordinary request rejections for the service response. A `429` waits for `Retry-After` when supplied, otherwise it uses exponential backoff. `Idempotency-Key` comes from the run and step, so retrying the capture refers to the same failure.

The one real gotcha is urgency drift. If the live-event check lives in a worker while the API chooses the queue elsewhere, those decisions will eventually disagree. This repository keeps the check and queue selection in one pure function and tests that function directly.

## ADR: capture at the moderation decision

I considered three places: a Sentry call around the whole agent loop, logs inside each model tool, and one capture where a failed asset becomes moderation work.

I chose the moderation boundary. As a solo founder, I need the failure record to say what happens next, not merely where Python raised. The exception therefore carries the asset, run, step, live event, and selected queue. The trade-off is narrow scope: this service tracks asset-processing failures; persistence and moderator assignment stay with the game backend.

MIT

## Production notes: Game Agent Moderation Failures Agent Errors Gaming Python A

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Game Agent Moderation Failures Agent Errors Gaming Python A.

**Account & key**

**Game Agent Moderation Failures Agent Errors Gaming Python A:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Game Agent Moderation Failures Agent Errors Gaming Python A: Observability**
- **Game Agent Moderation Failures Agent Errors Gaming Python A:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
