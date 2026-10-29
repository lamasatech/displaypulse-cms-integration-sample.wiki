# Local API

The local HTTP API of the DisplayPulse app (Audience feature) is documented in one place, the
DisplayPulse developer site, so this wiki does not repeat it:

- [Campaign integration overview](https://displaypulse.com/docs/audience/campaign-integration/)
- [API reference](https://displaypulse.com/docs/audience/campaign-integration/api-reference/):
  authentication, endpoints, the play lifecycle, clock rules, error codes, rate limits and
  examples.
- [Android guide](https://displaypulse.com/docs/audience/campaign-integration/platforms/android/)

## Where the sample implements each rule

| Rule | Where in the sample |
|------|---------------------|
| Play event body with schema `1.1` | `data/api/dto/PlayEventRequestDto.kt` |
| Content duration (`expected_duration_ms`, 5 s to 2 h), checked before sending | `domain/model/ContentDuration.kt` |
| Retry with the same `event_id`; wait out `429` | `domain/PlayEventSender.kt` |
| What to do with each reply (accepted, duplicate, refused, already ended, retry) | `domain/DeliveryOutcomeClassifier.kt`, pinned by `PlayEventReplyContractTest` |
| One open play at a time; a closing event only for the open play | `domain/PlaybackReducer.kt` |
| Store the pending event and the open play; resend after a restart | `data/store/PrefsPlaybackStore.kt`, `ui/audience/AudienceViewModel.kt` |
| Host must be `127.0.0.1` or `localhost`; requests never leave the device | `data/store/ConnectionSettings.kt`, `data/api/SameDeviceOnlyInterceptor.kt` |
| Token stored encrypted | `data/store/KeystoreTokenCipher.kt` |
| "No data" shown as "—", never 0 | `ui/audience/AudiencePresenter.kt` |

Paths are relative to `app/src/main/java/com/lamasatech/displaypulse/samples/cmsintegration/`,
except the test, which is under `app/src/test/`.
