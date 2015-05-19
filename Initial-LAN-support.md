How to test
* Checkout the wip/lan branches, both on the nuntius-linux and nuntius-android repositories.
* Build both and install them.
* Check both Linux machine and phone are on the same LAN and grab the phone IP address in Settings, Info, Status.
* Launch nuntius-android on the phone.
* Launch nuntius-linux from command line (make sure no other nuntius process is running) with:
`nuntius --connect PHONE_IP:12233`

STEP 0
* Add a static boolean in android code to enable the LAN. Disabled by default.
* If LAN is enabled:
    * show the phone IP address on nuntius-android preference page
    * enable LAN server

STEP 1
* Investigate how to make the nuntius-android discoverable by nuntius-linux. Check what our competitors are doing. Check http://developer.android.com/training/connect-devices-wirelessly/nsd.html, ZeroConf, Bonjour, UPnP, mDNS, Avahi. Check valadoc.org for the Avahi bindings...

STEP 2
* Secure communication via TLS. Refer to https://github.com/holylobster/nuntius-android/wiki/TCP-Connection-Use-Case
    * Generate the self-signed certificate on nuntius-linux
    * Show the representation of the certificate fingerprint as a QRCode in the UI (check wip/qrcode on nuntius-linux, check wip/tls for nuntius-android)
    * Read the QRCode and add it to the trusted certificate store.

STEP 3
* Expose LAN support in the UI. Open question: should it be alternative to Bluetooth or complement it?

STEP 4
* See if we can embed ZXing library in nuntius-android instead of using an external activity