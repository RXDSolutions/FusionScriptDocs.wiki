# Description

Provides access to Application level information

# Properties

* Id
* Name
* FullName
* IsLoaded
* Positions - List of [[Position]]

# Methods

* Load()
* Compute()
* GetColumnValue(string columnName)


# Example

```python
portfolio = Portfolio(12345)
if(portfolio.IsLoaded == False):
   portfolio.Load()
   portfolio.Compute()

print(portfolio.FullName)

```