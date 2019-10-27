# Description

Provides access to Application level information

## Properties

* SelectedPortfolios - Returns a List of integers where the number is the Portfolio Id.
* SelectedPositions - Returns a List of integers where the number is the Position Id.

## Methods

* None

## Example

```python
import clr
clr.AddReference("System.Windows.Forms")

import FusionMacro as fm
import System.Windows.Forms as forms

selectedFolios = fm.Application.SelectedPortfolios
forms.MessageBox.Show(str(selectedFolios))

selectedPositions = fm.Application.SelectedPositions
forms.MessageBox.Show(str(selectedPositions))
```