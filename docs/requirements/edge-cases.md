# Edge Cases (Awkward Cases)

The system must handle the following scenarios:

## EC01 -- Multiple Shares

A member owns two shares and must pay 2,000 EGP monthly when the
contribution per share is 1,000 EGP.

## EC02 -- Partial Payment

A member owes 1,000 EGP but pays only 600 EGP. The remaining balance is
400 EGP.

## EC03 -- Turn Swap

Two members exchange their payout turns. The system must preserve the
original and updated orders.

## EC04 -- Dropout After Payout

A member receives the payout and then withdraws. Their historical
transactions and remaining obligations must be preserved.

## EC05 -- Guarantor Partial Payment

A guarantor pays 600 EGP on behalf of a member who owes 1,000 EGP. The
remaining balance must be tracked.

## EC06 -- Duplicate Payment

The same contribution is accidentally recorded twice. The system must
detect or prevent duplicate transactions.

## EC07 -- Replacement Member

A withdrawn member is replaced, and the system must preserve the
relationship between the old and new membership records.

## EC08 -- Multiple Guarantors

Two guarantors cover different portions of the same outstanding
obligation without double-counting payments.
