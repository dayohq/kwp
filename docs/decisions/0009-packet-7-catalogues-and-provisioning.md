# 0009: Packet 7 catalogues, provisioning and finance dependencies

Status: Proposal for review before implementation

Recorded: 15 October 2026

## Scope and evidence

Packet 7 is reserved for the financial account catalogue, income/expense category catalogue, required system ledger accounts, and user-specific provisioning rules. This ADR consolidates the repository's existing decisions with proposals that still need product review. It does not authorize implementation. Packets 1–6B remain numbered and described in the development roadmap; Packet 8 remains the posting-service packet.

Repository inspection confirms that Packet 6 created the six finance models and Packet 6B clarified special transaction kinds and opening-balance/reconciliation representation. It did not provision records or implement posting, APIs or finance UI. `LedgerAccount.Kind` and the initial migration allow asset, income, expense and equity only; liability is absent. FinancialAccount currently uses the user-facing kinds bank, wallet, cash and other, and has an optional one-to-one link to an asset ledger. Category has income/expense kind, optional parent, and an optional one-to-one link to a same-owner ledger of the same class. Both links are nullable and saving either object creates no companion. Normal `save()` validation does not protect system records from later user edits because there is no user-facing finance API yet; finance admin permits changes to accounts, categories and ledgers while keeping existing owner fields read-only. Transactions are single-kind, draft-only records. See [ADR 0007](0007-finance-domain-schema.md) and [ADR 0008](0008-opening-balances-and-reconciliation.md).

The supplied project discussion's category list and original 22-packet plan are not present in the inspected repository. Therefore the catalogue below is a concrete proposal, not a claim that every group or subcategory was already agreed. Before implementation, product review should confirm or replace it. The existing packet title/numbering must be recovered from the project source if the plan is restored; this ADR does not create replacement packet titles.

## Decision status

| Topic | Status |
| --- | --- |
| Hidden double-entry ledger; one owner and currency designation per user; visible opening balances and reconciliation adjustments with equity counter-accounts | Accepted in ADRs 0002, 0003 and 0008 |
| Account template counts and optional selection; two-level categories; uncapped user-created records | Proposed here for Packet 7 review |
| Liability ledger kind and loan accounting treatment | Required architectural change; schema proposal here, implementation deferred to the appropriate reviewed packet |
| Provisioning transaction boundaries and ownership rules | Proposed here; no provisioning implemented |
| Counterparties, transaction allocations, loan features and manual reconciliation workflow | Later-packet dependencies, not Packet 7 implementation scope |

## Financial account catalogue

Offer optional starter templates, grouped in familiar terms. Nigerian users should recognize bank current accounts, savings, cash and wallets; names such as “current/checking” should be understood across regions. A user selects only the entries they need. Do not create all templates automatically. Selected entries are user-owned, editable records and may be renamed. Users may create any number of additional accounts; these are suggestions, not a closed catalogue.

| Template group | Optional slots | FinancialAccount kind |
| --- | ---: | --- |
| Current / checking account | 1–3 | bank |
| Savings account | 1–3 | bank |
| Cash | 1–3 | cash |
| Wallet | 1–3 | wallet |
| Other bank account | 1–2 | bank |

The names are starter labels only, not locked identity or account subtype. “Wallet” includes a fintech or mobile-money balance; institution and subtype can clarify the provider. The `FinancialAccount.kind` expresses how a user recognizes the place holding money. Its linked `LedgerAccount.kind` expresses accounting classification. Every such account is an asset for this model, so its distinct internal ledger is `kind=asset`, regardless of whether the user-facing kind is bank, wallet, cash or other. Pairing is a same-owner one-to-one link; account and ledger names may be synchronized initially for clarity but are not identities and later renames must not break the link. There is no fixed catalogue limit and no full bank identifier is required.

## Income and expense category catalogue

Categories describe the nature of the income or expenditure. They do not identify the money account or counterparty. Transfers, opening balances and balance adjustments remain outside ordinary income/expense categories under ADRs 0007 and 0008. The following proposed two-level defaults are a reviewable starting point, because no agreed list was found in the repository. Products may offer the catalogue during onboarding; users can select relevant groups, rename them, archive them, create additional parents/children without a fixed numerical limit, or proceed with a smaller set. Users may post directly to a parent or choose one child. A category's type must match its parent.

| Type | Proposed parent group | Proposed child categories |
| --- | --- | --- |
| Income | Employment | Salary; Bonus; Benefits |
| Income | Business Income | Sales; Services; Business profit/other receipts |
| Income | Investment and interest | Dividends; Interest received |
| Income | Gifts and support | Gifts received; Family support |
| Income | Other income | Other classified income |
| Expense | Housing and bills | Rent; Utilities; Home maintenance |
| Expense | Food | Groceries; Dining out |
| Expense | Transport | Fuel; Public transport; Ride-hailing; Vehicle costs |
| Expense | Health | Medical care; Medication; Health cover |
| Expense | Personal and family | Clothing; Education; Personal care; Family care |
| Expense | Business Expenses | Supplies; Operating costs; Business travel; Professional services |
| Expense | Financial costs | Bank charges; Interest and loan fees |
| Expense | Giving and leisure | Gifts given; Donations; Entertainment |
| Expense | Other expenses | Other classified expense |

This list deliberately excludes smoking as a default. “Business Income” and “Business Expenses” provide useful basic personal-finance classification without a business-transaction flag, business entity, or full business bookkeeping. Refunds and reimbursements should be recorded/reclassified so they do not inflate ordinary income by default; the exact refund/reimbursement entry workflow is open for the transaction design. Loan proceeds are liabilities, not income; principal repayments reduce liabilities, not expense. Interest and lender fees are expenses. A transaction can later be reclassified, subject to preserving its accounting meaning and audit history.

Category-to-ledger mapping should preserve the existing model contract: each income category maps to a same-owner `kind=income` ledger and each expense category maps to a same-owner `kind=expense` ledger. Since parent and child can both receive direct postings, each postable category needs its own ledger link; parent totals are report rollups, not extra journal postings. A report sums direct activity at the selected node and its descendants once. It must not add parent totals to child totals in a way that double-counts. A report that displays both parent and child rows must label parent values as inclusive rollups and use only leaf/direct postings in grand totals, or otherwise make the aggregation disjoint.

## System ledger catalogue and liability support

The ledger must classify at least Assets, Liabilities, Equity, Income and Expenses. Existing source and migration support the first, third, fourth and fifth categories (asset, equity, income, expense), but not Liability. Add a liability kind through a forward migration before loan posting is implemented. Do not repurpose equity or income for debts. The user-facing FinancialAccount kind remains bank/wallet/cash/other; loan liability accounts are internal ledger accounts associated with a separately modeled loan/lender relationship, not spendable asset accounts.

Each user needs distinct equity ledger concepts consistent with ADR 0008:

- **Opening Balance Equity**: counter-account for an account's initial positive opening balance.
- **Reconciliation / Unclassified Balance Adjustment Equity**: counter-account for explicitly confirmed positive or negative reconciliation differences.

These are separate, internal equity accounts. Adjustments remain visible and separately reportable, never silently classified as income or expense. Their display names may be refined without changing purpose. Provisioning must not seed balances or journals.

Future loan accounting needs a liability ledger account per loan (or another reviewed loan-grouping model), plus the asset account receiving proceeds and expense category ledgers for interest/fees. Proceeds debit the receiving asset and credit the liability. Principal repayment debits the liability; interest and fees debit expense, with the cash/bank asset credited for the total paid. Principal is not income on receipt or expense on repayment. Repayments can contain principal, interest and fee components. Outstanding principal is derived from posted liability movements, not maintained as a manually editable balance. Reporting should show borrowed, repaid, outstanding principal and interest/fees paid by lender. Model structure, ownership, validation and allocation support are later design dependencies. Automated amortisation, lender integrations and automatic interest accrual are deferred beyond MVP.

## Provisioning proposal

Registration remains the identity/profile step already implemented: it creates a user with explicit base currency and timezone and does not create finance rows. Finance setup occurs in later onboarding after authentication. No account, category, ledger, opening-balance transaction or journal is silently created at registration.

When the user selects a starter financial account, onboarding creates a `FinancialAccount` and its distinct same-owner `LedgerAccount(kind=asset)`, then connects them one-to-one. The user can rename the selected account and add custom accounts later with the same pairing. Custom categories similarly create a user-owned `Category` and matching income/expense `LedgerAccount`; a child must have a same-owner parent of the same kind. Parent and child links remain optional only where the product allows a directly postable root; no synthetic Income/Expense category is created. Category and ledger names need not be unique.

Provision per-user system ledger records for Opening Balance Equity and Reconciliation Equity as part of finance setup, or atomically when the corresponding supported workflow is first enabled. The product decision between these timing options remains open. Such rows must be marked/protected as system-managed in a way future APIs can enforce; names alone are not a safe marker. User-facing APIs must not permit changing their owner, accounting kind, purpose, deleting them, or unlinking them. Whether users may rename their display labels is an open product decision. Existing Django admin registration is developer inspection tooling, not a user API; before non-superuser finance administration is enabled, filter records by owner and make system ledgers read-only.

Provisioning should be an explicit service called from onboarding/account/category creation, using database transactions for each logical setup operation. Give each template/system purpose a stable per-user identity (for example a constrained template key or unique provisioning key), and use database-enforced uniqueness plus idempotent get-or-create behavior so retries cannot duplicate rows. Current models have no provenance key or system-managed flag; implementation must add reviewed schema support or another robust uniqueness design rather than treating mutable names as identifiers. For a selected account and its ledger, both records and the link commit together or neither does. The same applies to a category and ledger. A setup batch should either commit all selected records, or report a recoverable failure without leaving half-provisioned companions; retry must safely complete. Do not swallow errors and claim onboarding succeeded.

Every provisioned row is scoped to the authenticated user. APIs must always filter by request user and validate every submitted parent/account/ledger reference against that owner. Database relations use protective deletion; cross-user IDs must fail without revealing another user's data. Provisioning and future posting must lock or otherwise guard relevant rows within transactions where concurrent operations can violate uniqueness or hierarchy. Raw bulk/queryset writes remain unsupported unless they implement equivalent checks. Existing model `save()` ownership checks are useful structural validation but do not replace API isolation or transactional provisioning.

## Later-packet dependencies

### Counterparties

Counterparty/source information is optional and separate from categories and financial accounts. The intended selector is searchable and offers “add new” during transaction entry; a normalized owned record, not unrestricted free text, is the durable identity. Use context-sensitive labels such as “Received from”, “Paid to” and “Lender”. Transfers normally use source and destination accounts instead of a counterparty. Define same-user ownership, normalization and duplicate prevention (including concurrent create), archive/merge policy, privacy, and counterparty reports before implementation. If a split transaction has a general counterparty, allow an allocation-level override only where needed; clarify precedence and reporting. No counterparty model exists today.

### Transaction dates

The transaction occurrence date/time defaults to the current date/time in the user's selected timezone and can be backdated. Keep the event's `occurred_at` distinct from record creation timestamps (`created_at`); the current Transaction already has these separate concepts, with `occurred_at` stored as a timezone-aware datetime. UI display and date-boundary conversion must use the user's IANA timezone. The exact date-only versus time precision UX and storage contract needs confirmation. Scheduled and future-dated behavior is outside this decision unless a later established project decision says otherwise. Current product roadmap says no future posting in MVP; Packet 8 must settle and validate that boundary.

### Split transactions and allocation model

The current `Transaction` is a single-kind event with one amount, primary account, optional destination account and optional category. It cannot represent a cash withdrawal that is simultaneously a transfer and two expenses. Proposed direction: preserve `Transaction` as the user-facing event/header (owner, occurred time, note, idempotency, status and total) and add ordered allocation records. Each allocation has a kind/direction, positive amount, relevant account(s), optional category, and optional counterparty reference/override. Mixed transfer and expense allocations belong to one header; the example ₦5,120 withdrawal is a ₦5,000 bank-to-cash transfer, ₦100 POS withdrawal charge and ₦20 bank charge. Allocation amounts must sum exactly to the header total using Decimal arithmetic and the owner's currency precision. Transfer components identify source and destination; expense/income components identify an account and category. Define whether income may mix with other kinds and what total means for each event before implementation.

One JournalEntry remains attached to the header and contains lines for all allocations. Each allocation's journal legs are balanced independently and the combined journal balances. Reports and account balances read journal lines or allocations according to their purpose, never sum header totals in addition to components. Ordinary unsplit capture remains a one-allocation transaction, while the UI can preserve the current simple flow and reveal allocation controls only when the user adds a split. The backend still supports allocations for every event. Consider an explicit single-allocation compatibility/service path rather than maintaining two competing sources of amounts.

This is preferred over overloading Transaction with repeated nullable fields or creating multiple unrelated Transactions for one event: it preserves one real-world identity, supports mixed kinds, and creates one balanced journal/report event. It is a material migration from the current one-kind shape. Existing draft rows can map to one allocation from their current fields, but migration must account for incomplete drafts, nullable account/category values, special opening/adjustment kinds, idempotency, and journal linkage. Forward migration and data conversion must be reviewed with posting lifecycle rules; do not backfill or change schema in Packet 7. Open design questions include header-total semantics for income/expense mixtures, allocation ordering/edit audit, reversals, and whether per-allocation notes are needed.

### Loans and liabilities

Loan proceeds increase an asset and liability; principal is never income. Principal repayments reduce the liability and are not expenses. Interest and fees are expenses and repayments may split these components. Derive outstanding principal from posted liability movements. Reporting by lender depends on normalized counterparty records and allocation-aware loan references. Required dependencies include liability ledger kind; a loan/lender model or equivalent durable loan identity; transaction allocations for mixed repayment; atomic balanced posting; ownership and cross-record validation; and tests for principal, interest, fees, partial repayment and overpayment policy. Define whether loan events may be backdated and how corrections affect outstanding totals. Amortisation schedules, lender integrations and automatic interest accrual are deferred beyond MVP.

### Manual reconciliation

Future manual reconciliation should capture account, statement period, opening/closing statement balance and the KWP-calculated balance; let the user match existing transactions, identify missing or differing entries, record valid missing transactions, and show unresolved differences. Preserve each completed/in-progress reconciliation and its decisions as history. A remaining difference must never silently become income or expense. Only a user-confirmed, explicit adjustment using the ADR 0008 reconciliation-equity counter-account may close a difference that cannot be explained by a valid transaction. Opening Balance Equity is for initialization, not routine adjustments. Future commands must atomically create visible adjustment transactions and journals, keep the adjustment direction explicit, and report it separately. Automated bank feeds, statement imports and AI extraction remain deferred.

## Open questions before implementation

1. What exact category parent/child defaults were agreed in project discussion? Review or replace the proposal above before any seed data is written.
2. Where is the authoritative original 22-packet plan, including all packet titles? Restore/link it so status and dependencies can be updated without inventing titles.
3. Are starter categories optional individually, by group, or selected as a complete proposed set? Can onboarding be skipped, and when is the minimum setup complete?
4. Should the two system equity ledgers be provisioned during finance onboarding or lazily on first use? Can users rename their labels?
5. What durable provisioning provenance/uniqueness fields and system-managed protections should be added to the models?
6. How should refunds/reimbursements be captured so they reduce/reclassify expenditure without inflating ordinary income, while preserving reclassification history?
7. Confirm transaction date UX precision (date only or date and time), timezone behavior at daylight-saving boundaries, and the no-future-posting MVP rule.
8. For split headers, define total semantics for mixed income/expense, allocation edit/audit behavior, allocation-level counterparty overrides, and loan linkage.
9. Define manual reconciliation statement fields, matching semantics, difference confirmation, history/immutability, and when an adjustment is allowed.
10. Decide which packet owns liability schema and loan model work, and sequence it after allocation/counterparty dependencies without changing existing packet titles.

## Deliberately deferred

This ADR does not add models, migrations, seeds, APIs, UI, posting or provisioning code. Packet 7 remains limited to reviewed catalogues, liability/system-ledger design, and provisioning design. Posting, split allocation implementation, counterparties, loan workflows, reconciliation workflows, bank feeds/imports, OCR/AI, automatic interest accrual and reporting implementation remain unstarted future work.
