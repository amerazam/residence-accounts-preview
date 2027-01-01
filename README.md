# Dar Alhayat Residence Accounts

A static Arabic right-to-left application for inpatient residence, canteen, personal-expense, and insurance accounts.

## Architecture

- **Frontend:** `index.html` — a single-page HTML/CSS/JavaScript application.
- **Hosting:** GitHub Pages.
- **Authentication:** Firebase Authentication (email/password).
- **Database:** Cloud Firestore, project `dar-alhayat-residence`.
- **No application server:** the browser communicates directly with Firebase.
- **Current access scope:** the deployed UI currently exposes the owner workspace. Staff-specific roles and least-privilege screens are not implemented yet.

Live site: https://amerazam.github.io/residence-accounts-preview/

## Demo data policy

All patient and financial records in this project are demo data, as explicitly confirmed by the project owner. The application writes application records to collections prefixed with `demo_`.

The current initializer version is `residence-scenario-2027-01-01-v10`, stored in `demo_test_batches`. On owner sign-in, the initializer checks the version marker. When a newer version is required, it:

1. Builds the full replacement data set in memory.
2. Validates patient counts, department/ward distribution, referral allocation, stay durations, identity consistency, payment settlements, insurance deposits/refunds, canteen arithmetic, item catalog counts, and required patient expenses.
3. Stops before deleting anything if a validation fails.
4. Replaces the designated demo collections and legacy collections that the owner confirmed contain only demo records.
5. Creates stable Firestore document references for patients and their stay records, national-ID indexes, and the next patient-code counter.

The scenario contains 25 current residents (12 men/psychiatric, 10 men/rehabilitation, 3 women) and 50 discharged patients. It creates associated residence payments, canteen deposits/withdrawals, personal expenses, insurance transactions, doctor catalogs, and price lists.

## Financial behavior

- Residence billing uses the accommodation grade's weekly and daily tariffs. The configured 20-week schedule continues at week-20 rates for later weeks.
- During an active stay, the current week is charged as a full week. At settlement, completed weeks plus actual additional days are used, subject to the minimum first-week charge.
- Canteen deposits and canteen/personal withdrawals are separate ledger movements.
- Insurance is a separate account. Deposits and refunds do not enter the residence or canteen balance.
- Laundry charges are EGP 50 per week only while a laundry agreement is active. An agreement created later starts from its activation date.
- Ordinary discharge requires both residence and canteen accounts to be settled. The patient, stay record, settlement, receipts/refunds, insurance refund, and audit entry are saved in a Firestore transaction.
- The exceptional early organic-medical discharge path requires an explicit selection and reason, is limited to the admission day or following day, refunds all previously paid residence amounts, and settles canteen and insurance independently.
- Discharged patient files are read-only. The application and financial write functions both enforce this restriction.

## Firestore security

`firestore.rules` is the version-controlled owner-only staging baseline. It requires an authenticated user whose `users/{uid}` profile has `role == "owner"` and `active == true`.

**Important:** committing `firestore.rules` to GitHub does not deploy it. The active rules must be reviewed and published separately in Firebase Console or through an explicitly configured Firebase deployment workflow. Do not assume the live project is protected by this file until that has been verified.

## Validation status

Maintenance checks performed against the repository include:

- JavaScript syntax parsing for all three inline scripts.
- Duplicate HTML ID and duplicate function checks.
- Internal navigation target checks.
- Demo scenario invariant tests, including 75 patient records, 199 residence payments, 150 canteen deposits, 375 canteen withdrawals, 188 personal-expense entries, and 125 insurance movements (75 deposits plus 50 graduate refunds).
- Graduate residence and canteen settlement calculations, identity-field consistency, canteen quantity/price arithmetic, and item-catalog counts.

The repository does not currently include an automated build/test pipeline. A live, authenticated end-to-end test against Firebase and a verification of the active Firestore rules are still required before production use.

## Repository files

- `index.html` — application.
- `firestore.rules` — version-controlled owner-only rules baseline.
- `README.md` — architecture, data model, business rules, and validation notes.
