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

| scheme(protocol) | host | (port) | resource |
|:----------------:|:---:|:---:|:---:|
| http:// | www.example.com | (:80) | /folder/file.html |

위에서 포트까지의 부분이 같다면 같은 출처로, 다르다면 다른 출처로 식별된다.

그러나, 이런 정책이 모든 요청에 동일하지 않다.

* `<img>` `<link>` `<script>` `<video>` `<audio>` `<object>` `<embed>` 등

이러한 태그에는 SOP가 적용되지 않는다.

**SOP**는 script에서 `XMLHttpRequest`나 `FetchAPI`를 사용해 다른 출처 리소스 요청 시 적용된다.

결론은, 이 SOP 적용되는 방식으로 다른 출처의 자원에 접근했기 때문에 CORS error가 발생한 것.

## 그런데 왜 로컬에서🤷‍♂️

```javascript
<script type="module" src="chart-bliiv.js"></script>
```
하지만, 이 부분은
1. `XMLHttpRequest`나 `FetchAPI`도 아니고
2. 동일경로니까 **다른 출처 자원**도 아닌데

왜 SOP에 위배될까?

## type="module"
[MDN-JavaScript modules](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Modules)에 따르면 `type="module"`로 설정한 `<script>`가 포함된 HTML 파일을 local에서 로드할 경우 _자바스크립트 모듈 보안 요구사항_ 으로 인해 CORS ERR가 발생한다고 한다.

## origin "null"
같은 경로에 대한 자원을 요청했지만 출처가 null로 넘어왔고 CORS 정책에 따라 제한되었다.

이에 대한 이유는, 웹에서 local 파일에 대한 접근 방지를 목적으로 이러한 방식을 사용한다고 한다.
즉, `null/**.js` 의 경로로 요청한 것이 되어 CORS 에러가 발생한다.

그렇기 때문에, 서버에 배포하여 `프로토콜` `호스트` `포트` 를 동일하게 만들어 CORS 에러가 없어졌던 것이다.
