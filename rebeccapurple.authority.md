# [REBECCAPURPLE] AUTHORITY

이 클래스는 호스트와 포트 그리고 사용자를 통하여 호스트에 접근할 수 있는 위치와 접근 허용 사용자를 속성으로 가지고 있다. 파일 시스템의 경우 호스트가 존재하지 않음으로 이 클래스의 모든 속성이 NULL 일 수 있다.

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

| METHOD                                               | VISIBILITY | ABSTRACT  | DESCRIPTION         |
| ---------------------------------------------------- | ---------- | --------- | ------------------- |
| Authority()                                          | public     | -         | default constructor |
| Authority(host: String)                              | public     | -         | -                   |
| Authority(host: String, user: String)                | public     | -         | -                   |
| Authority(host: String, port: Integer)               | public     | -         | -                   |
| Authority(host: String, port: Integer, user: String) | public     | -         | -                   |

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
