All tests are run with multi transactions on or off (with exceptions). Check status at the end.

| Test Number | Description | Expected Result | Error Code |
| ------------- | ------------- | ------------- | ------------- | 
| 1  | Single token transfer transaction -> account1  | Account1 balance changed accordingly  | TBD |
| 2  | Multiple token transfer transactions to one account (account1)  | Account1 balance changed accordingly | TBD |
| 3 | Token transfer to different accounts (without  duplications) | Check accounts balance after finish | TBD |
| 4 | Multiple token transfers to multiple accounts (with  duplications) | Check accounts balance after finish | TBD |
| 5 | Single transaction when no gas on account (test can be duplicated with small amount of gas) | Status of the driver is no gas left (with information how much you have and how much you need) | Suggested code eror: ErrorBiedak{msg: "Jesteś biedakiem"} |
| 6 | Single transaction when no token on account (test can be duplicated with small amount of token) | Status of the driver is no token left. | TBD |
| 7 | Single transaction that you can not sign (due to missing private key in config) | Status of invalid transaction due to impossiblity of signing it. | TBD |
| 8 | Transaction with wrong chain id | Status of invalid transaction due to missing chain id in configuration? | TBD |
| 9 | Transaction to null address | Invalid transaction due to trying to send to zero. | TBD |
| 10 | Blockchain in high gas state. Single transaction with gas limit set low, after deadline | tatus transaction is stuck - probably due to high gas conditions. | TBD |
| X | X | X | TBD |
| X | X | X | TBD |
| TBD | TBD | TBD | TBD |


11.
Wrong nonce (other transaction done in the same moment)
Effect: Invalid transaction due to wrong nonce.

12.
Test scenario with cancelling transaction:
1. Transaction is stuck due to low gas price
2. Transaction is cancelled and retried (it should be exactly the same transaction)
Effect: New transaction is send instead of old


12.
Test scenario with cancelling transaction and lowering gas between 1st and 2st step
1. Transaction is stuck due to low gas price
2. Transaction is cancelled and retried, but in the middle old transaction is processed
Effect: New transaction has wrong nonce error, but driver detects that old transaction is processed and succeeded (all token transfers points now to old transaction)

13.
The same as 12 but with 3 transactions (chaining). Details to be thinked of.
Test scenario with cancelling transaction and lowering gas between 1st and 2st step
1. Transaction is stuck due to low gas price
2. Transaction is cancelled and retried, but in the middle old transaction is processed
Effect: New transaction has wrong nonce error, but driver detects that old transaction is processed and succeeded (all token transfers points now to old transaction)

14.
Single transaction wrong nonce (because of external transaction)
Start two instances at once. 
Effect: Random one should succeed and other should have invalid transaction due to wrong nonce.

15.
Load tests (for example 100000 transactions to be processed)

This tests can be preformed in different configurations (for example payments generated during the run)





