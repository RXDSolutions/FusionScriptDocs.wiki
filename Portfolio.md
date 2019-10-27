# Description

Provides access to a Portfolio

## Constructors

* Portfolio(id)

## Properties

* Id - Id of the portfolio
* Name - Name of the portfolio
* FullName - Full path to the portfolio
* IsLoaded - Returns true if an F8 has been performed on the portfolio.
* Positions - List of [[Position]]

## Methods

* Load() - Performs a F8 on the portfolio
* Compute() - Performs a F9 on the portfolio
* GetColumnValue(string columnName) - Returns the value of the given portfolio column

## Example

```python
import FusionMacro as fm
portfolio = fm.Portfolio(12345)
if(portfolio.IsLoaded == False):
   portfolio.Load()
   portfolio.Compute()

print(portfolio.FullName)

```