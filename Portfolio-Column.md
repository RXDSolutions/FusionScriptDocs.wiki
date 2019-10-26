# Description

Provides a wrapper around the Portfolio Column allowing the easy creation of new Portfolio Columns from python

# Constructors

* PortfolioColumn(string name)

# Properties

* string Name
* string Group

* bool RefreshOnUnknown
* bool RefreshOnQuotation
* bool RefreshOnInstrumentUpdate
* bool RefreshOnPositionUpdate
* bool RefreshOnPortfolioUpdate

* PortfolioCellValueHandler Portfolio
* PositionCellValueHandler Position
* UnderlyingCellValueHandler Underlying

# Methods

* Register()

# Example

```python
s = "Python syntax highlighting"
print s
```