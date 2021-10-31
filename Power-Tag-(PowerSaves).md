## __Disclaimer: Power Tag support is EXPERIMENTAL__ 
__Using third-party applications with Power Tags may damage your Power Tag or PowerSaves device.__

__We take no responsibility for any damage__
***

New versions of TagMo (version 2.6+) support using Datel "Power Tag" tokens as rewritable NFC tokens. This allows you use the same tag to represent entirely different Amiibo by overwriting the existing data on them (Similar to an N2 Elite device).

Only Power Tag tokens are needed for TagMo. The PowerSaves USB reader device is not required to write Amiibo, but is required to reset a previously used Power Tag. Power Tags can be bought for less than $10 each.

## Setup
### New Power Tag
* Enable Power Tag support in TagMo settings
* Select or scan the desired tag to open the Amiibo preview
* Use the Ammibo functions, as you would with any NTAG-215

### Used Power Tag
**This applies to any Power Tag previously used with PowerSaves**
* Download https://github.com/HiddenRamblings/TagMo/files/1294195/PowerTag.Reset.Dump.zip
* Make sure the "PowerSaves for AMIIBO" folder exists.
    * Click the Backup button and save an empty file
* Extract the above file to "%USERPROFILE%\PowerSaves For AMIIBO\"
    * ~/Documents/Powersaves For AMIIBO on MacOS
* Run the PowerSaves application
* Select the Power Tag button then "TagMo_Reset"
* Click the button to confirm a restore
* Follow the steps for a new Power Tag

There are rumors that the Power Tag will expire after a certain number of writes to them. We are not responsible for any loss as a result of using TagMo.

If you run into any difficulties please open a bug report with a Logcat dump.
