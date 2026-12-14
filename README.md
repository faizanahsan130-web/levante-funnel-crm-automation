# levante-funnel-crm-automation

Documentation for the Levante funnel and CRM automation workflow that was tested end to end.

> **No secrets in this repository.** No passwords, API keys, access tokens, webhook secrets, private URLs, or personal/customer data are stored here. Configuration values belong in the automation/CRM platform's own settings or in a secret manager — never in this repo.

## Overview

The workflow connects a marketing funnel to a CRM so that a new lead is captured once, recorded consistently, and followed up without manual copy-pasting:

```text
Funnel page / form
      |
      v
Form submission (lead details + source/UTM fields)
      |
      v
Automation step (validate, de-duplicate, map fields)
      |
      v
CRM contact + pipeline/opportunity record
      |
      v
Tags, stage, owner assignment, and follow-up task/notification
```

## Workflow tested

1. **Lead capture** — A test submission was made through the funnel form with clearly identifiable test data.
2. **Field mapping** — Name, email/phone, source, and campaign (UTM) fields were checked to confirm they land in the matching CRM fields, with no values swapped or dropped.
3. **Contact creation / de-duplication** — A first submission creates a new CRM contact; a repeat submission with the same email updates/matches the existing contact instead of creating a duplicate.
4. **Pipeline placement** — The lead is placed at the correct starting pipeline stage for a new funnel lead.
5. **Tagging and source attribution** — Source/campaign tags are applied so leads from this funnel can be filtered and reported on separately.
6. **Assignment and follow-up** — The record is assigned for follow-up and a task/notification is generated so no new lead sits unworked.
7. **Confirmation** — The funnel's confirmation/thank-you step is shown to the submitter after a successful submission.

## Test checklist

- [x] Test lead submitted through the live funnel form
- [x] Lead appears in the CRM with correctly mapped contact fields
- [x] Source/UTM attribution is preserved on the CRM record
- [x] Repeat submission does not create a duplicate contact
- [x] Correct pipeline stage, tags, and follow-up assignment applied
- [x] Confirmation step shown after submission
- [x] Test records identified as test data (not real customer data)

Last verified: 2026-12-14.

## How to re-test

1. Submit the funnel form using clearly labelled test data (for example, a name containing "Test").
2. Open the CRM and search for that test contact.
3. Verify the mapped fields, pipeline stage, tags, source attribution, and follow-up task.
4. Submit the same test details again and confirm no duplicate contact is created.
5. Delete or archive the test records when finished so reporting stays clean.

## Configuration

Keep all environment-specific values outside this repository, for example:

| Setting | Where it lives |
| --- | --- |
| CRM / automation API credentials | Platform settings or secret manager |
| Webhook URLs and signing secrets | Platform settings or secret manager |
| Funnel and CRM account IDs | Platform settings |
| Notification recipients | Platform settings |

Only placeholder names — never real values — should ever be added to this repo.

## Security notes

- Do not commit `.env` files, exported workflow files containing credentials, screenshots showing tokens, or customer exports.
- If a credential is ever exposed, rotate it in the platform first, then remove it from the repository history.
- Use least-privilege API access for the automation where the platform supports it.

## Notes and next steps

- This README documents the workflow and its test evidence only; the live funnel, automation, and CRM configuration remain in their respective platforms.
- Future updates should record any change to field mapping, pipeline stages, tags, or follow-up rules, and re-run the test checklist above after each change.
