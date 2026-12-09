# Gam'eya – Problem Description

## 1. Project Overview

Gam'eya is a database system for managing rotating savings circles (Gam'eya). Members commit to contributing an agreed amount on a recurring monthly basis. In each round, the collected amount is paid to the member or share assigned to that payout turn.

The project replaces manual notebook-based record keeping with a structured, reliable, and auditable database. The database will be implemented using **Microsoft SQL Server** and **T-SQL**, and its relational design will target **Third Normal Form (3NF)**.

## 2. Business Problem

In the current manual process, the organizer records members, contributions, payout turns, and payments without a centralized system. This makes it difficult to maintain accurate balances and trace changes, especially when exceptional situations occur.

The system must handle situations such as:

- A member owning more than one share in the same savings circle.
- A member participating in more than one savings circle.
- Members exchanging payout turns.
- Members paying in installments or paying late.
- A member withdrawing after receiving a payout.
- A replacement member taking over agreed future obligations.
- A guarantor paying part or all of another member's outstanding amount.
- More than one guarantor contributing toward the same obligation.
- Accidental duplicate payments and financial corrections.

Without a structured database, these situations can cause inaccurate balances, lost history, duplicated records, and disagreements between members and the organizer.

## 3. Proposed Solution

Develop a relational database that stores and connects the information required to operate savings circles and track their financial activity.

The database will support:

1. **Circle management:** circle details, contribution amount, start date, duration, and status.
2. **Member and share management:** member records, circle membership, and the shares held by each member.
3. **Cycle and round management:** monthly rounds and the payout turn assigned to each share.
4. **Contribution management:** amounts due, payments received, payment dates, partial payments, and outstanding balances.
5. **Payout management:** payout recipient, related share and round, amount, and actual payout date.
6. **Turn-swap management:** original and updated turn orders, swap dates, and change history.
7. **Late-payment and penalty management:** overdue obligations, late payments, applicable penalties, and penalty payments.
8. **Guarantor management:** guarantor details and payments made on behalf of the original debtor.
9. **Withdrawal and replacement management:** withdrawal details, replacement relationships, and preservation of historical obligations.
10. **Organizer and audit management:** organizer responsibilities and a traceable record of administrative changes.

## 4. Main Users

- **Organizer:** creates and manages circles, records transactions, assigns turns, and reviews reports.
- **Members:** participate in circles, hold shares, make contributions, and receive payouts.
- **Guarantors:** may pay part or all of an outstanding obligation on behalf of a member.

The database project focuses on the data model and database operations. A separate user interface is not assumed unless it is added to the project scope.

## 5. Project Objectives

- Centralize savings-circle and member information.
- Track each share's financial obligations independently.
- Record contributions and payouts accurately.
- Calculate outstanding balances from recorded transactions.
- Preserve the history of turn swaps, withdrawals, replacements, and corrections.
- Reduce duplicate and inconsistent financial records.
- Provide useful financial and operational reports.
- Maintain data integrity, security, reliability, and auditability.

## 6. Scope and Technical Constraints

| Item | Decision |
|---|---|
| DBMS | Microsoft SQL Server |
| Query language | T-SQL |
| Project type | Information modeling and database design |
| Team size | 2 members |
| Normalization target | Third Normal Form (3NF) |
| Version control | Git and GitHub |
| Documentation | Markdown |
| ERD tool | Draw.io or equivalent |

## 7. Expected Database Reports

The database should support, at minimum:

- Members who have received a payout but still have outstanding obligations.
- Total amount owed by each member in each circle.
- Final payout-turn order after recorded swaps.
- Number of late payments per member.
- Total contributions collected per round.
- Total penalties per member.
- Withdrawn members and their replacements.
- A complete financial statement for each savings circle.

## 8. Expected Deliverables

- Business problem description and documented assumptions.
- Client interview questions and answers.
- Entity definitions and relationship descriptions.
- Conceptual E-R diagram.
- Logical relational model with primary and foreign keys.
- Normalization to 3NF, including at least two raw-form normalization examples.
- Runnable SQL DDL script with keys and constraints.
- Sample data (at least 15 rows in the main tables).
- Awkward/edge-case test scenarios.
- At least eight SQL queries and their results.
- Documentation of at least five real implementation problems, their causes, fixes, and lessons learned.
