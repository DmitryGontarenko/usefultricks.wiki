Generics (обобщения) - обобщения позволяют типам (классам и интерфейсам) быть параметрами при определении класов, интерфейсов и методов. Передача разных параметров дает нам возможность повторно использовать один и тот же код.  
Еще одно преимущеста обобщений в том, что они позволяют предотвращать ошибки времени выполнения (runtime) при приобразовании типов, переводя такие ошибки в ошибки компиляции (compile exception). Это намного упрощает поиск ошибок и делает код безопаснее.  

Рассмотрми небольшой пример:  
```java
public class GenericsApplication {
    public static void main(String[] args) {
        GenericTest<String> t1 = new GenericTest<>("Paul");
        GenericTest<Integer> t2 = new GenericTest<>(17);

        t1.display(); // Paul
        t2.display(); // 17
    }
}

class GenericTest<T> {
    private T obj;

    /**
     * Пример обобщенного типа в качестве возвращаемого значения
     */
    public T getObj() {
        return obj;
    }

    public GenericTest(T obj) {
        this.obj = obj;
    }

    void display() {
        System.out.println(obj);
    }
}
```
При создании экземпляра мы параметризировали класс типами `String` и `Integer`.  
Таким образом, если мы захотим присвоить одну переменную другой - это приведет к ошибки компиляции:  
```java
        t1 = t2; // Incompatible types. Required: String, Found: Integer
```
А если не использовать обобщения при создании экземпляров или заменить тип `T` на тип `Object`, то такой код не вызовет ошибок компиляции, но при запуске программы вызовет ошибку времени выполнения:
```java
        GenericTest t1 = new GenericTest("Paul");
        GenericTest t2 = new GenericTest(17);

        t1 = t2;
        String text = (String) t1.obj; // ClassCastException: java.lang.Integer cannot be cast to java.lang.String
```  

### Multiple Type Parameters
Generic-класс может иметь несколько параметров типа.  
Например, создадим класс, который будет хранить пару ключ-значение:  
```java
public class GenericsApplication {
    public static void main(String[] args) {
        Pair<String, Integer> pair1 = new Pair<>("Sarah", 18);
        Pair<String, String> pair2 = new Pair<>("Russia", "st. Petersburg");

        System.out.println("Name: " + pair1.getKey() + ", age: " + pair1.getValue()); 
        // Name: Sarah, age: 18
        System.out.println("Country: " + pair2.getKey() + ", city: " + pair2.getValue()); 
        // Country: Russia, city: st. Petersburg
    }
}

class Pair<K, V> {
    private K key;
    private V value;

    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() {
        return key;
    }

    public V getValue() {
        return value;
    }
}
```

## Generic methods
Обобщенные методы - это методы, которые могут использовать свои собственные параметры типа. Область действия таких параметров будет ограничена методом, в котором они объявлены.  
Параметры указываются внутри угловых скобок, перед типом возвращаемого значения, например:  
`public static <V> int method(V value);`  

Рассмотрим на примере:  
```java
public class GenericsApp {
    public static void main(String[] args) {
        Pair<Integer, String> p1 = new Pair<>(1, "Sarah");
        Pair<Integer, String> p2 = new Pair<>(1, "Sarah");

        boolean result = Service.compare(p1, p2);
        System.out.println(result); // true
    }
}

@AllArgsConstructor
class Pait<K, V> {
    private K key;
    private V value;
}

class Service {
    public static <K, V> boolean compare(Pair<K, V> p1, Pair<K, V> p2) {
        return p1.getKey().equals(p2.getKey()) &&
               p2.getValue().equals(p2.getValue());
    }
}
```
Полный синтаксис для вызова метода будет с использованием ковычек перед именем самого метода, но этого указывать не обязательно:  
```java
boolean result2 = Service.<Integer, String>compare(p1, p2);
```

## Generics extends
Все Generics в коде существуют только в момент компиляции, а в момент выполнения (запуска программы) заменяются на тип `Object`. Тем самым Generic работают и помогают в поиске ошибок именно в моменте компиляции.   
Исходя из этого, мы не можем вызвать у Обобщенного типа какой-либо кастомный метод (кроме методов самого класса Object).  

Рассмотрим на примере - мы написали обобщенный класс и хотим вызвать в цикле метод из этого класса:  
```java
class Service<T> {
    T[] array;

    void display() {
        for (T temp : array) {
            temp.someMethod(); // Error: Cannot resolve method 'someMethod()'
        }
    }
}
```
В таком случае мы получим ошибку компиляции, т.к. у класса Object отсутствует такой метод.  

На помощью нам придет возможность наследования в Generics - `<T extends Class>`.  
Рассмотрим готовый пример с использованием наследования:  
```java
/**
 * Клиентский код
 */
public class GenericsApplication {
    public static void main(String[] args) {
        Backend[] backends = {
                new Backend("Java"),
                new Backend("Python")
        };
        Service<Developer> service = new Service<>(backends);
        service.display(); // Developer writes Java code
                           // Developer writes Python code
    }
}

interface Developer {
    void write();
}

@AllArgsConstructor
class Backend implements Developer  {
    private String language;

    @Override
    public void write() {
        System.out.println("Developer writes " + language + " code");
    }
}

@AllArgsConstructor
class Service<T extends Developer> {
    private T[] array;

    void display() {
        for (T temp : array) {
            temp.write();
        }
    }
}
```
В данном случае мы указали, что обобщенный тип `T` наследуется от типа `Developer` и может вызывать его методы.  

### Multiple extends
В Generics есть возможность наследоваться сразу от нескольких классов или интерфейсов.  
Рассмотрим синтаксис:    
```java
class A { /* ... */  }
interface B { /* ... */ }
interface C { /* ... */ }

class D <T extends A & B & C> { /* ... */ }
class F <T extends A & B, U extends C> { /* ... */ }
```
Наследование нескольких классов или интерйесов для одного параметра осуществляется с помощью символа `&`.  
Если же нужно указать несколько параметров, используется запятая.  
**ВАЖНО!** При множественном наследовании первым должен стоять класс (если он пристутствует), а затем уже интерфесы. Иначе будет получена ошибка компиляции.  

### The Diamond
The Diamond (или ромб) - в Java 7+ можно заменить парамеры типа, необходимые для вызова конструктора, пустым набором параметров`<>`, если компилятор может вывести эти аргументы из контекста.  
Например, можно создать экземпляр класса `GenericTest` следующим образом:
```java
        GenericTest<String> stringGenericTest = new GenericTest<>("Paul");
```