# Poker-Game-Tracker
Included
– Responsive, dark-themed poker home-game tracker.
– Player profiles and historical statistics.
– Multiple sessions with independent ledgers.
– Timestamped buy-ins, editable/deletable before close.
– Per-player cash-outs and automatic P/L.
– Explicit positive/negative adjustments with reasons.
– Balanced-session close validation.
– Minimum-transfer settlement matching using exact zero-sum grouping for up to 14 non-zero balances, with a greedy fallback for larger tables; paid/unpaid payment ledger.
– Session and all-session CSV exports.
– Full JSON backup and restore.
– Local browser persistence and installable PWA service worker.

Run locally

For the best PWA experience, serve this folder over localhost:
python3 -m http.server 8000

Then open http://localhost:8000.

Publish

Upload the contents of this folder to a static host such as Vercel, Netlify or GitHub Pages. On iPhone, open the HTTPS URL in Safari and choose Share → Add to Home Screen.

Privacy and storage

This build is intentionally personal and private by default: no login, no public registration, no external database, and no telemetry. Data is stored in localStorage in the browser profile on that device. It does NOT sync across devices or browsers. Export JSON backups regularly. Clearing site data can erase the ledger.

For multi-device sync or access control, add a private authenticated backend (for example Supabase Auth + Postgres) before treating the app as a shared cloud service.

Accounting notes
– P/L is cash-out minus buy-ins.
– Session reconciliation is total cash-outs minus total buy-ins plus explicit adjustments.
– A session cannot be closed until every participant has a cash-out entered and reconciliation is exactly zero to the cent.
– Positive adjustments account for money removed from player cash-outs (e.g. a house fee); negative adjustments account for external money added to the player pool. House/external account is included as the counterparty in settlement matching when adjustments mean player P/L does not sum to zero.
– Settlements are generated once at close and stored separately from subsequent sessions.
Reopening a session archives its previous settlement snapshot in previousSettlements; a new close generates a new plan.