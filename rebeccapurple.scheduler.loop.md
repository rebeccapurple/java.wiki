# [REBECCAPURPLE.SCHEDULER] LOOP

내부 스케쥴러다. 이 스케쥴러는 독립적으로 동작하도록 설계하였다. 그렇기 때문에, 사용할 때 스레드 안정성에 고민을 많이 해야 한다. 분명, 특별히 정의하지 않으면, 스케쥴러에 등록된 작업은 스케쥴러 스레드에서 동작한다. 만약에 처음 등록하는 것이라면, dispatch 메서드를 사용해야 하고, 그렇지 않다면, reset 메서드를 사용해야 한다. 이 이름을 SCHEDULER 라고 이름 짓지 않은 것은 개인적인 취향으로 rebeccapurple.scheduler.Scheduler 라고 scheduler 가 두 번이나 정의되는 것이 마음에 들지 않기 때문이다. 그래서 Loop 란 이름으로 정의하였다.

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
| SINGLETON  | SINGLETON   |

## MEMBER

내부적으로 스레드를 관리하도록 설계하였다. 동작의 상태라면 스레드 객체는 널이 아니고, 이 변수가 널이면 스레드가 동작하지 않는 상태를 의미한다. 휠이란 자료구조를 정의하였고, 이 자료구조에 스케쥴이 등록된다.

| VARIABLE     | TYPE                          | VISIBILITY | FINAL | DEFAULT         | DESCRIPTION                  |
| ------------ | ----------------------------- | ---------- | ----- | --------------- | ---------------------------- |
| \_\_thread   | java.lang.Thread              | protected  | -     | null            | internal thread object       |
| \_\_onecycle | java.lang.Runnable            | protected  | -     | this::onecycle  | one cycle                    |
| wheel        | rebeccapurple.scheduler.Wheel | protected  | final | new Wheel(this) | data structure for schedules |

## METHOD

reset & dispatch 는 서로 다른 일을 한다. 처음에는 두 메서드를 두지 않고, dispatch 를 통해서 reset 도 가능하도록 하였으나, 게념이 잘 어울리지 않아서, 두 개의 메서드로 나누었다.

| METHOD                                               | VISIBILITY | ABSTRACT | DESCRIPTION                               |
| ---------------------------------------------------- | ---------- | -------- | ----------------------------------------- |
| onecycle()                                           | protected  | -        | scheduler's one cycle                     |
| complete(task: Task, exception: Throwable)           | protected  | -        | call this function when task need to work |
| &lt;TASK extends Task&gt; dispatch(task: TASK): TASK | public     | -        | dispatch task                             |
| &lt;TASK extends Task&gt; reset(task: TASK): TASK    | public     | -        | reset task                                |
| cancel(task: Task)                                   | public     | -        | cancel task                               |
| on()                                                 | public     | -        | on scheduler                              |
| loop()                                               | protected  | abstract | scheduler's loop                          |
| off()                                                | public     | abstract | off scheduler                             |

## TODO

__reset & dispatch 메서드에서 task 가 등록되지 않으면, null 을 반환하도록 계획하고 그렇게 구현하였다. 만약에 이 때, 예외를 던지는 구조로 가지고 간다면?__

__complete(task: Task, exception: Throwable) 이름이 마음에 들지 않는다. 이 메서드는 process 란 이름이 더 어울리는 듯 보인다.__

__여러가지를 고려하여 구조는 마음에 든다. 하지만 많은 부분 리팩토링이 필요하다.__
