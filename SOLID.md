Использование принципов SOLID может помочь в создании более удобного, понятного и гибкого программного обеспечения.  

В принципы SOLID входит:  
1. Single Responsibility Principle (Принцип единственной ответственности)
2. Open Closed Principle (Принцип открытости/закрытости)
3. Liskov’s Substitution Principle (Принцип подстановки Барбары Лисков)
4. Interface Segregation Principle (Принцип разделения интерфейса)
5. Dependency Inversion Principle (Принцип инверсии зависимостей)

## _Принцип единственной ответственности (SRP)_
Принцип гласит, что для каждого класса должно быть определено **единственное назначение**. Все ресурсы, необходимые для его существования, должны быть инкапсулированы в этом классе и быть направлены на одну задачу.  
Другими словами, класс должен нести ответственность только на одну операцию, а не быть "универсальным".  

Рассмотрим на примере. Представим что у нас есть класс, который полностью отвечает за обработку заказа:  
```java
public class OrderProcessor {
    public void process(Order order){
        if (save(order)) {
            sendConfirmationEmail(order);
        }
    }

    private boolean save(Order order) {
        // сохранение заказа в БД
    }

    private void sendConfirmationEmail(Order order) {
        // уведомление клиента
    }
}
```
Получается, что класс `OrderProcessor`, по сути, содержит в себе сразу три разные обязанности - обработка заказа, способ сохранения и отправка уведомления. Каждая "обязанность" должна быть вынесена в одельный класс или модуль.  

```java
public class OrderRepository {
    public boolean save(Order order) {
        // сохранение заказа в БД
    }
}

public class EmailNotofication {
    public void sendEmail(Order order) {
        // уведомление клиента
    }
}

public class OrderProcessor {
    public void process(Order order){
        OrderRepository repository = new OrderRepository ();
        EmailNotofication notification = new EmailNotofication ();

        if (repository.save(order)) {
            notification.sendEmail(order);
        }
    }
}
```

## _Принцип открытости/закрытости (OCP)_
Принцип гласит, что программные сущности (классы, модули, функции и т.п.) должны быть **открыты для расширения, но закрыты для изменения**.  
Принцип служит для того, что бы иметь возможность добавлять/изменять поведение класса, не внося изменения в текущие операции, которые он уже выполняет.  
Это осуществляется с помощью расширения класса и переопределения некоторых его функций.  

Рассмотрим на примере. Представим, что мы хотим изменить логику нашего класса `OrderProcessor`, добавляя некую логику ДО и ПОСЛЕ обработки заказа:  
```java
public class OrderProcessorWithPreAndPostProcessing extends OrderProcessor {
    @Override
    public void process(Order order) {
        beforeProcessing();
        super.process(order);
        afterProcessing();
    }
}
```