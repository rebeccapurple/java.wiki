# [REBECCAPURPLE.SCHEDULER] TASK

스케쥴러에 등록된 작업을 추상화 시켜 놓은 추상클래스다. 스케쥴은 반환이 필요하다기 보다 특정 시간에 동작하는 OPERATOR를 등록하는 구조다. 그래서 실제 구현된 클래스는 람다로 함수를 등록하도록 하였다. 이 클래스는 또한 상태별로 특정한 동작이 수행되도록 하였는데, ready, unready 등의 그 메서드들이다. 특히나 ready 상태가 되도록 하려면, ready 를 호출하는 구조로, ready 의 반환 값이 Long 인 것은 반환된 결과가 스케쥴러에 등록되어야 하는 timestamp 값이다.

__CLASS DIAGRAM__

[[rebeccapurple.scheduler.loop.jpg]]

__PROPERTY__

| PROPERTY   | DESCRIPTION |
| ---------- | ----------- |
| AUTHOR     | sean        |
| SINCE      | 0.0.1       |
| DATE       | 2018. 4. 4. |
| VISIBILITY | public      |
| STEREOTYPE | class       |

__LAMBDA__

```
public interface Operator { void call(Task task, Throwable exception, rebeccapurple.Operator.On<Task> callback); }
```

위의 람다는 스케쥴이 호출될 때 불리는 메서드에 대한 정의이다.

## MEMBER

| VARIABLE      | TYPE                                  | VISIBILITY | FINAL | DEFAULT | DESCRIPTION                     |
| ------------- | ------------------------------------- | ---------- | ----- | ------- | ------------------------------- |
| \_\_in        | java.lang.Long                        | protected  | -     | -       | dispatched timestamp            |
| \_\_state     | int                                   | protected  | -     | -       | state                           |
| \_\_out       | java.lang.Long                        | protected  | -     | -       | executed or cancelled timestamp |
| \_\_operator  | rebeccapurple.scheduler.Task.Operator | private    | final | -       | internal operator               |
| \_\_exception | java.lang.Throwable                   | protected  | -     | -       | exception                       |
| \_\_internal  | rebeccapurple.scheduler.Loop          | protected  | -     | -       | internal scheduler              |
| \_\_ttl       | java.lang.Long                        | protected  | -     | -       | time to live                    |

## METHOD

| METHOD                                                                                         | VISIBILITY | STATIC | ABSTRACT | SYNCHRONIZED | DESCRIPTION                                            |
| ---------------------------------------------------------------------------------------------- | ---------- | ------ | -------- | ------------ | ------------------------------------------------------ |
| cancel(task: Task, exception: Throwable, callback: rebeccapurple.Operator.On&lt;Task&gt;)      | public     | static | -        | -            | cancel task                                            |
| timestamp(): long                                                                              | public     | -      | abstract | -            | get schedule's timestamp from current system timestamp |
| call(operator:Operator, exception: Throwable, callback: rebeccapurple.Operator.On&lt;Task&gt;) | protected  | -      | -        | -            | call method                                            |
| on(exception: Throwable, , callback: rebeccapurple.Operator.On&lt;Task&gt;)                    | protected  | -      | -        | -            | -                                                      |
| repeatable(): boolean                                                                          | public     | -      | -        | -            | repeatable status                                      |
| schedulable(): boolean                                                                         | public     | -      | -        | -            | schedulable status                                     |
| reset(internal: Loop): Long                                                                    | default    | -      | -        | synchronized | reset schedule                                         |
| ready(internal: Loop): Long                                                                    | default    | -      | -        | synchronized | ready schedule                                         |
| unready()                                                                                      | default    | -      | -        | synchronized | unready schedule                                       |
| complete(excetion: Throwable): boolean                                                         | default    | -      | -        | synchronized | complete schedule                                      |
| in(): Long                                                                                     | public     | -      | override | -            | retrieve timestamp to dispatched                       |
| state(): int                                                                                   | public     | -      | override | -            | retrieve schedule's state                              |
| exception(): Throwable                                                                         | public     | -      | override | -            | retrieve exception                                     |
| ttl(): Long                                                                                    | public     | -      | override | -            | time to live (millisecond)                             |
| cancel(exception: Throwable)                                                                   | public     | -      | override | -            | cancel                                                 |

## TODO

__call(operator:Operator, exception: Throwable, callback: rebeccapurple.Operator.On&lt;Task&gt;) 이 함수에서 operator 가 사용되는지 확인하자.__

__아직은 REPEATABLE 을 구현하지 않았지만, 이 REPEATABLE SCHEDULE 을 구현할 때, 람다나 조건을 삽입할 수 있도록 해주자.__

__schedulable() 함수를 사용되어지지 않는 것 같다.__

__task & scheduler 는 전반적으로 이름에 대한 리팩토링이 필요하다.__

__scheduler 에 SEQUENCE DIAGRAM 을 도식화하자.__
