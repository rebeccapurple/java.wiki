# TASK

사용자가 특정 모듈에 어떤 작업을 요청한 후에 작업의 진행 상태를 관리, 작업을 요청할 때 필요한 값을 보관하고 필요하면 그 값을 반환해주거나, 작업 진행 중에 취소를 가능하도록 하는 메서드의 원형을 정의한 인터페이스다. 순수하게 작업에 대한 결과를 관리하는 것이 필요하면 [REQUEST](request.md) 를 사용해야 한다. 이 인터페이스는 작업의 상태를 관리하기 위하여 설계되었고, [REQUEST](request.md) 인터페이스는 작업의 상태뿐이 아니라 작업의 결과물을 관리할 수 있도록 설계하였다.

__CLASS DIAGRAM__

![task class diagram](https://github.com/rebeccapurple/repository/blob/master/rebeccapurple/task.jpg)
[[rebeccapurple/task.jpg]]
[[task.jpg]]


__PROPERTY__

| PROPERTY   | DESCRIPTION |
| ---------- | ----------- |
| AUTHOR     | sean        |
| SINCE      | 0.0.1       |
| DATE       | 2018. 4. 4. |
| VISIBILITY | public      |
| STEREOTYPE | interface   |

__GENERIC__

| GENERICE | DESCRIPTION       |
| -------- | ----------------- |
| IN       | input object type |

## METHOD

기본적인 메서드는 작업을 수행할 때, 매개변수를 반환하는 메서드와 현재 작업의 상태를 반환하는 메서드, 그리고 취소와 관련한 메서드들이 정의되어 있다. 그리고 이 인터페이스에는 작업의 결과물 중에 예외에 대한 값을 반환할 수 있도록 하였고, 필요에 의하여 TIME TO LIVE 값을 반환하도록 하였다.

__METHOD__

| METHOD                      | VISIBILITY | ABSTRACT  | DESCRIPTION                                         |
| --------------------------- | ---------- | --------- | --------------------------------------------------- |
| in(): IN                    | public     | interface | retrieve input object                               |
| state(): int                | public     | interface | retrieve state                                      |
| exception(): Throwable      | public     | interface | retrieve exception that is a reason to be cancelled |
| ttl(): Long                 | public     | interface | retrieve time to live                               |
| cancel(exception: Throwable | public     | interface | cancel                                              |
| is(v: int): boolean         | public     | default   | compare state by input state                        |
| in(c: Class<T>): T          | public     | default   | retrieve input object for casting                   |

## STATE

작업의 상태는 UNKNWON, READY, IN PROGRESS, COMPLETED 로 하나의 흐름처럼 이어진다. 각 상태에서는 당연히 CANCELLED 상태로 이동할 수 있다.

![task state chart diagram](task.state.chart.jpg)

| STATE      | TYPE | VALUE            | DESCRIPTION                                                 |
| ---------- | ---- | ---------------- | ----------------------------------------------------------- |
| UNKNWON    | int  | 0x00000000 <<  0 | the state that was given when the task object was created   |
| READY      | int  | 0x00000001 <<  0 | the state when the task object was dispatched in the module |
| INPROGRESS | int  | 0x00000001 <<  1 | the state when the task object was executed or excuting     |
| COMPLETED  | int  | 0x00000001 <<  2 | the state that task was completed                           |
| CANCELLED  | int  | 0x00000001 <<  3 | the state that task was cancelled                           |

## TODO

__rebeccapurple.Task.ttl(): Long - 과연 이 메서드가 rebeccapurple.Task 인터페이스 안에 정의할 필요가 있나?__



__rebeccapurple.Task.exception(): Throwable - 과연 이 메서드가 rebeccapurple.Task 인터페이스 안에 정의할 필요가 있나?__

작업의 결과물을 관리하기 위한 객체는 [REQUEST](request.md) 이것을 사용하라고 하였는데, exception 역시 작업의 결과물이다. 이런 관점에서 보면, 이 메서드는 [REQUEST](request.md) 안에 정의하는 것이 맞지만, exception 을 상태 값으로 보면 이 메서드는 여기에 잘 정의한 것이다.
