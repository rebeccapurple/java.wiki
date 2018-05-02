# [REBECCAPURPLE] IDENTIFIER

이 클래스는 UNIFORM RESOURCE IDENTIFIER 를 기반으로 구현하였다. 외부 시스템의 접근 및 연동을 URI 와 JSON 기반으로 동작하도록 근본을 잡아가고 있어서, JAVA 에서 기본으로 그리고 ANDROID 에서 기본으로 제공해주는 URI 객체를 사용하지 않고, 직접 구현하였다. 이렇게 따로 구현한 이유는 이 라이브러리에서 모든 리소스의 접근 및 생성/수정/삭제/조회등을 URI 기반으로 하려 하는 것이다. 만약에 REALM 데이터베이스에 접근하려면, ```realm://user@localhost/io.textory/contact?id=hello``` 등으로 공통의 특정 함수를 통하여 리소스에 접근하고 리소스를 컨트롤 하려 하는 것이다. 아직은 어떤 메서드로 어떻게 접근해야 하는지에 대한 컨셉은 잡지 않았다.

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

따로, 생성자의 설명을 기술하지는 않았다. 파라미터를 보고 유추할 수 있을 것이다. 생성 후에 set & get 메서드를 통해서 접근할 수 있을 것이다.
그리고 PRIMITIVE 타입이 아닌 경우는 PUBLIC 으로 정의하였는데, 이유는 개인적 코드의 취향이다. authorith().get() 이런 코드가 싫고, authority.get() 이런 코드를 요즘 선호한다.

## METHOD

| METHOD              | VISIBILITY | ABSTRACT  | DESCRIPTION                    |
| ------------------- | ---------- | --------- | ------------------------------ |
| scheme(): String    | public     | -         | retreive scheme                |
| fragment(): String  | public     | -         | retrieve fragment              |
| scheme(v: String)   | public     | -         | set scheme                     |
| fragment(v: String) | public     | -         | set fragment                   |
| to(): String        | public     | -         | serialize identifier to string |

## MEMBER

| MEMBER       | TYPE                          | VISIBILITY | FINAL | DESCRIPTION |
| ------------ | ----------------------------- | ---------- | ----- | ----------- |
| \_\_scheme   | String                        | private    | -     | scheme      |
| authority    | Authority                     | public     | final | authority   |
| query        | HashMap&lt;String, String&gt; | public     | final | query       |
| path         | LinkedList&lt;String&gt;      | public     | final | path        |
| \_\_fragment | String                        | private    | -     | fragment    |

## TODO

__현재 이 클래스는 URI의 모든 기능을 제공하지 않는다. URI의 표준 스펙틀 잘 따르도록 업그레이드 해야 한다.__

__rebeccapurple.Authority.to(): String 은 serializable 객체의 기반 메서드일 수 있어서, 아직은 정의되지 않았지만, SERIALIZABLE 을 정의하면 변할 수 있는 메서드다. 다만 메서드 이름은 변경되지 않을 것이다.__
