### Jackson operations without the need of exception handling

``` java
SamplePojo sampleObject = new SamplePojo();

// Convert the object to its JSON representation
String pojoAsString = JsonUtils.convertToJSONString(sampleObject);
byte[] pojoAsBytes = JsonUtils.convertObjectToBytes(sampleObject);

// Convert it back to object
SamplePojo stringJsonAsObject = JsonUtils.parseJSON(pojoAsString, SamplePojo.class);
SamplePojo bytesAsObject = JsonUtils.parseByteArray(pojoAsBytes, SamplePojo.class);

// Convert object to Map<String, Object>
Map<String, Object> objectMap = JsonUtils.convertJSONToMap(pojoAsString);

Map<String, Object> pojoMap = JsonUtils.convertObjectToMap(sampleObject);

// There are wrapper methods for ObjectMapper as well

// This reads the whole json into a JsonNode, like .readTree()
JsonNode jsonTree = JsonUtils.readJSON(pojoAsString);

// You can also clone objects using jackson
SamplePojo pojoDeepCopy = JsonUtils.deepCopy(sampleObject);
```