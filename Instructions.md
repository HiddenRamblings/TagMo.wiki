## Instructions:

### Setup:

* Download the latest version of Tagmo here on Github
* Install the app on the phone as usual. (You might have to give your phone the permission to install apps from other sources then the Google Play Store. [Here is a more detailed instruction for that](https://www.cnet.com/how-to/how-to-install-apps-outside-of-google-play/))
* If this is the first time you run the app, the app will prompt you to load the key file(s). You can also do that step later using the settings. Use Settings->Load key(s) file to load the key file(s)
* Enable NFC on your phone

### Clone Amiibo:

* Use "Scan Tag" to scan an Amiibo.
* On the top of the screen you will see the name of the Amiibo you just scanned.
* Use "Write Tag" and place the phone over a blank NTAG215 tag to write the data and create a Amiibo out of it.
* **Amiibo created**

### Create Amiibo from dumped file:

* Use "Load Tag" to load an amiibo dump file.
* On the top of the screen you will see the name of the loaded Amiibo.
* Use "Write Tag" and place the phone over a blank NTAG215 tag to write the data and create a Amiibo out of it.
* **Amiibo created**

### Saving Amiibo data to file (Amiibo Dump)

* Use "Scan Tag" to scan an Amiibo.
* Click "Save Tag" to save data to a binary file. (A file named after the scanned Amiibo will be saved to the tagmo folder in your phones base directory)

### Sharing Amiibos via QR-codes:

* Loading and Creating QR codes requires [this app](https://play.google.com/store/apps/details?id=com.google.zxing.client.android&hl=en_GB)
* Load or scan a amiibo
* Use "Show QR Code" to generate a QR code containing the amiibo data
* Use "Scan QR Code" to scan a QR code containing amiibo data and load the Amiibo

### Editing Super Smash Bros (SSB) data

* Click "Scan Tag" to scan a SSB amiibo. Make sure that the amiibo was once used in Super Smash Bros before.
* Click "Edit SSB Data" to edit properties related to SSB. Using this on non SSB amiibo will corrupt its saved data, requiring you to restore it from a save file (if you have one) or to reset it. It is recommended you backup the amiibo data using the steps above before trying this out.
* Hit the save icon on the top right corner
* Use "Restore Tag" and put your amiibo on the NFC reader on your phone to save your changes to the amiibo
