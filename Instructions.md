## Downloading TagMo
* Releases are separated and tagged for the [master](https://github.com/HiddenRamblings/TagMo/releases/tag/master) and [experimental](https://github.com/HiddenRamblings/TagMo/releases/tag/experimental) branch builds.
* Each release is labeled with the hashtag for the last commit included in the build.
* Releases from either branch can be installed over each other without uninstalling. 
* Please update before posting issues and include the branch or hash in the resport.

## Cloning / Writing Amiibo 
* Install TagMo on the phone and enable NFC, if necessary
* If this is the first time you run the app. Use the Settings -> Import Keys option to load the key file(s)
* Allow TagMo to scan for Amiibo files and click one or press the pink tag icon in the bottom right to scan an Amiibo
* Click "Write" and place the phone over a blank NTAG215 tag to write the data and create an Amiibo from it

## Saving Amiibo data to file 
* Click the pink NFC icon in the bottom right of the main browser
* Scan the Amiibo and wait for the preview window to appear
* Click "Save" and follow the prompts to input a name and save
* Bin files are saved to "TagMo Backups" in the selected root folder

## Sharing Amiibo via QR-codes
* Loading and Creating QR codes requires [this app](https://play.google.com/store/apps/details?id=com.google.zxing.client.android&hl=en_GB)
* Select or scan the desired Amiibo
* Use "Show QR Code" to generate a QR code containing the Amiibo data
* Use "Scan QR Code" to scan a QR code containing Amiibo data to load

## Writing to Power Tag
* Please see the [Power Tag (PowerSaves) Wiki](<https://github.com/HiddenRamblings/TagMo/wiki/Power-Tag-(PowerSaves)>) for setup and usage instructions

## Editing Super Smash Bros / Wolf Link / Custom data  
* Click the pink NFC icon to scan or select an Amiibo from the browser.
    * Make sure SSB Amiibo were once used in Super Smash Bros.
* Click the three dot button and select the "Edit Properties" option
* Enable the editor using the slider on the right.
    * Enable "APP DATA" for SSB and Wolf Link Amiibo and select App ID
* When finished, click the disk icon and write the edited Amiibo
