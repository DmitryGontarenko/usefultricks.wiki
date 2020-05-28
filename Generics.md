Generics (обобщения) - обобщения позволяют типам (классам и интерфейсам) быть параметрами при определении класов, интерфейсов и методов. Передача разных параметров дает нам возможность повторно использовать один и тот же код.  
Еще одно преимущеста обобщений в том, что они позволяют предотвращать ошибки времени выполнения (runtime) при приобразовании типов, переводя такие ошибки в ошибки компиляции (compile exception). Это намного упрощает поиск ошибок и делает код безопаснее.  

Рассмотрми небольшой пример:  
```java
public class GenericsApplication {
    public static void main(String[] args) {
        GenericTest<String> t1 = new GenericTest("Paul");
        GenericTest<Integer> t2 = new GenericTest(17);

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

Рассмотрим еще один пример с коллекцией.  
Следующий код без использования обобщений требует явного приведения типа:  
```java
        List list = new ArrayList();
        list.add("Hello");
        String text = (String) list.get(0);
```
При использовании обобщений приведение типов не требуется:  
```java
        List<String> list = new ArrayList<>();
        list.add("Hello");
        String text = list.get(0);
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