# Dar Alhayat Residence Accounts

Static Arabic right-to-left application for inpatient residence, canteen, personal-expense, and insurance accounts.

## Architecture

- **Frontend:** `index.html` — HTML, CSS, and browser JavaScript in a single-page application.
- **Hosting:** GitHub Pages.
- **Authentication:** Firebase Authentication (email/password).
- **Database:** Cloud Firestore project `dar-alhayat-residence`.
- **No application server:** the browser communicates directly with Firebase.
- **Current access scope:** the UI exposes the owner workspace. Staff-specific roles and least-privilege staff screens are not implemented yet.

Live site: https://amerazam.github.io/residence-accounts-preview/

## Demo data lifecycle

All patient and financial records in this project are demo data, as explicitly confirmed by the project owner. Application data is stored in collections prefixed with `demo_`.

The current initializer marker is `residence-scenario-2027-01-01-v12`, stored in `demo_test_batches`. On owner sign-in, the app checks this marker. For a new scenario version, it:

1. Builds the complete replacement data set in memory.
2. Validates the patient counts and allocation, accommodation grades, stay durations, doctor allocation, demographic consistency, residence payments, canteen balances, insurance deposits/refunds, canteen arithmetic, and required expense categories.
3. Stops before deleting records if any preflight check fails.
4. Replaces the approved demo and legacy demo collections.
5. Creates stable patient and stay document references, national-ID indexes, and the next patient-code counter.
 
## Financial behavior

- Residence billing follows the accommodation grade's weekly and daily tariffs. After week 20, the week-20 rates continue.
- During an active stay, the current week is charged as a full week. At settlement, completed weeks plus actual extra days are used, subject to the minimum first-week charge.
- Residence payments, canteen deposits, canteen withdrawals, and personal expenses are stored as separate ledger movements.
- Insurance is a separate account. Deposits and refunds do not enter residence or canteen balances.
- Laundry is EGP 50 per week while an active laundry agreement is in effect. An agreement added later starts from its activation date.
- Initial registration creates the patient file, stay record, national-ID index, next code counter, and any initial payments/deposits/insurance transaction atomically.
- Financial writes re-check that the referenced patient exists, matches the patient code, and is still admitted inside the Firestore transaction.
- Ordinary discharge requires both residence and canteen accounts to be settled. The patient, stay record, settlement, receipts/refunds, insurance refund, and audit event are saved in a Firestore transaction.
- Early organic-medical discharge requires explicit selection and a reason, is limited to the admission day or following day, refunds all previously paid residence amounts, and settles canteen and insurance independently.
- Discharged patient files are read-only. Both the UI and financial write paths enforce this restriction.
- Owner edits to guarantor/contact/canteen agreement are saved with an audit entry. Laundry billing begins from the agreement's activation date.

## Firestore security

`firestore.rules` is the version-controlled owner-only staging baseline. It requires an authenticated user whose `users/{uid}` profile has `role == "owner"` and `active == true`.

**Important:** committing `firestore.rules` to GitHub does not deploy it. The active rules must be reviewed and published separately in Firebase Console or through an explicitly configured Firebase deployment workflow. Do not assume the live project is protected by this file until verified.

## Validation status

Repository checks performed during maintenance include:

- JavaScript syntax parsing for all three inline scripts.
- Duplicate HTML ID and function checks.
- Internal navigation target checks.
- Demo scenario invariants, including 75 patient records, 199 residence payments, 150 canteen deposits, 375 canteen withdrawals, 188 personal-expense entries, and 125 insurance movements (75 deposits plus 50 graduate refunds).
- Graduate residence/canteen settlement calculations, identity consistency, canteen arithmetic, item catalog counts, and stay-document linkage.

There is currently no automated build/test pipeline. A live authenticated end-to-end test against Firebase, verification of active Firestore rules, and staff-role permission testing remain required before production use.

## Repository files

- `index.html` — application.
- `firestore.rules` — owner-only rules baseline, version-controlled but not auto-deployed.
- `README.md` — architecture, business rules, data lifecycle, and validation status.
