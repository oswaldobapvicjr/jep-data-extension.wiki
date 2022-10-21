## Average

Returns the average (arithmetic mean) of the elements inside the given array. It also accepts JSON arrays, Java Collections and valid string representations of JSON arrays, provided that the collection contains only number elements. 

```java
average("[2,3]") //result: 2.5
```

> **Note:** Also achievable using the alias: `avg`


## Count

Returns the number of elements inside the given array. It also accepts JSON arrays, Java Collections and valid string representations of JSON arrays. 

If a regular object (i.e., not a collection) is passed to the function, the result will always be 1 (one); if a null or empty object is passed to this function, the result will always be 0 (zero).

```java
count("[0,1,2]") //result: 3.0
```

> **Note:** Also achievable using the alias `length`.

## Max

Returns the largest value in the given array. It also accepts JSON arrays, Java Collections, and valid string representations of JSON arrays.

```java
max("[9,10,8]") //result: 10
```

> **Note:** Supported data types: numbers, dates and string representations of date in RFC-3339 format.

## Min

Returns the smallest value in the given array or set. It also accepts JSON arrays, Java Collections, and valid string representations of JSON arrays.

```java
min("[9,10,8]") //result: 8
```

> **Note:** Supported data types: numbers, dates and string representations of date in RFC-3339 format.
