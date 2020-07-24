## Apache StringUtils
Данная библиотека помогает в работе над строками.  
Все методы имеют имеют проверку на null.  
### Dependencies
Maven
```xml
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.8</version>
        </dependency>
```
### Checking for Empty and Blank
С помощью методов `isEmpty` и `isNotEmpty`, а также методов, которые принимают последовательность строк - `isAllEmpty`, `isAnyEmpty` и `isNoneEmpty`, можно проверить строку на null. Данные методы вернут true, если переданная строка равна null или не содержит символов.
```java
StringUtils.isEmpty("") // true

StringUtils.isAllEmpty(null, "") // true
StringUtils.isAnyEmpty("hello", "") // true

StringUtils.isNotEmpty("hello") // true
StringUtils.isNoneEmpty("hello", "country") // true
```

Методы `isBlank` и `isNotBlank` проверяют, содержит ли переданная строка пустое значение:  
```java
StringUtils.isBlank("  ") // true
StringUtils.isNotBlank("hello") // true
```

### Equals
Методы `equals` и `equalsAny` сранивают одну строку с другой (или с набором строк):
```java
StringUtils.equals("Cosmos", "Cosmos") // true
StringUtils.equalsAny("Cosmos", "Cosmos", "Space") // true

StringUtils.equalsIgnoreCase("Cosmos", "COSMOS") // true
StringUtils.equalsAnyIgnoreCase("Cosmos", "COSMOS", "SPACE") // true
```

### Contains
Методы `contains`, `containsAny` и `containsNone` проверяют, содержит ли строка какой-либо символ или подстроку из переданного набора:  
```java
String cosmos = "cosmos.com";

StringUtils.contains(cosmos, "c") // true
StringUtils.containsAny(cosmos, "c", "s", "h") // true
StringUtils.containsNone(cosmos, "h") // true

StringUtils.containsIgnoreCase(cosmos, "COSMOS")  // true
```

### Case Changing
С помощью методов `upperCase`, `lowerCase`, `swapCase`, `capitalize` и `uncapitalize` можно менять регистр переданной строки:  
```java
StringUtils.upperCase("cosmos")  // COSMOS
StringUtils.lowerCase("COSMOS")  // cosmos
StringUtils.swapCase("cosmos.COM") // COSMOS.com
StringUtils.capitalize("cosmos") // Cosmos
StringUtils.uncapitalize("Cosmos") // cosmos
```

### Checking case
С помощью методов `isAllLowerCase`, `isAllUpperCase` и `isMixedCase` можно проверить регистр переданной строки:  
```java
StringUtils.isAllLowerCase("city") // true
StringUtils.isAllUpperCase("CITY") // true
StringUtils.isMixedCase("City") // true
```

### Appending and Prepending
Метод `appendIfMissing` добавляет суффикс, если строка не заканчивается одним из переданных суффиксов.  
Аналогично, метод `prependIfMissing` доавляет префикс к началу заданной строки.  
```java
StringUtils.appendIfMissing("cosmos.com", ".com")  // cosmos.com
StringUtils.prependIfMissing("cosmos.com", "www.") // www.cosmos.com

StringUtils.appendIfMissingIgnoreCase("cosmos.COM", ".com") // cosmos.COM
StringUtils.prependIfMissingIgnoreCase(WWW.cosmos, "www.") //  WWW.cosmos.com
```



### Reverse
Метод `reverse` определяет обртный порядок символов в строке:  
```java
 StringUtils.reverse("dell") // lled
```
Метод `reverseDelimited` меняет порядок групп строк по указанному разделителю: 
```java
StringUtils.reverseDelimited("www.dell.com", '.') //  com.dell.www
```

### Count Matches
Метод `countMatches` подсчитывает, сколько раз символ или подстрока встречаются в переданной строке:  
```java
StringUtils.countMatches("cosmos.com", "os") // 2
```

### Rotate
Метод `rotate` сдвигает символы переданной строки на указанную позицию вправо:  
```java
StringUtils.rotate("abc", 1) // // cab
```

### Difference
Метод `difference` сравнивает две строки и возвращает остаток второй строки, начиная с позиции, где она отличается от первой:  
```java
StringUtils.difference("This color is white", "This color is orange")  // orange
```

### Stripping and Trimming
Метод `trim` удаляет из начала и конца строки лишнии пробелы и управляющии символы.  
Данный метод делегирует функцию `trim()` в String и добавляет обработку на null.  
```java
StringUtils.trim("\n Cosmos ") // Cosmos
```
Метод `strip` удаляет указанный символ из начала и конца строки:  
```java
 StringUtils.strip("+++Cosmos+++", "+") // Cosmos
```

## Apache CollectionUtils

### Dependencies

Maven  
```xml
    <dependency>
      <groupId>org.apache.commons</groupId>
      <artifactId>commons-collections4</artifactId>
      <version>4.1</version>
    </dependency>
```
### Checking for Non-Empty
С помощью методов `CollectionUtils.isEmpty()` и `CollectionUtils.isNotEmpty()` можно проверять коллекцию на **null**:  
```java
        CollectionUtils.isEmpty(Arrays.asList()); // true
        CollectionUtils.isNotEmpty(Arrays.asList("Hello")); // true
```
### Checking Equals
Метод `CollectionUtils.isEqualCollection()` сравнивает две коллекции по размеру, а затем по содержимому:  
```java
        List<String> stringListOne = Arrays.asList("Mazda", "BMW");
        List<String> stringListTwo = Arrays.asList("BMW", "Mazda");

        CollectionUtils.isEqualCollection(stringListOne, stringListTwo); // true
```
### Adding Only Non-Null Elements
Метод `CollectionUtils.addIgnoreNull()` добавляет в коллекцию только ненулевые значения. Первый аргумент - сама коллекция, второй - объект для вставки:  
```java
        List<String> stringList = new ArrayList<>();
        CollectionUtils.addIgnoreNull(stringList, "hello");
        CollectionUtils.addIgnoreNull(stringList, null);
        System.out.println(stringList); // [hello]
```
### Collating Lists
Метод `CollectionUtils.collate()` объединяет две коллекции (без сортировки).  
С помощью дополнительного аргумента можно исключить наличие дубликатов.  
```java
        List<String> stringListOne = Arrays.asList("A", "B", "B");
        List<String> stringListTwo = Arrays.asList("D", "C");

        CollectionUtils.collate(stringListOne, stringListTwo); // [A, B, B, D, C]
        CollectionUtils.collate(stringListOne, stringListTwo, false); // [A, B, D, C]
```

### Checking Inclusion
Метод `CollectionUtils.isSubCollection()` проверяет, является ли содержимое первой коллекции - частью содержимого второй коллекции:  
```java
        List<Integer> intListOne = Arrays.asList(2, 1);
        List<Integer> intListTwo = Arrays.asList(1, 2, 3, 4, 5);

        CollectionUtils.isSubCollection(intListOne, intListTwo); // true
```

### Intersection of Collections
Метод `CollectionUtils.intersection()` объединяет две коллекции и содержит только те значения, которые встречаются в обоих коллекциях:  
```java
        List<Integer> intListOne = Arrays.asList(2, 1);
        List<Integer> intListTwo = Arrays.asList(1, 2, 3, 4, 5);

        CollectionUtils.intersection(intListOne, intListTwo); // [1, 2]
```

### Subtracting Collections
Метод `CollectionUtils.subtract` объединяет две коллекции и содержит только те значения, которые есть в первой коллекции, но нет во второй:  
```java
        List<Integer> intListOne = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> intListTwo = Arrays.asList(1, 2, 3);

        CollectionUtils.subtract(intListOne , intListTwo); // [4, 5]
```

### Union of Collections
Метод `CollectionUtils.union()` объединяет две коллекции, но будет при этом содержать только уникальные значения:  
```java
        List<Integer> intListOne = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> intListTwo = Arrays.asList(1, 2, 3);

        CollectionUtils.union(intListOne , intListTwo) // [1, 2, 3, 4, 5]
```