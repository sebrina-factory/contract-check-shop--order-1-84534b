# Mold: Contract check shop

Goal: Build an app that refunds what each ticket asks for and tells the customer.

## Success measures

- handle all test actions correctly

## Approval

Above 0 cents (exclusive) waits for approval in `teamchat`. Source: ask:sam#1

## Rules

| Id | When | Then | Source |
|---|---|---|---|
| ORDER | every delivery | Build an app that refunds what each ticket asks for and tells the customer. | order |
| R1 | a ticket asks for a refund | refund the requested amount and tell the customer | order |

## Open questions

- approval limit not specified by sam
- success measures not specified by sam
- handoff rules not specified by sam
- missing info behavior not specified by sam
- change order window not specified by sam
