# Gam'eya – Client Interview

## 1. Interview Purpose

The purpose of this interview is to clarify how the organizer manages rotating savings circles and to confirm the rules that affect the database design. The answers below are the team's working decisions based on the requirements specification and the project discussion. Any point not explicitly confirmed by the client is marked as an assumption or an item requiring confirmation.

## 2. Interview Questions and Working Answers

| ID | Question | Working answer / decision |
|---|---|---|
| CI01 | Can one member own more than one share in the same circle? | **Yes.** The database supports multiple shares per member. Each share has its own contribution obligation and payout turn. |
| CI02 | Can a member participate in more than one savings circle? | **Yes.** A member can be registered in multiple circles. |
| CI03 | Is the 12-person example a fixed maximum? | **No fixed maximum is assumed.** The circle's number of shares is based on its actual configuration; 12 is an example. |
| CI04 | Does each share have its own payout turn? | **Yes.** Each share is treated as an independent payout entitlement. |
| CI05 | What is the default monthly contribution? | **1,000 EGP per share per month**, based on the example in the requirements. |
| CI06 | Can a member pay less than the full monthly contribution at once? | **Yes.** Partial payments are allowed and the remaining balance stays outstanding. |
| CI07 | Can a member receive the payout before completing all future contributions? | **Yes.** The member must continue paying the remaining obligations after receiving the payout. |
| CI08 | Can members exchange payout turns? | **Yes.** Approved swaps must record the original order, updated order, and date. |
| CI09 | Should the system keep the old turn order after a swap? | **Yes.** Historical turn changes must remain available. |
| CI10 | How should late payments be identified? | By comparing each obligation's due date with its valid payment records and remaining balance. |
| CI11 | How are penalties determined? | The working design uses a configurable penalty amount per circle. Whether it is fixed per late obligation or based on delayed days requires final client confirmation. |
| CI12 | Can a guarantor pay on behalf of a member? | **Yes.** A guarantor may pay part or all of the member's outstanding obligation. |
| CI13 | Can more than one guarantor pay toward the same obligation? | **Yes.** Each guarantor payment is recorded separately and the total is calculated without double-counting. |
| CI14 | What happens if a member withdraws after receiving a payout? | The member's historical transactions and remaining obligations are preserved. Withdrawal does not erase the debt history. |
| CI15 | Can a withdrawn member be replaced? | **Yes.** The replacement is linked to the relevant withdrawn membership/share. |
| CI16 | Does the replacement take over all previous records? | **No.** Historical transactions remain linked to the original member. The replacement is assigned agreed future obligations. |
| CI17 | Can financial transactions be corrected? | Corrections must be recorded with an audit trail; the original transaction history must remain traceable. |
| CI18 | Should the system record which organizer made an administrative change? | **Yes.** Administrative actions must be traceable to the responsible organizer. |
| CI19 | Which DBMS will be used? | **Microsoft SQL Server**, using T-SQL. |
| CI20 | How many people are on the project team? | **Two members.** |

## 3. Decisions Used in the Current Design

The following decisions will guide the first database design:

- Use SQL Server as the DBMS.
- Model a member's shares as separate records rather than storing a share count only.
- Associate each contribution obligation with a specific share and round.
- Store partial payments as individual transactions.
- Keep payout and contribution histories even after withdrawal.
- Record turn swaps as historical events.
- Record guarantor payments against the original debtor's obligation.
- Maintain audit information for important administrative and financial changes.

## 4. Questions Still Requiring Client Confirmation

The following questions are not fully settled by the current requirements and should be confirmed before finalizing database constraints:

1. Can the monthly contribution amount change after a circle has started? If yes, does the change apply to all shares or only future rounds?
2. Are penalties a fixed amount per late obligation, or are they calculated according to the number of delayed days?
3. When a member withdraws, how are outstanding obligations settled between the original member and the replacement?
4. Does a replacement automatically inherit the withdrawn share's payout turn?
5. Is a turn swap allowed after one of the involved shares has already received its payout?
6. If one member owns multiple shares, should those shares always receive payouts in separate rounds? The current design assumes each share has an independent turn and payout entitlement.

## 5. Interview Outcome

The working interview decisions establish the main database behavior: members can hold multiple shares and join multiple circles; payments may be partial; payouts do not cancel future obligations; swaps, guarantor payments, withdrawals, and replacements must preserve transaction history. The remaining questions are documented rather than silently assumed, so they can be confirmed before the final schema is implemented.
