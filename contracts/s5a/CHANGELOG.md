# S5A contract changelog

## 0.1.0 — initial draft (not yet agreed)

This version is a **draft offer**. It does not represent acceptance by any consumer team. No unanswered cross-team question has been silently considered resolved.

- `listRatings`: scores for up to 100 targets of one type (S1:N-10, S2:N-06); NFR-02 load-test target documented.
- `getOrganizerRating`: Bayesian score and review count of an organizer (S3:N-03).
- `createMedia`, `completeMediaUpload`, `getMedia`, and `mediaProcessed`: media lifecycle and notifications (S7:N-03, S8A:N-05, S8B:N-05).
- `contentRemoved`: hidden/deleted review or media; review events are **offered** to S1, S2 and S4, but not sent to them unless they request the event and supply a webhook endpoint. Media events are routed only to registered relevant consumers (S8A:N-05, S8A:N-08, S8B:N-05).
- `damageReported` and `answerDamageReport`: proposed damage-report flow with S7 (S7:N-04); depends on unresolved ownership question OQ-02.
- Tightened the `ContentRemoved` and `Rating` JSON Schemas so invalid conditional combinations are rejected.
- Clarified service authentication, access to previously issued media URLs and outbox receiver registration.
- Data model 0.4: reconciled webhook routing and documented the unresolved privacy-versus-outbox-retention policy; no table or column change.

### Deferred / not agreed (do not claim closure by other teams)

- **OQ-01:** ownership of place attributes (C1 versus S5A).
- **OQ-02:** ownership of raw heritage damage reports (S7 versus S5A); implementation is provisional.
- **OQ-03:** signed review-license interoperability and service-to-service authentication with S2, S3 and S4; S2's consume-by-API proposal is not yet reconciled with local signature verification.
- **OQ-05:** exact panorama angle metadata and compressed audio format, pending S8A/S8B confirmation. The current schema is an S5A proposal only.
- **OQ-08:** retention of consumed licenses, moderation decisions and any undelivered event containing personal data after 90 days requires a final course policy.
- **Content transition gap:** moving a published review to `pending_review` after editing and restoration after appeal are not represented by `contentRemoved`. This draft must not be treated as a complete review state-change subscription.
- **Consumer agreement:** no additional team replies are assumed. Agreement requires actual issue discussion and explicit consumer acknowledgement; populate consumers.yaml issue numbers only when verified.

### Publication notes

- The contract is limited to capabilities requested by other teams. Internal review creation, moderation and attribute APIs are intentionally outside this first published contract.
- `0.1.0` remains a draft until review; do not mark it agreed or bump to `1.0.0` without consumer approval.
