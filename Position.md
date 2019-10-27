# Description

Provides access to a position

## Constructors

* Position(id)

## Properties

* Id - The id of the position
* Portfolio - Returns the [[Portfolio]] the position is booked in.
* Instrument - Returns the [[Instrument]] of the position.
* Transactions - Returns a List of [[Transaction]] that make up the position.

## Methods

* GetColumnValue(columnName) - Returns the value of the given portfolio column.

## Example

```python
import FusionMacro as fm
position = fm.Position(123456)
print(position.Id)
```