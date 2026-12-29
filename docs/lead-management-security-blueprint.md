# RFR Lead Management — Security & Product Blueprint

## Status
Foundation/specification only. This repository is a static GitHub Pages website. This document does not create a live CRM, authentication, database, or intake endpoint.

## Product objective
Give authorized RFR personnel a controlled way to track prospective engagements from first contact to accepted or declined instruction, while keeping confidential matter information out of the public website and analytics.

## Non-negotiable security boundary
- Never store lead records, names, phone numbers, email addresses, opposing-party names, case facts, legal documents, conflict-check details, or fee proposals in the public GitHub repository, static HTML, browser localStorage/sessionStorage, URL query strings, GA4, or client-side JavaScript.
- The public website may record only aggregate interaction metadata in GA4 (for example event name, service segment, contact channel, CTA location, and page path), subject to the privacy/consent configuration.
- A WhatsApp click or web inquiry is not automatically an accepted client or an established advocate-client relationship.
- Do not upload client data to GitHub Issues, Pull Requests, test fixtures, analytics, or screenshots.

## Recommended architecture
1. Public website (GitHub Pages): public information and contact pathways only. No private CRM screen or client database.
2. Private application: separate authenticated application on a managed platform, not deployed as public static assets.
3. Identity: individual user accounts; MFA required; no shared team password. Prefer managed identity provider with secure session cookies (HttpOnly, Secure, SameSite) and short-lived sessions.
4. API: server-side authorization on every request. UI hiding is not access control. Validate inputs server-side; apply CSRF protection where cookie sessions are used; rate-limit authentication and write endpoints.
5. Database: managed relational database with encryption in transit and at rest, automated backups, tested restore, least-privilege database roles, and audit logs.
6. File handling: no document upload in the first release. If introduced later, use private object storage, malware scanning, short-lived signed URLs, access logging, and a separate retention policy.
7. Secrets: store provider/database/API secrets only in deployment secret management. Never commit .env files, tokens, credentials, or service-role keys.

## Workflow and allowed statuses
1. Baru masuk
2. Perlu dihubungi
3. Sudah dihubungi
4. Konsultasi dijadwalkan
5. Konsultasi terlaksana
6. Pemeriksaan konflik kepentingan
7. Penawaran dikirim
8. Menunggu keputusan
9. Penugasan diterima
10. Tidak dilanjutkan

Transitions must be recorded with actor and timestamp. "Penugasan diterima" must require explicit confirmation by an authorized user; it must not be inferred from a click, chat, or consultation.

## Minimum data model for first release
Keep the first release deliberately small:
- lead_id: random opaque identifier (not sequential and not derived from personal data)
- created_at, updated_at
- source_channel: website / referral / phone / other
- service_segment: perusahaan-hr / umkm-bisnis / perorangan / other
- status: one of the approved statuses above
- assigned_to: internal user ID
- next_action_at: optional date/time
- internal_note: optional, short operational note only; no detailed case narrative or document contents

Do not store opposing-party names, detailed chronology, identity numbers, health data, criminal allegations, privileged legal analysis, or documents in the initial CRM. Conduct conflict checks in a separately approved restricted process; do not treat a generic lead record as a conflict-check register.

Contact details should be collected only when necessary, under a defined lawful basis and privacy notice, in a separately protected contact-data table with stricter access. They are intentionally excluded from this first-release schema until RFR approves the provider, access model, retention, and privacy notice.

## Roles
- Administrator: manage users, role assignments, retention settings, and audit access.
- Advocate: access assigned leads and update permitted status/next action.
- Intake staff (if appointed): create minimal lead records and update contact workflow; no access to legal analysis or conflict-check results unless separately authorized.
- Read-only reviewer: aggregate pipeline reporting only; no contact details or notes.

Use deny-by-default authorization. Require server-side checks for every read/write and tenant/record ownership where applicable. Log privileged access and changes. Do not expose a global export to ordinary users.

## Privacy, retention, and incident response
- Publish a clear privacy notice before collecting personal contact details.
- Define controller/contact details, purposes, lawful basis, categories of data, processors, retention, data-subject request channel, and cross-border processing disclosures where applicable.
- Set a documented retention period for unconverted inquiries and accepted matters; do not retain indefinitely by default.
- Provide a verified process for access, correction, deletion, and legal hold requests.
- Establish an incident process: contain access, preserve logs, assess affected data, notify responsible management/counsel, and meet applicable notification duties.
- Review processor agreements, hosting region, backup policy, MFA, access list, and audit logs before launch.

## Reporting
Report only aggregate counts and rates: new inquiries, status counts, median time to first response, consultation scheduled/completed, proposals sent, accepted instructions, and source/service segment trends. Suppress small groups where a report could identify an individual. Do not send contact details, notes, matter names, or fee proposal text to GA4.

## Acceptance criteria before production
- [ ] Hosting and backend provider selected and approved.
- [ ] Data processing terms, hosting region, backup and restore verified.
- [ ] MFA enabled for every user; no shared accounts.
- [ ] Server-side RBAC and record-level authorization tested.
- [ ] Audit log records actor, action, timestamp, and record ID without duplicating sensitive content.
- [ ] Encryption in transit/at rest and secret management verified.
- [ ] CSRF, XSS, injection, rate-limit, session-expiry, and authorization tests passed.
- [ ] Privacy notice and retention schedule approved.
- [ ] Backup restore and account offboarding tested.
- [ ] Synthetic test data only; no real client data in development or screenshots.
- [ ] Manual security review and production owner sign-off completed.

## Implementation decision needed
Before building the live application, RFR must choose and authorize:
- managed backend/database and hosting provider;
- identity/MFA provider;
- named users and role assignments;
- retention period and privacy contact;
- whether contact details are collected in CRM or remain in an existing approved channel.

Until these are approved, this repository should contain only public website code and this non-sensitive blueprint.
