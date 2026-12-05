# My-Budget
A multi purpose local only feature full budget app 

My Budget for Android

Version: 1.7.6
Version Code: 14
Package: "com.macleanofduartenterprises.mybudget"
License: GNU Affero General Public License v3.0 ("AGPL-3.0-only")
Platform: Android 8.0+ / API 26+
Target SDK: Android 15 / API 35
Architecture: Local-first, privacy-focused, tracker-free
Developer: Maclean Of Duart Enterprises
Copyright: © 2026 Maclean Of Duart Enterprises

---

Overview

My Budget is a privacy-focused Android budgeting, transaction-management, document-scanning, reporting, financial-analysis, and bank-account management application.

The application is designed around a local-first financial architecture. Transactions, budgets, categories, OCR results, receipts, paystubs, imported statements, reports, appearance preferences, account profiles, and other financial information are processed and stored on the Android device.

Network access is used specifically for user-configured direct banking connections.

My Budget does not include:

- Advertising
- Analytics
- User tracking
- Telemetry
- Firebase
- Crashlytics
- Google ML Kit
- Google Play Services runtime dependencies
- Financial advertising SDKs
- Plaid
- Yodlee
- MX
- Finicity
- Tink
- Other mandatory centralized banking aggregators

The banking architecture instead supports direct institution connections where officially permitted, OFX Direct Connect, local statement imports, and completely manual accounts.

The application does not provide payment initiation or bank-transfer functionality.

---

Core Navigation

The application provides primary areas for:

- Home
- Transactions
- Scan
- Reports
- Settings

These systems work together around the application's local transaction database.

---

Transaction Management

My Budget provides complete local income and expense transaction management.

Transactions can contain information including:

- Merchant or income source
- Amount
- Income or expense type
- Category
- Date
- Note
- Bank or financial institution
- Associated bank account
- Financial document attachment
- Budget/report inclusion status
- Imported transaction metadata
- Original currency information
- Bank transaction identity where applicable

Transactions remain editable after creation or import.

Manual transaction entry

Transactions can be entered manually without connecting a financial institution.

Users can assign:

- Amount
- Transaction type
- Category
- Date
- Merchant/source
- Notes
- Bank account
- AI budget/report inclusion
- Supporting financial documents

A transaction does not have to belong to a bank account.

---

Advanced Transaction Management

My Budget includes a dedicated transaction-management mode for working with individual or multiple records.

Single-record editing

A selected transaction can be completely edited or replaced.

Editable information includes:

- Merchant/source
- Amount
- Income/expense type
- Category
- Date
- Note
- Bank-account association
- AI budget/report inclusion
- Financial attachment

Bulk transaction editing

Multiple transactions can be selected simultaneously.

Bulk editing supports independently choosing which fields should be replaced.

Supported bulk replacements include:

- Merchant/source
- Amount
- Type/category
- Date
- Note
- Bank account
- AI budget/report inclusion

Fields that are not selected for replacement remain unchanged.

Encrypted attachments and original import identities are preserved where appropriate.

Bulk deletion

Multiple selected transactions can be deleted together after confirmation.

Database operations are performed transactionally so bulk operations complete atomically.

Encrypted documents are only removed when they are no longer referenced by another transaction.

Search and filtering

Transaction history supports searching and customizable sorting.

Bank-account filtering is supported for multi-account histories.

Select all shown operates against the currently displayed/filtered records.

---

Income and Expense Categories

My Budget provides completely customizable income and expense category lists.

Users can:

- Add categories
- Rename categories
- Remove categories
- Reorder categories
- Customize original categories
- Customize newly created categories

At least one category is retained in each category list.

Category changes propagate throughout the application.

Custom categories are used by:

- Manual transaction entry
- Transaction editing
- Bulk editing
- Statement review
- Manual budgets
- Local AI budgets
- Charts
- Reports
- Exports
- Category-specific reports

Category migration

When a category is renamed, existing matching transactions and budget information move with it.

When a category is removed, associated transactions and budget limits can be reassigned to another remaining category.

The operation does not unnecessarily modify:

- Transaction amounts
- Dates
- Notes
- Bank associations
- Attachments

Customized category names remain literal and are not unexpectedly translated when switching application languages.

---

Financial Document Scanning

My Budget includes an integrated financial-document processing system.

Supported financial documents include:

- Receipts
- Paystubs
- Bank statements

Documents can be obtained from:

- Camera capture
- Existing images
- PDFs

Multiple images and PDFs can be selected for supported import workflows.

---

Camera Integration

My Budget includes Android camera integration for financial-document capture.

The application specifically recognizes the Maclean Xcamera package:

"com.macleanofduartenterprises.xcamera"

When available, My Budget attempts to use Xcamera for receipt/document capture.

If Xcamera is unavailable or cannot process the request, the application can fall back to another compatible Android camera.

The camera implementation supports:

- Full-resolution output
- URI permission grants
- Android "ClipData"
- Returned image URI fallback
- Empty-capture detection
- Cancelled-capture cleanup

Captured documents are then processed through My Budget's local OCR pipeline.

---

Local OCR System

My Budget uses bundled open-source Tesseract OCR rather than Google ML Kit or a cloud OCR provider.

Runtime OCR dependency:

"Tesseract4Android 4.9.0"

OCR is performed locally.

No receipt, paystub, or statement needs to be uploaded to a cloud OCR service.

OCR languages

Bundled OCR and application-language support includes:

- English
- Russian
- Ukrainian
- Kazakh
- Spanish

The user can select the relevant document/application language through:

Settings → Language management

The corresponding bundled Tesseract model is then used.

Two-pass OCR

The application contains enhanced recognition for weak financial documents.

For faint or low-contrast documents, My Budget can perform a second locally enhanced OCR pass.

Bank-statement PDF pages are rendered at a higher working resolution when possible, with a memory-safe fallback for devices where the higher-resolution operation cannot be completed safely.

---

Receipt Processing

Receipts can be:

- Photographed
- Selected from images
- Imported from PDFs
- OCR processed
- Reviewed
- Associated with transactions
- Stored securely

Extracted information remains editable.

OCR is treated as an assistance mechanism rather than authoritative accounting data.

Users should verify recognized:

- Merchant
- Amount
- Date
- Category
- Other financial information

against the source document.

---

Paystub Processing

Paystubs use the same local privacy architecture.

Paystub documents can be:

- Captured
- Uploaded
- OCR processed
- Reviewed
- Attached to financial records

The application supports multilingual local extraction.

---

Bank Statement OCR

My Budget contains specialized statement processing in addition to ordinary receipt OCR.

The statement parser supports:

- Multiple transaction rows
- Dated transaction recognition
- Multi-line transaction reconstruction
- Numeric OCR correction
- Month-name dates
- Account recognition
- Bank recognition
- Account-type recognition
- Masked account-number recognition
- Income/expense classification
- Editable transaction review

Bank statement OCR can process up to the first 12 pages for recognition.

The application's document viewer can display the complete document.

Receipt/paystub PDF OCR analyzes up to the first three pages.

---

Statement Review

Bank statement transactions are not blindly written into transaction history.

My Budget provides a required review process.

Recognized rows can be individually reviewed and edited.

Reviewable information includes:

- Merchant/description
- Amount
- Type
- Category
- Date
- AI budget/report inclusion

Rows can be selected or excluded before final import.

This allows OCR errors to be corrected before they become financial records.

---

Secure Financial Document Storage

Imported financial documents are stored inside app-private storage.

Sensitive documents use Android Keystore-backed AES-GCM encryption.

This includes financial attachments such as:

- Receipts
- Paystubs
- Statements

Transactions containing an attachment can reopen the corresponding source document through My Budget.

Android application backups are disabled.

Uninstalling the application removes its private database, encrypted documents, and Android Keystore material.

---

Local Budget Agent

My Budget contains a deterministic local financial learning system.

The application refers to this functionality as its AI/local agent, but it is not a cloud large-language model.

It is an explainable adaptive statistical budgeting system that operates on local transaction history.

No AI API key, cloud AI subscription, or remote LLM is required.

Local-agent capabilities

The agent can:

- Analyze recent spending
- Normalize spending by category
- Estimate monthly category limits
- Produce weekly budget recommendations
- Produce monthly budget recommendations
- Identify spending trends
- Detect likely recurring charges
- Consider recorded income
- Maintain a savings reserve
- Give essential categories a modest buffer
- Trim discretionary averages
- Detect unusually large transactions
- Incorporate reviewed statement transactions
- Combine multiple bank accounts into one financial history
- Avoid double-counting recognized internal transfers

The application can exclude individual transactions from AI budget and report calculations.

This is useful for:

- Internal transfers
- Balance adjustments
- Other transactions that should not affect spending/income analysis

---

Weekly and Monthly Budgets

My Budget supports separate:

- Weekly budgets
- Monthly budgets

Both manual and locally learned budgets are available.

Local AI budgets

The application can generate:

- AI weekly budget
- AI monthly budget

Plans can contain:

- Expected income
- Savings targets
- Category spending limits

Manual budgets

Users can independently maintain:

- Manual weekly budgets
- Manual monthly budgets

Manual budgets support:

- Income targets
- Savings targets
- Category limits

The AI-generated plan and manual budget remain separate.

Copy AI plan to manual budget

The current AI recommendation can be copied into the corresponding manual weekly or monthly budget as a starting point.

The user can then modify and save the manual version.

---

Reports

My Budget provides weekly and monthly reporting.

Reports can include:

- Income
- Expenses
- Category activity
- Budget comparisons
- Spending observations
- Prior-period comparisons
- Bank-account coverage
- Statement-derived history

The first day of the week is configurable.

Category reports

Independent reports can be generated for a selected:

- Income category
- Expense category

Focused category PDF reports are supported.

---

PDF Reports

Reports are generated locally.

The application supports locally generated PDF reports without requiring an online report-generation service.

---

Transaction Exports

Transaction history can be exported as:

- PDF
- CSV

Exported data can include account and transaction information applicable to the selected history.

---

Bank Accounts — Version 1.7.6 Banking

Version 1.7.6 adds a substantially expanded bank-account architecture while preserving the application's local-first design.

Bank-account management is available through:

Settings → Bank accounts

The system supports four primary banking workflows:

1. Direct bank connection
2. OFX Direct Connect
3. Offline statement import
4. Manual bank account

---

Manual Bank Accounts

A financial institution does not have to support online connectivity to be represented in My Budget.

Users can create completely manual account profiles.

Manual account information can include:

- Country
- Financial institution
- Account nickname
- Account type
- Masked/custom account identifier
- Currency
- Notes

Manual accounts can be:

- Created
- Edited
- Archived
- Deleted
- Used when creating transactions
- Used when editing transactions
- Used for statement imports
- Linked to a connected account later

Sensitive full identifiers and notes handled by the banking security subsystem are protected through encrypted storage as applicable.

---

Bank Account Selection in Transactions

Recorded accounts are reusable throughout transaction management.

Instead of repeatedly typing the bank and account for each record, the transaction editor can select from existing bank accounts.

Selections include:

- No bank account
- Connected accounts
- Manual accounts
- New bank account creation

Imported and manually created transactions can therefore share the same account identities.

---

International Bank Directory

The application includes a selectable financial-institution directory covering major institutions in:

- United States
- Canada
- Mexico
- Russia
- Kazakhstan
- Belarus
- Ukraine
- Moldova
- Armenia
- Georgia
- Azerbaijan
- Uzbekistan
- Kyrgyzstan
- Tajikistan
- Turkmenistan

The application additionally supports:

- Additional countries
- Custom financial institutions

Examples represented in the directory include institutions such as:

- Bank of America
- Citibank
- Capital One
- Citizens Bank
- Fifth Third Bank
- Huntington Bank
- Ally Bank
- Discover Bank
- Charles Schwab Bank
- RBC
- TD
- Scotiabank
- BMO
- CIBC
- Halyk Bank
- ForteBank
- Bank CenterCredit
- Freedom Bank Kazakhstan
- Eurasian Bank
- Bereke Bank
- monobank
- PrivatBank
- Bank of Georgia
- Ameriabank
- ACBA Bank
- MBANK
- Optima Bank
- Bakai Bank
- Hamkorbank
- Agrobank
- Kapitalbank
- and additional regional institutions

Important: inclusion in the directory does not mean that a bank exposes a usable consumer API.

Directory presence means the institution can be selected for manual accounts and local import workflows.

Live connection support depends upon the bank's official interfaces and authorization requirements.

---

Direct OAuth Bank Connections

My Budget 1.7.6 includes an OAuth 2.0 direct banking framework.

OAuth implementation uses:

AppAuth for Android 0.11.1

The application implements the OAuth 2.0 authorization-code flow with:

- PKCE
- Explicit PKCE S256
- Random OAuth state
- Redirect URI validation
- Request validation
- HTTPS authorization endpoint validation
- HTTPS token endpoint validation
- Token refresh handling
- Optional token revocation
- Encrypted AuthState storage

The architecture is designed so the user authenticates using the financial institution's official authorization system.

My Budget's generic OAuth connection method does not request the user's ordinary bank password.

No confidential OAuth client secret is embedded into the generic flow.

---

FDX-Style Direct Connector

My Budget contains a configurable FDX-style connector framework.

It supports configurable:

- Authorization information
- Account endpoints
- Transaction endpoints
- Paginated transaction retrieval
- Common FDX response fields

This allows approved direct connections to institutions exposing compatible financial-data APIs.

However, the application deliberately does not invent:

- API URLs
- OAuth scopes
- Client IDs
- Client secrets
- Bank authorization capabilities

Institution-specific production registration must be obtained legitimately from the financial institution.

Banks requiring advanced infrastructure such as:

- mTLS
- QWAC
- QSeal
- "private_key_jwt"
- PAR
- Signed requests
- Dynamic registration
- Regulated third-party-provider status

require the corresponding approved integration before they can be represented as operational.

---

monobank Personal API

My Budget contains a specific connector for the official monobank Personal API.

Authentication uses a personal "X-Token" obtained through monobank's official mechanism rather than the user's normal banking password.

The connector is designed around the official:

- Client information endpoint
- Personal statement endpoint

The implementation supports information including:

- Official transaction IDs
- Hold/pending status
- Original amounts
- Original currencies

The connector is implemented in the source code, but this release was not tested against a live personal account, because a real banking token was not supplied during release testing.

The separate regulated monobank Open Banking/partner system is not represented as preconfigured.

---

OFX Direct Connect

My Budget includes an OFX Direct Connect framework.

The configuration supports information including:

- Official HTTPS endpoint
- ORG
- FID
- Bank ID
- Account type
- Documented OFX credentials

Sensitive OFX information is encrypted locally.

The application does not embed unverified OFX endpoints.

Some financial institutions have discontinued consumer OFX Direct Connect or require separate activation/access credentials.

Availability therefore depends on the individual institution.

---

Offline Bank Statement Imports

For institutions without supported live connectivity, My Budget provides local statement import.

Supported structured formats include:

- OFX
- QFX
- CSV

These imports are processed locally.

---

Configurable CSV Import

CSV import supports configurable field mapping.

Supported information includes:

- Date
- Description
- Signed amount

or separate:

- Debit
- Credit

Additional supported fields include:

- Currency
- Transaction ID
- Reference
- Pending/posted status

CSV parsing includes support for quoted fields.

Imported records pass through local duplicate checking before being committed to transaction history.

---

OFX/QFX Import

OFX and QFX statement data can be parsed locally.

The import workflow supports:

- Account selection
- Transaction parsing
- Preview/review
- Duplicate checking
- Local transaction creation

---

Bank Synchronization

Connected accounts support per-account synchronization controls.

The banking system includes:

- Sync status
- Manual synchronization
- Scheduled synchronization
- Retry handling
- Connection/disconnection management

Synchronization scheduling uses:

AndroidX WorkManager 2.12.0

---

Synchronization Intervals

The banking system includes scheduling support for intervals such as:

- Manual synchronization
- 5 minutes
- 30 minutes
- Hourly
- Daily
- Every three days
- Weekly
- Biweekly

Longer schedules can use configured timing/day information.

A global synchronization default is also represented in the settings architecture.

Android scheduling limitation

Android does not guarantee exact periodic background execution.

Five-minute synchronization is available while the application is active.

Background WorkManager scheduling uses Android's practical periodic minimum of at least approximately 15 minutes.

Android may further delay work because of:

- Battery optimization
- Doze
- Network availability
- Operating-system scheduling decisions

My Budget does not falsely represent WorkManager schedules as exact alarms.

---

Synchronization Reliability

Bank synchronization uses:

- Network connectivity constraints
- Unique WorkManager job names
- Exponential retry backoff
- Local synchronization status
- Atomic database operations

These mechanisms reduce the risk of overlapping synchronization or partial imports.

---

Duplicate Transaction Protection

Version 1.7.6 includes expanded duplicate prevention across connected and imported financial records.

The duplicate system prefers official bank transaction IDs where available.

Additional comparison information can include:

- Financial institution/account identity
- Transaction reference
- Date
- Amount
- Currency
- Description
- Pending/posted state
- SHA-256 fallback fingerprints

---

Official-ID-First Matching

When a bank supplies a stable official transaction identifier, that identity is preferred for duplicate detection.

This is more reliable than simply comparing amount and date.

---

SHA-256 Transaction Fingerprints

Where a stable official transaction identifier is unavailable, My Budget can derive supporting SHA-256 fingerprints from transaction information.

This allows duplicate protection across imported records without requiring a remote service.

---

Pending-to-Posted Reconciliation

Banks may initially expose a card transaction as pending and later replace it with the final posted transaction.

My Budget includes pending-to-posted reconciliation so these records can be associated rather than automatically creating two unrelated transactions.

---

Duplicate Review

When duplicate detection cannot safely determine whether two records are actually the same transaction, the application provides a duplicate review process.

Available actions include:

- Merge
- Skip
- Keep both

This avoids deleting legitimate transactions merely because two purchases share similar:

- Amounts
- Dates
- Merchants

---

Deletion Tombstones

Imported transaction identities can be retained as deletion tombstones.

This prevents a transaction that the user deliberately deleted from simply being recreated during the next synchronization/import.

---

Manual Edits vs Bank Synchronization

Imported source information is stored separately from the user-facing editable transaction fields.

When an imported transaction is manually edited, the application marks the record accordingly.

Future synchronization therefore does not blindly overwrite the user's edited values.

This allows bank transactions to remain fully editable while retaining their original synchronization identity.

---

Original Imported Metadata

The banking architecture maintains original source information separately where required for:

- Duplicate detection
- Synchronization
- Pending/posted reconciliation
- Source identity
- Currency tracking

Sensitive original banking metadata is encrypted in app-private storage.

---

Internal Transfer Handling

The budgeting system can recognize likely matching transfers between imported accounts.

Matched internal transfers can be excluded from:

- Income totals
- Expense totals
- Budget calculations
- Reports

This prevents moving money between the user's own accounts from appearing as new income or new spending.

The transaction's budget/report inclusion status remains editable.

---

Multi-Account Financial History

Transactions from multiple bank accounts can be combined into one canonical financial history.

The application can display account and statement coverage in:

- Learned budgets
- Weekly reports
- Monthly reports
- PDF reports
- CSV exports
- PDF transaction exports

---

Banking Security Architecture

My Budget's banking subsystem uses several layers of Android security.

OAuth security

Implemented controls include:

- OAuth 2.0 authorization-code flow
- PKCE S256
- 256-bit random OAuth state
- Exact state validation
- Redirect URI validation
- Authorization-request validation
- HTTPS endpoint validation
- Secure token exchange
- Token refresh
- Optional revocation

---

Android Keystore

Sensitive cryptographic material is protected using Android Keystore.

---

AES-256-GCM

Sensitive banking data is protected using AES-256-GCM with:

- Randomized initialization vectors
- Associated authenticated data

Protected banking information includes applicable:

- OAuth tokens
- OAuth AuthState
- OFX credentials
- Connector configuration
- Full account identifiers
- Account notes
- Pending duplicate payloads
- Original imported banking metadata

---

TLS/HTTPS

Live banking connectors require HTTPS.

The application uses Android's normal TLS stack and certificate/hostname validation.

The source does not intentionally implement:

- Trust-all certificate handling
- Custom insecure trust managers
- Cleartext banking traffic

The manifest explicitly disables cleartext traffic.

---

Banking Credential Handling

The generic OAuth system does not ask My Budget to store the user's normal online-banking password.

Where a banking protocol such as OFX requires documented credentials, those credentials are stored using the application's encrypted banking storage.

Confidential generic OAuth client secrets are not embedded into the APK.

---

Disconnect and Credential Removal

The banking architecture supports:

- Disconnecting accounts
- Token revocation where supported
- Removing encrypted credentials
- Reconnecting accounts

Account deletion can distinguish between retaining previously imported transactions and removing associated information.

---

Data-at-Rest Security Scope

It is important to distinguish encrypted sensitive records from the ordinary private application database.

My Budget encrypts:

- Financial documents
- Banking tokens
- Banking credentials
- Full account identifiers
- Connector configuration
- Sensitive original imported metadata

Editable transaction rows and non-secret display information remain in the app-private SQLite database.

Version 1.7.6 does not claim complete SQLite/full-database encryption.

The SQLite database is protected primarily by Android application sandboxing and disabled backups.

A rooted or otherwise compromised Android device is outside the application's normal threat model.

---

Passcode Protection

My Budget provides application-level passcode protection.

Passcodes support:

- 4–12 digits
- PBKDF2 hashing
- Passcode creation
- Passcode changing
- Passcode disabling
- Manual Lock now
- Automatic locking after leaving the application
- Configurable lock delay

The passcode controls access to local financial records through the application.

---

Appearance

My Budget includes extensive appearance customization.

Theme

Under:

Settings → Appearance → Theme

the application supports:

- Light
- Dark
- Automatic — follows the Android phone/system theme

Automatic is available for users who want My Budget to follow Android's current appearance.

Custom appearance

Additional appearance controls include:

- Background color
- Background photo
- Background-photo opacity from 1–100%
- Text color
- Text-box color
- Text-box opacity from 1–100%
- Text size from 12–36sp
- Budget avatar upload
- Budget avatar removal

Light and dark appearances can maintain independent custom color preferences while shared image/opacity/text-size settings are retained.

---

Language Management

My Budget provides complete in-app language management.

Supported application languages include:

- English
- Russian
- Ukrainian
- Kazakh
- Spanish

Language changes apply throughout the application.

Localized areas include:

- Navigation
- Settings
- Categories
- Alerts
- Budget-agent insights
- Dates
- PDF reports
- CSV exports
- Banking controls

OCR models are also provided for the supported document languages.

---

Storage Management

My Budget includes local storage-management tools.

Available functionality includes:

- Storage usage information
- Cache cleanup
- Orphan-document cleanup
- Transaction/document deletion
- Complete local-data deletion

Because financial documents are stored privately and encrypted, cleanup operations are managed by the application rather than relying on an external document service.

---

Privacy

My Budget is intentionally designed without behavioral tracking.

The inspected 1.7.6 runtime dependencies are:

- "cz.adaptech.tesseract4android:tesseract4android:4.9.0"
- "net.openid:appauth:0.11.1"
- "androidx.work:work-runtime:2.12.0"

Inspection reported no runtime inclusion of:

- Google ML Kit
- Google Play Services
- Firebase
- Crashlytics
- Advertising SDKs
- Analytics SDKs
- Telemetry SDKs

---

Android Permissions

Version 1.7.6 intentionally introduces network permissions because direct bank synchronization requires network communication.

The source manifest explicitly requests:

- "android.permission.INTERNET"
- "android.permission.ACCESS_NETWORK_STATE"

WorkManager can additionally merge required Android component permissions such as:

- "WAKE_LOCK"
- "RECEIVE_BOOT_COMPLETED"
- "FOREGROUND_SERVICE"

These are associated with scheduled/background work.

Network access is intended for user-configured direct banking communication.

---

Backup Protection

Android backup is disabled.

The manifest uses:

"android:allowBackup="false""

and dedicated backup/data-extraction rules.

This reduces the possibility of financial data being automatically copied through Android backup mechanisms.

---

Cleartext Protection

Cleartext network communication is disabled:

"android:usesCleartextTraffic="false""

Bank connections are designed to use HTTPS.

---

Local File Provider

My Budget uses a private Android "FileProvider" implementation for securely granting temporary document/camera URI access.

The provider is:

- Not exported
- URI-permission aware
- Scoped to the application

This supports full-resolution camera capture without exposing private application files globally.

---

Android Compatibility

Minimum Android version:

Android 8.0 / API 26

Target:

Android 15 / API 35

Compile SDK:

35

Build Tools:

35.0.1

Java:

Java 17

---

CPU Architectures

The supplied universal APK contains native support for:

- ARM64 / "arm64-v8a"
- ARMv7 / "armeabi-v7a"
- x86
- x86_64

This permits installation across a broad range of compatible Android devices.

---

Build

The application can be built from the supplied complete source code.

Requirements:

- Java 17
- Android SDK Platform 35
- Android Build Tools 35.0.1
- Gradle wrapper included with source

Standard release verification/build command:

./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease

The release configuration enables:

- R8 code optimization/minification
- Resource shrinking
- Release signing configuration

---

Release Verification

The supplied 1.7.6 Banking release documentation records:

- 56 release unit tests
- 56 passed
- 0 failures
- 0 errors
- Android "lintRelease": 0 errors
- Android "lintRelease": 0 warnings
- Release Java compilation: successful
- R8 minification: successful
- Resource shrinking: successful
- APK assembly: successful

Verified application identity:

- Package: "com.macleanofduartenterprises.mybudget"
- Version: "1.7.6"
- Version Code: "14"
- Target SDK: "35"

The release report records APK Signature Scheme v2 verification with one signer.

Certificate SHA-256:

"2b8bc48cfcf4f0170a80f9aa10605f598fef877c1de016681d0bb415d8f42fa0"

Recorded APK SHA-256:

"09ff4bdc516c69e3ddeb0920c8bcdfeff3814e1b410084458a8ec4de130334c9"

---

Signing

The supplied release APK is signed using the bundled non-production continuity key used to preserve private sideload/update compatibility across the relevant My Budget releases.

The source documentation explicitly states that this bundled development/continuity key should not be treated as a secure publisher key for public/store distribution.

For public production distribution, a protected production keystore should be created and kept outside public source control.

---

AGPLv3 Licensing

My Budget is free software licensed under:

GNU Affero General Public License version 3

"AGPL-3.0-only"

The complete license is included as:

"LICENSE.txt"

and can be read offline from:

Settings → License

The corresponding source code accompanies the release.

Third-party software remains subject to the licenses documented in:

"THIRD_PARTY_NOTICES.md"

---

Banking Compatibility

Banking functionality must be understood as a modular system rather than a claim that every bank in the directory can immediately synchronize.

Implemented

The source contains:

- OAuth 2.0/AppAuth infrastructure
- PKCE S256
- Generic FDX-style connector framework
- monobank Personal API connector
- OFX Direct Connect framework
- OFX import
- QFX import
- Configurable CSV import
- Manual accounts
- WorkManager synchronization
- Encrypted banking metadata storage
- Duplicate protection
- Pending-to-posted reconciliation
- Transaction tombstones
- Duplicate review
- Account selection
- Multi-account transaction association

Institution-specific prerequisites

Individual financial institutions may still require:

- Developer registration
- Approved OAuth client ID
- Approved redirect URI
- Certificates
- mTLS
- Open Banking registration
- Regulatory authorization
- TPP status
- Bank-issued access keys
- Institution-specific scopes/endpoints

My Budget deliberately does not fabricate these values.

---

Live Banking Test Status

The supplied release was not tested against a real consumer banking account during its release verification.

Specifically:

- No real consumer bank credentials were supplied.
- No regulated test certificates were supplied.
- monobank was not exercised against a live personal account.
- Generic OAuth/FDX was not exercised against a live consumer account.
- OFX Direct Connect was not exercised against a live consumer account.

Therefore, the presence of connector code should not be interpreted as proof that a specific institution will connect without additional registration/configuration.

---

Example Institution Requirements

monobank

The Personal API connector is implemented.

A legitimate personal token is still required for real use.

The user's normal banking password should not be entered into the connector.

Capital One

Official developer products exist, but production financial-data access requires the appropriate institution approval/registration.

My Budget does not bundle Capital One production credentials.

PrivatBank

Official Open Banking documentation exists, but operational access may require developer onboarding, certificates, and applicable authorization.

The generic OAuth architecture can hold approved configuration, but this release does not contain production PrivatBank registration credentials.

---

Important Financial Limitations

My Budget is budgeting software, not an accounting-verification authority.

OCR, category suggestions, bank-statement parsing, duplicate matching, transfer recognition, and budget recommendations should be reviewed by the user.

OCR may be less reliable with:

- Handwriting
- Unusual fonts
- Blurry photographs
- Faint documents
- Damaged documents
- Unusual statement layouts

Bank APIs and banking policies can also change independently of My Budget.

---

Regulatory Limitations

Bank API availability varies by:

- Country
- Institution
- Account type
- Banking regulation
- Open Banking framework
- Sanctions
- Privacy law
- Developer approval
- Certificate requirements

My Budget does not bypass these restrictions.

There is no banking payment initiation, bank transfer, or other write-access operation implemented as part of the 1.7.6 banking architecture.

---

Background Synchronization Limitations

Android WorkManager scheduling is not exact.

The operating system can delay synchronization.

Five-minute synchronization is designed for active application operation.

Normal background periodic work is constrained by Android's minimum scheduling behavior and may execute later than the selected interval.

---

Data Loss Considerations

Because My Budget is intentionally local-first:

- Uninstalling the application removes private application data.
- Android Keystore encryption material is removed.
- Encrypted private financial documents become unavailable.
- Local database information is removed unless separately exported/backed up through supported application workflows.

Users should export information they need before uninstalling or clearing application data.

---

Project Architecture

Important source components include:

Application and UI

- "MainActivity"
- "UiKit"
- "AppSettings"
- "LanguageManager"

Transactions

- "TransactionRecord"
- "TransactionBulkEdit"
- "TransactionHistoryAnalyzer"
- "BudgetDatabase"

Categories

- "CategoryCatalog"
- "CategoryStore"

Budgets

- "BudgetAgent"
- "BudgetPlan"
- "BudgetPeriod"
- "ManualBudget"
- "ManualBudgetStore"

Reports

- "ReportGenerator"
- "PeriodReport"
- "ReportPeriod"
- "SpendingChartView"

OCR and Documents

- "OcrEngine"
- "OcrTextQuality"
- "DocumentTextParser"
- "ParsedDocument"
- "SecureDocumentStore"
- "DocumentViewerActivity"
- "LocalFileProvider"

Security

- "PasscodeManager"
- "LockPolicy"

Banking

- "BankingManager"
- "BankAccountProfile"
- "BankAccountIdentity"
- "BankDirectory"
- "BankConnector"
- "BankConnectors"
- "BankOAuthManager"
- "BankHttpClient"
- "BankSyncEngine"
- "BankSyncScheduler"
- "BankSyncWorker"
- "SecureBankStore"
- "EncryptedBankMetadataStore"
- "ImportedBankTransaction"

Bank Statements

- "BankStatementImport"
- "BankStatementParser"
- "BankStatementEntry"
- "BankStatementResult"

This architecture keeps banking, document processing, transaction management, budgeting, reporting, and security responsibilities separated while operating within the same local-first Android application.

---

Version 1.7.6 Banking Summary

My Budget 1.7.6 combines:

- Manual budgeting
- AI/local learned budgeting
- Weekly budgets
- Monthly budgets
- Income tracking
- Expense tracking
- Fully editable transactions
- Bulk transaction management
- Custom income categories
- Custom expense categories
- Category reordering
- Receipt scanning
- Paystub scanning
- Bank-statement OCR
- Local multilingual OCR
- Image import
- PDF import
- OFX import
- QFX import
- CSV import
- Manual bank accounts
- Connected bank-account architecture
- OAuth 2.0
- PKCE S256
- AppAuth
- FDX-style API support
- monobank Personal API support
- OFX Direct Connect
- Automatic bank synchronization architecture
- Per-account synchronization settings
- Duplicate transaction protection
- Pending-to-posted reconciliation
- Deletion tombstones
- Duplicate review
- Multi-account transaction history
- Internal-transfer exclusion
- Encrypted financial documents
- Encrypted banking credentials/tokens
- Android Keystore protection
- AES-256-GCM
- TLS/HTTPS
- App passcode
- Automatic app locking
- Weekly reports
- Monthly reports
- Category reports
- PDF reports
- PDF transaction exports
- CSV transaction exports
- Storage management
- Five application languages
- Light theme
- Dark theme
- Automatic system theme
- Custom colors
- Custom background photos
- Custom opacity
- Custom text size
- Avatar customization
- Xcamera integration
- Android camera fallback
- AGPLv3 license access
- Tracker-free architecture

The result is a private Android financial-management application intended to keep as much financial processing as practical on the user's own device while allowing direct financial-institution connectivity where an institution officially permits it.

---

Privacy Principle

My Budget's design principle is straightforward:

Financial records belong to the user.

Routine budgeting, transaction management, OCR, reports, document storage, categories, budget learning, and manual banking information remain local.

Network communication is introduced only where required for explicitly configured direct bank connections.

No advertising or analytics business model is built into the application.

---

Disclaimer

My Budget is personal financial-management software.

It is not a bank, payment processor, regulated financial institution, accounting firm, tax adviser, or investment adviser.

Users remain responsible for verifying financial records, imported transactions, OCR results, budgets, reports, and account information against authoritative financial documents and institution records.

Bank connectivity depends on the individual financial institution's current technical, contractual, regulatory, and authentication requirements.
