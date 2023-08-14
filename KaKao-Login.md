1. [KaKao Application](https://developers.kakao.com/docs/latest/ko/getting-started/app) 접속
2. Application 추가

<div align="center">

<img width="500" height="300" src=https://github.com/ChaejinE/Login/assets/69780812/460329c9-6799-49d1-a727-a62b30743be2/>

</div>

3. Client_ID 기록 - kakao에서는 ```REST_API``` key가 Client_ID다.

<div align="center">

<img width="500" height="300" src=https://github.com/ChaejinE/Login/assets/69780812/46b8a781-0350-43c8-84ad-23df006c7685 />

</div>

4. Redirect URI 등록

<div align="center">

<img width="500" height="300" src=https://github.com/ChaejinE/Login/assets/69780812/8c27d16d-af9a-43e0-b7e3-d500e3193684 />

</div>

5. 플랫폼 메뉴에서 Site Domain 등록

<div align="center">

<img width="500" height="300" src=https://github.com/ChaejinE/Login/assets/69780812/de4f97a0-6dc2-4d66-8672-b3a1c2eff431 />

</div>

6-1. Frontend 에서 인가 페이지 가기
```js
const kakao_url = "https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=${REST_KEY}&redirect_uri=http://localhost:3000"

...

<button onClick={() => { window.location.href = kakao_url; }} className="btn btn-outline-light btn-lg px-5">KaKao</button>
```

<div align="center">

<img width="493" alt="image" src="https://github.com/ChaejinE/Login/assets/69780812/9f294f3f-83a8-421c-947c-ffad2311bfde">

<img width="549" alt="image" src="https://github.com/ChaejinE/Login/assets/69780812/3fee9b4b-fb99-4fce-bae6-1af63d3e6e5f">

</div>

6-2. Backend 에서 인가 페이지 가기
- redirect_url을 axios로 전달받아 db에서 client_id와 결합해 Redirect를 return 하였으나 CORS 에러가 발생했다.
- [이 내용](https://devtalk.kakao.com/t/topic/126926)을 참고해보니, axios로는 인가코드요청(authorize)은 카카오측 페이지 이동 후, 리다이렉트 하므로 요청이 불가능한 것으로 판단되었다.
