Welcome to the Money-Transfer-Application wiki!

# **A simple restful money transfer application using vert.x https://vertx.io/ framework**

## Currently the APIs supported are :

* To create user and account : POST /user/create-account
    Request Body - { "userName":"user1", "userId":"user1", "userAccountType":"Savings", "balance":200 }

* Deposit amount to account : POST user/:userId/deposit 
   Request Body - { "toAccount":"1", "amount":200 }

* Withdraw from account : POST user/:userId/withdraw 
    Request Body - { "fromAccount":"1", "amount":200 }

* Transfer money between different account of same user : POST user/:userId/transfer-money 
   Request Body - 
   { "toAccount":"1", "fromAccount":"2", "amount":100 }

* Transfer money between different account of different user :
 POST user/:userId/transfer-money
 Request Body - { "toAccount":"1", "toAccountUser":"userX", "fromAccount":"2", "amount":100 }

* Get user account details : POST user/:userId/account/:accountId

Assumption - Currency Exchange and Bank details are not considered as of now for implementation.