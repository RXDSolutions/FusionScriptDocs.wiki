```python





```

Drawing a graph using Matplotlib

```python
import matplotlib
matplotlib.use('agg')
import matplotlib.pyplot as plt 

def createGraph(location):
    sectorPnL = getSectorPnL()

    x = list(sectorPnL.keys())
    y = list(sectorPnL.values())
    x_pos = [i for i, _ in enumerate(x)]
    plt.bar(x_pos, y) 
    plt.xlabel('Sector') 
    plt.ylabel('Daily P&L') 
    plt.xticks(x_pos, x)
    plt.title('Sector Breakdown') 
    plt.savefig(location)

createGraph(graphLocation)
```