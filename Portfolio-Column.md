# Description

Provides a wrapper around the Portfolio Column allowing the easy creation of new Portfolio Columns from Python.

As well as properties for the column details, the object takes three delegate callbacks

## Constructors

* PortfolioColumn(string name)

## Properties

* Name - Gets or sets the name of the Portfolio Column.
* Group - Gets or sets the group of the Portfolio Column.
* RefreshOnUnknown - Gets or sets whether to refresh the value on an 'unknown' event type.
* RefreshOnQuotation - Gets or sets whether to refresh the value on an 'quotation' event type.
* RefreshOnInstrumentUpdate - Gets or sets whether to refresh the value on an 'instrument' event type.
* RefreshOnPositionUpdate - Gets or sets whether to refresh the value on an 'position' event type.
* RefreshOnPortfolioUpdate - Gets or sets whether to refresh the value on an 'portfolio' event type.
* Portfolio - Sets the [[PortfolioCellValueHandler]] which defines the callback for when a value for the portfolio cell is requested.
* Position - Sets the [[PositionCellValueHandler]] which defines the callback for when a value for the position cell is requested.
* Underlying - Sets the [[UnderlyingCellValueHandler]] which defines the callback for when a value for the position cell is requested.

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