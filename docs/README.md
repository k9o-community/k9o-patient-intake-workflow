# Patient Intake Workflow

Workflow templates that hold a booked appointment or a walk-in registration for clinician review.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Patient intake (appointment booked)** draft or the **Patient intake (walk-in registration)** draft.
3. Map the **Clinician reviewing triage** slot to a role.
4. Activate the workflow.
5. The booking template runs on a signed webhook. An operator starts the walk-in template.

## 2. What it does and does not do

**Patient intake (appointment booked)** (`patient_intake_booking`)

- Trigger: webhook, verified with an HMAC-SHA256 signature.
- Step 1: asks the person mapped to the **Clinician reviewing triage** slot to review.

**Patient intake (walk-in registration)** (`patient_intake_walkin`)

- Trigger: manual. An operator starts it for a walk-in.
- Step 1: asks the same clinician slot to review.

Map the clinician slot to a role before activating.

**Not included.** Registration form capture, payer eligibility, identity verification, consent collection, triage, scheduling, pre-visit preparation and reminders, provider notification and post-visit follow-up are not part of the templates. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Clinician reviewing triage**.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_wearable_vitals` | project | off | Pre-collect vital signs from wearables during pre-visit prep. |
| `enable_post_visit_followup` | project | on | Schedule post-visit follow-up after the encounter. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| A booking webhook starts no run | The trigger verifies an HMAC-SHA256 signature. | Sign the request with HMAC-SHA256. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. No template carries a patient value or a health-record field, and none references the chief complaint. The templates write nothing to a collection. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
