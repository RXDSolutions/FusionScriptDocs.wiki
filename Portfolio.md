# Description

Provides access to Application level information

# Properties


# Methods



# Example

```python
portfolio = Portfolio(12345)
if(portfolio.IsLoaded == False):
   portfolio.Load()
   portfolio.Compute()

print(portfolio.FullName)

```