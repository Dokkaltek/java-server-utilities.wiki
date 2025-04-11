## Validate UUIDs

``` java
String uuidString = "eae584ae-6f61-46d9-a5ef-9c3ffc524cfb";

// Validates that a given string is a valid UUID
boolean isUUID = ValidationUtils.validateUUID(uuidString);

// Validates that a given string is a valid UUID, otherwise throws an exception
ValidationUtils.validateUUIDWithEx(uuidString);
```

<br>

## Validate JSON

``` java
String jsonString = "{}"

// Validates that a given string is a valid JSON
boolean isJSON = ValidationUtils.validateJSON(jsonString);

// Validates that a given string is a valid JSON, otherwise throws an exception
ValidationUtils.validateJSONWithEx(jsonString);
```

<br>

## Validate URI

``` java
String uri = "example.com"

// Validates that a given string is a valid URI
boolean isUri = ValidationUtils.validateUri(uri);

// Validates that a given string is a valid URI, otherwise throws an exception
ValidationUtils.validateUriWithEx(uri);
```

<br>

## Validate URL

``` java
String url = "https://example.com"

// Validates that a given string is a valid URL
boolean isUri = ValidationUtils.validateUrl(url);

// Validates that a given string is a valid URL, otherwise throws an exception
ValidationUtils.validateUrlWithEx(url);
```

<br>

## Validate date

``` java
String date = "2020-10-01";
String format = "yyyy-MM-dd";

// Validates that a given string is a valid date in the given format
boolean isValidDate = ValidationUtils.validateDateFormat(date, format);

// Validates that a given string is a valid date in the given format, otherwise throws an exception
ValidationUtils.validateDateFormatWithEx(url);
```

<br>

## Validate date

``` java
String date = "2020-10-01";
String format = "yyyy-MM-dd";

// Validates that a given string is a valid date in the given format
boolean isValidDate = ValidationUtils.validateDateFormat(date, format);

// Validates that a given string is a valid date in the given format, otherwise throws an exception
ValidationUtils.validateDateFormatWithEx(date, format);
```

<br>

## Validate email

``` java
String email = "guybrush@threepwood.com";

// Validates that a given string is a valid email
boolean isValidEmail = ValidationUtils.validateEmail(email);

// Validates that a given string is a valid email, otherwise throws an exception
ValidationUtils.validateEmailWithEx(email);
```

<br>

## Validate NIF

``` java
String nif = "12345678Z";

// Validates that a given string is a valid NIF
boolean isValidNif = ValidationUtils.validateNIF(nif);

// Validates that a given string is a valid NIF, otherwise throws an exception
ValidationUtils.validateNIFWithEx(nif);
```

<br>

## Validate NIE

``` java
String nie = "Y8237411K";

// Validates that a given string is a valid NIE
boolean isValidNif = ValidationUtils.validateNIE(nie);

// Validates that a given string is a valid NIE, otherwise throws an exception
ValidationUtils.validateNIEWithEx(nie);
```

<br>

## Validate DNI

``` java
String nif = "12345678Z";
String nie = "Y8237411K";

// Validates that a given string is a valid DNI (NIF or NIE)
boolean isValidNif = ValidationUtils.validateDNI(nif);

// Validates that a given string is a valid DNI (NIF or NIE), otherwise throws an exception
ValidationUtils.validateDNIWithEx(nie);
```