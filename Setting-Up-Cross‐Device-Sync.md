Cross-Device Sync is a feature which you to keep your song stats updated across devices which run OuterTune, on both Android and Windows. This feature includes LAN-based syncing, which only happens when you are on the same Wi-Fi network. The main feature, which I strongly recommend you enable to keep your stats up-to-date if you use multiple devices, uses a server-based Firebase database to store and transmit data. 

### How It Works
The app requires you to authenticate devices using a code. This code, if keyed into another device with the same YouTube Music account, can link these two devices. When the devices are linked, it is then possible to send data of song plays across the Internet to a Google Firebase database. 

### How to Set Up Cross-Device Sync
On one device, preferably your main device (e.g. your phone) go to Privacy and History > Cross-device sync. Generate a code and type that into your client device. Once you confirm your code, click sync on either device, and the data will sync.

### Troubleshooting
If you get an error when syncing, let the Firebase database domain, firebasedatabase.app through your firewall or adblocker, so the sync is successful. This is only needed on some firewall software, so it is recommended that you try it first before adding a whitelist rule. 