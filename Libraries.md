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