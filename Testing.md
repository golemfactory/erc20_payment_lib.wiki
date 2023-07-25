All tests are run with multi transactions on or off (with exceptions). Check status at the end.

1.
test: Single token transfer transaction -> account1
effect: Account1 balance changed accordingly
2.
test: Multiple token transfer transactions to one account (account1)
effect: Account1 balance changed accordingly
3.
test: Token transfer to different accounts (without  duplications)
effect: Check accounts balance after finish
4.
test: Multiple token transfers to multiple accounts (with  duplications)
effect: Check accounts balance after finish


5.
Single transaction when no gas on account (test can be duplicated with small amount of gas)
Effect: Status of the driver is no gas left (with information how much you have and how much you need)
Suggested code eror: ErrorBiedak{msg: "Jesteś biedakiem"}

6.
Single transaction when no token on account (test can be duplicated with small amount of token)
Effect: Status of the driver is no token left.

7.
Single transaction that you can not sign (due to missing private key in config)
Effect: Status of invalid transaction due to impossiblity of signing it.

8.
Transaction with wrong chain id
Effect: Status of invalid transaction due to missing chain id in configuration?

9. 
Transaction to null address
Effect: Invalid transaction due to trying to send to zero.

10.
Blockchain in high gas state.
Single transaction with gas limit set low, after deadline
Effect: Status transaction is stuck - probably due to high gas conditions.






