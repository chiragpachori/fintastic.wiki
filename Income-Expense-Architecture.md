```mermaid
---
title: Income Expense Archietecture
---
classDiagram
class Expenses{
	+datetime DateTime
	+int AccountID
	+int MerchaantID
	+ Amount
	+varchar Note
	}

class Income
Income : datetime DateTime
Income : int AccountID
Income : int SourceID
Income : int MerchaantID
Income : int Amount
Income : date PeriodStart
Income : date PeriodEnd

class Sources
Sources : int SourceID
Sources : str Name
Sources : date BeginDate
Sources : date EndDate

class Merchants
Merchants : int MerchantID
Merchants : str Name
Merchants : int MerchantTypeID

class MerchantTypes
MerchantTypes : int MerchantTypeID
MerchantTypes : string Expense Type 
MerchantTypes : bool NecessaryExpenses
MerchantTypes : bool Frequent

class Accounts
Accounts : int AccountID
Accounts : str Name
Accounts : int CurrentBalance
Accounts : bool Active
Accounts : date OpeningDate
Accounts : date ClosingDate

class CreditAccounts
CreditAccounts : int AccountID
CreditAccounts : int Limit
CreditAccounts : int BalanceDue
CreditAccounts : date DueDate

class DebitAccounts
DebitAccounts : int AccountID
DebitAccounts : str Type
DebitAccounts : int Balance
DebitAccounts : bool InterestEarned
DebitAccounts : datetime LastChangedDateTime

Income --> Accounts : Feeds into
Expenses --> Accounts : Deducted from
Sources --> Income : Provide
Accounts -- CreditAccounts
Accounts -- DebitAccounts
```