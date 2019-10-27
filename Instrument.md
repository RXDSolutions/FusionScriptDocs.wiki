# Description

Provides access to information about an Instrument

## Constructors

* Instrument(id)

## Properties

* Id - The sicovam of the instrument.
* Reference - The reference of the instrument
* Name - The name of the instrument.

## Methods

* None

## Example

```python
import FusionMacro as fm
equity = fm.Instrument(67001001)
print(equity.Name)
```