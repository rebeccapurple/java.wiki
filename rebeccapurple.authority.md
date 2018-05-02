# [REBECCAPURPLE] AUTHORITY

이 클래스는 호스트와 포트 그리고 사용자의 정보를 내부 변수로 가지고 있다. 이 정보와 스키마를 통하여 특정 호스트에 접근할 수 있는 계정과 위치를 IDENTIFIER 객체에 제공하게 된다. 파일 시스템의 경우 호스트가 자기 자신임으로 AUTHORITY 정보가 NULL 일 수 있다.

__CLASS DIAGRAM__

[[rebeccapurple.identifier.jpg]]

__PROPERTY__

| PROPERTY   | DESCRIPTION |
| ---------- | ----------- |
| AUTHOR     | sean        |
| SINCE      | 0.0.1       |
| DATE       | 2018. 4. 4. |
| VISIBILITY | public      |
| STEREOTYPE | class       |

## CONSTRUCTOR

| METHOD                                               | VISIBILITY | ABSTRACT  | DESCRIPTION                   |
| ---------------------------------------------------- | ---------- | --------- | ----------------------------- |
| Authority()                                          | public     | -         | default constructor           |
| Authority(host: String)                              | public     | -         | specified only host           |
| Authority(host: String, user: String)                | public     | -         | specified host and user       |
| Authority(host: String, port: Integer)               | public     | -         | specified host and port       |
| Authority(host: String, port: Integer, user: String) | public     | -         | specified host, port and user |

> PORT 의 경우 스키마와 스키마 정보를 통하여 디폴트 포트를 가질 수 있다. 예를 들어 HTTP 의 경우 PORT 가 널이면, 실제 접속 포트는 80이며, HTTPS 의 경우 PORT 가 널이면, 443 이다. 이 부분에 대하여 IDENTIFIER 객체에서 포트 정보를 요청하면, 실제 포트 정보를 주는 메서드를 기술하자.

## METHOD

| METHOD           | VISIBILITY | ABSTRACT  | DESCRIPTION                   |
| ---------------- | ---------- | --------- | ----------------------------- |
| host(v: String)  | public     | -         | set host                      |
| user(v: String)  | public     | -         | set user                      |
| port(v: Integer) | public     | -         | set port                      |
| host(): String   | public     | -         | retrieve host                 |
| user(): String   | public     | -         | retrieve user                 |
| port(): Integer  | public     | -         | retrieve port                 |
| to(): String     | public     | -         | serialize authority to string |
