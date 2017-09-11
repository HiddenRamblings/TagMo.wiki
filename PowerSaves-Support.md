## __Disclaimer: The support for PowerTags is at an Alpha stage. It might damage your PowerTag or PowerSave device. We take no responsibility for any damage__
***

New version of TagMo (version 2.6) supports using Datel "PowerTags" tokens as rewritable NFC tokens. This allows you use the same tag to represent entirely different Amiibos by overwriting the existing data on them (Similar to N2Elite device). These powertag

Only PowerTags tokens are needed for TagMo the PowerSaves USB reader device is not required. These powertags currently can be brought for less than $10.

Usage:

If you have a brand new PowerTag token:
* Enable power tag support in TagMo settings.
* Load a tag in TagMo.
* Use the "Write Tag" function as normal.

If you have a PowerTag token which has already been used with PowerSaves, You will require to user PowerSaves application to reset the tag for use with TagMo: 
* Download https://github.com/HiddenRamblings/TagMo/files/1294195/PowerTag.Reset.Dump.zip
* Extract the fake amiibo file from within the zip file into "%USERPROFILE%\PowerSaves For AMIIBO\" folder
* Run PowerSaves application and use the PowerTag option to write the "TagMo_Reset" save to the tag.
* Follow the same steps as for a brand new PowerTag above.

There are rumours that the PowerTags expire after a certain number of writes to them. We are not responsible for any losses as a result of using TagMo.

If you run into any difficulties please open a bug report with a Log dump.