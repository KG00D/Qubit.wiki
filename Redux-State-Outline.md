# Redux State Management Outline

## State Structure
### `auth`
- `isLoggedIn`: Boolean
- `user`: Object (contains user details like email, name)

### `accounts`
- `list`: Array of account objects
- `selectedAccount`: Object (details of the currently selected account)

### `holdings`
- `byAccountId`: Object (maps account IDs to their holdings)
- `selectedHolding`: Object (details of the currently selected holding)

### `transactions`
- `byHoldingId`: Object (maps holding IDs to their transactions)
- `selectedTransaction`: Object (details of the currently selected transaction)

## Actions
### Auth Actions
- `LOG_IN`
- `LOG_OUT`
- `REGISTER_USER`

### Account Actions
- `FETCH_ACCOUNTS`
- `SELECT_ACCOUNT`
- `CREATE_ACCOUNT`
- `UPDATE_ACCOUNT`
- `DELETE_ACCOUNT`

### Holding Actions
- `FETCH_HOLDINGS`
- `SELECT_HOLDING`
- `ADD_HOLDING`
- `UPDATE_HOLDING`
- `DELETE_HOLDING`

### Transaction Actions
- `FETCH_TRANSACTIONS`
- `SELECT_TRANSACTION`
- `ADD_TRANSACTION`
- `EDIT_TRANSACTION`
- `DELETE_TRANSACTION`

## Reducers
### `authReducer`
- Handles authentication actions

### `accountReducer`
- Handles actions related to accounts

### `holdingReducer`
- Handles actions related to holdings

### `transactionReducer`
- Handles actions related to transactions

## Selectors
- Functions to retrieve specific parts of the state from the store, such as:
  - `getCurrentUser(state)`
  - `getAccounts(state)`
  - `getHoldingsForAccount(state, accountId)`
  - `getTransactionsForHolding(state, holdingId)`

## Thunks/Middleware
- Asynchronous action creators for handling side effects, such as API calls to fetch or update data.
