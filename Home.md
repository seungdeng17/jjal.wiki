### client
- react
- recoil
- react-query

### server
- express
- mongoDB
- s3
- web socket

<br/>
<hr/>

### API

base path: /api

|URL|Method|Params|Description|
|:---:|:---:|:---:|:---:|
|/image|GET|page(number)|페이지별 게시물|
|/image|POST|key(string), image_url(string), tag(string[])|이미지 등록 요청|

<br/>
<hr/>

### 중복 추천 처리 - 아이피
```javascript
var ip = req.headers['x-forwarded-for'] || req.socket.remoteAddress 
```
https://stackoverflow.com/questions/10849687/express-js-how-to-get-remote-client-address

<br/>

### 푸시 메시지 필터
socket 연결시 고유 아이디를 key로 서버에서 map 데이터를 구성 / key(소켓 아이디): value(클라이언트에서 조회중인 게시물 아이디)
<br/>
클라이언트에서 특정 게시물 조회시 payload에 post id를 담아 메시지 보내야함

<br/>
