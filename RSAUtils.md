## RSA encryption and decryption

By default the library uses `RSA/ECB/OAEPWithSHA-256AndMGF1Padding`, which isn't the same that java uses by default, but is considered to be more secure.

### Strings

``` java
// RSA (RSA/ECB/OAEPWithSHA-256AndMGF1Padding)
String sampleString = "Your message here";
KeyPair result = RSAUtils.generateRSAKeyPair(RSAKeyBits.KEY_2048);
String encryptedMessage = RSAUtils.encryptToRSA(sampleString, result.getPublic());
String decryptedMessage = RSAUtils.decryptRSA(encryptedMessage, result.getPrivate());
```

### Bytes

``` java
// RSA (RSA/ECB/OAEPWithSHA-256AndMGF1Padding)
byte[] sampleBytes = "Your message here".getBytes(StandardCharsets.UTF_8);
KeyPair result = RSAUtils.generateRSAKeyPair(RSAKeyBits.KEY_2048);
byte[] encryptedBytes = RSAUtils.encryptBytesToRSA(sampleBytes, result.getPublic());
byte[] decryptedBytes = RSAUtils.decryptRSABytes(encryptedBytes, result.getPrivate());
```

<br>

## Writing and reading keys to files

### Writing keys to files

``` java
File publicKey = new File("rsa-public.pem");
File privateKey = new File("rsa-private.pem");
KeyPair result = RSAUtils.generateRSAKeyPair(RSAKeyBits.KEY_2048);
RSAUtils.writePublicKeyToFile(result.getPublic(), publicKey);
RSAUtils.writePublicKeyToFile(result.getPrivate(), privateKey);
```

### Reading keys from files

You can write a your keys to files:

``` java
File publicKeyFile = new File("rsa-public.pem");
File privateKeyFile = new File("rsa-private.pem");
PublicKey publicKey = RSAUtils.readPublicKeyFromFile(publicKeyFile);
PrivateKey privateKey = RSAUtils.readPrivateKeyFromFile(privateKeyFile);
```