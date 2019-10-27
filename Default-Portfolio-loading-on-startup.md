```python
import FusionMacro as fm
portfoliosToLoad = [12345,32145,22233] #Equity Long/Short, Global Macro, Hedge book

for folioId in portfoliosToLoad:

    print('Loading ' + str(folioId))

    p = fm.Portfolio(folioId)

    if(p.IsLoaded == False):
        p.Load()

    p.Compute()
```