The following describes the fields and tabs displayed on the manage macro screen.

### Title area

* **Id** - The unique id of the macro
* **Name** - The unique name for this macro. The name can be edited here.

### Script

[ ![](images/EditMacro_Script.PNG) ](images/EditMacro_Script.PNG)

#### Code editor

FusionMacro includes a built in Python editor which allows the user to write the macro with full syntax highlighting.

Simply start writing your macro into this window and click "Execute" whenever you are ready.

Please see the examples listed here [[Home]] to get you started.

#### Results

To view the output of [print](https://docs.python.org/3/library/functions.html#print) statements, two result panes are available. 

##### Results

The shows the output in plain text. Useful for debugging and for viewing errors that may have occurred.

##### Results HTML

The shows the output in HTML. To take advantage of this, the print statements should output valid HTML in order to build up a document. 

This is useful for viewing the output of reports created in HTML.

### Details

[ ![](images/EditMacro_Details.PNG) ](images/EditMacro_Details.PNG)

Shows additional information about the macro

* **Description**: Allows the macro to be fully documented describing its purpose and what it is used for. 
* **Icon**: Allows the user to select the icon that will be displayed in the Ribbon. See here [[Adding a shortcut to a script to the Ribbon]] for further information on how to configure these. 
* **Permission**: Whether the script is for private use or for the firm.
* **Owner**: In the case of a private script, the owner. See [[Security Rights]] for further information.

### Triggers

[ ![](images/EditMacro_Triggers.PNG) ](images/EditMacro_Triggers.PNG)

Allows the user to setup and modify triggers associated with the macro. See [[Triggers]] for further information.

### Audit

[ ![](images/EditMacro_Audit.PNG) ](images/EditMacro_Audit.PNG)

Shows all the changes that have been made to the setup of the macro including triggers.

### Compare

[ ![](images/EditMacro_Compare.PNG) ](images/EditMacro_Compare.PNG)

Allows the users to select different versions of the code to compare. See [[Compare]] for more information.

### History

[ ![](images/EditMacro_History.PNG) ](images/EditMacro_History.PNG)

Each time the macro is triggered and executed the results are stored the database. The screen allows the user to load and view the results of each execution.
