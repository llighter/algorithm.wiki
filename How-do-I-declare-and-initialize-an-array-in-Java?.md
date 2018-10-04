> [How do I declare and initialize an array in Java?][1] stackoverflow


[1]: https://stackoverflow.com/questions/1200621/how-do-i-declare-and-initialize-an-array-in-java


``` java
// For primitive types:
int[] myIntArray = new int[3];
int[] myIntArray = {1,2,3};
int[] myIntArray = new int[]{1,2,3};

// For classes, for example String, it's the same:
String[] myStringArray = new String[3];
String[] myStringArray = {"a","b","c"};
String[] myStringArray = new String[]{"a","b","c"};

String[] myStringArray;
myStringArray = new String[]{"a","b","c"};
```