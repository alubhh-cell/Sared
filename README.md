# مدير الكروت والمبيعات – Card Manager (Phase 1: Foundation)

Offline-first Android app (Kotlin, Jetpack Compose, Room/SQLite, MVVM + Repository).
Phase 1 contains the database, accounting core and business rules. The full UI,
DOCX import, invoices/PDF, reports, security and Google Drive backup come in later phases.

## Build and run
1. Install Android Studio (current stable) with JDK 17 and an Android SDK (API 34).
2. File > Open > this folder. Let Gradle sync (versions are pinned in `build.gradle.kts`;
   bump them if Studio suggests newer compatible ones).
3. Run on a device/emulator (minSdk 26). The home screen is a live dashboard read from the real database.
4. Optional: `gradle wrapper --gradle-version 8.9` to generate `./gradlew`.

## Tests
- `./gradlew test` : pure JVM tests of payment rules and allocation.
- `./gradlew connectedAndroidTest` : in-memory Room tests (cash / credit / partial sales,
  double-sale prevention, idempotent resubmits, rollback after a mid-sale DB failure,
  overpayment rejection, FIFO debt allocation, expenses, seed).

## Design decisions
- **Money** is `Long` whole rials. No floating point anywhere. Sums use `addExact` (overflow throws).
- **IDs** are UUID text; **times** are UTC epoch millis. Stable IDs make backup/restore safe.
- **Card numbers** are `TEXT` with a UNIQUE index, so leading zeros survive and duplicates are impossible.
- **Atomic operations**: every sale, collection and expense runs in one `withTransaction`.
  Any failure rolls back cards, invoice, payments and ledgers together.
- **No double sale**: three layers: status check, SQL compare-and-set (`UPDATE ... WHERE status='AVAILABLE'`
  with row-count check), and a UNIQUE index on `invoice_items.cardId`.
- **Double-tap protection**: each sale / collection / expense takes an `idempotencyKey`.
  A repeat returns the original result instead of creating a second record.
- **No overpayment**: enforced in code and again inside the SQL `UPDATE` (`paidMinor + amount <= totalMinor`).
- **Ledgers are append-only** (DAOs have insert + read only). Cash balance = SUM(cash ledger).
  `RECEIVABLE` = +total on issue, -amount on each payment, so its sum equals customer debt.
  Customer balances are always computed from invoices, never stored.
- **Credit sales never count as cash.** Cash collected = payments actually received.
- **Profit** is `null` (shown as "not available") if any sold card lacks a purchase cost.
- **Foreign keys are RESTRICT** and there is no destructive-migration fallback, so history cannot be
  wiped by deleting a parent row or by a schema change.
- Denominations with any history can only be deactivated; unused ones can be deleted.

## Rules I assumed (change if wrong)
- Anonymous customers must pay in full; a debt needs a named customer.
- Non-cash expenses (bank transfer / other) are recorded in the expenses ledger but not the cash ledger.
- Inventory value = available cards x current selling price.
- Max 500 cards per sale.
- Dashboard "credit sales today" = today's invoice totals minus what was paid at sale time.

## Not built yet (planned phases)
2. DOCX import (batches, duplicates, progress) + inventory screens
3. Sales / customers / payment screens, invoices, PDF, WhatsApp share, invoice reversal/correction
4. Reports, expenses UI, PDF/XLSX export
5. PIN/biometric lock, Keystore, encrypted DB snapshot
6. Google Drive backup/restore (needs your own Google Cloud OAuth client)
