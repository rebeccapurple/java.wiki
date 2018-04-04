# [REBECCAPURPLE.SCHEDULER] WHEEL

스케쥴을 관리하고 동작해야 하는 시간이 된 스케쥴을 가장 빨리 수행하기 위하여 설계하였다. 내부적으로 해쉬맵과 트리맵을 사용하여, 스케쥴이 중복되지 않도록 해쉬맵을 그리고 타임스탬프로 정렬하기 위해서 트리맵을 그리고 트리맵에서 내부적으로 중복되지 않도록 링크드해쉬맵을 사용하였다. 링크드 해쉬 셋을 구현한 것은 제거 시에  O(1) 의 수행시간이 걸리도록 하기 위해서 도입하였다. 실제 동작하는 코드는 이 휠 객체에서 수행되도록 하였는데, 이유는 LOCK 때문이다. 스레드 안정성을 보장하기 위해서 락이 또 필요한데, 락 객체를 하나 더 만들 필요 없이 휠 객체의 락을 사용하여도 로직과 스레드 안정성을 보장하는데 문제가 없기 때문이다.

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

> 혹시나 외부에서 상속하여 사용할 수 있어 보여서, PUBLIC 으로 접근할 수 있도록 하였다. 그래서 SINGLETON으로 설계하지 않았다.

## MEMBER

| VARIABLE      | TYPE                                                     | VISIBILITY | FINAL | DEFAULT               | DESCRIPTION                     |
| ------------- | -------------------------------------------------------- | ---------- | ----- | --------------------- | ------------------------------- |
| \_\_internal  | rebeccapurple.scheduler.Loop                             | private    | final | -                     | internal scheduler              |
| \_\_tasks     | java.util.HashMap&lt;Task, Long&gt;                      | private    | -     | new HashMap&lt;&gt;() | tasks                           |
| \_\_wheel     | java.util.TreeMap&lt;Long, LinkedHashSet&lt;Task&gt;&gt; | private    | -     | new TreeMap&lt;&gt;() | wheel                           |
