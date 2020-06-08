# Relationships in JPA
## Annotations
@OneToOne  
@JoinColumn

## One-To-One

Рассмотрим связь один к одному на примере сущностей Developer и Computer, где у разработчика есть только один компьютер и один компьютер принадлежит только одному разработчику.  

### Using a Foreign Key
Создадим таблицы:  
```sql
create table COMPUTER (
    id int primary key auto_increment,
    model varchar(50),

    constraint pk_computer primary key(id)
);

create table DEVELOPER (
    id int auto_increment,
    name varchar(50),
    salary int,
    computer_id int not null,

    constraint pk_developer primary key(id),
    constraint fk_developer_computer_id foreign key (computer_id) references COMPUTER(id)
);
```

Создадим сущности:  
```java
@Entity
@Table(name = "DEVELOPER")
public class Developer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "name")
    private String name;

    @Column(name = "salary")
    private int salary;

    @OneToOne(optional = false, cascade = CascadeType.ALL)
    @JoinColumn(name = "computer_id", referencedColumnName = "id")
    private Computer computer;
}
```
В параметре `name` аннотации `@JoinColumn` задается имя столбца, в котором будет храниться ссылка внешний объект (в данном случае `Computer`).  
```java
@Entity
@Table(name = "COMPUTER")
public class Computer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "model")
    private String model;

    @OneToOne(mappedBy = "computer")
    private Developer developer;
}
```
Параметр `mappedBy` аннотации `@OneToOne` указывает, какое поле в классе `Developer` будет хранить объект типа `Computer`.  