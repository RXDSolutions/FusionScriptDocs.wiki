# Description

Provides access to a report object

## Constructors

* Report(string name)

## Properties

* Name
* OutputFileName
* GenerationType

## Methods

* AddParameter(name, value)
* GenerateDocument()

## Example

```python
import FusionMacro as fm
report = fm.Report('Flash PnL Snapshot')
report.AddParameter("FolioId", 29937)
report.GenerateDocument()
```