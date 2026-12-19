## Why

The Transactions list already offers search and transaction-type filters, but its Add Filter control only supports amount filtering. Users also need to narrow the visible transactions by category and payment mode, while retaining the existing list controls.

## What Changes

- Expand the Add Filter modal to support amount comparisons (greater than, less than, or equal to), category selection, and payment-mode selection.
- Apply selected filter criteria to the transaction list and combine them with the existing search and transaction-type filters.
- Allow users to cancel without changing current results and clear applied filter criteria.

## Capabilities

### New Capabilities

- `expense-amount-filter`: Filter the Transactions list by amount, category, and payment mode using a modal.

### Modified Capabilities

## Impact

- Updates the Add Filter control and transaction filtering behavior in `src/components/ExpenseList.jsx` to support amount, category, and payment-mode criteria.
- Uses the existing client-side transaction data and list controls; no API, persistence, or dependency changes are expected.
