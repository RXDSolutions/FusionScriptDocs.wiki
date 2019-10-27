# Description

Provides access to Transaction level information

## Constructors

* Transaction(string name)

## Properties

* Id - Returns the Refcon of the transaction
* TradeDate - Returns the date of the transaction
* TradeTime - Returns the time of the transaction
* Instrument - Returns the [[Instrument]] of the transaction
* Position - Returns the [[Position]] of the transaction

## Methods

None

## Example

```python
import FusionMacro as fm
t = fm.Transaction(232323)
print(str(t.TradeDate))
```