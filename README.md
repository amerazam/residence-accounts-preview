# Dar Alhayat Residence Accounts

Static Arabic residence-account application hosted from GitHub Pages.

## Current architecture
- Frontend: `index.html` (HTML, CSS and browser JavaScript).
- Authentication: Firebase Authentication (email/password).
- Data: Cloud Firestore project `dar-alhayat-residence`.
- The current project dataset is demo-only. Current application writes should stay in demo collections.
- The application currently exposes the owner workspace only; staff roles and their least-privilege permissions are not implemented in the client.

## Demo data model
Patient files and financial activity are stored in collections prefixed with `demo_`. The scenario initializer currently builds 25 residents and 50 discharged patients, together with the associated payment, canteen, expense and price records.

The initializer currently uses version marker `residence-scenario-2027-01-01-v10` in `demo_test_batches`. Changing the scenario requires a new marker version. Per the project owner's explicit instruction, all existing patient and financial records in this project are demo data; the initializer may replace the designated demo and legacy collections. It validates the complete replacement scenario before deleting any current records.

## Firestore security
`firestore.rules` contains the owner-only staging policy used as the project rules baseline. It is version-controlled for review; **this repository does not deploy Firestore Security Rules**. Verify the active rules in Firebase Console before relying on them or deploying a rules change.

## Validation
The repository is currently a single-page static app and has no automated build/test pipeline. JavaScript syntax and scenario invariants are checked during maintenance, but browser-level and live Firestore integration tests remain separate required checks.

## Important workflows
- Residence billing uses the 20-week grade-specific weekly/daily tariff arrays; after week 20, the week-20 rates continue.
- Ordinary discharge calculates account values from stored ledger movements, requires both the residence and canteen accounts to be settled, then atomically records new settlement receipts, insurance refund, discharged status and audit trail in Firestore.
- Early organic-medical discharge is limited to the admission day or following day, requires a reason, refunds all previously paid residence amounts, settles canteen independently, refunds insurance independently and is recorded in the audit log.
- Graduated patient files are read-only in the application.

## Hosting
GitHub Pages site: https://amerazam.github.io/residence-accounts-preview/

The Pages deployment serves the root `index.html`. Updating the repository does not guarantee the live deployment is ready immediately; verify the published site and a read-only smoke test after each deployment.


## Latest maintenance note
- Demo scenario v9 validates insurance deposits and refunds separately; residents retain their insurance balance and discharged patients have a zero insurance balance after refund.
- Graduate read-only behavior is enforced in the page and financial write functions.
- Discharge uses a Firestore transaction for the patient status, settlement record, receipts/refunds and audit event.
- Medical early discharge requires an explicit owner-side exception selection and a reason.
- Firestore rules remain a repository baseline only; they are not deployed automatically by GitHub Pages.
- Demo scenario v6 uses gender-consistent names and explicit medical-discharge selection.

- Demo scenario v10 stores deterministic item order for the ten regular canteen items and three cigarette types.
- Doctor catalogs and reception fees are stored in Firestore and reloaded on sign-in.
- The canteen administration screen and daily withdrawal screen use the same Firestore price catalog.
