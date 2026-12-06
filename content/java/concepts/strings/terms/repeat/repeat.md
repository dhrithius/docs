\---

Title: '.repeat()'

Description: 'Returns a new string composed of the original string repeated a specified number of times.'

Subjects:

&#x20; - 'Computer Science'

Tags:

&#x20; - 'Strings'

&#x20; - 'Methods'

CatalogContent:

&#x20; - 'learn-java'

&#x20; - 'paths/computer-science'

\---



The \*\*`.repeat()`\*\* method returns a new `String` consisting of the original string concatenated with itself a specified number of times.



\## Syntax



```pseudo

string.repeat(count)

```

\- `count`: A non-negative integer (`int`) specifying how many times to repeat the string.



\## Example



The following example demonstrates how to use `.repeat()` to repeat a string multiple times:



```java

public class Main {

&#x20; public static void main(String\[] args) {

&#x20;   String word = "Hi! ";

&#x20;   System.out.println(word.repeat(3));

&#x20; }

}

```

