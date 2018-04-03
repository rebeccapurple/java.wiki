# [REBECCAPURPLE] IDENTIFIER

이 클래스는 UNIFORM RESOURCE IDENTIFIER 를 기반으로 구현하였다. 외부 시스템의 접근 및 연동을 URI 와 JSON 기반으로 동작하도록 근본을 잡아가고 있어서, JAVA 에서 기본으로 그리고 ANDROID 에서 기본으로 제공해주는 URI 객체를 사용하지 않고, 직접 구현하였다.

```
functional.http.client.get("https://api.github.com/users/yellowgrape", http.response::json);
functional.android.firebase.storage.set("fs://" + downloads.getAbsolutePath() + "/logo.png", "/hello/logo2.png", functional.log::e);
```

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

| METHOD                                                                                                                                  | VISIBILITY | ABSTRACT  | DESCRIPTION            |
| --------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------- | ---------------------- |
| Identifier()                                                                                                                            | public     | -         | default constructor    |
| Identifier(scheme: String, host: String)                                                                                                | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer)                                                                                 | public     | -         | -                      |
| Identifier(scheme: String, host: String, user: String)                                                                                  | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, user: String)                                                                   | public     | -         | -                      |
| Identifier(scheme: String, authority: Authority)                                                                                        | public     | -         | -                      |
| Identifier(scheme: String, host: String, path: List<String>)                                                                            | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, path: List<String>)                                                             | public     | -         | -                      |
| Identifier(scheme: String, host: String, user: String, path: List<String>)                                                              | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, user: String, path: List<String>)                                               | public     | -         | -                      |
| Identifier(scheme: String, authority: Authority, path: List<String>)                                                                    | public     | -         | -                      |
| Identifier(scheme: String, host: String, path: List<String>, query: Map<String, String>)                                                | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, path: List<String>, query: Map<String, String>)                                 | public     | -         | -                      |
| Identifier(scheme: String, host: String, user: String, path: List<String>, query: Map<String, String>)                                  | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, user: String, path: List<String>, query: Map<String, String>)                   | public     | -         | -                      |
| Identifier(scheme: String, authority: Authority, path: List<String>, query: Map<String, String>)                                        | public     | -         | -                      |
| Identifier(scheme: String, host: String, path: List<String>, fragment: String)                                                          | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, path: List<String>, fragment: String)                                           | public     | -         | -                      |
| Identifier(scheme: String, host: String, user: String, path: List<String>, fragment: String)                                            | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, user: String, path: List<String>, fragment: String)                             | public     | -         | -                      |
| Identifier(scheme: String, authority: Authority, path: List<String>, fragment: String)                                                  | public     | -         | -                      |
| Identifier(scheme: String, host: String, path: List<String>, query: Map<String, String>, fragment: String)                              | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, path: List<String>, query: Map<String, String>, fragment: String)               | public     | -         | -                      |
| Identifier(scheme: String, host: String, user: String, path: List<String>, query: Map<String, String>, fragment: String)                | public     | -         | -                      |
| Identifier(scheme: String, host: String, port: Integer, user: String, path: List<String>, query: Map<String, String>, fragment: String) | public     | -         | -                      |
| Identifier(scheme: String, authority: Authority, path: List<String>, query: Map<String, String>, fragment: String)                      | public     | -         | -                      |

## METHOD

| METHOD              | VISIBILITY | ABSTRACT  | DESCRIPTION                    |
| ------------------- | ---------- | --------- | ------------------------------ |
| scheme(): String    | public     | -         | retreive scheme                |
| fragment(): String  | public     | -         | retrieve fragment              |
| scheme(v: String)   | public     | -         | set scheme                     |
| fragment(v: String) | public     | -         | set fragment                   |
| to(): String        | public     | -         | serialize identifier to string |

## TODO

__현재 이 클래스는 URI의 모든 기능을 제공하지 않는다. URI의 표준 스펙틀 잘 따르도록 업그레이드 해야 한다.__

__rebeccapurple.Authority.to(): String 은 serializable 객체의 기반 메서드일 수 있어서, 아직은 정의되지 않았지만, SERIALIZABLE 을 정의하면 변할 수 있는 메서드다. 다만 메서드 이름은 변경되지 않을 것이다.__

__
