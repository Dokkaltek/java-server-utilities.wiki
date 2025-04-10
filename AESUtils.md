# Easy AES encryption and decryption
You can encrypt and decrypt things with AES CBC or GCM easily:

## Generating a key

To generate the key you can let it generate the key from random bytes, or use a password and salt to generate it:

``` java
// Generate the key without password (recommended)
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
```

``` java
// Generate the key with password and salt
String password = GeneratorUtils.generateSecureRandomString(16);
String salt = GeneratorUtils.generateSecureRandomString(10);
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256, password, salt);
```

To generate the key you have to use one of the enum values of **AESKeyBits**, which is 128, 192, or 256 bits. In most cases you'd want to use the 256 key.

<br>

## Generating the initializing vector

Depending on if you are going to use the IV for CBC or GCM, you should use different methods:

### IV for CBC

You can generate the IV using random bytes (recommended)

``` java
// Generates IV from random bytes
IvParameterSpec iv = AESUtils.generateIv();
```
...or you can generate it from a random string of 16 characters length.

``` java
// Generates IV from the bytes of the input string
String ivInput = GeneratorUtils.generateSecureRandomString(16);
IvParameterSpec iv = AESUtils.generateIv(ivInput);
```

### IV for GCM

You can generate the IV using random bytes (recommended)

``` java
// Generates IV from random bytes
IvParameterSpec iv = AESUtils.generateIvForGCM();
```
...or you can generate it from a random string of 16 characters length.

``` java
// Generates IV from the bytes of the input string
String ivInput = GeneratorUtils.generateSecureRandomString(16);
IvParameterSpec iv = AESUtils.generateIvForGCM(ivInput);
```

<br>

## CBC encryption and decription

The default CBC implementation of the utils is `AES/CBC/PKCS5PADDING`, which is mostly provided for old applications, otherwise you should be using GCM.

### Strings

``` java
// AES CBC (AES/CBC/PKCS5PADDING)
String sampleString = "Your message here";
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = AESUtils.generateIv();

// Encrypt the string and decrypt it
String encryptedMessage = AESUtils.encryptToAESWithCBC(sampleString, key, iv);
String decryptedMessage = AESUtils.decryptAESWithCBC(encryptedMessage, key, iv);
```

### Bytes

``` java
// AES CBC (AES/CBC/PKCS5PADDING)
byte[] sampleBytes = "Your content here".getBytes(StandardCharsets.UTF_8);
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = AESUtils.generateIv();

// Encrypt the string and decrypt it
byte[] encryptedBytes = AESUtils.encryptBytesToAESWithCBC(sampleBytes, key, iv);
byte[] decryptedBytes = AESUtils.decryptAESBytesWithCBC(encryptedBytes, key, iv);
```

### Objects

``` java
SecretKey key = generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = generateIv();
SamplePojo sampleEntry = new SamplePojo();
sampleEntry.setName("test");

// Encrypt the object into a SealedObject
SealedObject encryptedObj = AESUtils.encryptObjectToAESWithCBC(sampleEntry, key, iv);
SamplePojo decryptedObject = AESUtils.decryptAESObjectWithCBC(encryptedObj, key, iv);
```

### Files

``` java
File rawUnencryptedFile = new File("some-file.bin");
File encryptedFile = new File("output-encrypted-file");
SecretKey key = generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = generateIv();

// This encrypts the file and writes to the second file
AESUtils.encryptFileToAESWithCBC(rawUnencryptedFile, encryptedFile, key, iv);

// This reads and decrypts the file and writes to the second file
File decryptedFile = new File("decrypted-file.bin");
AESUtils.decryptAESFileWithCBC(encryptedFile, decryptedFile, key, iv);
```

<br>

## GCM encryption and decryption

### Strings

``` java
// AES GCM (AES/GCM/NoPadding)
String sampleString = "Your message here";
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = AESUtils.generateIvForGCM();

// Encrypt and decrypt the string
String encryptedMessage = AESUtils.encryptToAESWithGCM(sampleString, key, iv);
String decryptedMessage = AESUtils.decryptAESWithGCM(encryptedMessage, key, iv);
```

### Bytes

``` java
// AES GCM (AES/GCM/NoPadding)
byte[] sampleBytes = "Your content here".getBytes(StandardCharsets.UTF_8);
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = AESUtils.generateIvForGCM();

// Encrypt the string and decrypt it
byte[] encryptedBytes = AESUtils.encryptBytesToAESWithGCM(sampleBytes, key, iv);
byte[] decryptedBytes = AESUtils.decryptAESBytesWithGCM(encryptedBytes, key, iv);
```

### Objects

``` java
SecretKey key = generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = AESUtils.generateIvForGCM();
SamplePojo sampleEntry = new SamplePojo();
sampleEntry.setName("test");

// Encrypt the object into a SealedObject and decrypt it after
SealedObject encryptedObj = AESUtils.encryptObjectToAESWithGCM(sampleEntry, key, iv);
SamplePojo decryptedObject = AESUtils.decryptAESObjectWithGCM(encryptedObj, key, iv);
```

### Files

``` java
File rawUnencryptedFile = new File("some-file.bin");
File encryptedFile = new File("output-encrypted-file");
SecretKey key = generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = generateIvForGCM();

// This encrypts the file and writes to the second file
AESUtils.encryptFileToAESWithGCM(rawUnencryptedFile, encryptedFile, key, iv);

// This reads and decrypts the file and writes to the second file
File decryptedFile = new File("decrypted-file.bin");
AESUtils.decryptAESFileWithGCM(encryptedFile, decryptedFile, key, iv);
```

<br>

## Custom AES algorithm

You can also use any other AES algorithm using the methods for it:

### Strings

``` java
// AES with given algorithm
String sampleString = "Your message here";
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = AESUtils.generateIvForGCM();

// Encrypt and decrypt the string
String encryptedMessage = AESUtils.encryptToAESWithAlgorithm("AES/GCM/NoPadding", sampleString, key, iv);
String decryptedMessage = AESUtils.decryptAESWithAlgorithm("AES/GCM/NoPadding", encryptedMessage, key, iv);
```

### Bytes

``` java
// AES with given algorithm
byte[] sampleBytes = "Your content here".getBytes(StandardCharsets.UTF_8);
SecretKey key = AESUtils.generateAESKey(AESKeyBits.KEY_256);
GCMParameterSpec iv = AESUtils.generateIvForGCM();

// Encrypt the string and decrypt it
byte[] encryptedBytes = AESUtils.encryptBytesToAESWithAlgorithm("AES/GCM/NoPadding", sampleBytes, key, iv);
byte[] decryptedBytes = AESUtils.decryptAESBytesWithAlgorithm("AES/GCM/NoPadding", encryptedBytes, key, iv);
```

### Objects

``` java
SecretKey key = generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = AESUtils.generateIv();
SamplePojo sampleEntry = new SamplePojo();
sampleEntry.setName("test");

// Encrypt the object into a SealedObject and decrypt it after
SealedObject encryptedObj = AESUtils.encryptObjectToAESWithAlgorithm("AES/CBC/PKCS5PADDING", sampleEntry, key, iv);
SamplePojo decryptedObject = AESUtils.decryptAESObjectWithAlgorithm("AES/CBC/PKCS5PADDING", encryptedObj, key, iv);
```

### Files

``` java
File rawUnencryptedFile = new File("some-file.bin");
File encryptedFile = new File("output-encrypted-file");
SecretKey key = generateAESKey(AESKeyBits.KEY_256);
IvParameterSpec iv = generateIv();

// This encrypts the file and writes to the second file
AESUtils.encryptFileToAESWithAlgorithm("AES/CBC/PKCS5PADDING", rawUnencryptedFile, encryptedFile, key, iv);

// This reads and decrypts the file and writes to the second file
File decryptedFile = new File("decrypted-file.bin");
AESUtils.decryptAESFileWithAlgorithm("AES/CBC/PKCS5PADDING", encryptedFile, decryptedFile, key, iv);
```