# [REBECCAPURPLE] REQUEST

이 인터페이스는 [TASK](rebeccapurple.task) 를 상속하여 구현하여, 작업 객체를 통한 일반적인 메서드(작업 상태, 작업 실행을 위한 입력 값, 그리고 작업 취소와 관련한 메서드) 외에 추가적으로 작업 결과를 관리하는 메서드를 추가하였다. 즉, 작업의 결과를 중요하게 생각하지 않으면, TASK 를 상속하여 구현하면 되고, 그렇지 않고, 작업의 결과를 중요하게 여기거나 혹은 작업 결과를 반환하여야 할 필요가 있는 경우 이 인터페이스를 상속하여 사용해야 한다.

- _REQUEST 의 상태는 TASK의 상태와 동일하다._

__EXTENDS__

- [rebeccapurple.Task](rebeccapurple.task)

__CLASS DIAGRAM__

[[rebeccapurple.task.jpg]]

__PROPERTY__

| PROPERTY   | DESCRIPTION |
| ---------- | ----------- |
| AUTHOR     | sean        |
| SINCE      | 0.0.1       |
| DATE       | 2018. 4. 4. |
| VISIBILITY | public      |
| STEREOTYPE | interface   |

__GENERIC__

| GENERICE | DESCRIPTION        |
| -------- | ------------------ |
| IN       | input object type  |
| OUT      | output object type |

## METHOD

| METHOD              | VISIBILITY | ABSTRACT  | DESCRIPTION            |
| ------------------- | ---------- | --------- | ---------------------- |
| out(): OUT          | public     | interface | retrieve output        |
| out(c: Class<T>): T | default    | default   | retrieve casted output |

## SEE

- [[REBECCAPURPLE] TASK](rebeccapurple.task)

## TODO

이것도 리팩토링의 대상이지만, 조금 더 고민해서 컨셉을 잡자. 사실 현재까지의 구현이 너무 상속을 많이 사용해서 조금 복잡해 보인다. SIMPLE IS BEST!
