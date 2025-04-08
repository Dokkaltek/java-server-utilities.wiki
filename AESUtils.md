### Easy AES encryption and decryption
You can encrypt and decrypt things with AES CBC or GCM easily:

``` java
// AES CBC (AES/CBC/PKCS5PADDING)
String sampleString = "Your message here";
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = AESUtils.generateIv();
String encryptedMessage = AESUtils.encryptToAESWithCBC(SAMPLE_MESSAGE, key, iv);
String decryptedMessage = AESUtils.decryptAESWithCBC(encryptedMessage, key, iv);
```

``` java
// AES GCM (AES/GCM/NoPadding)
String sampleString = "Your message here";
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = AESUtils.generateIvForGCM();
String encryptedMessage = AESUtils.encryptToAESWithGCM(sampleString, key, iv);
String decryptedMessage = AESUtils.decryptAESWithGCM(encryptedMessage, key, iv);
```