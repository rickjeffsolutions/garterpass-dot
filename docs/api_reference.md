# GarterPass DOT — REST API Reference

**version: 2.1.4** (or maybe 2.1.5, Yusuf bumped the minor version in the dockerfile but never updated this doc — TODO fix before the CDFW review)

Base URL: `https://api.garterpass.dot/v2`

Auth: Bearer token in Authorization header. Get your token from `/auth/issue` — see below. Don't use the v1 token endpoint, it still works but Priya is going to kill it in August.

---

## Authentication

### POST /auth/issue

Issues a JWT for subsequent requests. Tokens expire in 8 hours. If you're running the nightly audit batch jobs set `long_lived: true` and you'll get 30 days. Marcus asked for this in March. It shipped in April. You're welcome, Marcus.

```bash
curl -X POST https://api.garterpass.dot/v2/auth/issue \
  -H "Content-Type: application/json" \
  -d '{
    "client_id": "your_client_id",
    "client_secret": "your_client_secret",
    "long_lived": false
  }'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR...",
  "expires_at": "2026-07-10T20:14:00Z",
  "scope": ["survey:write", "permit:read", "corridor:read", "audit:generate"]
}
```

Scopes matter. If you get a 403 on permit writes it's because CDFW-facing creds only get `permit:read` by default. Email ops@ to upgrade. Or bug Yusuf directly, he responds faster.

---

## Survey Submission

### POST /surveys

Submit a new field survey record. This is the big one. A lot of validation happens here — see the schema below or just submit and read the 422 carefully, the errors are actually decent now (fixed in #338).

```bash
curl -X POST https://api.garterpass.dot/v2/surveys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project_id": "HWY-101-SONOMA-EXT",
    "survey_date": "2026-06-18",
    "surveyor_ids": ["usr_cmartin", "usr_rbernal"],
    "gps_track": {
      "type": "LineString",
      "coordinates": [[-122.9876, 38.4421], [-122.9901, 38.4455]]
    },
    "species_observations": [
      {
        "species_code": "THAM_SIRT",
        "count": 3,
        "life_stage": "adult",
        "behavior": "basking",
        "substrate": "riparian_rock",
        "coordinates": [-122.9882, 38.4431],
        "photo_ids": ["img_8827a", "img_8828b"]
      }
    ],
    "weather": {
      "temp_c": 21,
      "cloud_cover_pct": 15,
      "wind_beaufort": 1
    },
    "notes": "Dense willow stand along drainage — likely refugium. Recommend buffer expansion."
  }'
```

**Species codes** that matter for highway projects in CA:

| Code | Species | Listed |
|------|---------|--------|
| THAM_SIRT | Coast garter snake | State Species of Concern |
| THAM_GIGAS | Giant garter snake | Federal Threatened |
| THAM_HAML | San Francisco garter snake | Federal + State Endangered |
| CROTALUS_OR | Western rattlesnake | não listada mas ainda assim documenta |
| DIAD_PUNCT | Ring-neck snake | unlisted, include anyway if > 5 |

<!-- TODO: add COLUBER_CONSTR when Renata finishes the range polygon update, she said Tuesday but it's been three Tuesdays -->

**Response 201:**
```json
{
  "survey_id": "surv_a4f8bc219e",
  "status": "pending_review",
  "flagged": false,
  "created_at": "2026-07-10T02:17:44Z"
}
```

**Response 422** — common errors:
- `species_observations[0].coordinates outside project_boundary` — your GPS points aren't in the project envelope. Check your project_id.
- `weather.temp_c below minimum survey threshold (12°C)` — yeah the CDFW protocol requires ≥12°C for the data to count. Cold surveys still get stored but `valid_for_permit: false`.

### GET /surveys/:survey_id

```bash
curl https://api.garterpass.dot/v2/surveys/surv_a4f8bc219e \
  -H "Authorization: Bearer $TOKEN"
```

Returns full survey record. `status` will be one of: `pending_review`, `approved`, `flagged`, `rejected`. Flagged means Priya or someone on the bio team needs to look at it, usually because the count seems high or coordinates are in a weird spot. Doesn't mean it's wrong.

### GET /surveys

List surveys for a project. Paginated (100/page, there's no way to change this, JIRA-8827 has been open since forever).

```bash
curl "https://api.garterpass.dot/v2/surveys?project_id=HWY-101-SONOMA-EXT&page=1&status=approved" \
  -H "Authorization: Bearer $TOKEN"
```

Filters: `project_id` (required), `status`, `species_code`, `surveyor_id`, `date_from`, `date_to`.

---

## Permit Status

### GET /permits/:permit_id

```bash
curl https://api.garterpass.dot/v2/permits/ITP-CA-2026-0441 \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**
```json
{
  "permit_id": "ITP-CA-2026-0441",
  "type": "incidental_take",
  "agency": "CDFW",
  "project_id": "HWY-101-SONOMA-EXT",
  "status": "under_review",
  "submitted_at": "2026-05-02T09:00:00Z",
  "estimated_decision": "2026-09-15",
  "covered_species": ["THAM_HAML", "THAM_GIGAS"],
  "conditions": [],
  "notes": "Awaiting supplemental survey data for Section 3b corridor"
}
```

Status values: `draft`, `submitted`, `under_review`, `approved`, `approved_with_conditions`, `denied`, `withdrawn`.

> ⚠️ `estimated_decision` is pulled from CDFW's CERES system via nightly sync. It is often wrong. Do not put it in a contract. Dmitri tried to use it in an agency presentation and it was embarrassing for everyone.

### GET /permits

List permits. Filter by `project_id`, `agency`, `status`, `species_code`.

```bash
curl "https://api.garterpass.dot/v2/permits?project_id=HWY-101-SONOMA-EXT&agency=CDFW" \
  -H "Authorization: Bearer $TOKEN"
```

### POST /permits/:permit_id/documents

Attach supporting docs to a permit application. Max 50MB per file, PDF or TIFF only.

```bash
curl -X POST https://api.garterpass.dot/v2/permits/ITP-CA-2026-0441/documents \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@supplemental_survey_section3b.pdf" \
  -F "doc_type=supplemental_survey" \
  -F "description=June transect data, Section 3b drainage corridor"
```

Doc types: `supplemental_survey`, `mitigation_plan`, `hcp_amendment`, `species_report`, `photo_log`, `correspondence`.

---

## Corridor Mapping

This section is v2 only. If you're calling v1 corridor endpoints you'll get the old GeoJSON back which doesn't have the sensitivity classification field and USFWS will reject your package. Ask me how I know.

### GET /corridors/:corridor_id

```bash
curl https://api.garterpass.dot/v2/corridors/cor_hwy101_n_sec3 \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**
```json
{
  "corridor_id": "cor_hwy101_n_sec3",
  "project_id": "HWY-101-SONOMA-EXT",
  "name": "Northern Riparian Corridor — Section 3",
  "geometry": {
    "type": "Polygon",
    "coordinates": [[...]]
  },
  "sensitivity": "high",
  "confirmed_species": ["THAM_HAML"],
  "potential_species": ["THAM_SIRT", "CROTALUS_OR"],
  "survey_coverage_pct": 67.4,
  "last_surveyed": "2026-06-18",
  "recommended_buffer_m": 150,
  "notes": "Perennial stream with rock outcrops. High confidence refugium."
}
```

`sensitivity` is one of `low`, `moderate`, `high`, `critical`. Critical means you basically can't touch it without a federal ITP and probably a congressional act.

`survey_coverage_pct` — this is calculated from the intersection of approved survey tracks against the corridor polygon. If it's below 80% CDFW will ask for more surveys. The threshold used to be 75% but they changed it in the 2025 protocol update. We haven't updated the UI warning yet (#441 — I keep saying I'll get to it).

### GET /corridors

```bash
curl "https://api.garterpass.dot/v2/corridors?project_id=HWY-101-SONOMA-EXT&sensitivity=high" \
  -H "Authorization: Bearer $TOKEN"
```

Optional filters: `sensitivity`, `species_code`, `survey_coverage_lt` (useful for finding undercovered corridors — e.g. `survey_coverage_lt=80`).

### POST /corridors

Create a new corridor polygon. Usually done through the map UI but the API works too. GeoJSON only, WGS84, don't send me anything in California State Plane.

```bash
curl -X POST https://api.garterpass.dot/v2/corridors \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project_id": "HWY-101-SONOMA-EXT",
    "name": "South Drainage Corridor",
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[-122.991, 38.431], [-122.994, 38.435], [-122.990, 38.438], [-122.987, 38.434], [-122.991, 38.431]]]
    },
    "sensitivity": "moderate",
    "notes": "Seasonal drainage, mostly dry June-Sept. Monitor for THAM_SIRT movement."
  }'
```

---

## Audit Package Generation

This is the endpoint that actually matters when you're 48 hours from a submittal deadline. It bundles everything — surveys, permits, corridor maps, photo logs, mitigation commitments — into a CEQA/ESA-compliant audit package.

Generation is async. You POST to kick it off, then poll the job endpoint or just wait for the webhook.

### POST /audit-packages

```bash
curl -X POST https://api.garterpass.dot/v2/audit-packages \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project_id": "HWY-101-SONOMA-EXT",
    "package_type": "cdfw_itp_submittal",
    "include_surveys": true,
    "include_corridor_maps": true,
    "include_photo_log": true,
    "survey_date_range": {
      "from": "2026-03-01",
      "to": "2026-07-01"
    },
    "species_filter": ["THAM_HAML", "THAM_GIGAS"],
    "output_format": "pdf_bundle",
    "notify_webhook": "https://yourapp.com/webhooks/audit-complete"
  }'
```

`package_type` options:
- `cdfw_itp_submittal` — California ITP package
- `usfws_esa_section7` — Federal Section 7 biological assessment format
- `usfws_esa_section10` — HCP support package (this one takes the longest to generate, like 10-15 min sometimes)
- `internal_progress` — loose bundle for internal use, no cover page, less formal. Priya uses this for her monthly updates to the PM.

**Response 202:**
```json
{
  "job_id": "job_f7d3a19c",
  "status": "queued",
  "estimated_completion_seconds": 120,
  "poll_url": "https://api.garterpass.dot/v2/audit-packages/job_f7d3a19c"
}
```

### GET /audit-packages/:job_id

Poll for generation status.

```bash
curl https://api.garterpass.dot/v2/audit-packages/job_f7d3a19c \
  -H "Authorization: Bearer $TOKEN"
```

**When complete:**
```json
{
  "job_id": "job_f7d3a19c",
  "status": "complete",
  "download_url": "https://api.garterpass.dot/v2/audit-packages/job_f7d3a19c/download",
  "download_expires_at": "2026-07-11T02:30:00Z",
  "package_summary": {
    "surveys_included": 14,
    "corridors_mapped": 3,
    "species_documented": ["THAM_HAML", "THAM_GIGAS", "THAM_SIRT"],
    "coverage_gaps_flagged": 1,
    "permit_status": "under_review",
    "package_type": "cdfw_itp_submittal",
    "page_count": 87
  }
}
```

Status values: `queued`, `processing`, `complete`, `failed`.

If it fails, `error_detail` will be in the response. Common failures:
- Missing photos for observations flagged as `unusual_count` — attach a photo_log first
- Corridor coverage below threshold with no coverage-gap acknowledgement in the project record
- The PDF renderer just dies sometimes on very large photo logs. Re-submit with `include_photo_log: false` and attach separately. Known issue, CR-2291, Yusuf has been "looking at it" since February.

### GET /audit-packages/:job_id/download

Download the completed package. Direct file download, not JSON. Will be a PDF or ZIP depending on output_format.

```bash
curl -L https://api.garterpass.dot/v2/audit-packages/job_f7d3a19c/download \
  -H "Authorization: Bearer $TOKEN" \
  -o garterpass_audit_HWY101_SONOMA.pdf
```

The `-L` matters, there's a redirect to S3. If you're piping this somewhere and it doesn't work that's probably why.

Download links expire after 24 hours. After that you have to regenerate (same parameters, same data, just a new job). I know. I know.

---

## Webhooks

Set `notify_webhook` on audit package generation or configure project-level webhooks via the dashboard. We send `application/json` POST with HMAC-SHA256 signature in `X-GarterPass-Signature`. Verify it. Fatima wrote a verification snippet for Node and Python in the `/docs/webhook-verification` page which I haven't actually finished writing yet.

Event types: `survey.approved`, `survey.flagged`, `permit.status_changed`, `corridor.coverage_updated`, `audit.complete`, `audit.failed`.

---

## Rate Limits

100 req/min per token for most endpoints. Audit package generation is limited to 10/hour because of the PDF renderer load. If you're running automated nightly jobs use a service token with the `batch` scope flag which gets a separate rate limit bucket.

429 responses include `Retry-After` header. Please respect it. The infra bill is real.

---

## Error Reference

| Code | Meaning |
|------|---------|
| 400 | Bad request — probably malformed JSON |
| 401 | Token missing or expired |
| 403 | Valid token, wrong scope |
| 404 | Resource not found (or you don't have access to it — same response, intentionally) |
| 409 | Conflict — e.g. duplicate survey submission for same date/project/surveyor |
| 422 | Validation error — check `errors` array in response |
| 429 | Rate limited |
| 500 | Something on our end. It happens. The status page is status.garterpass.dot |
| 503 | CERES sync is down. Permit status endpoints will return stale data. |

---

*Last updated: sometime in late June, I think. Check the changelog for anything after 2.1.0.*

*Questions? File an issue in the internal tracker or ping #garterpass-api in Slack. If it's urgent and it's Friday afternoon, call Marcus directly — he actually picks up.*