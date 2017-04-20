Mark Hadley
CS 422
Distributed Project
No partner
4/20/2017

Bank, ATM, Branches, distributed communication of a ledger.

This project will implement and mimic a series of Bank branches and ATM locations.
There will be multiple branches, and multiple ATMS.  Customers will be simulated conducting normal business at the various locations.  ATMs will only communicate with their associated branch, however Branches will need to communicate with all branches that the current state of the ledger for that customer is up to date.  This is to ensure that a customer is not logging into multiple ATMs and double-spending their money. 
This will meet the requirement of not having a single server handling all requests, but rather a distributed set of servers communicating with each other.

Customers will have the standard options of a banking institution:
	+ Withdraw funds
	+ Deposit funds
	+ Balance inquiry
	+ Creation of account (branch only)
	+ Closing of account (branch only)

Accounts will have the standard characteristics:
	+ Unique Account Number
	+ Pin
	+ Name
	+ Balance

Additional features that may be implemented:
	+ ATM out of cash
	+ ATM not working
	+ Branch closed for holiday (ATM still functions normally)

Use case for a withdraw from an ATM:
1) Customer provides credentials
2) ATM communicates to local branch, which then in turn locks the account so that only the requesting ATM can access the account.
3) Customer requests withdraw from ATM
4) ATM completes withdraw, and communicates to local branch that the transaction is complete.
5) Local branch releases lock on account.
6) Customer is logged off of ATM and transaction is complete