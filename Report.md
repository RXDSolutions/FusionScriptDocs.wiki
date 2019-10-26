# Description

Provides access to Application level information

# Properties


# Methods



# Example

```python
import FusionMacro as fm
report = fm.Report('Flash PnL Snapshot')
report.AddParameter("FolioId", 29937)
report.GenerateDocument()
```