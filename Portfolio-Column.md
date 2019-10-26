# Description

Provides a wrapper around the Portfolio Column allowing the easy creation of new Portfolio Columns from Python.

As well as properties for the column details, the object takes three delegate callbacks

## Constructors

* PortfolioColumn(string name)

## Properties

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

## Methods

* Register()

## Example

```python
import clr
import FusionMacro as fm
import random
from datetime import datetime

def PortfolioCellHandler(id): 
    value = random.random()
    result = fm.CellResult(value) 
    return result

def PositionCellHandler(id):
    position = fm.Position(id)
    instrumentType = position.GetColumnValue('Instrument Type')
    if(instrumentType == 'Forex'):
        return fm.CellResult(position.GetColumnValue('Diff. Result curr. global (D-1)')) 
    else:
        return fm.CellResult(random.random()) 

def UnderlyingCellHandler(id): 
    value = random.random()
    result = fm.CellResult(value) 
    return result

p = fm.PortfolioColumn('Demo')
p.Group = 'Python'
p.Portfolio = fm.PortfolioCellValueHandler(PortfolioCellHandler)
p.Position = fm.PositionCellValueHandler(PositionCellHandler)
p.Underlying = fm.UnderlyingCellValueHandler(PositionCellHandler)
p.Register()
```