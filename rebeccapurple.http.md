# [REBECCAPURPLE] HTTP

[[rebeccapurple.http.jpg]]

## Client

HTTP 클라이언트 인터페이스, rebeccapurple/android 라이브러리에 Volley를 이용해서 구체적으로 구현되어 있다. 다른 HTTP 라이브러리를 이용하려면, 이 객체를 상속받아서 구현하면 기존의 로직을 변경하지 않은채 라이브러리를 교체할 수 있다.

## Identifier

HTTP 에서 사용하는 URI 는 기본 URI 와 틀리게, 메시지의 헤더에 호스트가 정의되어 있을 수 있거나 혹은 모든 리소스를 가리키는 `*` 를 정의할 수 있다.

## Message

REQUEST & RESPONSE 를 모두 아우르는 메시지.

## Method

HTTP REQUEST 메서드를 ENUM 으로 정의함

## Request

요청 메시지

## Response

응답 메시지의

## Task

이 객체는 실제 rebeccapurple.Request 를 상속받았다. 하지만 Task 란 이름을 쓰게 된 것은 Request 가 이미 메시지 클래스 이름을 사용되었기 때문이다. 꼬옥 유의하자.
