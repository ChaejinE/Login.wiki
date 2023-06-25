---
1. [☑️ OAuth Bearer token vs JWT](#OAuth-Bearer-token-vs-JWT)
---

# Reference
- [JWT와 OAuth 차이점](https://lewis-kku.tistory.com/34)
- [[Backend] JWT와 OAuth의 관계](https://jeonyoungho.github.io/posts/JWT%EC%99%80-OAuth%EC%9D%98-%EA%B4%80%EA%B3%84/)

# Overview
- JWT가 과일(Token의 하나의 형식)이라면 OAuth는 과일을 담는 상자(Framework)
- JWT는 Token의 종류, OAuth는 Token을 발급하고, 인증하는 Open Standard Protocol이다.

# OAuth Bearer token vs JWT
- OAuth Token은 사용자의 정보와 같은 중요 정보가 있는 Token이 아니다. 그리고 사용자도 이 Token이 가지고 있는 정보에 대해서는 아는 바가 없다.
- OAuth Token이 가지고 있는 정보는 일련의 랜덤 문자열로, OAuth Framework로 들어가서 해당 정보가 저장되어있는 주소를 확인할 수 있는 인식표로 일종의 Pointer다.
- JWT는 명확한 정보를 가지고 있는 Token이며 속성 정보에 따라 Size가 클 수 있다. (Overhead)

```
{
	"token_type":"bearer",
	"access_token":"eyJ0eXAiOiJKV1QiLCJh",
	"expires_in":20,
	"refresh_token":"fdb8fdbecf1d03ce5e6125c067733c0d51de209c"
}
```
- goolge에서 token endpoint에서 발급되는 토큰의 예시다.
- 구글 로그인 수행 시, 구축한 Server는 google로 부터 accessToken 객체를 얻을 수 있는 것이다.
- OAuth에서 주로 사용하는 bearer 라는 Token의 일종이며 유저 정보와 같은 명확한 정보를 담고 있지는 않고, 다시 구글 서버로 API 요청을 보내야만 회원의 정보를 받아오기 위한 용도이다.
- JWT는 토큰 자체에 유저 정보를 담고있어 HTTP로 실어 전달하므로 유저 세션을 유지할 필요가 없어 가볍게 데이터를 주고 받을 수 있는 장점이있기도하다.