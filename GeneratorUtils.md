### You can generate random strings and values

``` java
// This generates a Lorem Ipsum type of placeholder text of the
// given length
String loremIpsum = GeneratorUtils.generatePlaceholderText(200);

// Generates a random letters and numbers using SecureRandom.
// Can be useful when we need a random seed for something.
String secureRandomString = GeneratorUtils.generateSecureRandomString(16);

// Generates a random number between 0 an 100.
int randomNumber = GeneratorUtils.generateRandomInt(0, 100);
```