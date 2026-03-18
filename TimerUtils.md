# Simple benchmarking and timing

With this class you can calculate the time in milliseconds that a code block spent executing. It is not intended as a full-featured benchmarking class, but as a simple way of checking the time that code blocks take.

<br>

## Time Runnables and Suppliers

You can time code blocks using the time method.

``` java
// Runnable
long timeSpent = TimerUtils.time(() -> myCustomMethod());
System.out.println("The method took: " + timeSpent);

// Supplier
Duo<String,Long> timerResult = TimerUtils.time(() -> myCustomMethodWithReturnValue());
System.out.println("The result of the method was: " + timerResult.first());
System.out.println("The method took: " + timerResult.second());
```

You can do the same with a consumer to do something with the timer result:

``` java
// Runnable
TimerUtils.time(() -> myCustomMethod(), timer -> System.out.println("The method took: " + timer));

// Supplier
String result = TimerUtils.time(() -> myCustomMethodWithReturnValue(), timer -> System.out.println("The method took: " + timer));
System.out.println("The result of the method was: " + result);
```

<br>

## Time consumers

You can also time code blocks that use a consumer:

``` java
long timeSpent = TimerUtils.timeConsumer("test", (String input) -> doSomethingWithTestString(input));
System.out.println("The method took: " + timeSpent);
```

The method allows up to 5 parameters to be passed to the consumer, as well as passing a second consumer to do something with the time spent:

``` java
long timeSpent = TimerUtils.timeConsumer("test", "test2", (String input, String input2) -> doSomethingWithTestStrings(input, input2), 
  timer -> System.out.println("The method took: " + timer));
```

<br>

## Time functions

It's also possible to time functions that return a value:

``` java
Duo<String, Long> result = TimerUtils.timeFunction("test", (String input) -> doSomethingWithTestStringAndReturnValue(input));
System.out.println("The result of the method was: " + result.first());
System.out.println("The method took: " + result.second());
```

It also accepts up to 5 parameters and a consumer to do something with the time:

``` java
String result = TimerUtils.timeFunction("test", "test2", (String input, String input2) -> doSomethingWithTestStringAndReturnValue(input, input2), 
  timer -> System.out.println("The method took: " + timer));
System.out.println("The result of the method was: " + result);
```