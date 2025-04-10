## Connvert Object to string or bytes

``` java
SamplePojo sampleObject = new SamplePojo();

// Convert the object to its JSON or bytes representation
String pojoAsString = JsonUtils.convertToJSONString(sampleObject);
byte[] pojoAsBytes = JsonUtils.convertObjectToBytes(sampleObject);

// You can also offer fallback values for string
pojoAsString = JsonUtils.convertToJSONStringOrElse(sampleObject, pojoAsString);
```

<br>

## Convert String or bytes into object

``` java
// Convert it back to object
SamplePojo stringJsonAsObject = JsonUtils.parseJSON(pojoAsString, SamplePojo.class);
SamplePojo bytesAsObject = JsonUtils.parseByteArray(pojoAsBytes, SamplePojo.class);

// You can also offer a fallback value
stringJsonAsObject = JsonUtils.parseJSONOrElse(pojoAsString, SamplePojo.class, stringJsonAsObject);
```

<br>

## Convert objects into map

``` java
// Convert object to Map<String, Object>
Map<String, Object> objectMap = JsonUtils.convertJSONToMap(pojoAsString);

Map<String, Object> pojoMap = JsonUtils.convertObjectToMap(sampleObject);
```

<br>

## Read values from a JSON string

``` java
// This reads the whole json into a JsonNode, like .readTree()
JsonNode jsonTree = JsonUtils.readJSON(pojoAsString);

// You can also cast it automatically to an ArrayNode if you know that the string contains an array
List<SamplePojo> inputList = List.of(new SamplePojo());
String jsonArrayString = JsonUtils.convertToJSONString(inputList);
ArrayNode jsonTree = JsonUtils.readJSONArray(jsonArrayString);
```

<br>

## Deep copy objects

``` java
// You can also clone objects using jackson
SamplePojo pojoDeepCopy = JsonUtils.deepCopy(sampleObject);
```

<br>

## Get or update the ObjectMapper instance

You can get or replace the ObjectMapper instance for the class. If you are going to use it for many operations, make sure that config changes you make to it won't affect the parsing of the JsonUtils class.

``` java
// Getter
ObjectMapper objectMapper = JsonUtils.getObjectMapperInstance();

// Setter
JsonUtils.setObjectMapperInstance(objectMapper);