## __Disclaimer: The support for PowerTags is at an Alpha stage. It might damage your PowerTag or PowerSave device. We take no responsibility for any damage__
***

New versions of TagMo (version 2.6+) support using Datel "Power Tag" tokens as rewritable NFC tokens. This allows you use the same tag to represent entirely different Amiibos by overwriting the existing data on them (Similar to N2Elite device). These powertag

Only Power Tag tokens are needed for TagMo. The PowerSaves USB reader device is not required. These Power Tags can currently be bought for less than $10.

Usage:

If you have a brand new Power Tag token:
* Enable Power Tag support in TagMo settings.
* Load a tag in TagMo.
* Use the "Write Tag" function as normal.

If you have a Power Tag token which has already been used with PowerSaves, You will be require to use the PowerSaves application to reset the tag for use with TagMo: 
* Download https://github.com/HiddenRamblings/TagMo/files/1294195/PowerTag.Reset.Dump.zip
* Extract the fake Amiibo file from within the zip file into "%USERPROFILE%\PowerSaves For AMIIBO\" folder
* Run the PowerSaves application and use the Power Tag option to write the "TagMo_Reset" save to the tag.
* Follow the same steps as for a brand new Power Tag above.

There are rumors that the Power Tag will expire after a certain number of writes to them. We are not responsible for any loss as a result of using TagMo.

If you run into any difficulties please open a bug report with a Logcat dump.