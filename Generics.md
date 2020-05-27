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
    T obj;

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