## REDUX STATE
There is a separate reducer: `status`, that holds all alerts state:
* `actionStatus` - stores status for all actions that were dispatched (it's not erased). It has a form of an object instead of an object array, so it's easier to handle. It also stores all error info for every dispatched action.
* `mainLoader` - shows if all actions are ready - it's `true` if there is at least one action that is still pending.
* `globalAlert` - used to show Global Alerts
* `localAlert` - used to show Local Alert

## HOW TO USE
### 1. Global Alert can be shown in three ways:
* `showAlert` added to action meta

example: https://github.com/near/near-wallet/blob/master/src/actions/account.js#L327

* `walletError`

example: https://github.com/near/near-wallet/blob/master/src/utils/wallet.js#L505

* `dispatchWithAlert` - for a situation where we want to show an alert only for specific dispatch. Just use it instead of regular `dispatch`.

example: https://github.com/near/near-wallet/blob/master/src/actions/account.js#L133

* `showCustomAlert` - to show Global Alert in any place in code.

example: https://github.com/near/near-wallet/blob/master/src/components/login/LoginDetails.js#L97

All of these methods used the same additional params:
* `onlyError` -  to show alert only if an error appears
* `onlySuccess` - to show alert only if on success
* `console` - to show/hide console error for global alert (default is `true`)
* `localAlert` - to show local alert instead of global alert
* `messageCodeHeader` - for custom header translation id in global Alert

source: https://github.com/near/near-wallet/blob/master/src/utils/alerts.js#L4

### 2. `actionsPending` will check if action or actions are in a pending state - it takes a string or array of strings as param.

example: https://github.com/near/near-wallet/blob/master/src/components/accounts/ledger/SetupLedgerSuccess.js#L14

### 3. In `walletError` translation id suffix (`walletErrorCodes`) is added automatically. All walletError codes are stored in `walletErrorCodes` object in a translation file.

example: https://github.com/near/near-wallet/blob/master/src/utils/wallet.js#L505 

translation: https://github.com/near/near-wallet/blob/master/src/translations/en.global.json#L100

## ADDITIONALLY
1. Global Alert now handles multiple alerts, so if there is a need we can display several alerts.
2. All alerts translations are in one object in the translation file.
3. `actionsStatus` redux object has a pending state for every action.
