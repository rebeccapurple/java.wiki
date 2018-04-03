# [REBECCAPURPLE] LAMBDA

이 프로젝트에서 간단하게 사용할 람다 함수들이다. 이 프로젝트에서는 복잡한 함수형 라이브러리를 사용하지 않고, 간단하게, SYNC/ASYNC 를 사용할 것이다. 그리고 FUNCTION 을 사용할 때, 함수 레퍼런스를 참조하는 방법을 많이 취할 것이다. 아래의 예제도, Time 이벤트가 동작할 때, 그 출력함수를 functional.scheduler::log 로 사용하라는 예제이다. 원형은 같지만, 람다의 정의가 틀려도 아래 처럼 레퍼런스를 통해서 동작할 수 있다.

```
functional.scheduler.dispatch(new Time(functional.timestamp.after(1000L), functional.scheduler::log));
```

__CLASS DIAGRAM__

[[rebeccapurple.lambda.jpg]]

## LAMBDA

| LAMBDA                                                                          | DESCRIPTION                      |
| ------------------------------------------------------------------------------- | -------------------------------- |
| public interface Factory&lt;IN, OUT&gt; { OUT create(IN in) throws Throwable; } | factory                          |
| public interface Function&lt;IN, OUT&gt; { OUT call(IN in) throws Throwable; }  | function                         |
| public interface Listener&lt;T&gt; { void on(T o); }                            | listener or callback             |
| public interface Operator<IN, OUT> { void call(IN in, On<OUT> callback); }      | operator(asynchronouse function) |
| public interface Operator.ON&lt;T&gt; { void on(T o, Throwable exception); }    | operator's callback or listener  |
