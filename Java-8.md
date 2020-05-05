# Contents
+ [Lambda](#Lambda)
+ [Stream](#Stream)
  + [Создание стримов](#Создание-стримов)
  + [Создание стримов из примитивов](#Создание-стримов-из-примитивов)
    + [Преобразование примитивных стримов](#Преобразование-примитивных-стримов)
  + [Методы работы со стримами](#Методы-работы-со-стримами)
    + [Конвейерные операции](#Конвейерные-операции)
      + [skip](#skip)
      + [limit](#limit)
      + [distinct](#distinct)
      + [map](#map)
      + [sorted](#sorted)
      + [filter](#filter)
    + [Терминальные операции](#Терминальные-операции)
      + [count](#count)
      + [anyMatch](#anyMatch)
      + [noneMatch](#noneMatch)
      + [allMatch](#allMatch)
      + [findAny](#findAny)
      + [findFirst](#findFirst)
      + [forEach](#forEach)
      + [collect](#collect)
      + [sum](#sum)
      + [average](#average)
      + [orElse](#orElse)
+ [Sources](#Sources)  

# Lambda
**Лямбда-выражение** - это набор инструкций, более удобная замена анонимным классам. Лямбда-выражение не выполняется само по себе, а реализует абстрактный метод, определенный в **функциональном интерфейсе**.  
В лямбда-выражениях используется лямбда-оператор `->`, левая часть лямбда-выражения определяет параметры ввода (метода), а правая часть содержит набор инструкций (тело). Например -  `x -> x * 5`.  

Мы можем использовать поля на уровне класса в теле лямбда-выражений. Но для использования локальных переменных на уровне метода в теле лямбда-выражений, как и в обычных анонимных классах, мы должны финализировать такие переменные ключевым словом `final`. В Java 8 стало необязательно использование ключевого слова `final` в таких случаях, но при попытке изменение переменной - будет выведена ошибка.  

Рассмотрим следующий пример, в котором будет показано, в каких случаях можно использовать лямбда-выражение:
```java
/**
 * Данный интерфейс является функциональным
 * и описывает только один метод - 
 * выполнение работы сотрудника
 */
interface Employee {
    void work();
}

/**
 * Перечень конкретных Сотрудников.
 */
class Developer implements Employee {
    @Override
    public void work() {
        System.out.println("Developers writes code");
    }
}

class Analyst implements Employee {
    @Override
    public void work() {
        System.out.println("Analyst creates tasks");
    }
}

/**
 * Класс Company реализует Компанию.
 * Содержит коллекцию Сотрудников и методы для
 * работы с ними.
 * Реализация класс схожа с паттерном Composite.
 */
class Company {
    private List<Employee> employees = new ArrayList<>();

    public void addEmployee(Employee employee) {
        employees.add(employee);
    }

    // Вызываем метод work() у каждого Сотрудника из коллекции
    public void startWork() {
        System.out.println("Разработка проекта началась");

        for (Employee employee : employees) {
            employee.work();
        }
    }
}

/**
 * Клиентский код
 */
public class LambdaApplication {
    public static void main(String[] args) {
        Company company = new Company();
        Employee developer = new Developer();
        Employee analyst = new Analyst();

        company.addEmployee(developer);
        company.addEmployee(analyst);

        company.startWork();
    }
}

// Output:
//        Разработка проекта началась
//        Developers writes code
//        Analyst creates tasks
```

А теперь представим, что нам нужно добавить еще одного сотрудника. Если действовать по аналогии с выше приведенном кодом, то нам пришлось бы создать новый класс, создать экземпляр этого класса и передать его в метод `addEmployee()`.  
Для того, что бы упростить эту процедуру создания нового класса, мы можем воспользоваться анонимным классом:  
```java
        company.addEmployee(new Employee() {
            @Override
            public void work() {
                System.out.println("QA Engineer tests code");
            }
        });
```
У анонимного класса не указан тип или имя экземпляра, потому что он не будет использоваться где то еще. Вместо этого указывается только имя интерфейса (в данном случае `Employee`), который будет реализован этим анонимным классом.  
Но мы не просто создаем класс, мы создаем объект этого анонимного класса, поэтому в конце имени интерфейса должны быть круглые скобки (в данном случае - `Employee()`), которые говорят о вызове конструктора.  
Затем идет описание структуры нашего анонимного класса. Т.к. мы заявили, что данный анонимный класс реализует интерфейс, в структуре будет описана реализация методов данного интерфейса.  

Но конструкция абстрактного класса все равно является достаточно громоздкой, давайте попробуем это исправить.  
Особенность нашего интерфейса `Employee` в том, что у него есть только один единственный метод, а это значит, когда мы хотим этот метод реализовать, нет необходимости указывать имя этого метода. Такие интерфейсы называют функциональными.  
**Функциональные интерфейсы** - это интерфейсы, которые имеют ровно один абстрактный метод. В Java 8 такие интерфейсы помечаются одноименной аннотацией `@FunctionalInterface`, если такая аннотация установлена, компилятор будет выкидывать ошибку при попытке добавить еще один метод в интерфейс.  
Если в качестве параметра нашего метода `addEmployee()` выступает функциональный интерфейс, то запись можно сократить:  
1. Нет необходимости в явном указании интерфейса `Employee`, т.к. компилятор сам может узнать, какой параметр должен быть подставлен для метода `addEmployee()`;  
2. Поскольку интерфейс является функциональным и состоит из одного единственного метода, то нет необходимости указывать имя метода, и так понятно, что речь идет только о нем;  
3. Тип возвращаемого значения и модификатор доступа можно опустить по той же причине, что метод только один;  

Для того, что бы разделить набор параметров, которые указываются в круглых скобках и тело самого метода, применяется специальный символ `->`, после чего идет тело метода. Вся получившиеся конструкция и называется **лямбда-выражением**:  
```java
        company.addEmployee(() -> {
            System.out.println("QA Engineer tests code");
        });
```

4. Если в нашем методе, которые используется в лямбда-выражении, были бы какие то параметры, то тип этих параметров можно было бы не писать, т.к. компилятор узнал бы их аналогично имени метода в интерфейсе;  
5. Круглые скобки указываются только тогда, когда параметры отсутствуют или их больше одного, при наличии одного параметра в методе круглые скобки можно опустить;  
6. Если тело метода состоит из единственного оператора (строки), то фигурные скобки также можно опустить;  
7. Если метод имеет какое-то возвращающее значение и состоит из одного оператора, то ключевое слово `return` можно опустить.  

Теперь применим всю полученную информацию к нашему лямбда-выражению и получим финальный результат:  
```java
        company.addEmployee(() -> System.out.println("QA Engineer tests code"));
```
Таким образом, мы получили полностью рабочий, легко читаемый и компактный код.  

# Stream
Java Stream API - это новый способ взаимодействия с данными, представляя их в виде потока данных.  

## Создание стримов
`collection.stream()` - создание стрима из коллекции:
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        Stream<Integer> stream = list.stream();
```
`Stream.of()` - создание стрима из значений или объектов:  
```java
        Stream<Integer> integerStream = Stream.of(1, 2, 3, 4, 5);
```
`Arrays.stream()` - создание стрима из массива:  
```java
        String[] array = {"One", "Two", "Three"};
        Stream<String> stream = Arrays.stream(array);
```
`Files.lines()` - создание стрима из файла (каждая строка в файле будет считаться отдельным элементом стрима):
```java
        Stream<String> lines = Files.lines(Paths.get("test.txt"));
```
`Stream.builder()` - создание стрима с помощью билдера:  
```java
        Stream<String> builder = Stream.<String>builder()
                .add("One")
                .add("Two")
                .build();
```
## Создание стримов из примитивов  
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

## Методы работы со стримами
Stream API предлагает два вида методов:  
1. Конвейерные — возвращают другой stream, то есть работают как builder;  
2. Терминальные — возвращают другой объект, такой как коллекция, примитивы, объекты, Optional и т.д. Такие методы "закрывают" использование стрима.  

### Конвейерные операции
### skip
`skip()` - позволяет пропустить N первых элементов:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.stream()
                .skip(3)
                .forEach(e -> System.out.println(e));  // 4, 5
```
### limit
`limit()` - позволяет ограничить выборку определенным количеством первых элементов:
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.stream()
                .limit(3)
                .forEach((e) -> System.out.println(e)); // 1, 2, 3
```
### distinct
`distinct()` - Возвращает стрим без дубликатов:  
```java
        List<Integer> list = Arrays.asList(1, 1, 1, 2, 3);
        list.stream()
                .distinct()
                .forEach(e -> System.out.println(e)); // 1, 2, 3
```
### map
`map()` - метод, который принимает лямбда-выражение известное как функция (Function) и преобразует каждый элемент стрима:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.stream()
                .map(e -> e * 2)
                .forEach(e -> System.out.println(e)); // 2, 4, 6, 8, 10
```
### sorted
`sorted()` - позволяет сортировать значения либо в натуральном порядке, либо задавая Comparator*:  
```java
        List<Integer> list = Arrays.asList(4, 5, 3, 1, 2);
        list.stream()
                .sorted()
                .forEach((e) -> System.out.println(e)); // 1, 2, 3, 4, 5
```
### filter
`filter()` - это метод, который позволяет фильтровать данные по каком-либо значению, в качестве аргумента он принимает лямбда-выражение, известное как Предикат.   

Вывести список четных чисел коллекции:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.stream()
                .filter(integer -> integer % 2 == 0)
                .forEach(integer -> System.out.println(integer)); // 2, 4
```
К стриму может быть применено несколько фильтров одновременно:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.stream()
                .filter(integer -> integer % 2 == 0)
                .filter(integer -> integer != 2)
                .forEach(integer -> System.out.println(integer)); // 4
```

### Терминальные операции
### count
`count()` - возвращает количество элементов в стриме:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        long count = list.stream()
                .count();
        System.out.println(count); // 5
```
### anyMatch
`anyMatch()` - этот метод принимает Предикат и возвращает true, если условие выполняется хотя бы для одного элемента:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3);

        boolean b = list.stream()
                .anyMatch(e -> e % 2 == 0);
        System.out.println(b); // true
```
### noneMatch
`noneMatch()` - этот метод принимает Предикат и возвращает true, если условие не выполняется ни для одного элемента:  
```java
        List<Integer> list = Arrays.asList(1, 3, 5);

        boolean b = list.stream()
                .noneMatch((e) -> e % 2 == 0);
        System.out.println(b); // true
```
### allMatch
`allMatch()` - этот метод принимает Предикат и возвращает true, если условие выполняется для всех элементов:  
```java
        List<Integer> list = Arrays.asList(2, 4, 6);

        boolean b = list.stream()
                .allMatch((e) -> e % 2 == 0);
        System.out.println(b); // true
```
### findAny
`findAny()` - возвращает первый попавшийся элемент из стрима, в виде обертки Optional.  
Но если использовать метод `orElse()`, возвращенный элемент будет того же типа, что и коллекция:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        Integer integer = list.stream()
                .findAny()
                .orElse(0);
        System.out.println(integer); // 1
```
### findFirst
`findFirst()` - возвращает первый элемент из стрима, в виде обертки Optional.  
Но если использовать метод orElse(), возвращенный элемент будет того же типа, что и коллекция:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        Integer integer = list.stream()
                .filter((e) -> e > 3)
                .findFirst()
                .orElse(0);
        System.out.println(integer); // 4
```
### forEach
`forEach()` - терминальный метод, который предназначен для перебора коллекции и выполнения определенного действия над наждым элементом.  
Перебор коллекции типа List:
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.forEach(number -> System.out.println(number)); // 1, 2, 3, 4, 5
```
Перебор коллекции типа Set:
```java
        Set<Integer> set = new HashSet<>(Arrays.asList(1, 1, 2, 3, 4));
        set.forEach(number -> System.out.println(number)); // 1, 2, 3, 4
```
Перебор коллекции типа Map:
```java
        Map<Integer, String> map = new HashMap<Integer, String>() {{
            put(1, "John");
            put(2, "Paul");
            put(3, "Sarah");
        }};
        map.forEach((key, value) -> System.out.println("id: " + key + ", value: " + value)); // id: 1, value: John, etc.
```

Так как метод `forEach()` принимает в качестве аргумента лямбда-выражение, мы можем задавать разные дополнительные условия:  
```java
        List<Integer> list = Arrays.asList(100, 200, 300);
        list.forEach(number -> {
            if (number > 150) {
                System.out.println(number); // 200, 300
            }
        });
```
### collect
`collect()` - это метод, позволяющий приминимать лямбда-выражения известное как коллектор (Collector)*, которое собирает данные в необходимую структуру данных. В Java 8 уже существует класс Collectors с необходимыми нам методами, например:    

`Collectors.toList()` - вернет нам ArrayList:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        List<Integer> collect = list.stream()
                .filter((e) -> e % 2 == 0)
                .collect(Collectors.toList());
        System.out.println(collect); // [2, 4]
```
`Collectors.toSet()` - вернет нам HashSet:
```java
        List<Integer> list = Arrays.asList(1, 1, 1, 2, 3);

        Set<Integer> collect = list.stream()
                .collect(Collectors.toSet());
        System.out.println(collect); // 1, 2, 3
```
`Collectors.toCollection()` - принимает лямбда-выражение типа поставщик (Supplier), которое должно вернуть коллекцию, в которую мы хотим сохранить данные. В данном случае возвращается коллекция типа LinkedList:  
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        LinkedList<Integer> collect = list.stream()
                .collect(Collectors.toCollection(() -> new LinkedList<>()));
        System.out.println(collect); // 1, 2, 3, 4, 5
```
### sum
`sum()` - терминальная операция для примитивных стримов, которая возвращает сумму всех элементов стрима:  
```java
        int intSum = IntStream.of(1, 2, 3).sum(); // 6
        double doubleSum = DoubleStream.of(1.3, 4.7, 8.2).sum(); // 14.2
        long longSum = LongStream.of(1, 2, 3).sum(); // 6
```
### average
`average()` - терминальная операция для примитивных стримов, которая возвращает среднее значение из всех элементов стрима. Этот метод возвращает тип OptionalDouble, обертку над double:  
```java
        OptionalDouble intAverage = IntStream.of(1, 2, 3).average(); // 2.0
        OptionalDouble doubleAverage = DoubleStream.of(1.3, 4.7, 8.2).average(); // 4.7
        OptionalDouble LongAverage = LongStream.of(1, 2, 5).average(); // 2.6
```

### orElse
`orElse()` - возвращает значение по дефолту.  
Например, если коллекция пуста - возвращаем 0:  
```java
        List<Integer> list = Arrays.asList(); // пустая коллекция

        Integer integer = list.stream()
                .findFirst()
                .orElse(0);
        System.out.println(integer); // 0
```

# Sources
1. [YouTube. Лямбда-выражения в Java 8](https://www.youtube.com/watch?v=DNC6Lknn2AE)  
2. [Metanit. Лямбда-выражения](https://metanit.com/java/tutorial/9.1.php)





