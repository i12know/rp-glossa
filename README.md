# RP Glossa

**Multilingual worship and sermon-to-discipleship integration for Redemption Point Church (RP).**

Status: Discovery / proof of concept | Started: December 2, 2026

## Vision

Help people hear and understand the Gospel across language and generational barriers, then extend the fruit of Sunday worship into everyday discipleship.

[Glossa](https://glossa.live/) provides live AI transcription, translation, synthesized audio and captions. RP Glossa is the proposed integration layer around that service, not a replacement translation engine or an official Glossa product. Its initial focus is English and Vietnamese, with room for other languages as ministry needs arise.

## Place in the RP technology stack

| Component | Responsibility |
| --- | --- |
| Church AV / soundboard | Clean spoken-audio feed; independent sanctuary sound |
| Glossa | Live speech recognition, translation, listener experience and session data |
| rp-glossa (this repository) | Evaluation, configuration guidance, provider adapter, event processing and integration contracts |
| [RP Kiosk](https://github.com/i12know/rp-kiosk) | Potential live translation availability and listener QR links |
| [J-Life Platform](https://github.com/i12know/jlife-platform) | Potential downstream, pastor-reviewed sermon-based discipleship resources |
| ProPresenter | Native Glossa caption display where useful |

```mermaid
flowchart TD
    A[Speaker and church AV] --> G[Glossa]
    A --> PA[Sanctuary sound]
    G --> L[Listener phones: audio and captions]
    G --> P[ProPresenter captions]
    G -->|Signed webhooks| R[RP Glossa integration]
    R -->|Read-only REST API| G
    R --> K[RP Kiosk: live status and QR link]
    R --> S[Private sermon archive]
    S --> H[Pastoral review]
    H --> J[J-Life: discipleship resources]
```

The diagram describes a proposed architecture, not deployed software. Native Glossa features should be preferred wherever they meet the ministry need. RP Glossa should be optional: a failure of our integration must not interrupt worship or the native listener experience.

## Current discovery

- Trial account and initial service created; first desktop English-to-Vietnamese experiment conducted. Translation latency needs further evaluation.
- Account-level language limitation, translation instructions and dictionary are available. The current UI limits instructions to 500 characters and the speech-recognition dictionary to 50 terms; use a curated master vocabulary and a rotating sermon-series subset.
- Evaluate Quality versus Speed with the same sermon excerpt. Prefer accurate theological meaning and natural Vietnamese without unacceptable latency.
- API and webhook configuration are visible on the trial account. Authenticated requests, webhook delivery, transcript export, reverse-direction translation and AV integration have not yet been validated.

## Provider capabilities (documented, not yet integration-tested)

| Capability | Potential use |
| --- | --- |
| Read-only REST API, scoped bearer keys | Services, live status, sessions, account balance, usage and recap retrieval |
| Session transcript exports (JSON, TXT, SRT) | Bilingual sermon archive, captions and editorial workflows |
| Signed webhooks | Trigger archival jobs, update status and collect aggregate usage |
| Live translated utterance events | Optional custom captions or audio clients |
| Native QR listener links and caption embeds | Phones, church website and ProPresenter |
| RTMP ingest | Future encoder-based session control and clean audio feed |
| Recaps and recorded-media dubbing | Evaluate reusable sermon resources; confirm availability and separate charges |

The API is documented at `https://api.glossa.live/v1/`. Do not assume it can start/stop browser sessions, update settings or translate arbitrary text. Use the documented RTMP workflow if automated streaming is needed. See the API reference and OpenAPI specification before implementing endpoint paths, scope names or payload schemas.

### Webhook strategy

| Event | Proposed consumer action |
| --- | --- |
| `session.started` | Refresh live service status |
| `session.ended` | Queue a final transcript retrieval job |
| `session.usage_ready` | Reconcile usage and cost |
| `listener.joined` / `listener.left` | Optional aggregate metrics, not individual attendance tracking |
| `translation.utterance` | Optional live captions; defer until a demonstrated need |
| `webhook.test` | Verify endpoint connectivity |

Treat the final REST transcript as the archival source rather than assuming every live utterance event arrives. Implement bounded retries/reconciliation for transcript availability. Validate signatures against the raw body, deduplicate by event ID, tolerate out-of-order delivery and acknowledge only after durable acceptance. Use a queue for downstream processing; never block webhook acknowledgement on AI generation. Confirm the exact signature format, replay controls and retry schedule in current provider docs.

## Milestones

### Phase 0 - Christmas pilot (December 20, 2026)

Combined English/Vietnamese worship service. No custom software is required for this milestone.

- [x] Create Glossa trial account and initial service.
- [x] Conduct first desktop translation experiment.
- [ ] Verify saved custom instructions and curated vocabulary.
- [ ] Test Quality and Speed modes with the same sermon excerpt; record transcription errors, theological accuracy, naturalness and caption/audio delay separately.
- [ ] Test English-to-Vietnamese and Vietnamese-to-English; validate source-language switching, listener reconnect behavior and QR links.
- [ ] December 6 and 13: proposed volunteer/AV trials, subject to team availability. Confirm soundboard output, network, iOS/Android access, earbuds and native ProPresenter captions.
- [ ] Review usage after each test and reserve enough trial credit for Christmas.
- [ ] Obtain a bilingual pastoral and AV go/no-go decision before December 20; retain a human interpretation or bilingual outline fallback.
- [ ] Document Christmas pilot results and decide whether to proceed.

Proposed acceptance criteria: no material distortion of the Gospel or Scripture; understandable Vietnamese; manageable audio/caption delay (target around 10 seconds or less for audio, measured rather than guaranteed); reliable access for older adults; no interference with sanctuary sound. Avoid rapid source-language switching if the product requires stopping and restarting the stream.

### Phase 1 - Developer proof of concept

- [ ] Review current OpenAPI and webhook contracts.
- [ ] Obtain a least-privilege API key via the administrator; test service status, usage, session metadata and sample transcript retrieval.
- [ ] Implement a minimal HTTPS receiver with verified signatures, idempotency and synthetic test fixtures; test the provider's test event and session lifecycle.
- [ ] Establish an internal service/session data model independent of Glossa; handle provider outages, rate limits and retries.
- [ ] Demonstrate an approved transcript export and a cost report, without publishing real listener data.
- [ ] Decide runtime, storage and hosting based on existing RP infrastructure and maintenance cost.

Phase 1 may be explored in isolation during the pilot, but is not a dependency for Christmas or the December 20 LATOC launch.

### Phase 2 - Ministry integrations (proposed for 2027)

- [ ] Archive reviewed bilingual sermons by date, preacher, series, passage and language, preserving original and translated versions.
- [ ] Add an opt-in live translation link/status to RP Kiosk and, if needed, the RP website.
- [ ] Provide aggregate weekly translation usage and cost reports.
- [ ] Evaluate native recaps and dubbing before implementing equivalents.
- [ ] Explore RTMP automation with manual override and a documented AV fallback.

### Phase 3 - Sermon-to-discipleship

- [ ] Generate draft bilingual discussion questions, devotionals, Scripture reading plans and practical applications from approved sermon transcripts.
- [ ] Require pastoral review for theology, references, attribution and translation before publication.
- [ ] Define an explicit J-Life import contract; keep provider credentials, raw events and audio outside J-Life.
- [ ] Explore sermon-based discipleship journeys independent of the existing LATOC reading plan.

## Stewardship, security and privacy

- Never commit API keys, webhook secrets, RTMP keys, account credentials, live listener URLs tied to private services, or actual session payloads. Store secrets in environment variables or a managed secret store; use placeholders in examples.
- Move operational ownership to a church-controlled account before production; verify account transfer, access and recovery procedures.
- Restrict API scopes and webhook event/service subscriptions. Rotate secrets and redact logs. Keep credentials server-side, never in kiosk/browser code.
- Use synthetic or explicitly approved samples in this public repository. Keep sermons and listener data in access-controlled storage; no individual listener tracking by default.
- Establish notice/consent, data retention, deletion and access policies before recording or archiving. Exclude sensitive pastoral conversations and private prayer requests. Confirm rights for sermons, Scripture versions and third-party media before redistribution.
- Treat AI transcripts/translations/recaps as fallible drafts, not authoritative Scripture or pastoral teaching. Preserve source attribution and require human review before publishing generated resources.
- Monitor billable language minutes; avoid forcing translations through utterance webhooks unless needed. Check transcription-only charges, recap/dubbing charges and hosting costs against current pricing. Do not assume credits or pricing are permanent.
- Maintain a provider-neutral boundary so another translation service could be evaluated later without reworking RP Kiosk or J-Life.

## Proposed repository layout

```text
README.md
docs/                 # Pilot runbook, architecture decisions, evaluation notes
config/examples/      # Sanitized instructions and dictionary templates
src/                  # Future provider adapter and webhook receiver
tests/                # Synthetic fixtures and contract tests
```

Only this README is initialized. No runtime, dependency, hosting, license or production deployment has been selected. Confirm these decisions with RP before implementation. Use GitHub issues for scoped experiments and pull requests for reviewed changes.

## Developer references

Official documentation (reviewed December 2, 2026; recheck before implementation):

- [Glossa documentation](https://docs.glossa.live/)
- [REST API guide and OpenAPI link](https://docs.glossa.live/developers/rest-api/)
- [API reference](https://docs.glossa.live/developers/api-reference/)
- [Webhooks and delivery/security details](https://docs.glossa.live/developers/webhooks/)
- [Custom translation instructions](https://docs.glossa.live/features/custom-translation-instructions/)

See the official documentation navigation for RTMP ingest, caption embedding, ProPresenter, privacy, usage and billing.

## Success measure

Success is not the amount of software we build. It is whether people can participate meaningfully in worship across languages, understand the Gospel faithfully and grow as disciples throughout the week, with a sustainable workload and cost for the church.
