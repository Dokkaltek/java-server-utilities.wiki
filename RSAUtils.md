### Easy RSA encryption and decryption

By default the library uses `RSA/ECB/OAEPWithSHA-256AndMGF1Padding`, which isn't the same that java uses by default, but is considered to be more secure.

``` java
// RSA (RSA/ECB/OAEPWithSHA-256AndMGF1Padding)
String sampleString = "Your message here";
KeyPair result = RSAUtils.generateRSAKeyPair(RSAKeyBits.KEY_2048);
String encryptedMessage = RSAUtils.encryptRSA(sampleString, result.getPublic());
String decryptedMessage = RSAUtils.decryptRSA(encryptedMessage, result.getPrivate());
```