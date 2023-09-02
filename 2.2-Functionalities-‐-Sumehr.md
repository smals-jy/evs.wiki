# Which actions for Sumehr?

ℹ️ Only transactions of transactiontype "Sumehr" can be used for input. Any other transactiontype will be ignored.

## Action "add"

This action will add a transaction to the vault for all transactions found in each Kmehrmessage found in all dropped files. If one of the Sumehr transactions within a kmehrmessage does not have an EVS REF yet, an EVS REF will be generated.

In the example below, 3 transactions are dropped in the add folder to be added to the vault:

![image](https://github.com/smals-jy/evs/assets/9306961/8ca28dbc-7fad-4d04-a92f-85abc2e20edf)

## Action "empty"

This action will remove all transactions from the vault that belong to transactiontype "Sumehr". EVS will do this action once for each dropped file, without any parsing. 

In the example below, a newly created file will trigger emptying of the vault by removing all existing transactions of transactiontype "Sumehr":

![image](https://github.com/smals-jy/evs/assets/9306961/5f6c135d-fc6f-475a-965a-84dad7f2c0ea)

## Action "export"

This action will export the contents of the vault that belong to transactiontype "Sumehr", without any change to the vault itself. EVS will do this action once for each dropped file, without parsing this file.

In the example below, a newly created file will trigger an export of the contents of the vault of transactiontype "Sumehr":

![image](https://github.com/smals-jy/evs/assets/9306961/6a2d0810-7f12-48c7-bfd8-1edbe2e87c0d)

## Action "generateRef"

This action will generate an EVS REF for each Sumehr transaction currently in the vault.  
ℹ️ The 'old' EVS, with Vitalink connector-integration, added the references to the input file, followed by putting this in the vault.

* If an EVS REF exists already in the Sumehr transaction, no new EVS REF will be generated.
* If no EVS REF exists, the new EVS REF is put in the first text field.

![image](https://github.com/smals-jy/evs/assets/9306961/de468a66-bcb2-482e-a8a3-1e8b3798a07d)

## Action "removeRef"

This action will remove the transactions that belong to transactiontype "Sumehr" identified by the EVS REF in the input file from the vault.

![image](https://github.com/smals-jy/evs/assets/9306961/532f8a02-69f1-41fb-8ce6-3d2e7d754372)

## Action "replace"

This action will replace the contents of the vault that belong to transactiontype "Sumehr" by all the transactions found in the input file. Be aware of the fact that dropping multiple files in the replace-folder will result in a vault with as contents the transactions of the last input file! If one of the Sumehr transactions within a file does not have an EVS REF yet, this will be generated.

In the next example, after processing the next 3 input files, the vault contains 4 transactions.

![image](https://github.com/smals-jy/evs/assets/9306961/60537b14-5b9c-493c-a8fb-71e1778cb285)

## Action "updateRef"

This action will update the transactions that belong to transactiontype "Sumehr" identified by the EVS REF in the input file.
![image](https://github.com/smals-jy/evs/assets/9306961/634111c7-a34b-42d7-8b03-609034a8b226)
