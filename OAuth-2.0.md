# Reference
- [OAuth 2.0 개념과 동작원리](https://hudi.blog/oauth-2.0/)
- [[Spring boot] Spring boot Security로 시작해보는 인증](https://blog.neonkid.xyz/236)

# Overview
- 사용자는 제 3의 서버를 통해서 Google, FaceBook, Twitter 같은 곳의 서비스를 이용하기 위해 ID/PWD를 줄 수 있을까? 보안적으로 매우 불안할 것이다.
- 제 3의 서버도 Google, FaceBook 등에 대한 정보를 갖고 있는 것에 부담스러울 수 없다. 이 정보를 탈취 당하면, 대부분의 사용자들은 같은 ID/PWD를 사용하므로 2차, 3차, ..., n차 피해가 발생할 수 있다.
- Google, FaceBook, Twitter 등도 제 3의 서버를 신뢰할 수 있는가 ? 자신들의 사용자 정보를 신뢰할 수 없는 제 3의 서버에 맡기는 것이 매우 불만족스러울 것이다.
- OAuth 이전에는 Google, Yahoo의 경우 개별 인증 방법을 사용하고, 개별적으로 개발/유지/보수를 했어야 했다. OAuth1.0, 1.0a 버전이 차례로 출시되면서 여러 안전하지 못한 사례들을 보완, 단순화하여 OAuth2.0 버전이 2012년에 등장하게 되었다.

# OAuth ?
- Google, Facebook, Twitter와 같은 플랫폼에서 사용자가 데이터에 접근하기 위해 해당 플랫폼을 간접적으로 서비스하고 있는 **제 3의 서버가 사용자의 접근 권한을 위임**받을 수 있는 **표준 프로토콜**이다.
- 제 3의 서버에서 서비스중인 것을 이용하는 유저가 타사 플랫폼 정보에 접근하기 위해 권한을 제 3의 서버 플랫폼에서 위임받는 것이다.

## Resource Owner
- 제 3의 서버의 서비스를 이용하면서 Google, FaceBook 등의 플랫폼에서 리소스를 소유하고있는 사용자를 의미한다.
- "구글 캘린더", "페이스북 친구 목록" 등

## Authorization & Resource Server
- Authorization Server : Resource Owner를 인증하고, Client에게 Access Token을 발급해주는 Server를 의미한다.
- Resource Server : 구글, 페이스북, 트위터 처럼 리소스를 갖고 있는 Server를 의미한다.
- 별개의 서버로 구성할지, 하나의 서버로 구성할지에 따라 Authorization Server, Resource Server가 나뉠 수도 하나의 서버로 구성될 수 있다.

## Client
- Resource Server의 자원을 이용하고자 하는 서비스. 즉, 개발하고자하는 서비스이다.
- Resource Owner와 헷갈리지 않도록 주의한다. 이는 단지 Resource & Authorization Server 입장에서 정의된 용어이다.

# Application 등록
- OAuth 2.0 서비스 이용 전에 선행되어야 하는 작업
- Client를 Resource Server에 등록해야된다. Redirect URI를 등록해야된다.

## Redirect URI
- OAuth 2.0 서비스에서 인증을 마치고, 사용자를 Redirection 시키는 위치를 뜻한다.
- Authorization Code를 중간에 탈취당할 위험성을 없애기 위해 Redirect URI를 등록해야된다.
- 기본적으로 Redirect URI는 https만 허용된다.
  - **loop back인 localhost는 예외로 http가 허용**된다.

## Client ID, Client Secret
- 등록과정을 마치면, Client ID/Secret을 얻는다.
- Client ID/Secret은 Access Token을 획득하는데 사용된다.
- Client ID는 public이지만, Secret은 절대 유출되면 안되는 중요한 보안정보이다.

# Action
<img width="705" alt="image" src="https://github.com/ChaejinE/Login/assets/69780812/f7b87b61-5a51-4d1c-ba3f-82a09b5bc9af">

## 1 - 2 로그인 요청
- 구글로 로그인하기 등의 버튼으로 로그인 요청
- Client가 OAuth 프로세스를 시작하기 위해 브라우저를 Authorization Server로 보내준다.
  - Client는 Authorization Server가 제공하는 Authorization URL에 ```response_type```, ```client_id```, ```redirect_uri```, ```scope``` 등 매개변수를 쿼리 스트링으로 포함하여 보낸다.

```
https://authorization-server.com/auth?response_type=code
&client_id=29352735982374239857
&redirect_uri=https://example-app.com/callback
&scope=create+delete
```
- 가령 ```https://authorization-server.com/auth```가 Authorization URL 이면, Client는 위 URL을 빌드한다.
- ```response_type``` : 반드시 code로 값을 설정하고, 인증 성공할 경우 Client는 뒤에 적어줄 Authorization Code를 받을 수 있다.
- ```client_id``` : Application을 생성했을 때, 발급받는다.
- ```redirect_uri``` : Application 생성 시 등록한 URI다.
- ```scope``` : Client 부여받은 리소스 접근 권한이다.

## 3 - 4 로그인 페이지 제공, ID/PW 제공
- Resource Owner는 Authorization URL로 이동 후 로그인하여 인증한다.

## 5 - 6 Authorization Code 발급, Redirect
- 인증 성공 시, Authorization Server는 제공된 Redirect URI로 Resource Owner를 Redirection 시킨다.
- Redirection 시, 해당 URI에 **Authorization Code를 포함해 사용자를 Redirection**시켜준다.
  - 구글의 경우에는 Authorization Code를 쿼리 스트링에 포함한다.
- 여기서 Authorization Code는 **Client가 Access Token을 획득하기 위해 사용하는 임시 코드**다.
  - Code가 수명이 대략 1 ~ 10분으로 짧다.

## 7 - 8 Authorization Code와 Access Token 교환
- Client는 Authorization Server에 Authorization Code를 전달하고 Access Token을 응답받아 이 때, 발급받은 Resource Owner의 Access Token을 저장한다.
- Client는 저장한 Access Token을 가지고 이후에 Resource Server에있는 Resource Owner의 리소스에 접근하기 위해서 Access Token을 사용한다.
  - 이 때, Access Token은 유출이 되어서는 안된다. 제 3자가 가로채지 못하도록 HTTPS 연결을 통해서만 사용될 수 있다.

```
POST /oauth/token HTTP/1.1
Host: authorization-server.com

grant_type=authorization_code
&code=xxxxxxxxxxx
&redirect_uri=https://example-app.com/redirect
&client_id=xxxxxxxxxx
&client_secret=xxxxxxxxxx
```
- Authorization Code, Access Token의 교환은 token endpoint에서 이뤄진다.
- 위는 Access Token을 받기위한 HTTP 요청의 예시이며, applcation/x-www-form-urlencoded 형식에 맞춰 전달해야된다.
- ```grant_type``` : ***항상 authorization_code로 설정***되어야된다. (사실 타입이 4가지정도 있다. 자주 사용되는 탕비이 Authorization Code Grant Type인 것이다.)
- ```code``` : 발급 받은 Authorization Code
- ```redirect_uri``` : Redirect URI
- ```client_secret``` : Client Secret이 발급된 경우, 포함하여 요청해야된다. RFC 표준상 필수는 아니다.

## 9 Login 성공
- Client는 Resource Owner에게 로그인 성공을 알린다.

## 10 - 13 Access Token으로 리소스 접근
- 이후 Resource Owner가 Resource Server의 리소스가 필요한 기능에대해 Client에 요청하면, 발급 받아 저장해둔 Resource Owner의 Access Token을 사용해 제한된 리소스에 접근하고, Resource Owner에게 서비스를 제공한다.

# Authorization Code가 필요한 이유
- Authorization Code를 발급받고 Access Token을 획득하는 과정이 있는 이유는 Client가 직접 받으려면 URL 자체에 실어서 보낸 방법만 존재하여 브라우저에서 데이터가 곧바로 노출되기 때문이다.
- Access Token은 노출되어서는 안되는 데이터이므로 Authorization Code를 사용해 교환하는 것이다.
- 통상 Redirect URL을 프론트 엔드 주소로 설정하여 Authorization Code가 전달되고, Authorization Code는 프론트엔드에서 백엔드로 전달된다.
- 비로소 백엔드는 Authorization Server의 token endpoint로 요청해 Access Token을 발급받는다.
  - 이는 백엔드 Application과 OAuth 서비스의 Back-channel로 전송되므로 Access Token을 가로챌 수 없게 된다.