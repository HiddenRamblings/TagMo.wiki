## Downloading TagMo
* Releases are tagged with the master and experimental branches, respectively.
* Each build is labeled with the hashtag for the last commit included in that build.
* Releases published from the experimental branch are also tagged as "Pre-Release" and will not appear on the main repository page. You must click on the "Releases" label to download these builds.
* Both tags include a signed copy of the apk in their assets. Builds from either tag can be installed over each other without uninstalling. Please include the branch or hash in any issue reports.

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

## Sharing Amiibo via QR-codes:

* Loading and Creating QR codes requires [this app](https://play.google.com/store/apps/details?id=com.google.zxing.client.android&hl=en_GB)
* Select or scan the desired Amiibo
* Use "Show QR Code" to generate a QR code containing the Amiibo data
* Use "Scan QR Code" to scan a QR code containing Amiibo data to load

## Writing to Power Tag
* Please see the [Power Tag (PowerSaves) Wiki](<https://github.com/HiddenRamblings/TagMo/wiki/Power-Tag-(PowerSaves)>) for setup and usage instructions

## Editing Super Smash Bros (SSB) / Wolf Link / Custom data  
* Click the pink NFC icon to scan or select an Amiibo from the browser.
    * Make sure SSB Amiibo were once used in Super Smash Bros.
* Click the three dot button and select the "Edit Properties" option
* Enable the editor using the slider on the right.
    * Enable "APP DATA" for SSB and Wolf Link Amiibo and select App ID
* When finished, click the disk icon and write the edited Amiibo