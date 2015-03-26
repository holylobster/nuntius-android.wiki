We are experimenting notification delivery over TCP.

#Preable
* The TCP server is on the Android side and the client is on the Linux side at the moment.
    __We may want to reverse this but at the moment there is no known reason for doing this and however the use case should not depend on__
* We need the connection to be encrypted (so TLS seems a possible choice)
* We need the Linux side to be trusted since we are disclosing notifications and permitting actions on the phone from it (so TLS seems ok, but we need a way to trust the client certificate)
* Mutual trust is not a strong requirement at the moment, i.e. the Linux side is not at risk if connecting to an untrusted device. We may add this later.

#Proposal
Here is a partially implemented proposal

1. from nuntius-linux on the PC the User asks to connect a new device
1. nuntius-linux checks if a X509 certificate is available, otherwise creates a self-signed certificate
1. nuntius-linux computes the fingerprint of the certificate
    ```openssl x509 -in certificate.pem -fingerprint -sha1```
1. nuntius-linux uses the fingerprint to create a QRCode and shows it to the User
    * See https://github.com/zxing/zxing
    * For testing: http://zxing.appspot.com/generator and http://zxing.org/w/decode.jspx
1. the User opens nuntius-android, selects "Add a computer"
    * nuntius-android fires the QRCode scanning (temporarily implemented via https://github.com/zxing/zxing/wiki/Scanning-Via-Intent)
    * nuntius-android reads the fingerprint and temporarily stores it as a "trusted fingerprint"
1. the User presses a "Done" button on nuntius-linux
    * nuntius-linux detects (TBD) and connects to the device running nuntius-android using TLS
    * nuntius-android receives the connection, the certificate is not in the trusted store
    * nuntius-android checks if the certificate fingerprint matches the "trusted fingerprint"
    * if the fingerprints match, the incoming certificate is added to the trusted certificates permanently, the connection is accepted, the device is added to the trusted TCP devices
    * if the fingerprints do not match, the connection is closed
    * in any case the "trusted fingerprint" is cleared and a toast message is shown to the user with information about the success or failure

#How to Test
1. Checkout the https://github.com/holylobster/nuntius-android/tree/wip/tls branch, build the app and install it
1. Get the Android IP (under Settings)
    ```Example: 192.168.31.130```
1. If using the emulator additional steps are required:
    1. Connect to the emulator ```telnet localhost 5554```
    1. Then redirect a PC port to the emulator ```redir add tcp:12233:12233```
    1. Then use localhost instead of the IP in next steps
1. Try to connect to Android using SSL and a self-signed cert and a private key:
   ```openssl s_client -connect 192.168.31.130:12233 -cert certificate.pem -key key.pem```
   The connection should be accepted and then closed because the certificate is not trusted
1. Create the fingerprint for the certificate:
    ```openssl x509 -in certificate.pem -fingerprint -sha1 -noout```
    That should look like:
    ```SHA1 Fingerprint=14:5F:C4:F5:A9:E9:18:37:2A:8F:BA:82:68:48:01:CE:D6:8C:03:9E```
1. Grab the fingerprint and add at the end "-" followed by a device label for your PC:
    14:5F:C4:F5:A9:E9:18:37:2A:8F:BA:82:68:48:01:CE:D6:8C:03:9E-MyComputer
1. Open http://zxing.appspot.com/generator select Text contents, paste the string and get the QRCode:
    http://zxing.org/w/chart?cht=qr&chs=350x350&chld=M&choe=UTF-8&chl=14%3A5F%3AC4%3AF5%3AA9%3AE9%3A18%3A37%3A2A%3A8F%3ABA%3A82%3A68%3A48%3A01%3ACE%3AD6%3A8C%3A03%3A9E-MyComputer
1. Open Nuntius on the phone, select QRCode menu item and scan the QRCode
1. Try again to connect to the phone using SSL:
    ```openssl s_client -connect 192.168.31.130:12233 -cert certificate.pem -key key.pem```

The connection should be established!