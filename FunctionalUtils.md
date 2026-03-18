These utilities try to make some conditionals a bit more fluent, while also allowing you to chain them more easily.

The runner and supplier methods of this class return a **ReturnChain** object, which is a helper class that allows you to chain calls with conditions.

## If null

### Return value

``` java
SamplePojo input = new SamplePojo();

// You can return a value if the given param is null, which can be useful in getters
String name = FunctionalUtils.ifNullThenReturn(input.getName(), "fallbackName");

// It can also be useful on setters if mapping some values, so that we keep the current value it had
input.setName(FunctionalUtils.ifNullThenReturn("some-value-to-check", input.getName());
```

### Throw exception

``` java
// This way you can make sure that some value is not null before you continue
FunctionalUtils.ifNullThenThrow(someResult, new ResultNotFoundException());
```

### Run code

``` java
// Run some void method when the input is null
FunctionalUtils.ifNullThenRun(someResult, () -> auditEmptyResult());
```

### Supply a new value when null

``` java
// Supply a new value with a method when the input is null
List<String> newInput = FunctionalUtils.ifNullThenSupply(someResult, () -> List.of("fallback-result"));
```

### Apply a mapping operation

``` java
// Apply a any operation on a given input when the input is not null (up to 5 parameters)
String stringRepresentation = FunctionalUtils.ifNotNullThenApply(samplePojo, value -> value.toString()));
```

### Consume some input 

``` java
// Consume any value as far as the input is not null (up to 5 parameters)
FunctionalUtils.ifNotNullThenConsume(samplePojo, value -> System.out.println(value));
```

<br>

## If blank or null

### Return value

``` java
SamplePojo input = new SamplePojo();

// You can return a value if the given param is blank or null, which can be useful in getters
String name = FunctionalUtils.ifBlankOrNullThenReturn(input.getName(), "fallbackName");

// It can also be useful on setters if mapping some values, so that we keep the current value it had
input.setName(FunctionalUtils.ifBlankOrNullThenReturn("some-value-to-check", input.getName());
```

### Throw exception 

``` java
// This way you can make sure that some value is not blank or null before you continue
FunctionalUtils.ifBlankOrNullThenThrow(someString, new ResultNotFoundException());
```

### Run code

``` java
// Run some void method when the input is blank or null
FunctionalUtils.ifBlankOrNullThenRun(someString, () -> auditEmptyInput());
```

### Supply a new value

``` java
// Supply a new value with a method when the input is blank or null
List<String> newInput = FunctionalUtils.ifBlankOrNullThenSupply(someString, () -> List.of("new-supplied-value"));
```

### Apply a mapping operation

``` java
// Apply a mapping operation when the input is not blank or null
SamplePojo samplePojo = FunctionalUtils.ifNotBlankOrNullThenApply("someValue", value -> new SamplePojo(value)));
```

<br>

## If empty or null

### Return value

``` java
List<String> inputList = Collections.emptyList();

// You can return a different list if the input list is empty
List<String> values = FunctionalUtils.ifEmptyOrNullThenReturn(input, List.of("fallbackValue"));
```

### Throw exception 

``` java
// This way you can make sure that some collection is not null or empty before you continue
FunctionalUtils.ifEmptyOrNullThenThrow(inputList, new ResultNotFoundException());
```

### Run code

``` java
// Run some void method when the input is null or empty
FunctionalUtils.ifEmptyOrNullThenRun(inputList, () -> auditEmptyList());
```

### Supply a new value

``` java
// Supply a new value with a method when the input is empty or null
List<String> newInput = FunctionalUtils.ifEmptyOrNullThenSupply(inputList, () -> List.of("new-supplied-value"));
```

### Apply a mapping operation

``` java
// Apply a mapping operation when the input is not empty or null
int collectionSize = FunctionalUtils.ifNotBlankOrNullThenApply(List.of(samplePojo), value -> value.size()));
```

<br>

## If conditional

### Return value

``` java
// Return a value if the condition matches
FunctionalUtils.ifTrueThenReturn(input == null, "fallback-value");
FunctionalUtils.ifFalseThenReturn(input != null, "fallback-value");
```

### Throw exception

``` java
// Throw an exception if a condition matches
FunctionalUtils.ifTrueThenThrow(input == null, new ResultNotFoundException());
FunctionalUtils.ifFalseThenThrow(input != null, new ResultNotFoundException());
```

### Run code

``` java
// Run some void method when the condition matches
FunctionalUtils.ifTrueThenRun(input == null, () -> auditEmptyInput());
FunctionalUtils.ifFalseThenRun(input == null, () -> auditEmptyInput());
```

### Supply a new value

``` java
// Run some void method when the condition matches
List<String> newTrueInput = FunctionalUtils.ifTrueThenSupply(input == null, () -> List.of("new-supplied-value"));
List<String> newFalseInput = FunctionalUtils.ifFalseThenSupply(input == null, () -> List.of("new-supplied-value"));
```

### Apply a mapping operation

``` java
// Apply a any operation on a given input when the input is not null (up to 5 parameters)
String stringRepresentation = FunctionalUtils.ifTrueThenApply(samplePojo != null, value -> value.toString()));
stringRepresentation = FunctionalUtils.ifFalseThenApply(samplePojo == null, value -> value.toString()));
```

### Consume some input 

``` java
// Consume any value as far as the input is not null (up to 5 parameters)
FunctionalUtils.ifTrueThenConsume(samplePojo != null, value -> System.out.println(value));
FunctionalUtils.ifFalseThenConsume(samplePojo == null, value -> System.out.println(value));
```