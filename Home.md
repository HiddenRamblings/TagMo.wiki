# What is TagMo?

TagMo is an Android app for cloning Amiibo to blank NTAG215 NFC tags, Power Tags, and Amiiqo / N2 Elite devices.

It was created as a result of the "[DIY Amiibo cards](https://gbatemp.net/threads/diy-amiibo-cards.406978/)" thread and all the collaboration that took place in it.

# Features
* Write dumped legitimate Amiibo to an NTAG215 tag in a way that WiiU / 3DS / Switch devices will recognize as Amiibo.
* Save data from a tag to a file and restore it to the same or different Amiibo / clone of the same character / game / series.
* Beta feature: Edit some parameters of SSB Amiibo (change special effects, stats, etc.) and other specialized data.

# Limitations
* Only NTAG215 tags can be used to clone Amiibo. No other type (eg: NTAG216/NTAG213) are supported.
* You will require the key files used in Amiibo encryption. Keys cannot be shared for legal reasons.
* Once you write an NFC card, it is effectively permanent.  Rewriting will break Amiibo recognition.
* **This means that writing to cards can not replace N2 Elite or other Amiibo emulator devices**
* Only Android phones with NFC capabilities are supported.

# Requirements
* Amiibo Key Files. (These cannot be shared for legal reasons. See limitations)
* Blank NTAG 215 tags, Power Tags, or Amiiqo / N2 Elite (Ebay / Aliexpress / Amazon)
* Android phone with NFC (Tested on various Samsung, Asus, and Nexus devices)
* Previous Amiibo backups or Amiibo. (Again, these cannot be shared for legal reasons)

# Credits
This app is a result of work by many others. Thanks go out to (In alphabetical order):

* \_Tim\_ - The originial idea
* 1RedOne - Support / README
* AbandonedCart - Rebuild, N2 Elite, and more
* azsde - Bug fixes / maintenance
* Bombastisch - Support and motivation
* brunomarchand - Change AmiiboAPI to https and upgrade to cmake
* DanTheMan827 - Fixes to Amiibo Generator
* FinalDoom - Bug fixes / maintenance
* H3llK33p3r - Images for browser and main screen
* hax0karti - Amiibo Generator For Wumiibo
* javiMaD - Encryption algorithm help
* Kidel - Bug Fixes
* N3evin - AmiiboAPI
* NevetsTheSteve - Compatibility layer for Xperia phones
* North101 - File browser, extended Amiibo info, QR code, general cleanup
* masterchan-777 - Bug fixes / maintenance
* possi - Wolf link editor
* socram8888 - Decryption / encryption code
* Supercool330 - Encryption algorithm help
* Others who preferred to remain anonymous
* Many more who helped in testing
