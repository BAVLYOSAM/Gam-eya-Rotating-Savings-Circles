# Gam'eya – Business Rules

The following rules describe the business constraints that the database must enforce or support. Rule identifiers are kept stable so they can be referenced in the ERD notes, SQL constraints, test cases, and project report.

## 1. Savings Circles and Shares

- **BR01:** A savings circle must have at least one participating share before it becomes active.
- **BR02:** A member may participate in multiple savings circles.
- **BR03:** A member may hold multiple shares in the same savings circle.
- **BR04:** Each share belongs to exactly one savings circle at a time.
- **BR05:** Each active share has a defined contribution amount for each applicable round.
- **BR06:** Each active share has an assigned payout turn within its cycle.
- **BR07:** A share's contribution obligation and payout entitlement are tracked independently of other shares held by the same member.

## 2. Rounds, Contributions, and Payouts

- **BR08:** Each savings cycle is divided into scheduled rounds.
- **BR09:** Each contribution obligation is associated with the relevant share and round.
- **BR10:** A contribution payment must record its amount and actual payment date.
- **BR11:** Partial payments are allowed, and the unpaid balance remains outstanding until settled.
- **BR12:** A payment must not be allocated to the same obligation more than once.
- **BR13:** Each payout is associated with the share entitled to receive it and the relevant round.
- **BR14:** A member may receive a payout before all future contribution obligations have been paid.
- **BR15:** Receiving a payout does not remove the member's responsibility for remaining obligations.

## 3. Turn Swaps

- **BR16:** Members may request or agree to exchange payout turns, subject to the circle's rules.
- **BR17:** Every approved turn swap records the involved shares/turns, the original order, the updated order, and the swap date.
- **BR18:** A turn swap must preserve historical records; previous turn assignments must remain traceable.
- **BR19:** The final payout order is determined from the original order and the sequence of approved swaps.

## 4. Late Payments and Penalties

- **BR20:** An obligation is overdue when its due date has passed and its valid outstanding balance is greater than zero.
- **BR21:** Late-payment status is determined using the obligation's due date and actual payment records.
- **BR22:** Any penalty must be associated with the relevant overdue obligation.
- **BR23:** Penalty assessments and penalty payments must be recorded so that the outstanding penalty balance can be calculated.
- **BR24:** Penalty rules and amounts must follow the configuration agreed for the relevant circle.

## 5. Guarantors

- **BR25:** A guarantor payment must identify the guarantor, the original debtor, and the obligation being covered.
- **BR26:** A guarantor may pay part or all of an outstanding obligation.
- **BR27:** Multiple guarantors may contribute toward one obligation.
- **BR28:** The total amount credited to an obligation must not exceed the amount actually due, unless an explicitly recorded adjustment or refund explains the difference.
- **BR29:** A guarantor payment reduces the outstanding obligation only once and must not be double-counted as both an ordinary member payment and a guarantor payment.

## 6. Withdrawal and Replacement

- **BR30:** A member withdrawal must record the withdrawal date and, when available, the reason.
- **BR31:** Withdrawal must not delete historical member, share, contribution, payout, penalty, or guarantor-payment records.
- **BR32:** A replacement member must be linked to the withdrawn member's relevant share or membership record.
- **BR33:** The replacement's future obligations must be explicitly identified; historical obligations and payments remain traceable to the original responsible party.
- **BR34:** A replacement does not automatically change historical payout or contribution records.

## 7. Organizers, Integrity, and Audit

- **BR35:** Each savings circle must be associated with its responsible organizer.
- **BR36:** Administrative actions that change important circle, share, payout, or financial data must be traceable to the organizer who performed them.
- **BR37:** Financial corrections must preserve an audit trail of the original and corrected information.
- **BR38:** Records referenced by financial transactions must not be physically deleted in a way that breaks historical traceability.
- **BR39:** Financial amounts must use exact decimal precision.
- **BR40:** The database must enforce referential integrity and prevent invalid or duplicate transaction records wherever possible.

## 8. Important Edge Cases for Testing

| ID | Scenario | Expected database behavior |
|---|---|---|
| EC01 | One member owns two shares | Create two distinct share records and track each obligation and payout turn separately. |
| EC02 | Member pays 600 EGP of a 1,000 EGP obligation | Record 600 EGP paid and retain 400 EGP outstanding. |
| EC03 | Two shares exchange turns | Preserve original order and record the updated order and swap date. |
| EC04 | Member withdraws after receiving a payout | Preserve payout history and all remaining obligations. |
| EC05 | Guarantor pays 600 EGP of a 1,000 EGP obligation | Credit 600 EGP and retain 400 EGP outstanding. |
| EC06 | Duplicate payment is entered | Reject or flag the duplicate; do not increase the credited amount twice. |
| EC07 | Withdrawn member is replaced | Link the replacement to the relevant prior share/membership and preserve historical records. |
| EC08 | Two guarantors cover one obligation | Record each payment separately and calculate the combined credited amount without double-counting. |
