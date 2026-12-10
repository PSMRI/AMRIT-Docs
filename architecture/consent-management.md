# Consent Management (DPDPA)

[Consent-API](https://github.com/PSMRI/Consent-API) is the AMRIT consent manager for the **Digital Personal Data Protection Act, 2023 (DPDPA)**. It is the only AMRIT service that stores or decides consent. It records:

* the notice the patient was shown,
* what the patient agreed to, purpose by purpose,
* how the consent was captured and proved, and
* every later change: preference, withdrawal and re-consent.

Consent-API is a shared service for **all AMRIT service lines**. Nothing in it is specific to one service line: the notices, purposes and project configuration are service-neutral, and each consent is stored with the service line it was taken in. Any service line can adopt it by calling the same APIs.

* **Source code:** [PSMRI/Consent-API](https://github.com/PSMRI/Consent-API)
* **API reference (Swagger):** [Consent API](https://psmri.github.io/AMRIT-Docs/swagger/?spec=consent-api)

## Features

* **Consent capture (any service line):** notice languages and the active notice (the project's own, or the service-neutral central notice), OTP for the patient or guardian, proof upload (a voice recording or a photo of the signed form, encrypted at rest), and saving Accept or Decline per purpose with the declaration shown. An SMS with the Consent ID is sent after the save.
* **Preference centre:** a patient's current consents and history, pending actions (missing consent, legacy consent, re-consent, guardian-to-self), turning purposes on (with OTP) or off, and withdrawal with a reason.
* **Doctor access grants:** time-limited access requested by a doctor and approved by the patient or guardian with an OTP.
* **Admin (through Common-API):** consent message authoring per project (draft, publish, translate) and the legacy consent upload (check, then import once).
* **Audit:** every consent change, and every read of a full consent or a proof file, is written to a hash-chained audit log.
* **Offline (vans):** consent data uses the existing AMRIT data sync. Consent tables upload with the van-to-server sync. Notices, purposes and project configuration come down with Download Masters. Proof files follow their rows to the central server.
* **Mobile apps (FLW):** consent syncs like every other FLW module, through `saveAll` (consents, purposes turned off and withdrawals captured offline) and `getAll` (consent changes to the ASHA's patients in a date window). OTP is not offered offline.

## Where it sits in AMRIT

| Depends on | Used for |
| --- | --- |
| Common-API (8083) | Login session and JWT (same `jwt.secret` and Redis), OTP and SMS delivery, admin APIs forwarded with `X-Consent-Service-Key` |
| MySQL 8, `db_identity` | Consent tables (`cm_*`), created by the [AMRIT-DB](https://github.com/PSMRI/AMRIT-DB) migrations. The service makes no schema changes. |
| Redis | The instance Common-API uses (sessions, OTP, rate limits) |
| MMU-API | Van-to-server sync of consent rows. MMU-API calls the evidence push after its upload. |

AMRIT service line front ends call Consent-API directly for capture and the preference centre. The Admin UI reaches the admin endpoints through Common-API.

## Endpoints

All paths are under `/consent/v1`. On Wildfly the service runs under the context root `/consent-api`, so a full path looks like `/consent-api/consent/v1/consents`.

| Area | Endpoints |
| --- | --- |
| Notices and purposes | `GET /notices/active/languages`, `GET /notices/active`, `GET /purposes` |
| OTP | `POST /otp/challenges`, `POST /otp/challenges/{id}/verify` |
| Capture | `POST /evidence`, `POST /consents`, `GET /consents/{consentId}` |
| Patient (principal) | `GET /principals/{benRegId}/consents`, `GET /principals/{benRegId}/pending-actions`, `POST /principals/pending-actions/batch`, `POST /principals/{benRegId}/preferences`, `POST /principals/{benRegId}/withdrawals` |
| Doctor access grants | `GET /principals/{benRegId}/access-grants`, `POST /access-grants`, `POST /access-grants/{grantId}/approve`, `POST /access-grants/{grantId}/revoke` |
| Evidence | `GET /evidence?consentId=`, `GET /evidence/{evidenceId}/content` |
| Admin | `GET /admin/projects/{projectId}/notices`, `PUT /admin/projects/{projectId}/notices/{context}/draft`, `POST /admin/projects/{projectId}/notices/{context}/publish`, `POST /admin/legacy/batches`, `POST /admin/legacy/batches/{batchId}/import` |
| Sync | `PUT /sync/evidence/{evidenceId}`, `POST /sync/evidence/push`, `POST /sync/mobile/saveAll`, `POST /sync/mobile/getAll` |
| Health | `GET /health`, `GET /version` (outside `/consent/v1`, no login) |

Every write (`POST` and `PUT`, except OTP verify and the sync calls) needs an **`Idempotency-Key`** header holding a UUID. A retry with the same key returns the original answer and never saves, sends or stores anything twice.

For the request and response models, see the [Swagger UI](https://psmri.github.io/AMRIT-Docs/swagger/?spec=consent-api).

## Running locally

Prerequisites: JDK 17, Maven, MySQL 8 (`db_identity` with the AMRIT-DB consent migrations), and the Redis instance Common-API uses.

```bash
# 1. Local configuration (git-ignored; never commit real values)
cp src/main/environment/common_example.properties src/main/environment/common_local.properties
#    set spring.datasource.*, spring.redis.*, jwt.secret (same as Common-API), cors.allowed-origins,
#    consent.encryption.key, consent.evidence.storage-dir, consent.common-api.base-url

# 2. Build (checkstyle, tests and coverage gate)
mvn clean install -DENV_VAR=local

# 3. Run (port 8100 in common_example.properties)
mvn spring-boot:run -DENV_VAR=local
```

Swagger UI is off by default. To turn it on outside production, set `springdoc.api-docs.enabled=true` and `springdoc.swagger-ui.enabled=true`, then open `http://localhost:8100/swagger-ui.html`.

For the full list of configuration keys and the Docker setup, see the [Consent-API README](https://github.com/PSMRI/Consent-API#readme). For general setup, see [For API repositories](../developer-guide/development-environment-setup/installation-instructions/for-api-repositories.md).

## Keeping the Swagger spec up to date

On every push to `main`, the Consent-API `swagger-json.yml` workflow starts the service with the `swagger` profile, exports `/v3/api-docs`, and opens a pull request here that updates `docs/swagger/consent-api.json` (branch `auto/swagger-update-consent-api`), as the other AMRIT APIs do.

## Related docs

* [API Guide](api-guide.md)
* [Cross-repo dependency map](cross-repo-dependency-map.md)
* [Data privacy and security](../data-management/data-privacy-and-security.md)
