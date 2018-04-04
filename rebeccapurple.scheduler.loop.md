# [REBECCAPURPLE.SCHEDULER] LOOP

내부 스케쥴러다. 이 스케쥴러는 독립적으로 동작하도록 설계하였다. 그렇기 때문에, 사용할 때 스레드 안정성에 고민을 많이 해야 한다. 분명, 특별히 정의하지 않으면, 스케쥴러에 등록된 작업은 스케쥴러 스레드에서 동작한다. 만약에 처음 등록하는 것이라면, dispatch 메서드를 사용해야 하고, 그렇지 않다면, reset 메서드를 사용해야 한다. 이 이름을 SCHEDULER 라고 이름 짓지 않은 것은 개인적인 취향으로 rebeccapurple.scheduler.Scheduler 라고 scheduler 가 두 번이나 정의되는 것이 마음에 들지 않기 때문이다. 그래서 Loop 란 이름으로 정의하였다.

[[rebeccapurple.scheduler.loop.jpg]]





## TODO

__reset & dispatch 메서드에서 task 가 등록되지 않으면, null 을 반환하도록 계획하고 그렇게 구현하였다. 만약에 이 때, 예외를 던지는 구조로 가지고 간다면?__

__complete(task: Task, exception: Throwable) 이름이 마음에 들지 않는다. 이 메서드는 process 란 이름이 더 어울리는 듯 보인다.__
