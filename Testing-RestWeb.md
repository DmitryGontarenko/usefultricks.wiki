RestTemplate - это клиент, с помощью которого можно делать простые HTTP запросы.  
Для совершения таких запросов RestTemplate имеет несколько методов.  

Рассмотрим несколько из них на примере.  
Контроллер:  
```java
@RestController
public class Controller {

    @RequestMapping(value = "/hello", method = RequestMethod.GET)
    public String getHello() {
        return "Hello!";
    }


}
```

Метод `getForObject` - позволяет получить новый объект указанного типа.  
```java
        String forObject = restTemplate.getForObject("http://localhost:8085/hello", String.class);
        assertThat(forObject, is("Hello!"));
```

Метод `exchange` - представляет собой более гибкую версию предыдущего метода. Может принимать в качестве параметров HTTP-метод, заголовки и тело в качетсве входных параметров. Возвращает ResponseEntity<T>.  
```java
        ResponseEntity<String> responseEntity = restTemplate.exchange(
                "http://localhost:8085/hello",
                HttpMethod.GET,
                HttpEntity.EMPTY,
                String.class
        );
        assertThat(responseEntity.getStatusCode(), is(HttpStatus.OK));
        assertThat(responseEntity.getBody(), notNullValue());
```

Рассмотрим еще один пример.  
Контроллер:  
```java
@RestController
public class Controller {

    private List<String> carList = new ArrayList<String>() {{
       add("Mazda");
       add("BMW");
    }};

    @RequestMapping(method = RequestMethod.GET)
    public List<String> getAll() {
        return carList;
    }
    
    @RequestMapping(method = RequestMethod.POST)
    public List<String> saveCar(@RequestBody String car) {
        System.out.println(car);
        carList.add(car);

        return carList;
    }
}
```

Получаем и сохраняем данные с помощью `exchange`:  
```java
        // GET
        ResponseEntity<List<String>> getAll = restTemplate.exchange(
                "http://localhost:8085",
                HttpMethod.GET,
                HttpEntity.EMPTY,
                new ParameterizedTypeReference<List<String>>() {}
        );
        assertThat(getAll.getStatusCode(), is(HttpStatus.OK));
        assertThat(getAll.getBody(), notNullValue());

        // POST
        ResponseEntity<List<String>> postFerrari = restTemplate.exchange(
                "http://localhost:8085",
                HttpMethod.POST,
                new HttpEntity<>("Ferrari"),
                new ParameterizedTypeReference<List<String>>() {
                }
        );
        List<String> body = postFerrari.getBody();
        assertThat(postFerrari.getStatusCode(), is(HttpStatus.OK));
        assertThat(body, notNullValue());
        assertThat(body.get(body.size() - 1), is("Ferrari"));
```