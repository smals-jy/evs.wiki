# General

EVS allows a certain actor to perform a number of actions for a certain patient. These actions are different, depending on the transactiontype.

These actions are triggered by dropping input files in (subfolders of) the input-folder:

![image](https://github.com/smals-jy/evs/assets/9306961/07c1d9e3-c959-4bd1-a615-193b25713c07)

EVS watches these folder(s), executes the action(s) and generates output in the processed-folder:

![image](https://github.com/smals-jy/evs/assets/9306961/58f2e5e7-582c-46b2-8edf-611980c2030c)

EVS can be launched via the "vault-uploader.cmd" batch file:

![image](https://github.com/smals-jy/evs/assets/9306961/33078d21-79e5-4584-8131-5c2e373ba162)

The behaviour of EVS must be determined by passing some mandatory parameters. Instead of using the "vault-uploader.cmd" batch file, it is easier to use the example batch file "start EVS.cmd":

![image](https://github.com/smals-jy/evs/assets/9306961/4fd058fe-a7fb-4ae3-a07d-248a0df8347e)

This batch file contains parameter values for a standard behaviour. How the parameters change the behaviour can be found in the paragraph [Parameterisation](https://wiki.ivlab.ilabt.imec.be/display/VLMS/EVS_3.x.y_Manual#EVS_3.x.y_Manual-Parameterisation).

# Input-folder

## Which patient?

The patient is determined by the folder under "..\exe\interaction\input".
After initial installation, 1 patient named "katrien" is available:

![image](https://github.com/smals-jy/evs/assets/9306961/b07feebf-13e1-49ce-9c4d-2c8271aebd3e)

## Which actor?

The actor is determined by the folder under "..\exe\interaction\input\<patient folder>".
After initial installation, 1 actor named "gp_van_gucht" is available:

![image](https://github.com/smals-jy/evs/assets/9306961/bf593f18-2ea4-4616-90de-8718dc53bc78)

## Which transactiontype?

The transactiontype is determined by the folder under "..\exe\interaction\input\<patient folder>\<actor folder>".
After initial installation, 3 types named "m", "s" and "d" (meaning "Medicationscheme", "Sumehr" and "Diarynote" respectively) are available:

![image](https://github.com/smals-jy/evs/assets/9306961/598395f5-4d09-4137-8527-1839cdadca8c)

## Which files?

Any type of files, with any extension, can be dropped. They are considered as "input-files". EVS will, depending on the action folder, parse the files and extract the MSE, TS, Sumehr and Diarynote transactions.

⚠️ All MS transactions are ignored as input. 

## Where to put the acceptation-environment-token from Vitalink ?

Since EVS went opensource we decided to not use a hard-coded acceptation-key anymore but a 'replaceable' key in the config which is read at run-time.
This key can be added in the (to be used) actor configuration file at the location as described hereabove in the topic 'Which actor?'.

Example: 

```xml
<!-- Acceptation key location in actor config file -->
<authenticationConfiguration>
    <evs>
        <type>fallback</type>
        <certificates>
            <certificate>
                <type>identification</type>
                <path>..\config\certificates\SSIN=[INSS+SPECIAL CODE].acc-p12</path>
                <password>[PW]</password>
            </certificate>
        </certificates>
    </evs>
    <ehealth>
        <entry>kmehr.hubservicev3.software.id.local.value.1=[VITALINK ACC-KEY]</entry>
        <entry>user.inss=[INSZ]</entry>
        <entry>user.nihii=[NIHII]</entry>
        <entry>user.firstname=[FIRSTNAME]</entry>
        <entry>user.lastname=[LASTNAME]</entry>
        <entry>careprovider.inss=${user.inss}</entry>
        <entry>careprovider.nihii=${user.nihii}</entry>
        <entry>careprovider.firstname=${user.firstname}</entry>
        <entry>careprovider.lastname=${user.lastname}</entry>
...
```