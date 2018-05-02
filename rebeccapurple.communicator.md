# [REBECCAPURPLE] COMMUNICATOR

[[rebeccapurple.communicator.jpg]]

## rebeccapurple.communicator.Base&lt;PACKET&gt;

Communicator's Base Interface

## rebeccapurple.communicator.Client&lt;PACKET&gt;

Communicator's 클라이언트 인터페이스로 요청을 보내는 주체며, 서버나 호스트로 접속하는 주체이다.

## rebeccapurple.communicator.Server&lt;PACKET&gt;

Communicator 서버 인터페이스로 요청을 받아 드리는 주체이며, 클라이언트의 접속을 받아주는 주체이다.

## rebeccapurple.communicator.Task&lt;PACKET&gt;

내부적으로 결과를 필요로하지 않는 작업을 클라이언트가 응답을 바라지 않고, 요청만 수행하거나 반대로 서버가 클라이언트로부터 응답을 바라지 않고 전송만을 하려 할 때, 상속받아서 구현하는 인터페이스다.

## rebeccapurple.communicator.Request&lt;PACKET&gt;

Task 와 유사하지만 응답이 필요한 경우 이 인터페이스를 상속받아서 구현하면 된다.
