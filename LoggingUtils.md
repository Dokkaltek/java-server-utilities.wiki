## Log forgery attack prevention

You can use the encodeForLog method to prevent [log forgery attacks](https://owasp.org/www-community/attacks/Log_Injection) on your logging.

``` java
log.info(LoggingUtils.encodeForLog("Some log"));
log.info(LoggingUtils.encodeForLog(new SamplePojo()));

// This would output "\nINFO: forged log" in the log, instead of adding a new line.
log.info(LoggingUtils.encodeForLog("\nINFO: forged log"));
```

<br>

## Field masking

You can mask field values on logs in different ways.

### Whole field masking

``` java
// This would output "username: guybrush, password: *****"
log.info(LoggingUtils.maskField("username: guybrush, password: secret-password", "password"));

// This would output "username=guybrush, password=*****"
log.info(LoggingUtils.maskField("username=guybrush, password=secret-password", "password"));
```

### Range field masking

This masks only a subset of the field

``` java
// This would output "username: guybrush, password: ******-password"
log.info(LoggingUtils.maskFieldRange("username: guybrush, password: secret-password", "password", 0, 7));
```

### Mask until a character

This masks up to a character in the field value, like '@', which can be useful for emails.

``` java
// This would output "email: ********@threepwood.com"
log.info(LoggingUtils.maskFieldUntilChar("email: guybrush@threepwood.com", '@', "email"));

// This would output "tags=****#tag, password = test"
log.info(LoggingUtils.maskFieldUntilChar("tags=some#tag, password = test", '#', "tags"));
```

### Mask up to a character and with range

This masks up to a character, and then a range after the character.

``` java
// This would output "email: ********@******wood.com"
log.info(LoggingUtils.maskFieldUntilCharWithRange("email: guybrush@threepwood.com", '@', 0, 6, "email"));
```