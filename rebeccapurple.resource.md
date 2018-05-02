# [REBECCAPURPLE] RESOURCE

내외부의 파일을 관리하기 위한 객체다. 아직은 컨셉을 잡아 가고 있는 상황인데, 이 클래스에는 Identifier 만 정의할 것이다. 즉, 실제 파일 데이터가 존재하는 것이 아니라, 위치만 존재하는 것이다. 그래서 파일을 가지고 오려면 아래처럼 정적함수의 파라미터로 리소스 객체를 입력하면, 파일이 나오도록 하는 컨셉을 잡고 있다. 물론, GET, SET OR PUT, SYNC 등의 컨셉을 정적함수로 구현할 것이고, 마찬가지로, 동기적 그리고 비동기적 메서드를 구현할 것이다.

[[rebeccapurple.resource.jpg]]

__SYNCHRONOUSLY GET RESOURCE__

```
File file = functional.resource.get(resource);
```

__ASYNCHRONOUSLY GET RESOURCE__

```
functional.resource.get(resource, (file, exception) -> { ...});
```

__SYNCHRONOUSLY SET RESOURCE__

```
if(functional.resource.set(resource)==true){
    ...
}
```

__ASYNCHRONOUSLY SET RESOURCE__

```
functional.resource.set(resource, (success, failure) -> { ...});
```

__SYNCHRONOUSLY SYNCHRONIZE RESOURCE__

```
if(functional.resource.sync(resource)==true){
    ...
}
```

__ASYNCHRONOUSLY SYNCHRONIZE RESOURCE__

```
functional.resource.sync(resource, (success, failure) -> { ...});
```

## TODO

리소스 객체도 현재 사용되지 않고, 지금에서 다시 보니 살짝 마음에 들지 않는다. ㅎㅎ 리팩터링의 대상이다.
