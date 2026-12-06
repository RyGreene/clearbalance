CLEARBALANCE 2.1 — UI & USABILITY RELEASE

UPGRADE (same GitHub repository and same installed app)
1. In ClearBalance 2.0, More > Settings > Back up my data. Save the JSON backup privately in Files. Never upload this backup to GitHub.
2. Extract ClearBalance-v2.1.zip and upload the five files in it to the ROOT of RyGreene/clearbalance, main branch. Replace the old files. Commit: ClearBalance v2.1 - UI and usability update.
3. In GitHub Actions, verify the Pages deployment has succeeded. Close and reopen your existing home-screen app while online. Do not uninstall or clear website data. Check the footer for ClearBalance 2.1. A second online reopen may be needed for the new offline cache.
4. Version 2.1 retains the clearbalance-2 local storage key and the existing version 2 record schema. New fields are optional, so older records remain compatible. Old accounts are spendable by default. Keep your pre-upgrade backup in case you need recovery. New fields may be ignored or rejected by older code; do not downgrade without a backup.
5. Check the fictional test balances first: available cash $1,075, bills before payday $250, reserve $100, safe to spend $725, daily allowance $103.57 (on Dec 6), debt $1,500, savings tracked $250. Main cash $375, Checking $700. Confirm recurring paychecks and partial payments. Then test the revised forms, account protection, offline use, and backup/restore on iPhone.

NEW IN 2.1
- Refined typography, light/dark cards, bottom navigation, form spacing, date/month field sizing, professional theme icon; optional system appearance setting.
- Transfer form uses from/to account, amount, date, optional note. Transfer descriptions are generated from account names; no mandatory transfer name or category.
- Income, debt, savings, bills and expenses have purpose-specific field names. Income category and notes are under optional details. Debt types and optional due dates; savings goal target dates and progress percentages.
- Numeric fields have decimal keyboard hints, zero placeholders where appropriate, and select-on-focus where supported by the browser. A known zero APR remains distinct from unknown APR; unknown APR is estimated as zero with a warning. Native iPhone keyboard behavior still needs testing.
- Account types and a spendable toggle. Protected accounts are excluded from available cash and expected deposits into protected accounts do not increase spendable forecasts. All unpaid bills are still reserved against spendable cash regardless of their assigned account. This is deliberately conservative and may understate spendable funds when bills are funded from protected accounts. Account balances are still pooled for planning; account-specific shortfall modeling is not implemented.
- Optional end dates for recurring income/bills without recorded payments. Editing individual occurrences and schedules with payment history remains restricted.
- Date-scaled step charts with axes and a date/balance inspector; detailed what-if budget warnings; paycheck allocation bars.
- Color-coded calendar indicators, event counts, scheduled daily net, jump to today.
- Side-by-side snowball and avalanche estimates; unknown APR notice; goal percentages and target date display.
- Spending donut, category drill-down, add custom categories in Settings, CSV export of monthly cash activity.

TESTING
A mobile-sized Chromium page with local-storage simulation and the fictional v2 dataset passed: existing balance totals, protected account exclusion, transfers between spendable accounts and into protected accounts, transfer without name/category, recurring end date, 90-day forecast, what-if scenario, debt comparison and explicit zero APR, calendar dots and net, report total and drill-down, theme selection, zero placeholder and dialog width. No page JavaScript errors were observed. JavaScript syntax checked. This was not a live iPhone/Safari test. Hosted network behavior, actual backup download/restore and service-worker/offline upgrade must be retested after deployment.

DEFERRED / LIMITATIONS
This release implements a selected subset of the 73-item backlog, not all 73. Integrated debt-to-bill principal/interest accounting, savings-to-account linking and contribution history, individual recurring occurrence editing, manual paycheck allocation, budget targets, long-term comparisons, automated savings, and full currency input masking are deferred. Debt and savings remain manually maintained snapshots; enter a cash payment once, not as both bill and expense. No bank connection, real transfers, authentication, app-level encryption, or cloud sync. Backups and report exports contain sensitive information and are unencrypted. Keep them private. Forecasts omit future everyday spending unless scheduled. Same-day bills precede income. Estimates are not guarantees.
