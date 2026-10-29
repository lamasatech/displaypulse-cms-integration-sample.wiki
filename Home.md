# DisplayPulse CMS Integration Sample

An Android app that shows how a CMS or signage player integrates with the DisplayPulse app
(Audience feature) on the same device, over its local HTTP API. It reads live audience figures and
reports every play of a campaign, so the DisplayPulse app can attach the measured audience to it.

Current version: [1.0.1](https://github.com/lamasatech/displaypulse-cms-integration-sample/releases/tag/v1.0.1),
which uses play events API `1.1`.

## Pages

| Page | What it covers |
|------|----------------|
| [Local API](Local-API) | The endpoints the sample calls, the play event format (API `1.1`), replies and limits, and where the sample implements each rule. |

## Start here

1. Read the repository [README](https://github.com/lamasatech/displaypulse-cms-integration-sample#readme):
   prerequisites, how to use each screen, restarts and pending events, troubleshooting and
   limitations.
2. Read the [Local API](Local-API) page before you write your own client.

## Key rules in one place

- Run the player on the same device as the DisplayPulse app and connect to `127.0.0.1`. The API is
  plain HTTP and carries your site token, so it must never leave the device.
- Send a `started` event when content begins and exactly one closing event (`completed`, `failed`
  or `interrupted`) with the same `play_id`.
- Declare the content length as `expected_duration_ms` on `started` (5 seconds to 2 hours).
  Without it, the DisplayPulse app ends a play still open after 5 minutes.
- Use a new `play_id` for every play, and reuse the same `event_id` when you retry.
- Store a pending event and the open play on disk, and resend the event with the same ids after a
  restart.
- Keep the player's clock on network time; a start that arrives too late is accepted but not
  measured.
- Read `/audience/current` no more than once per second per token, and give each app its own token.
- Treat `null` figures as "no data", never as zero.

## Upgrading from 1.0.0

1.0.1 is signed with a new key, so Android cannot install it over 1.0.0. Send or discard any
pending event in 1.0.0, uninstall it, install 1.0.1, and enter the site token again.
