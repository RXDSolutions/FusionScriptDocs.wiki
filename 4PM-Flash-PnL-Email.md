Creating a HTML table of PnLs

```python
def getFlashPL(id):
    portfolio = Portfolio(id)
    if portfolio.IsLoaded is False:
        portfolio.Load()

    portfolio.Compute()
    daily = portfolio.GetColumnValue("Diff. Result curr. global (D-1)")
    mtd = portfolio.GetColumnValue("Diff. Result curr. global (M-1)")
    qtd = portfolio.GetColumnValue("Diff. Result curr. global (Q-1)")
    ytd = portfolio.GetColumnValue("Diff. Result curr. global (Y-1)")

    return daily, mtd, qtd, ytd

def returnsTable(funds):
        
    resultHTML = '<table><thead><tr><th>Fund</th><th>Daily</th><th>MTD</th><th>QTD</th><th>YTD</th></tr></thead><tbody>' 

    for fund in funds:
        daily, mtd, qtd, ytd = getFlashPL(fund)

        resultHTML += '<tr>'
        resultHTML += '<td>' + str(fund) + '</td>'
        resultHTML += '<td>' + f'{daily:,.0f}' + '</td>'
        resultHTML += '<td>' + f'{mtd:,.0f}' + '</td>'
        resultHTML += '<td>' + f'{qtd:,.0f}' + '</td>'
        resultHTML += '<td>' + f'{ytd:,.0f}' + '</td>'
        resultHTML += '</tr>'

    resultHTML += '</tbody></table>'
    return resultHTML

html = returnsTable(funds)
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