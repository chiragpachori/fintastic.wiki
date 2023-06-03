```mermaid
---
title: Database Archietecture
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
## Expenses

### Categories

1. Housing
2. Transportation
3. Food
4. Utilities
5. Clothing
6. Medical/Healthcare
7. Insurance
8. Household Items/Supplies
9. Personal
10. Debt
11. Retirement
12. Education
13. Savings
14. Gifts/Donations
15. Entertainment

### Subcategories

Housing

[Mortgage or rent](https://localfirstbank.com/content/home-mortgage-calculator/)
Property taxes
Household repairs
HOA fees
Transportation

Car payment
Car warranty
Gas
Tires
Maintenance and oil changes
Parking fees
Repairs
Registration and DMV Fees
Food

Groceries
Restaurants
Pet food
Utilities

Electricity
Water
Garbage
Phones
Cable
Internet
Clothing

Adults’ clothing
Adults’ shoes
Children’s clothing
Children’s shoes
Medical/Healthcare

Primary care
Dental care
Specialty care (dermatologists, orthodontics, optometrists, etc.)
Urgent care
Medications
Medical devices
Insurance

Health insurance
[Homeowner’s or renter’s insurance](https://localfirstbank.com/content/homeowners-insurance-calculator/)
[Home warranty](https://housemethod.com/reviews/best-home-warranty/) or protection plan
Auto insurance
Life insurance
Disability insurance
Household Items/Supplies

Toiletries
Laundry detergent
Dishwasher detergent
Cleaning supplies
Tools
Personal

Gym memberships
Haircuts
Salon services
Cosmetics (like makeup or services like laser hair removal)
Babysitter
Subscriptions
Debt

Personal loans
[Student loans](https://blog.credit.com/2018/10/7-effective-ways-to-lower-your-student-loan-payments-171705/)
[Credit cards](https://localfirstbank.com/personal/credit-cards/)
Retirement

Financial planning
Investing
Education

Children’s college
Your college
School supplies
Books
Savings

Emergency fund
Big purchases like a [new mattress](https://www.mattressadvisor.com/best-mattress-guide/) or laptop
Other savings
Gifts/Donations

Birthday
Anniversary
Wedding
Christmas
Special occasion
Charities
Entertainment 

Alcohol and/or bars
Games
Movies
Concerts
Vacations
Subscriptions (Netflix, Amazon, Hulu, etc.)
