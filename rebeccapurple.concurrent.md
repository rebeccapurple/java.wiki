# [REBECCAPURPLE] CONCURRENT

멀티스레드 환경에서 데이터를 보호하거나 충돌을 방지하기 위한 락 객체와 작업이 없는 환경에서 스레드의 쓸모없는 작동을 관리하기 위한 컨디션 객체를 정의하였다. 내부적으로 REENTRANT LOCK을 기본적으로 사용하도록 하여, 사용자가 Lock 객체를 정의하지 않으면 ReentrantLock 이 기본적으로 생성된다. 물론 사용자는 자신에게 알맞은 Lock 을 생성할 수 있다.

[[rebeccapurple.concurrent.jpg]]

## [REBECCAPURPLE.CONCURRENT] LOCK

__METHOD__

| METHOD   | VISIBILITY | ABSTRACT  | DESCRIPTION |
| -------- | ---------- | --------- | ----------- |
| lock()   | public     | -         | lock        |
| unlock() | public     | -         | unlock      |

## [REBECCAPURPLE.CONCURRENT] CONDITION

| METHOD               | VISIBILITY | ABSTRACT  | DESCRIPTION                      |
| -------------------- | ---------- | --------- | -------------------------------- |
| suspend()            | public     | -         | suspend thread                   |
| suspend(nano: long)  | public     | -         | suspend thread until nano second |
| resume()             | pubilc     | -         | resume thread only one thread    |
| resume(all: boolean) | pubilc     | -         | resume all thread                |
