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

Displaying a template email in Outlook for review

```python
def sendMail(body, attachments):
    outlook = win32.Dispatch('outlook.application')
    mail = outlook.CreateItem(0)
    mail.To = 'mgmt@globalbank.com'
    mail.Subject = 'Flash P&L'
    mail.HTMLBody = body

    for att in attachments:
        mail.Attachments.Add(att)

    mail.Display()
```