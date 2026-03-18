There are a few helper classes that aim to aid you acting as wrappers for other elements.

## Duo
This class acts as the Pair<> class in Spring, and holds 2 different objects of your choice. It can be useful when you need to return 2 objects from a method.

Unlike Spring Boot Pair class, you can add nulls to the Duo using Duo.ofNullable(), but by default it won't allow nulls if using Duo.of()

<br>

## Trio

Pretty much the same as Duo but for 3 objects instead of 2.

<br>

## Timer
This class aims to be used as a simple benchmarking object.
You can perform the following methods:

- `start()` -> Start the timer.
- `stop()` -> Stops the timer and returns the result.
- `get()` -> Returns the current result.
- `reset()` -> Resets the timer to be able to be used again.
- `suspend()` -> Pauses the timer if not paused already.
- `resume()` -> Continues the timer if it was paused.

<br>

## WrapperList

This is a wrapper over an ArrayList that has some syntax sugar methods, like:

- `first()` -> Obtains the first element.
- `last()` -> Obtains the last element.
- `lastIndex()` -> Obtains the index of the last element (same as list.length - 1)
- `addToHead(T)` -> Adds the element as the first of the list, and moves all other elements after.
- `removeFirst(T)` -> Removes the first element of the list.
- `removeLast(T)` -> Removes the last element of the list.
- `filter(Predicate)` -> Keeps the elements that match a predicate.
- `map(Function)` -> Uses an iterator to map the elements of the list.
- `reduce(BinaryOperator<T>)` -> Reduces the entries to one using the Streams API.

You also have a few constructors, but also convenience ones like:

- `WrapperList.of("some", "elements", "here")` -> Creates a WrapperList of the given elements. Similar to Java 11 List.of(), but it returns a mutable list here.
- `WrapperList.from(anotherList)` -> Returns a list of fixed size with the initial size of the old list.