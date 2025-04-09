## Generate placeholder text

``` java
// This generates a Lorem Ipsum type of placeholder text of the given length
String loremIpsum = GeneratorUtils.generatePlaceholderText(200);
```

<br>

## Generate random strings

You can generate random strings:

``` java
// Generates a random letters and numbers using Random.
String randomString = GeneratorUtils.generateRandomString(16);
```

You can also specify a String with the allowed characters:

``` java
String allowedChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ-_abcdefghijklmnopqrstuvwxyz0123456789";

// Generates a random letters and numbers using Random.
String randomString = GeneratorUtils.generateRandomString(16);
```

<br>

## Generate secure random strings

You can generate secure random strings to be used for seeds of something:

``` java
// Generates a random letters and numbers using SecureRandom.
// Can be useful when we need a random seed for something.
String secureRandomString = GeneratorUtils.generateSecureRandomString(16);
```

You can also specify the allowed characters:

``` java
String allowedChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ-_abcdefghijklmnopqrstuvwxyz0123456789";

// Generates a random letters and numbers using SecureRandom using a string with the allowed characters
String secureRandomString = GeneratorUtils.generateSecureRandomString(16, allowedChars);
```

<br>

## Generate random numbers

``` java
// Generates a random number between 0 and 100.
int randomNumber = GeneratorUtils.generateRandomInt(0, 100);
```

<br>

## Get a SecureRandom instance

``` java
// Get a strong instance of SecureRandom for your own operations without the need of handling errors
SecureRandom secureRandom = GeneratorUtils.getSecureRandomInstance();
```