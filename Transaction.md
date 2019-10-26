# Description

Provides access to Transaction level information

## Properties

* Id
* TradeDate
* TradeTime
* Instrument - [[Instrument]]
* Position - [[Position]]

## Methods

None

## Example

```python
t = Transaction(232323)
print(str(t.TradeDate))
```