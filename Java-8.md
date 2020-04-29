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