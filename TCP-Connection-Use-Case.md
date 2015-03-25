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