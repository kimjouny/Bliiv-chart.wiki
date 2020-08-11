## Error message

```javascript
<script type="module" src="chart-bliiv.js"></script>
```

모듈화를 위해 다음과 같이 코드를 분리하였다.

> Access to script at 'file:///Users/kimjouny/Desktop/chart-bliiv/chart-bliiv.js' from origin 'null' has been blocked by CORS policy: Cross origin requests are only supported for protocol schemes: http, data, chrome, chrome-extension, https.
chart-bliiv.js:1 Failed to load resource: 

그 결과 이러한 에러가 발생했고, 렌더 또한 되지 않았다.

## Solution : http-server

http-server 패키지가 없을 경우,

```
npm install http-server -g
```

전역 옵션으로 설치한다.

```
npx http-server
```
실행 명령어.

```
http://localhost:8080
```
으로 접속하면 원활하게 실행될 것이다.

> 포트 바꾸고 싶을 때 :: npx http-server -p [port]

## 원인 : SOP
### SOP(Same Origin Policy - 동일 출처 정책)
어떤 출처에서 불러온 문서/스크립트가 다른 출처의 리소스와 상호작용을 제한하는 것이 브라우저 보안 방식
이 때, 같은 출처 여부를 식별하는 기준은 URI의 '`protocol`, `host`, `port`'의 일치이다.
<table>
  <tr>
    <td><b>scheme(protocol)</b></td><td><b>host</b></td><td><b>port</b></td><td><b>resource</b></td>
  </tr>
</table>