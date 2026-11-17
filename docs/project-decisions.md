# Snack Shack — Project Decisions

This document records decisions explicitly agreed during planning. Ideas not yet approved are intentionally left out.

## Product and operating model

- Single self-service kiosk, primarily used on one Android tablet.
- Trusted users; no sign-in for regular users.
- Admin-only functions are protected by a PIN.
- No payment processing or cash handling.
- Users can make deposits to their own profile under an honor system.
- The kiosk must remain useful while disconnected from the internet after initial installation/load.
- No multi-kiosk synchronization or cloud backend is required.

## Technology and deployment direction

- Blazor WebAssembly Progressive Web App.
- .NET 10 LTS.
- IndexedDB for persistent local application data.
- GitHub stores source code only; live operational data stays on the tablet.
- No containerization or continuously running server.
- GitHub Pages is the proposed static HTTPS hosting target; deployment details will be finalized during foundation work.

## Main user-selection page

- Compact directory-style list of users.
- Case-insensitive, partial-name search as the user types.
- Do not display balances in the user list.
- Include a Create New User action.
- Include an Admin entry point that requires the admin PIN.
- Selecting a user opens that user's profile.

## User profile

- Show the selected user's name and current balance.
- Users can edit their own profile.
- Deposits are entered through a separate modal component and are automatically approved.
- Show transaction history.
- Negative balances are allowed, subject to a configurable limit whose exact behavior remains to be designed.

Profile fields are not yet finalized.

## Shopping and checkout

- Product tiles appear on the left; the current cart appears on the right.
- Each tap on a product tile adds one separate cart line.
- Repeated products remain separate lines in the cart; no quantity steppers or grouped quantity display.
- Each cart line has its own remove/trash action.
- The total updates immediately.
- Checkout is intentionally quick and avoids an elaborate confirmation sequence.
- Show the current balance and resulting balance.
- Save the purchase and deduct the balance as one all-or-nothing operation; guard against duplicate submissions.
- Show a thank-you screen with the user's name, purchased items, total, and updated balance, then return to the main selection page after a brief pause.

## Ledger and history

- Transaction types for the initial version: Deposit and Purchase.
- Transactions include user, type, amount, timestamp, and optional description.
- Purchase detail records preserve product name and price snapshots so later product edits do not rewrite history.
- Maintain the user balance alongside the ledger, updating both atomically.
- Completed transactions are not edited or deleted in normal application workflows.
- No adjustment/refund/reversal workflow is required for the initial version.

## Products and availability

- Product catalog is not physical stock management.
- No on-hand quantities, low-stock thresholds, or restocking workflow.
- All Products includes every product created.
- Currently Available controls which product tiles appear on the kiosk.
- Admin can move products between available and unavailable lists; making a product unavailable does not delete it.
- Admin can create/edit product names and prices.
- Product tile ordering is configurable.
- Sales reporting is based only on recorded kiosk purchases, not cash purchases made outside the kiosk.
- Product images are a possible later enhancement, not an initial requirement.

## Admin capabilities

Planned admin areas:
- Dashboard
- User management
- Product management
- Transaction history
- Settings
- Exports and backups

Initial dashboard metrics:
- Highest positive balances
- Highest negative balances
- Total positive balances
- Total negative balances
- Most purchased products
- Total recorded sales

## Data protection and exports

- Full database backup and restore are essential because data is local to the tablet.
- Export users, transactions, and product sales.
- Support CSV and Excel exports.
- Request persistent browser storage where supported and provide sensible backup reminders.

## Still to decide

- Exact user profile fields.
- Exact negative-balance limit behavior.
- Admin PIN setup and recovery behavior.
- IndexedDB access implementation/library.
- Final hosting and GitHub Pages deployment configuration.
- Visual design and page layouts, to be decided one page at a time with the user.
