## Stream
Stream API - это новый способ взаимодействия с данными, представляя их в виде потока данных.  

## Создание стримов
## Создание стримов из примитивов.  
Примитивы не являются объектами и не могут использоваться в дженериках стримов. Поэтому для них созданы специальные фабричные методы:  
```java
        IntStream intStream = IntStream.of(1, 2, 3, 4, 5);
        DoubleStream doubleStream = DoubleStream.of(1.2, 3.8, 5.7);
        LongStream longStream = LongStream.of(1, 2, 3, 4);
```
При создании стрима можно задавать диапозон значений, который он будет содержать:  
```java
        IntStream intStream = IntStream.range(1, 10); // от 1 до 9
        LongStream longStream = LongStream.range(1, 10); // от 1 до 9

        IntStream intStream = IntStream.rangeClosed(1, 10); // от 1 до 10
        LongStream longStream = LongStream.rangeClosed(1, 10); // от 1 до 10
```
### Преобразование примитивных стримов
IntStream можно преобразовать в LongStream или в DoubleStream.  
LongStream только в DoubleStream.  
DoubleStream преобразовать нельзя:  
```java
        DoubleStream stream = IntStream.range(1, 10)
                .asLongStream()
                .asDoubleStream();
```
Примитивные стримы можно преобразовать в массивы примитивных типов:  
```java
        int[] ints = IntStream.of(1, 2).toArray();
        double[] doubles = DoubleStream.of(1, 2).toArray();
        long[] longs = LongStream.of(1, 2).toArray();
```
### Терминальные операции
Терминальные операции закрывают использование стрима.  

**Sum (получить сумму)**
```java
        int intSum = IntStream.of(1, 2, 3).sum(); // 6
        double doubleSum = DoubleStream.of(1.3, 4.7, 8.2).sum(); // 14.2
        long longSum = LongStream.of(1, 2, 3).sum(); // 6
```
**Average (получить среднее)**  
При получении среднего значения, метод `average()` возвращает тип OptionalDouble, обертку над double.  
```java
        OptionalDouble intAverage = IntStream.of(1, 2, 3).average(); // 2.0
        OptionalDouble doubleAverage = DoubleStream.of(1.3, 4.7, 8.2).average(); // 4.7
        OptionalDouble LongAverage = LongStream.of(1, 2, 5).average(); // 2.6
```
**Count (получить размер)**  
```java
        long intCount = IntStream.of(1, 2, 3).count(); // 3
        long doubleCount = DoubleStream.of(1.3, 4.7).count(); // 2
        long longCount = LongStream.of(1, 2, 3, 4, 5).count(); // 5
```
**forEach (цикл по элементам стрима)**
```java
        IntStream.of(5, 6, 7)
                .filter(i -> i > 5)
                .forEach(e -> System.out.println(e)); // 6, 7
```