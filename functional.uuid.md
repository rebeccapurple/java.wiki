# [FUNCTIONAL] UUID

## CONSTANT

| MEMBER                         | TYPE           | DESCRIPTION                                                       |
| ------------------------------ | -------------- | ----------------------------------------------------------------- |
| functional.uuid.namespace.dns  | java.util.UUID | default namespace for dns "6ba7b810-9dad-11d1-80b4-00c04fd430c8"  |
| functional.uuid.namespace.url  | java.util.UUID | default naemspace for url "6ba7b811-9dad-11d1-80b4-00c04fd430c8"  |
| functional.uuid.namespace.oid  | java.util.UUID | default namespace for oid "6ba7b812-9dad-11d1-80b4-00c04fd430c8"  |
| functional.uuid.namespace.x500 | java.util.UUID | default namespace for x500 "6ba7b814-9dad-11d1-80b4-00c04fd430c8" |

## METHOD

| METHOD                                                                        | SYNCHRONIZED | DESCRIPTION                                                                  |
| ----------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------- |
| functional.uuid.set(v: UUID)                                                  | synchronized | set default base uuid                                                        |
| functional.uuid.to.bytes(v: UUID): byte[]                                     | -            | convert uuid to byte array                                                   |
| functional.uuid.node(v: long)                                                 | -            | set node information                                                         |
| functional.uuid.from(bytes: byte[]): UUID                                     | -            | generate uuid from byte array                                                |
| functional.uuid.from(name: String): UUID                                      | -            | generate uuid from string (uuid style's string)                              |
| functional.uuid.from(name: String, namespace: UUID, md: MessageDigest): UUID  | -            | generate uuid from input string, base namespace and message digest           |
| functional.uuid.from(bytes: byte[], namespace: UUID, md: MessageDigest): UUID | -            | generate uuid from input byte array, base namespace and message digest       |
| functional.uuid.from(name: String, md: MessageDigest): UUID                   | -            | generate uuid from input string and message digest (use default namespace)   |
| functional.uuid.from(bytes: byte[], md: MessageDigest): UUID                  | -            | generate uuid from input bytes and message digest (use default namespace)    |
| functional.uuid.v1(): UUID                                                    | -            | generate time based uuid (version 1)                                         |
| functional.uuid.v1(millisecond: long): UUID                                   | -            | generate time based uuid using given millisecond (version 1)                 |
| functional.uuid.v1(millisecond: long, nano: long): UUID                       | -            | generate time based uuid using given millisecond and nano second (version 1) |
| functional.uuid.v3(name: String): UUID                                        | -            | generate name based uuid (version 3, md5)                                    |
| functional.uuid.v3(bytes: byte[]): UUID                                       | -            | generate name based uuid (version 3, md5)                                    |
| functional.uuid.v3(name: String, namespace: UUID): UUID                       | -            | generate name based uuid with specified namespace (version 3, md5)           |
| functional.uuid.v3(bytes: byte[], namespace: UUID): UUID                      | -            | generate name based uuid with specified namespace (version 3, md5)           |
| functional.uuid.v4(): UUID                                                    | -            | generate random based uuid (version 4)                                       |
| functional.uuid.v5(name: String): UUID                                        | -            | ganerate name based uuid (version 5, sha-1)                                  |
| functional.uuid.v5(bytes: byte[]): UUID                                       | -            | generate name based uuid (version 5, sha-1)                                  |
| functional.uuid.v5(name: String, namespace: UUID): UUID                       | -            | generate name based uuid with specified namespace (version 5, sha-1)         |
| functional.uuid.v5(bytes: byte[], namespace: UUID): UUID                      | -            | generate name based uuid with specified namespace (version 5, sha-1)         |

### functional.uuid.set(v: UUID)

functional.uuid.v5(...) 함수를 사용할 때, 사용할 기본 네임스페이스를 설정하지 않는 경우 설정된 네임스페이스를 사용하게 된다. 기본 값은 NULL 이며, 만약애 functional.uuid.namespace.url 을 사용한다. 네임스페이스를 설정하지 않고 UUID 를 생성하려 할 때, 기본적으로 사용하게 될 네임스페이스를 설정하는 함수이다. 보통 어플리케이션에 초기화될 때 정의한다.

__PARAMETER__

| PARAMETER | TYPE | IN/OUT | DESCRIPTION |
| --------- | ---- | ------ | ----------- |
| v         | UUID | IN     | uuid        |

__EXAMPLE__

```
functional.uuid.set(functional.uuid.from("6ba7b814-9dad-11d1-80b4-00c04fd430c8"));
```

### functional.uuid.to.bytes(v: UUID): byte[]

이 함수는 UUID 객체를 바이트 배열로 출력해주는 함수이다.

__PARAMETER__

| PARAMETER | TYPE | IN/OUT | SYNCHRONIZED | DESCRIPTION |
| --------- | ---- | ------ | ------------ | ----------- |
| v         | UUID | IN     | -            | uuid 객체   |

__RETURN__

| TYPE   | DESCRIPTION                                 |
| ------ | ------------------------------------------- |
| byte[] | byte array to be generated from uuid object |

__EXAMPLE__

```
byte[] bytes = functional.uuid.to.bytes(functional.uuid.namespace.dns);
```

### functional.uuid.node(v: long)

이 함수는 타임 기반의 UUID 의 노드 정보를 설정하는 함수이다. 이 함수는 functional.uuid.namespace.set(...) 함수와 동일하게 보통 어플리케이션 초기화 시에 정의한다.

__PARAMETER__

| PARAMETER | TYPE | IN/OUT | DESCRIPTION |
| --------- | ---- | ------ | ----------- |
| v         | long | IN     | node value  |

> 이전에 MAC ADDRESS 를 가지고 와서 NODE 정보를 설정하는 부분이 있었는데, 아직 찾지 못했다. 찾으면 예제로 등록해 놓자.

### functional.uuid.from(bytes: byte[]): UUID

바이트 배열로 부터 UUID 를 만드는 함수이다. 이 함수는 바이트 배열을 단순히 MOST SIGNIFICANT BITS, LEAST SIGNIFICANT BITS 값으로 변경하는 것이다. 그렇기에 파라미터의 값은 NOT NULL 이면서, 길이가 16 바이트보다 커야 한다.

__PARAMETER__

| PARARMETER | TYPE   | IN/OUT | DESCRIPTION |
| ---------- | ------ | ------ | ----------- |
| bytes      | byte[] | IN     | byte array  |

__RETURN__

| TYPE | DESCRIPTION                          |
| ---- | ------------------------------------ |
| UUID | uuid to be converted from byte array |

__EXAMPLE__

```
byte[] bytes = { 0x6b, 0xa7, 0xb8, 0x10, 0x9d, 0xad, 0x11, 0xd1, 0x80, 0xb4, 0x00, 0xc0, 0x4f, 0xd4, 0x30, 0xc8 };
UUID uuid = functional.uuid.from(bytes);
```

### functional.uuid.from(name: String): UUID

이 함수는 UUID 스타일의 문자열을 UUID 로 변경하는 함수이다. 즉 "6ba7b810-9dad-11d1-80b4-00c04fd430c8" 이런 16자리의 헥사코드 스타일의 문자열을 각각의 MOST SIGNIFICANT BITS & LEAST SIGNIFICANT BITS 로 변경한다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION                                                  |
| --------- | ------ | ------ | ------------------------------------------------------------ |
| name      | String | IN     | uuid style's string ("6ba7b810-9dad-11d1-80b4-00c04fd430c8") |

__RETURN__

| TYPE | DESCRIPTION                                   |
| ---- | --------------------------------------------- |
| UUID | uuid to be converted from uuid style's string |

__EXAMPLE__

```
UUID uuid = functional.uuid.from("6ba7b810-9dad-11d1-80b4-00c04fd430c8");
```

### functional.uuid.from(name: String, namespace: UUID, md: MessageDigest): UUID

특정 문자열을 UUID 로 변경하는 함수로, 이 함수는 실제 표준 스펙과 달리 여러 타입의 MessageDigest 를 설정할 수 있도록 해 놓았다. 이 함수를 사용하면 사용자는 RFC 문서의 스펙에 따르지 않고, 커스터마이즈 할 수 있다. 이 함수를 사용하면 버전 코드가 삽입되지 않는다.

__PARAMETER__

| PARAMETER | TYPE          | IN/OUT | DESCRIPTION       |
| --------- | ------------- | ------ | ----------------- |
| name      | String        | IN     | input value       |
| namespace | UUID          | IN     | default namespace |
| md        | MessageDigest | IN     | message digest    |

__RETURN__

| TYPE | DESCRIPTION                                                       |
| ---- | ----------------------------------------------------------------- |
| UUID | uuid to be generated by input value, namespace and message digest |

__EXAMPLE__

```
UUID uuid = functional.uuid.from("hello world", functional.uuid.namespace.url, MessageDigest.getInstance("SHA-1"));
```

### functional.uuid.from(bytes: byte[], namespace: UUID, md: MessageDigest): UUID

특정 문자열을 UUID 로 변경하는 함수로, 이 함수는 실제 표준 스펙과 달리 여러 타입의 MessageDigest 를 설정할 수 있도록 해 놓았다. 이 함수를 사용하면 사용자는 RFC 문서의 스펙에 따르지 않고, 커스터마이즈 할 수 있다. 이 함수를 사용하면 버전 코드가 삽입되지 않는다.

__PARAMETER__

| PARAMETER | TYPE          | IN/OUT | DESCRIPTION       |
| --------- | ------------- | ------ | ----------------- |
| bytes     | byte[]        | IN     | input value       |
| namespace | UUID          | IN     | default namespace |
| md        | MessageDigest | IN     | message digest    |

__RETURN__

| TYPE | DESCRIPTION                                                       |
| ---- | ----------------------------------------------------------------- |
| UUID | uuid to be generated by input value, namespace and message digest |

__EXAMPLE__

```
UUID uuid = functional.uuid.from("hello world".getBytes("UTF-8"), functional.uuid.namespace.url, MessageDigest.getInstance("SHA-1"));
```

### functional.uuid.v1(): UUID

이 함수는 TIME BASED UUID 를 생성한다. 기준 시간은 시스템 시간을 사용한다.

__RETURN__

| TYPE | DESCRIPTION                                 |
| ---- | ------------------------------------------- |
| UUID | time based uuid to be generated (version 1) |

__EXAMPLE__

```
UUID uuid = functional.uuid.v1();
```

### functional.uuid.v1(millisecond: long): UUID

이 함수는 VERSION 1 의 TIME BASED UUID 를 생성한다. 이 함수는 주어진 밀리세컨드를 바탕으로 만들어지며, 나노 세켠드는 시스템에서 주어진 값을 가지고 생성을 한다.

__PARAMETER__

| PARAMETER   | TYPE | IN/OUT | DESCRIPTION |
| ----------- | ---- | ------ | ----------- |
| millisecond | long | IN     | millisecond |

__RETURN__

| TYPE | DESCRIPTION                                 |
| ---- | ------------------------------------------- |
| UUID | time based uuid to be generated (version 1) |

__EXAMPLE__

```
UUID uuid = functional.uuid.v1(1525412694L);
```

### functional.uuid.v1(millisecond: long, nano: long): UUID

이 함수는 VERSION 1 의 TIME BASED UUID 를 생성한다. 이 함수에 파라미터가 같으면 항상 같은 값의 UUID를 출력하게 된다. 다만, PURE 하지 않은 이유는 노드 정보가 글로벌하게 설정되기 때문이다. 이 값이 외부에서 변하면 리턴 값은 달라질 수 있다.

__PARAMETER__

| PARAMETER   | TYPE | IN/OUT | DESCRIPTION |
| ----------- | ---- | ------ | ----------- |
| millisecond | long | IN     | millisecond |
| nano        | long | IN     | nano        |

__RETURN__

| TYPE | DESCRIPTION                                 |
| ---- | ------------------------------------------- |
| UUID | time based uuid to be generated (version 1) |

__EXAMPLE__

```
UUID uuid = functional.uuid.v1(1525412694L, 401463260L);
```

### functional.uuid.v3(name: String): UUID

이 함수는 파라미터로 주어진 값을 MD5 를 이용해서 UUID 생성한다. 버전3의 UUID를 생성하는 함수이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION |
| --------- | ------ | ------ | ----------- |
| name      | String | IN     | input value |

__RETURN__

| TYPE | DESCRIPTION                                           |
| ---- | ----------------------------------------------------- |
| UUID | name based uuid to be generated using md5 (version 3) |

__EXAMPLE__

```
functional.uuid.v3("hello");
```

### functional.uuid.v3(bytes: byte[]): UUID

이 함수는 파라미터로 주어진 바이트 배열을 VERSION 3의 NAME BASED UUID 를 생성한다. 버전 3의 UUID는 MD5 기반이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION |
| --------- | ------ | ------ | ----------- |
| bytes     | byte[] | IN     | input value |

__RETURN__

| TYPE | DESCRIPTION                                           |
| ---- | ----------------------------------------------------- |
| UUID | name based uuid to be generated using md5 (version 3) |

__EXAMPLE__

```
functional.uuid.v3("hello".getBytes("UTF-8"));
```

### functional.uuid.v3(name: String, namespace: UUID): UUID

이 함수는 기본적으로 설정된 UUID 를 사용하는 것이 아니라 사용자가 설정한 기반 UUID 와 문자열을 가지고 UUID 를 만든다. VERSION 3의 UUID 를 만들며, MD5 기반이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION    |
| --------- | ------ | ------ | -------------- |
| name      | String | IN     | input value    |
| namespace | UUID   | IN     | base namespace |

__RETURN__

| TYPE | DESCRIPTION                                           |
| ---- | ----------------------------------------------------- |
| UUID | name based uuid to be generated using md5 (version 3) |

__EXAMPLE__

```
functional.uuid.v3("hello", functional.uuid.namespace.dns);
```

### functional.uuid.v3(bytes: byte[], namespace: UUID): UUID

이 함수는 기본적으로 설정된 UUID 를 사용하는 것이 아니라 사용자가 설정한 기반 UUID 와 바이트 배열을 가지고 UUID 를 만든다. VERSION 3의 UUID 를 만들며, MD5 기반이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION    |
| --------- | ------ | ------ | -------------- |
| bytes     | byte[] | IN     | input value    |
| namespace | UUID   | IN     | base namespace |

__RETURN__

| TYPE | DESCRIPTION                                           |
| ---- | ----------------------------------------------------- |
| UUID | name based uuid to be generated using md5 (version 3) |

__EXAMPLE__

```
functional.uuid.v3("hello".getBytes("UTF-8"), functional.uuid.namespace.dns);
```

### functional.uuid.v4(): UUID

이 함수는 RANDOM BASED UUID 를 생성한다.

__RETURN__

| TYPE | DESCRIPTION                   |
| ---- | ----------------------------- |
| UUID | random based uuid (version 4) |

__EXAMPLE__

```
UUID uuid = functional.uuid.v4();
```

### functional.uuid.v5(name: String): UUID

이 함수는 sha-1 으로 생성된 version 5 의 UUID를 생성하는 함수이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION    |
| --------- | ------ | ------ | -------------- |
| name      | String | IN     | input value    |

__RETURN__

| TYPE | DESCRIPTION                                             |
| ---- | ------------------------------------------------------- |
| UUID | name based uuid to be generated using sha-1 (version 5) |

__EXAMPLE__

```
functional.uuid.v5("hello");
```

### functional.uuid.v5(bytes: byte[]): UUID

이 함수는 sha-1 으로 생성된 version 5 의 UUID를 생성하는 함수이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION    |
| --------- | ------ | ------ | -------------- |
| bytes     | byte[] | IN     | input value    |

__RETURN__

| TYPE | DESCRIPTION                                             |
| ---- | ------------------------------------------------------- |
| UUID | name based uuid to be generated using sha-1 (version 5) |

__EXAMPLE__

```
functional.uuid.v5("hello".getBytes("UTF-8"));
```

### functional.uuid.v5(name: String, namespace: UUID): UUID

이 함수는 sha-1 으로 생성된 version 5 의 UUID 를 생성하는 함수이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION    |
| --------- | ------ | ------ | -------------- |
| name      | String | IN     | input value    |
| namespace | UUID   | IN     | base namespace |

__RETURN__

| TYPE | DESCRIPTION                                           |
| ---- | ----------------------------------------------------- |
| UUID | name based uuid to be generated using md5 (version 3) |

__EXAMPLE__

```
functional.uuid.v5("hello", functional.uuid.namespace.dns);
```

### functional.uuid.v5(bytes: byte[], namespace: UUID): UUID

이 함수는 sha-1 으로 생성된 version 5 의 UUID 를 생성하는 함수이다.

__PARAMETER__

| PARAMETER | TYPE   | IN/OUT | DESCRIPTION    |
| --------- | ------ | ------ | -------------- |
| bytes     | byte[] | IN     | input value    |
| namespace | UUID   | IN     | base namespace |

__RETURN__

| TYPE | DESCRIPTION                                           |
| ---- | ----------------------------------------------------- |
| UUID | name based uuid to be generated using md5 (version 5) |

__EXAMPLE__

```
functional.uuid.v5("hello".getBytes("UTF-8"), functional.uuid.namespace.dns);
```
