# Local API

The DisplayPulse app (Audience feature) serves a local HTTP API on port `8400` of the device it runs
on. This page covers what the sample uses: play events API `1.1`, which needs a DisplayPulse app
that supports it. Earlier versions of the DisplayPulse app refuse every `1.1` event with `400`.

- [Connection](#connection)
- [Endpoints](#endpoints)
- [Reporting a play](#reporting-a-play)
- [Open-play limit](#open-play-limit)
- [Replies](#replies)
- [Live audience](#live-audience)
- [Where the sample implements each rule](#where-the-sample-implements-each-rule)

## Connection

- Address: `http://127.0.0.1:8400` (or `localhost`). The player must run on the same device as the
  DisplayPulse app; the API is plain HTTP, so requests must never leave the device.
- Authentication: `Authorization: Bearer <site token>` on every route except `/health`. The site
  token belongs to a CMS connection created in DisplayPulse; never put a real token in an issue, a
  commit or this wiki.

## Endpoints

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/health` | Is the API up; no token needed |
| `GET` | `/audience/current` | Current audience figures, filtered by the site's plan |
| `POST` | `/v1/play-events` | Report the start and the end of each play (Connect plan or higher) |

## Reporting a play

Send one `started` event when the content actually begins, and one closing event when it
completes, fails or is interrupted.

```http
POST /v1/play-events HTTP/1.1
Host: 127.0.0.1:8400
Authorization: Bearer <site token>
Content-Type: application/json

{
  "schema_version": "1.1",
  "event_id": "7c1d0f2e-3b4a-4c5d-8e9f-0a1b2c3d4e5f",
  "event_type": "started",
  "play_id": "b3f1c2d4-1111-4a2b-8c3d-5e6f7a8b9c0d",
  "campaign_id": "0c9e0c2a-de80-4292-a502-9a7bf85e9409",
  "content_id": "5d2e7c1a-9f0b-4e3d-a6c8-1b2f3e4d5a6c",
  "occurred_at": "2026-10-29T12:00:00.000Z",
  "expected_duration_ms": 600000
}
```

| Field | Rule |
|-------|------|
| `schema_version` | Exactly `"1.1"`. Anything else, including `"1.0"`, is `400` with the message `schema_version must be "1.1"`. |
| `event_id` | New for each event; the same value on every retry of that event. |
| `event_type` | `started`, `completed`, `failed` or `interrupted`. |
| `play_id` | New for each play; the same value on its `started` and closing event. Two plays of the same content in a row have different ids. |
| `campaign_id`, `content_id` | Required on `started`. |
| `occurred_at` | ISO-8601 UTC time the event happened on the player. |
| `reason` | Required on `failed` and `interrupted`; not allowed on `started` and `completed`. |
| `expected_duration_ms` | Optional, `started` only. A whole number of milliseconds from `5000` (5 s) to `7200000` (2 h). A value out of range, a string, a fraction, or the field on a closing event is `400`; it is never clamped. A retry must repeat it unchanged. |

Unknown fields are refused with `400`.

## Open-play limit

The DisplayPulse app ends a play that is still open, as `interrupted` with reason `timeout`, so a
player that stops without a closing event does not keep collecting audience:

| `started` carries | The play is ended this long after the start is received |
|-------------------|---------------------------------------------------------|
| `expected_duration_ms` | the duration plus 30 seconds |
| no duration | 5 minutes |

A closing event before then ends the play normally. A closing event after it is
`409 terminal_conflict`. A new `started` also ends the previous play, and a restart of the
DisplayPulse app ends any open play. So declare the duration for content longer than 5 minutes.

## Replies

| Reply | Meaning | What to do |
|-------|---------|------------|
| `202` | Accepted | Done |
| `200` | Identical retry of an event already accepted | Done |
| `400` | Invalid event or schema version | Fix the event; do not retry it unchanged |
| `401` | Token missing or not accepted | Enter the current site token |
| `403 tier_not_entitled` | The site's plan does not include play events | Keep the event pending; ask your administrator about the plan |
| `403 connection_identity_unavailable` | The CMS connection was created or changed a moment ago | Wait a few minutes, then retry the same event |
| `409` | A different event with the same ids, or the play already ended (`terminal_conflict`) | Do not resend; start a new play |
| `429` | Too many events on this connection (about 120 per minute) | Wait for `Retry-After` (seconds) or `retry_after_ms`, then resend the same `event_id` |
| `503` | The event could not be stored, or play reporting is off | Keep it pending and retry |

An identical retry (`200`) does not count towards the `429` limit, and a closing event followed
immediately by the next `started` is not throttled.

## Live audience

`GET /audience/current` returns the current figures. Absent or `null` figures mean "no data", never
zero. `active_campaign_id` is set only for the connection whose play is on screen. Read it no more
than about once per second per token; give each app its own token.

## Where the sample implements each rule

| Rule | Where in the sample |
|------|---------------------|
| Play event body with schema `1.1` | `data/api/dto/PlayEventRequestDto.kt` |
| Content duration range (5 s to 2 h), checked before sending | `domain/model/ContentDuration.kt` |
| Retry with the same `event_id`; wait out `429` | `domain/PlayEventSender.kt` |
| What to do with each reply | `domain/DeliveryOutcomeClassifier.kt`, pinned by `PlayEventReplyContractTest` |
| One open play at a time; a closing event only for the open play | `domain/PlaybackReducer.kt` |
| Store the pending event and the open play; resend after a restart | `data/store/PrefsPlaybackStore.kt`, `ui/audience/AudienceViewModel.kt` |
| Host must be `127.0.0.1` or `localhost`; requests never leave the device | `data/store/ConnectionSettings.kt`, `data/api/SameDeviceOnlyInterceptor.kt` |
| Token stored encrypted | `data/store/KeystoreTokenCipher.kt` |
| "No data" shown as "—", never 0 | `ui/audience/AudiencePresenter.kt` |

Paths are relative to `app/src/main/java/com/lamasatech/displaypulse/samples/cmsintegration/`,
except the test, which is under `app/src/test/`.
