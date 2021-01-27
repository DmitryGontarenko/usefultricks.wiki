PL/SQL явялется расширением стандартного SQL.  
В PL/SQL можно использовать только DML операторы - это SELECT, INSERT, UPDATE, DELETE.  

В PL/SQL все символы приводятся к верхнему регистру, поэтому объявленные переменные в примере ниже - будут идентичны.  
```sql
a varchar2(255);
A varchar2(255);
```

Специальные символы:  
Большенство символов (арифметических и логических), схожи со стандартными. Рассмотрим особенные для PL/SQL:  
`:=` - присвоение;  
`||` - конкатенация строк;  

Блок PL/SQL имеет три раздела - Declaration (объявления), Body (тело) и Exception (исключения). Но использовать их всегда вместе - необязательно.  
```sql
declare
	-- объявления
begin
	-- выполняемый код
exception
	-- обработка исключений
end;
/ -- символ завершения для запуска блока на компиляцию
```
Пример:  
```sql
set serveroutput on
begin
   dbms_output.put_line('Hello World!');
end;
/
```
Результат:  
```
Hello World!
PL/SQL procedure successfully completed.
```
Рассмотрим подробнее:  
`begin` и `end` - это обрамляющий программный блок.  
Строка `set serveroutput on` объявляется перед началом сеанса и говорит о том, что в консоль надо выводить все значения из `dbms_output`.  
Символ `/` запускает скрипт на исполнение.  

### DECLARE
Рассмотрим пример с блоком `declare`:  
```sql
declare
    a integer := 2;
    b integer;
begin
    b := 3;
    dbms_output.put_line(a+b); -- result: 5
end;
/
```
Мы объявили две переменные целочисленного типа в блоке `declare`. Переменную `a` мы инициализировали сразу, а переменной `b` присвоили значения уже в теле. И как результат мы вывели сумму двух значений этих переменных.  

Но при выводе чисел в консоль произошло неявное преобразование типа - из числа в строку. Что бы преобразовать явно, можно воспользоваться методом `to_char()`:    
```sql
    dbms_output.put_line(TO_CHAR(a+b));
```
Так же можно преобразовать и строку в число, воспользовавшись методом `to_number()`:  
```sql
    dbms_output.put_line(TO_CHAR(TO_NUMBER(inn)+a+b));
```

Рассмотрим некоторые особенности при инициализации переменных:   
```sql
declare
    age integer := 123; -- простоая переменная integer (подтип number)
    price number(4,2) := 12.34; -- number с плавающей точкой (максимум 4 знака и 2 после запятой).
    inn constant number := 12345; -- константа, в данном случае типа number
    name varchar2(255) := 'Sarah'; -- строковая переменная, может принимать NULL
    address varchar2(255) not null := 'Moscow'; -- строковая переменная, с проверкой на NULL
    country varchar2(50) default 'Russia'; -- строковая переменная со значением по умолчанию
    isOpen boolean not null := true; -- логическая переменная
begin
    DBMS_OUTPUT.put_line(TO_CHAR(price)); -- 12,34
    DBMS_OUTPUT.put_line(TO_CHAR(age)); -- 123
    DBMS_OUTPUT.put_line(TO_CHAR(inn)); -- 12345
    DBMS_OUTPUT.put_line(name); -- Sarah
    DBMS_OUTPUT.put_line(address); -- Moscow
    DBMS_OUTPUT.put_line(country); -- Russia
    -- переменную типа boolean нельзя вывести в консоли
end;
/
```

Также для переменных в PL/SQL можно устанавливать тип поля таблицы.  
Например, у нас есть таблица `Developer`, которая содержит поле `name varchar2(15)`.  
Мы хотим использовать значения этого поля в теле функции, для этого мы должны создать переменную, такого же типа, что и поле.  
```sql
declare
    d_name varchar2(15);
begin
    select name into d_name from developer where name = 'Sarah';
    dbms_output.put_line(d_name); -- Sarah
end;
/
```
Но! если тип поля `name` в исходной таблице изменится, например станет `name varchar(50)`, мы уже не сможем присваивать значения этого поля для нашей переменной `d_name`, т.к. количество допустимых символов будет различаться.  
В этом случае нам поможет конструкция `%type`, она имеет вид `variable table.field%type`.  
Применим ее для нашего скрипта:  
```sql
declare
    d_name developer.name%type;
begin
    select name into d_name from developer where name = 'Sarah';
    dbms_output.put_line(d_name); -- Sarah
end;
/
```
Теперь тип нашей переменной `d_name` будет всегда привязан к типу поля `name`.  

### SUBTYPE
В PS/SQL можно создавать подтипы, то есть типы, основанные на других. Такие типы, например, как integer и decimal основаны на типе number.  
Определения подтипа имеет вид `subtype new_type is type`.  
Рассмотрим это на примере:  
```sql
declare
    subtype name_type is developer.name%type; -- создали новый тип name_type на основе типа name
    d_name name_type(15); -- создали переменную на основе нового типа и ограничили количество допустимых символов
begin
    select name into d_name from developer where name = 'Sarah';
    dbms_output.put_line(TO_CHAR(d_name));
end;
/
```
Стоит заметить, что при создании подтипа - нельзя ограничивать масштаб, точность или диапазон значений. Но это можно делать потом, при создании переменных, как показано в примере выше.  

### IF-THEN-ELSE
Рассмотрим условные операторы `if-then-else`.  
Они имеют общий вид:   
```sql
    if(condition) then -- первое условие
    elsif(condition) then -- второе условие
    else -- ни одной из условий не выполнилось
    end if; -- конец условного оператора
```
При втором и последующем условии используется стандартный оператор `elsif`, не путать с `elseif`.  

Рассмотрим на примере и реализуем простейший калькулятор:  
```sql
declare
    a integer := 5;
    b integer := 5;
    operation varchar2(1) := '+';
begin
    if(operation = '+') then
        dbms_output.put_line('Result is '||TO_CHAR(a+b)); -- Result is 10
    elsif (operation = '-') then
        dbms_output.put_line('Result is '||TO_CHAR(a-b)); -- Result is 0
    else
        dbms_output.put_line('Требуемой операции не найдено');
    end if;
end;
/
```

Операция с числами в данном случае получается "зашитой" в скрипте. Изменим инициализацию операции таким образом, что бы операцию можно было выбирать каждый раз при запуске программы. Это можно сделать с помощью использования литерала `&`:   
```sql
    operation varchar2(1) := '&Operation';
```
Теперь, каждый раз при запуске программы - будет появляется окно, с просьбой инициализировать операцию (Enter value for **Operation**).  

### LOOP
PL/SQL имеет три вида циклов:  
+ Безусловные циклы (выполняемые бесконечно);  
+ Интерактивные циклы (FOR);  
+ Условные циклы (WHILE).  

Для выхода из цикла используются три оператора:  
+ EXIT - Безусловный выход из цикла. Можно использовать с условным оператором IF;  
+ EXIT WHEN - Выход при выполнении условия;  
+ GOTO - Выход из цикла во внешний контекст.  

Для начала рассмотрим безусловный цикл:  
```sql
declare
    i integer := 0;
begin
    loop
        i := i + 1;
        dbms_output.put_line(TO_CHAR(i)); -- 1 2 3 4 5
        if (i >= 5) then
            exit; -- используем безусловный выход из цикла
        end if;
    end loop;

    loop
        i := i + 1;
        dbms_output.put_line(TO_CHAR(i)); -- 6 7 8 9 10
        exit when (i >= 10); -- используем выход из цикла с условием
    end loop;
end;
/
```

Условный цикл `while`:  
```sql
declare
    i integer := 0;
begin
    while (i < 5) loop
        i := i + 1;
        dbms_output.put_line(TO_CHAR(i)); -- 1 2 3 4 5
    end loop;
end;
/
```

Интерактивный цикл `for`:  
```sql
declare
    i integer := 0;
begin
    for i in 1..5 loop
        dbms_output.put_line(TO_CHAR(i)); -- 1 2 3 4 5
    end loop;
end;
/
```

С помощью оператора `reverse`, в цикле `for` можно задать обратный порядок:  
```sql
    for i in reverse 1..5 loop
        dbms_output.put_line(TO_CHAR(i)); -- 5 4 3 2 1
    end loop;
```