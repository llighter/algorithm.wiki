> [Java Regex - Java Regular Expressions][1]

> [A Guide To Java Regular Expressions API][2] by Baeldung

> [Class Pattern][3] Oracle Docs

> [Class Matcher][4] Oracle Docs

Java regex는 공식 자바 API다.

* 위치 : `java.util.regex`

### Regular Expressions

택스트를 정규표현식을 통해 매칭한 결과는 둘 중 하나이다:
* A `true / false` specifying if the regular expression matched the text.
* A set of matches - one match for every occurrence of the regular expression found in the text.

### Java Regex Core Classes

Java regex API는 2개의 코어 클래스로 구성되어 있다:
* `Pattern` (`java.util.regex.Pattern`)
   * The `Pattern` class is used to create patterns (regular expressions). 
   * A pattern is precompiled regular expression in object form (as a Pattern instance), 
   * It's capable of matching itself against a text.
* `Matcher` (`java.util.regex.Matcher`)
   * The `Matcher` class is used to match a given regular expression (`Pattern` instance) against **a text multiple times**.
   * The `Matcher` will tell you where in the text (character index) it found the occurrences.
   * You can obtain a `Matcher` instance from a `Pattern` instance.



[1]: http://tutorials.jenkov.com/java-regex/index.html
[2]: https://www.baeldung.com/regular-expressions-java
[3]: https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html
[4]: https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html