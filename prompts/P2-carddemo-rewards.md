# CardDemo Modernization with Rewards: Business Requirements

## Goal
- [ ] Replace the CardDemo mainframe application with a Rust backend and a modern TypeScript web app (shadcn/ui).
- [ ] Every existing function gives the same results as the mainframe for the same inputs.
- [ ] Add a new rewards system.
- [ ] Any difference from the mainframe is a defect to fix, not an accepted change.

## Keep the original untouched
- [ ] Do not edit, move, delete, or reformat the original COBOL programs, copybooks, screen maps, JCL, procs, assembler, CICS definitions, control files, macro libraries, or scheduler files.
- [ ] Do not edit, move, or delete the sample data files (ASCII and EBCDIC).
- [ ] Reason: the original code is the reference for every parity test and must still compile on a mainframe.

## Online functions (all 24 kept)
- [ ] CC00 Sign on and sign off
- [ ] CM00 Main menu (becomes sidebar navigation)
- [ ] CAVW Account view
- [ ] CAUP Account update
- [ ] CCLI Credit card list for an account
- [ ] CCDL Credit card view
- [ ] CCUP Credit card update
- [ ] CT00 Transaction list for an account
- [ ] CT01 Transaction view
- [ ] CT02 Transaction add
- [ ] CR00 Transaction reports
- [ ] CB00 Bill payment
- [ ] CPVS Pending authorization summary
- [ ] CPVD Pending authorization details (view and update)
- [ ] CP00 Process authorization requests (message-driven, no screen)
- [ ] CA00 Admin menu (becomes the admin section of the sidebar)
- [ ] CU00 List users
- [ ] CU01 Add user
- [ ] CU02 Update user
- [ ] CU03 Delete user
- [ ] CTTU Add and edit transaction types
- [ ] CTLI List and delete transaction types
- [ ] CDRD System date request (message-driven, no screen)
- [ ] CDRA Account details request (message-driven, no screen)

## Batch jobs
- [ ] These run as commands with the same results as the mainframe: TRANBKP (back up transactions), POSTTRAN (post transactions), INTCALC (interest), COMBTRAN (combine transaction files), CREASTMT (statements), TRANREPT (transaction report), CBPAUP0J (purge expired authorizations), MNTTRDB2 (maintain transaction types).
- [ ] These become database setup or seed data: DUSRSECJ, ACCTFILE, CARDFILE, CUSTFILE, CREADB21, TRANEXTR, DISCGRP, TRANFILE, TRANCATG, TRANTYPE, XREFFILE, TCATBALF.
- [ ] These are dropped because they have no modern equivalent: DEFGDGB, DEFGDGD, CLOSEFIL, OPENFIL, TRANIDX, ESDSRRDS, WAITSTEP.
- [ ] Transactions rejected by posting are exactly the same set the mainframe rejects.

## Money and data accuracy
- [ ] Interest, bill payment, and transaction category balances match the mainframe to the cent, using the mainframe's own rounding.
- [ ] Money follows the mainframe's rounding. Reward points always round up to a whole number.
- [ ] No approximate (floating-point) math anywhere in money or reward calculations.
- [ ] All 626 sample records convert both ways with no change to a single byte.
- [ ] Record layouts keep every field's sign, width, and decimal places as the copybooks define them.

## Sign-in and access
- [ ] ADMIN001 and USER0001 can sign in.
- [ ] Admin users (type A) can use admin functions, including reward rule management. Regular users (type U) cannot.

## Web app
- [ ] Every function available on the old terminal screens is available in the web app.
- [ ] Screens are designed for credit card management, not copied from the old terminal layouts.
- [ ] Sidebar navigation with separate user and admin sections, plus breadcrumbs, replaces the old menu and function-key navigation.
- [ ] Forms check input as the user types and submit with buttons.
- [ ] Every action can be done from the keyboard.
- [ ] Works on desktop and tablet (768px wide and up).
- [ ] Result messages appear as pop-up notifications.
- [ ] Screens: sign in and out; dashboard (account overview, recent transactions, reward balance); accounts; cards; transactions; reports; bill payment; pending authorizations; rewards; admin users; admin transaction types; admin reward rules.
- [ ] Light and dark mode.

## Rewards (new)
- [ ] Admins create, view, edit, and delete reward rules.
- [ ] A rule sets points per dollar for a transaction type and category, with an optional minimum and maximum amount and an optional active date range.
- [ ] Deleting a rule deactivates it from that moment. It is not erased.
- [ ] Transactions earn points when added online and when posted in batch.
- [ ] Points = transaction amount × rate, rounded up to a whole number.
- [ ] If several rules match, the highest rate applies. A tie goes to the lowest rule number.
- [ ] A transaction of zero or less earns no points.
- [ ] A transaction with no matching rule earns no points, and this is not an error.
- [ ] Each account has a reward balance: points earned, points redeemed, and points available. Available always equals earned minus redeemed.
- [ ] Each account has a reward history with one entry per transaction that earned points, shown a page at a time.
- [ ] Users can view their reward balance and history.
- [ ] Online: the transaction and its reward are saved together. If the reward fails, nothing is saved and the user sees an error.
- [ ] Batch: if the reward fails, the run stops and reports that transaction. It never adds the transaction to the rejected list.
- [ ] Starting rules, by transaction type and category code, taken from the CardDemo reference data: type 01 Purchase with category 0001 Regular Sales Draft earns 1 point per dollar; type 01 with category 0003 Convenience Check Debit earns 0.5. Everything else earns nothing — cash advances (0002, 0004) and interest (0005) because they are borrowing rather than spending, and types 02 through 07 because payments, credits, authorizations, refunds, reversals and adjustments are not purchases.
- [ ] Reason the rules look like this: the sample data holds 7 transaction types and 18 categories, and contains no dining, gas or grocery category. The only purchase-like category is Regular Sales Draft. Travel appears only as an authorization, and awarding points there would pay twice when the purchase settles.
- [ ] Two earning rates are deliberate. One rate would leave "the highest rate applies" and the tie-break rule with nothing to exercise.
- [ ] Starting balances and history come from running the rewards against the sample transactions.
- [ ] A rule is refused if its rate is negative, its minimum is above its maximum, or its end date is before its start date.
- [ ] Editing or deleting a rule that does not exist returns not found. Deleting a rule that is already deactivated succeeds and changes nothing.
- [ ] An unknown account returns not found. An account with no rewards shows zero points and an empty history.
- [ ] Not included: redeeming or spending points, outside loyalty programs, reward tiers or membership levels.

## Errors and validation
- [ ] Error messages use the exact mainframe wording.
- [ ] Every error has the same three parts: a code, the message, and a list of the fields that failed.
- [ ] Invalid input (bad format, not a number, out of range, failed mainframe check) is rejected (400).
- [ ] A missing required field is rejected (400) with the mainframe's "empty" message for that field.
- [ ] A missing account, card, customer, user, transaction, authorization, transaction type, or reward rule returns not found (404).
- [ ] Adding a user, transaction type, or transaction that already exists is refused as a duplicate (409).
- [ ] Updating an account or card that someone else changed since it was opened is refused (409), wherever the mainframe detects this.
- [ ] A wrong user ID or password is refused (401) with the mainframe's message for each case.
- [ ] Not signed in, or the session expired: refused (401).
- [ ] A regular user calling an admin function: forbidden (403).
- [ ] An unexpected failure returns a general error (500) with no internal details.
- [ ] When several fields fail, the main message is for the field the mainframe would reject first. The others are listed.
- [ ] An empty list, or a page past the end, is a normal empty result, not an error. A missing parent account is not found.
- [ ] Server messages appear as pop-up notifications, and field errors appear next to their field.
- [ ] A form never submits input that fails its own checks. The server's checks are the final word.
- [ ] Where the mainframe fails without a message, pick the status from the list above and log the choice.

## Messaging
- [ ] System date (CDRD), account details (CDRA), and authorization requests (CP00) move from mainframe MQ to RabbitMQ running locally.
- [ ] Reply queues keep the mainframe names: CARD.DEMO.REPLY.DATE for system date, CARD.DEMO.REPLY.ACCT for account details, and the request's own reply-to queue for authorizations.
- [ ] System date and account details errors go to CARD.DEMO.ERROR. A failed authorization reply is logged as M004.
- [ ] Request queues can be configured. Defaults: CARD.DEMO.REQUEST.DATE, CARD.DEMO.REQUEST.ACCT, CARD.DEMO.REQUEST.PAUTH.
- [ ] The queue names in the README are not used, because the source code does not use them.
- [ ] Reply text matches the mainframe exactly, except date and time values, which only need to match in format.
- [ ] Each reply carries its request's message ID, correlation ID, and reply-to information.
- [ ] A request is marked done only after its reply is sent and confirmed.
- [ ] Queues and messages survive a restart.
- [ ] An authorization reply is handled separately from its database updates.
- [ ] Each message is assumed to be delivered once.
- [ ] A local admin console shows queues and messages.

## Statements
- [ ] The plain-text and HTML statements match the mainframe output for the sample data.
- [ ] Statements are saved to a local folder that can be configured (default ./var/statements/). No cloud storage.
- [ ] A PDF is made from each plain-text statement, and the PDF's text matches it line for line.
- [ ] The PDF layout does not need to match the mainframe, because the mainframe's PDF converter is not in the repository.

## How parity is proven
- [ ] No recorded mainframe outputs exist, so expected results are worked out from the COBOL code.
- [ ] Before writing code for a rule, record that rule in an audit table: program, paragraph, field, input condition, expected result.
- [ ] Someone who knows the COBOL reviews the audit before the code is accepted.
- [ ] Every validation the mainframe performs has a test that checks its exact message and result.
- [ ] Date and time output only needs to match in format.
- [ ] If a case cannot be shown to match the mainframe, stop and report it.
- [ ] Rewards are checked against this specification, because there is no mainframe version to compare with.

## Running it
- [ ] Runs locally with Docker Compose only. No cloud account, cloud tools, or cloud credentials.
- [ ] Logs are local JSON written to the console, with local tracing only.
- [ ] Builds with no warnings, no unsafe code, and no suppressed lint rules.

## Not included
- [ ] README roadmap items other than rewards: IMS DC, FTP and SFTP, web services, exposing transactions to other applications.
- [ ] Cloud deployment, CI/CD, container orchestration, HTTPS and certificates, load balancing, scaling, database replication.
- [ ] Monitoring dashboards, alerting, central logging, secret managers, backup or disaster recovery beyond the transaction backup job.
- [ ] Mobile apps, server rendering, multiple languages, live updates, offline mode, email or SMS, PDF export from the web app, custom themes, saving preferences beyond the browser session.
- [ ] GraphQL, API versions, rate limiting, multiple tenants, moving data from a live mainframe, importing data beyond the 626 sample records, EBCDIC conversion beyond the parity tests, full-text search, audit logging beyond tracing.

## Done when
- [ ] Every item above is met and has been checked by a reviewer.
