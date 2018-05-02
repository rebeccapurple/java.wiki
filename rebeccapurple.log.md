# [REBECCAPURPLE] LOG

필요한 상수 및 인터페이스를 정의.

모든 로그의 구현체는 FUNCTIONAL.LOG 패키지에 존재한다.

특히 METHOD 인터페이스의 경우 필요에 따라 리모트가 필요하면 이 인터페이스를 상속하여 구현하고,

```
functional.log.add(new CustomLogMethod());
```

로 메서드를 사용하겠다고 정의하면 된다.

[[rebeccapurple.log.jpg]]
