## Purpose

This capability lets users narrow the Transactions list by transaction amount, category, and payment mode, while retaining the list's existing search and transaction-type filters.

## ADDED Requirements

### Requirement: Configure transaction filters

The Transactions list SHALL provide an Add Filter control that opens a modal with optional amount, category, and payment-mode criteria. Amount criteria SHALL support greater than, less than, or equal to and a non-negative amount; category and payment mode SHALL each allow one selected value or no restriction. The user SHALL be able to apply valid criteria or cancel without changing the currently applied criteria.

#### Scenario: Open filter modal
- **WHEN** the user selects Add Filter
- **THEN** a modal is shown with amount comparison and value inputs, a category selector, and a payment-mode selector

#### Scenario: Apply amount criteria
- **WHEN** the user selects an amount comparison and enters a valid non-negative amount
- **THEN** the modal closes and only transactions matching the amount condition remain eligible for display

#### Scenario: Apply category and payment-mode criteria
- **WHEN** the user selects a category, a payment mode, or both and applies the filters
- **THEN** only transactions matching each selected category and payment mode remain eligible for display

#### Scenario: Reject an invalid amount
- **WHEN** the user enters a non-numeric or negative amount
- **THEN** the criteria are not applied and the user is informed that a valid non-negative amount is required

#### Scenario: Cancel filter configuration
- **WHEN** the user cancels the modal after changing its inputs
- **THEN** the modal closes and the currently applied criteria and results remain unchanged

### Requirement: Combine criteria with existing list filters

Applied amount, category, and payment-mode criteria SHALL be combined with the existing search and transaction-type filters so each visible transaction satisfies every active criterion.

#### Scenario: Apply multiple criteria with existing filters
- **WHEN** the user applies one or more modal criteria while a search query or transaction-type filter is active
- **THEN** the list contains only transactions matching the search query, selected transaction type, and every selected modal criterion

#### Scenario: No transactions match the selected criteria
- **WHEN** no transaction satisfies all active list criteria
- **THEN** the list displays its empty state and pagination does not expose an invalid page

### Requirement: Clear applied transaction filters

The Transactions list SHALL allow the user to clear applied amount, category, and payment-mode criteria without changing the search query or transaction-type filter.

#### Scenario: Clear modal criteria
- **WHEN** the user clears the applied modal criteria
- **THEN** results are recalculated using the current search query and transaction-type filter without amount, category, or payment-mode restrictions
