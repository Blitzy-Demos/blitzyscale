# CardDemo Modernization, Parity Only: Business Requirements

## Goal
- [ ] Replace the CardDemo mainframe application with a Rust backend and a TypeScript web app (shadcn/ui).
- [ ] The system gives the same results as the mainframe for the same inputs.
- [ ] No behavior changes. Any difference from the mainframe is a defect to fix, not an accepted change.

## Keep the original untouched
- [ ] Do not edit, move, delete, or reformat the original COBOL programs, copybooks, screen maps, JCL, procs, assembler, CICS definitions, control files, macro libraries, or scheduler files.
- [ ] Do not edit, move, or delete the sample data files (ASCII and EBCDIC).
- [ ] Reason: the original code is the reference for every parity test and must still compile on a mainframe.

## Online functions
- [ ] All 24 online transactions in the README keep the same screens and outcomes, including their function-key actions.
- [ ] Every online transaction responds through the new backend.
- [ ] Every terminal screen becomes a web screen that users can navigate to.

## Batch jobs
- [ ] The batch jobs in scope run as commands, with the same results as the mainframe.
- [ ] Transactions rejected by posting are exactly the same set the mainframe rejects.

## Money and data accuracy
- [ ] Interest, bill payment, and transaction category balances match the mainframe to the cent, using the mainframe's own rounding.
- [ ] No approximate (floating-point) math anywhere in money calculations.
- [ ] All 626 sample records convert both ways with no change to a single byte.
- [ ] Record layouts keep every field's sign, width, and decimal places as the copybooks define them.

## Sign-in and access
- [ ] ADMIN001 and USER0001 can sign in.
- [ ] Admin users (type A) can use admin functions. Regular users (type U) cannot.

## Errors and validation
- [ ] Error messages use the exact mainframe wording.
- [ ] Every error has the same three parts: a code, the message, and a list of the fields that failed.
- [ ] Invalid input (bad format, not a number, out of range, failed mainframe check) is rejected (400).
- [ ] A missing required field is rejected (400) with the mainframe's "empty" message for that field.
- [ ] A missing account, card, customer, user, transaction, authorization, or transaction type returns not found (404).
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
- [ ] This section is identical to the one in the with-rewards prompt, minus reward rules. The two runs must map the same failure to the same status, or their outputs are not comparable.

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

## Statements (CREASTMT is in scope)
- [ ] The plain-text and HTML statements match the mainframe output for the sample data.
- [ ] Statements are saved to a local folder that can be configured (default ./var/statements/). No cloud storage.
- [ ] A PDF is made from each plain-text statement, and the PDF's text matches it line for line.
- [ ] The PDF layout does not need to match the mainframe, because the mainframe's PDF converter is not in the repository.

## How parity is proven
- [ ] No recorded mainframe outputs exist, so expected results are worked out from the COBOL code.
- [ ] Before writing code for a rule, record that rule in an audit table: program, paragraph, field, input condition, expected result.
- [ ] Someone who knows the COBOL reviews the audit before the code is accepted.
- [ ] Date and time output only needs to match in format.
- [ ] If a case cannot be shown to match the mainframe, stop and report it.

## Running it
- [ ] Runs locally with Docker Compose only. No cloud account, cloud tools, or cloud credentials.
- [ ] Builds with no warnings, no unsafe code, and no suppressed lint rules.

## Scope lists

### Batch jobs in scope (8)
- [ ] TRANBKP (back up transactions), POSTTRAN (post transactions), INTCALC (interest), COMBTRAN (combine transaction files), CREASTMT (statements), TRANREPT (transaction report), CBPAUP0J (purge expired authorizations), MNTTRDB2 (maintain transaction types).
- [ ] Out of scope: the 12 README jobs that become database setup or seed data, and the 7 with no modern equivalent (DEFGDGB, DEFGDGD, CLOSEFIL, OPENFIL, TRANIDX, ESDSRRDS, WAITSTEP).

### Screens in scope (17)
- [ ] The terminal screens of the 24 online transactions, as defined by the BMS maps in `app/bms` — 17 maps. Each becomes one web screen with the same fields and outcomes.
- [ ] No screen is redesigned. Function-key actions are preserved as on-screen controls with the same effect.

### Endpoints
- [ ] One endpoint per online transaction listed above, plus whatever each transaction's own flow requires. No separate endpoint total is specified: the source gives a figure that cannot be reconciled with the 24 transactions, so the transaction list is authoritative.

## Done when
- [ ] Every item above is met and has been checked by a reviewer.
