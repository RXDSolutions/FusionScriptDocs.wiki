# Security

FusionMacro comes with a comprehensive security model which integrates to the FusionInvest / Fusion Sophis system.

FusionMacro adds three SDK rights to FusionInvest / Fusion Sophis system which are named:

* FusionMacro: Execute Macros
* FusionMacro: Manage Firm Macros
* FusionMacro: Manage Private Macros

Each of the security rights are detailed below.

[ ![](images/SDKRights.png) ](images/SDKRights.png)

Users without any permissions set will not load the Toolkit.

## Execute Scripts

Grants the user rights to execute scripts. The user does not have any rights to create / view / modify or delete views.

Scripts setup to execute on triggers will execute.

## Manage Scripts Private

Grants the user the ability to write and execute scripts for themselves only. 

## Manage Scripts Firm

Grants the user the ability to write scripts on behalf on all users in their firm. They can see and modify script from all users.

They can assign "Ownership"  of a script to a different user who will be able to execute or modify the script depending on their permissions.