# [FUNCTIONAL] TIMESTAMP

## METHOD

| METHOD                                               | SYNCHRONIZED | DESCRIPTION                              |
| ---------------------------------------------------- | ------------ | ---------------------------------------- |
| functional.timestamp.current(): long                 | -            | get current timestamp                    |
| functional.timestamp.after(millisecond: long): long  | -            | retreive millisecond + current timestamp |
| functional.timestamp.before(millisecond: long): long | -            | retreive millisecond - current timestamp |

### functional.timestamp.current(): long

현재의 타임스탬프 값을 출력한다.

__EXAMPLE__

```
long timestamp = functional.timestamp.current();
```

### functional.timestamp.after(millisecond: long): long

현재의 타임스탬프를 기준으로 특정 밀리세컨드 후의 타임스탬프를 출력한다.

__EXAMPLE__

```
long timestamp = functional.timestamp.after(10L);
```

### functional.timestamp.before(millisecond: long): long

현재의 타임스탬프를 기준으로 특정 밀리세컨드 이전의 타임스탬프를 출력한다.

__EXAMPLE__

```
long timestamp = functional.timestamp.before(-10L); /** same as functional.timestamp.after(10L); */
```
