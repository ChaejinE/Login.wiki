---
1. [☑️ JWT](#JWT)
2. [☑️ Server 기반 인증, Token 기반 인증](#Server-기반-인증과-Token-기반-인증)
3. [☑️ JWT 구조](#JWT-구조)
4. [☑️ Practice](#Practice)
---

# Reference
- [직접 만들어보며 이해하는 JWT](https://hudi.blog/self-made-jwt/)
- [JSON Web Token / JWT Raw Implementation in Python3](https://injaelee.medium.com/json-web-token-jwt-raw-implementation-in-python3-e6df3907b8c6)

# Overview

# JWT
- Json Web Token
  - RFC 7519 명세된 국제 표준
- 통신하는 주체들이 서로 JSON 형식을 사용해 안전하게 정보를 전송하기 위한 방법이다.
- 정보가 Token 자체에 포함된 Claim 기반 Token이다. (Self-Contained Claim)
- Authentication(인증), Authorization(권한부여)에 사용되는 것이 가장 일반적이다.
- 인증 절차 후 Server에서 JWT를 발급해주면, User는 이를 잘 보관하고 있다가 API 등 사용 시, Server에 JWT Token을 함께 제출하면서 행위에 대한 인가를 받을 수 있다.
- Hash, 비대칭 Key 방식을 사용해 서명하므로 무결성을 검증할 수 있다는 특징이 있다.
- URL에 대해 안전한 **URL-Safe** 문자열로 굿어되어 있으므로 어떤 경로로든 전송할 수 있다.

# Server 기반 인증과 Token 기반 인증
- HTTP는 Stateless 프로토콜이므로 각 요청이 독립적은 Transaction이다. 이는 인증에 성공하더라도 그 인증 상태가 어디에도 저장되지 않는다.
- 이를 극복하기 위해 여러 인증방법이 등장하면서 Server기반 인증, Token기반 인증 등이 나오게 되었다.

## Server 기반 인증
- User가 로그인에 성공하면, 서버에서 User에 대한 Session을 생성하고, Browser에는 Session ID를 저장하는 Cookie가 생성된다.
- Server는 이 Session ID를 통해 사용자를 식별하고, 정보를 저장,관리한다.
- 현대 대규모 트래픽 처리와 데이터 저장을 위한 서비스들은 일반적으로 수평적 서버 확장 즉, Scale-out을 한다. 이는 Session ID를 각 서버마다 접근할 수 있는 DB가 있거나, 없다면 local storage의 환경이 다르므로 User가 Login을 유지하는 데에 어려움이 있다.
  - 이를 해결하는 것은 운용중인 모든 서버 컴퓨터에서 User의 Session ID를 공유하는 것이다.

## Token 기반 인증
- Session 정보에는 일반적으로 User ID,Name,Authorization 등 여러 정보가 포함되어있다.
- Token 기반은 User 정보를 Server에 저장하지 않고, Server가 Browser로 JWT 같은 Token을 발급한다.
- Browser는 Token을 받아 저장하고, 요청 시 HTTP Header에 실어서 함께 전송한다.
  - Server는 이를 Verification이라 하고, User를 인가한다.
- Server는 **발급과 검증** 두 가지 역할만 할 뿐 정보를 갖고있지 않는 것이다. 저장 책임이 Server에서 Browser로 이동된 것이다.
  - 이로써 Scale-out 환경에서 매우 유리해진다.
- 하지만 User 정보가 Browser에 있어 노출되기 쉬우며, 이에따라 **민감한 정보를 담아서는 안되도록해야한다.**
- 또한 Token Size는 Session ID에 비해 용량이 큰데, **통신 Overhead**는 감안해야한다는 단점이 존재한다.
- 데이터를 직접 갖고있는 Claim 기반 토큰인 JWT는 토큰의 만료를 구현할 수 있게 되어있다.

# JWT 구조
- Header, Payload, Signature. 3 Parts로 구성되어있다.
- ```.```이 delimiter가 된다. ```Header.Payload.Signature```
- 각 요소는 JSON 형태로 표현되지만, 개행을 포함할 수 있으므로 한줄로 나타내기위해 최종적으로 Base64로 인코딩한다.

## Header
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
- ```alg``` 에는 암호화 알고리즘을 넣는다.
  - HMAC HSA256, RSA 등이 일반적이다.

## Payload
- User의 정보 혹은 데이터 속성 등을 나타내는 Claim 정보 단위로 구성된다.
- Claim은 Registered Claim, Public Claim, Private Claim 으로 구성되어 잇다.

### Registered Claim
- JWT 사양에 이미 정의된 Claim. 7개가있다.
- ```iss```: issuer, Token 발급자
- ```sub```: subject, Token Title
- ```aud```: Audience, Token 대상자
- ```exp```: Expiration Time, Token 만료 시각 (Numeric Data 형식)
- ```nbf```: Not Before, Token 활성 시각으로 이 시각 전에는 유효하지 않는다. (Numeric Data 형식)
- ```iat```: Issued At, Token 발급 시각 (Numeric Data 형식)
- ```jti```: JWT ID, JWT 식별자

## Public Claim
- 사람들에 의해 정의되는 Claim. 충돌 방지를 위해 URI 형태로 이름을 짓거나 [IANA JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml) 라는 곳에 직접 Claim을 등록해야된다.
- 사용자 인증 용도로 사용하면 크게 신경쓰지 않아도 좋다. 서버와 유저 사이 단순 통신을 넘어서 제 3자로 JWT 토큰을 사용해야할 때, 충돌이 일어나지 않도록 합의된 Claim이라고 생각하면 된다.

```json
{
  "email": "sample@domain.com",
  "profile": "http://domain.com/image.png",
  "http://domain.com/xxx/yyy/is_admin": true
}
```
- 등록된 public claim인 ```email```, ```profile```을 사용할 수도 있고, URI 형태로 사용할 수도 있다.

## Private Claim
- 서버와 클라이언트 사이에서만 협의된 Claim
- Public claim과 충돌이 일어나지 않게 사용하면 된다.

```json
{
  "user_id": "123456790",
  "user_age": 25
}
```

# Signature
- Signature를 통해 서버는 Header, Payload가 변조되었는지 그 무결성을 검증하고 보장할 수 있다.

```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```
- HMAC SHA256을 사용한 Signature 생성 pseudo-code 이다.
- 인코딩된 header, payload를 ```.```으로 이어 붙인 것을 sha256 알고리즘으로 HMAC으로 암호화한다.
- 이 또한 base64로 표현하여야한다. (base64시 생성되는 Padding은 제거한다.)
- HMAC(Keyed_hash Message Authentication Code) : 메시지 인증 코드(MAC)의 한 유형으로, 특정 key와 함께 특정 메시지를 hash로 만드는 암호화 방식이다.
  - 레인보우 테이블 기법의 해킹을 어렵게하기 위해 원문과 함께 Secret key를 더해 해싱하는 것이다.

# Practice
```python3
from typing import Union
import hashlib
import hmac
import base64
import json


"""
Reference : https://webisfree.com/2020-11-07/python-base64-%EC%9D%B8%EC%BD%94%EB%94%A9-%EB%94%94%EC%BD%94%EB%94%A9-%EB%B3%80%ED%99%98-%EB%B0%A9%EB%B2%95
"""


def convert_to_base64(data: Union[str, dict]) -> str:
    # Python에서 base64로 인코딩하려면 str type을 bytes type으로 인코딩, 디코딩하는 과정이 필요하다.
    try:
        data = json.dumps(data).encode("ascii")
    except TypeError:
        pass

    data = base64.urlsafe_b64encode(data)
    data = data.decode("ascii")
    data = data.strip("=")
    return data


def convert_base64to_origin(data: str):
    data = base64.urlsafe_b64decode(data)
    data = data.decode("ascii")
    return data


def generate_signature(header: str, payload: str, secret_key: bytes) -> str:
    data = f"{header}.{payload}"
    data = hmac.new(
        key=secret_key, msg=data.encode("ascii"), digestmod=hashlib.sha256
    ).digest()
    data = convert_to_base64(data)
    return data


def generate_jwt(header: str, payload: str, signature: str):
    return f"{header}.{payload}.{signature}"


header = {
    "alg": "HS256",
    "typ": "JWT",
}

payload = {
    "email": "myjwt@gmail.com",
    "name": "cjlotto",
    "isAdmin": True,
}

header = convert_to_base64(header)
payload = convert_to_base64(payload)
secret_key = b"secret_key"
signature = generate_signature(header, payload, secret_key)
jwt = generate_jwt(header, payload, signature)
print(jwt)
```