## Context

See `proposal.md` for motivation and `specs/expense-amount-filter/spec.md` for the user-visible behavior. The Transactions list currently filters client-side from `allTransactions`; search, transaction type, and the amount condition are controlled locally, and pagination is calculated from the filtered result. See `specs/expense-amount-filter/spec.md` for the expanded user-visible behavior.

## Goals / Non-Goals

**Goals:**
- Apply optional amount, category, and payment-mode criteria consistently with existing list criteria.
- Keep unsubmitted modal edits separate from the active condition.
- Preserve the existing client-side data flow and pagination behavior.

**Non-Goals:**
- Persist filter settings across page reloads or accounts.
- Add API-side filtering, persist criteria, or change transaction data.
- Add multi-select category/payment modes, amount ranges, or comparison operators beyond greater than, less than, and equal to.

## Decisions

- Keep active criteria and modal draft values in `ExpenseList`. This matches the current ownership of search and type filters and avoids changing component props or API behavior. Alternatives considered: lifting state to the page or sending criteria to the server; both add cross-component or API changes for a list-local interaction.
- Represent amount criteria as an operator and numeric amount, and category/payment-mode criteria as optional selected values. Derive category and payment-mode choices from available transaction data so the controls stay aligned with actual values.
- Apply each active modal criterion in the existing client-side filtering pass alongside search and transaction type. Multiple selected modal criteria intersect rather than overwrite one another, so pagination is calculated from the final filtered list.
- Use a form in a modal. Validate an entered amount as present, finite, and non-negative; leave amount inactive when no amount is entered. Keep active criteria unchanged if validation fails or the user cancels. Provide a clear action for all modal criteria without resetting search or transaction type.
- Reset to the first page whenever applied criteria change or are cleared, preventing a stale page selection from hiding results.

## Risks / Trade-offs

- Exact amount equality can be sensitive to decimal representation → compare numeric transaction amounts to the entered numeric amount, without converting to a formatted display string.
- Categories and payment modes in loaded data can be missing or inconsistent → build selector options from non-empty available values and treat no selection as no restriction.
- Filtering is client-side and scans the loaded transactions → this matches current list behavior and is appropriate unless transaction volumes later require server-side filtering.

## Migration Plan

No migration is required. Deploy the UI change; rollback consists of reverting the component change, with no persisted filter state or transaction data to clean up.
