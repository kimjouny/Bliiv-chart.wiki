DS_STORE 파일이란 Desktop Services Store의 약자로 애플에서 정의한 파일 포맷이다.

이런 형식의 파일은 git 저장소에 올리는 것은 부적절하다고 느꼈고 형상 관리에서 예외 처리를 했다.

```
vim .gitignore
```
> Project에 원하지 않는 Backup File이나 Log File , 혹은 컴파일 된 파일들을 Git에서 제외시킬수 있는 설정 File 생성

_.gitignore_
```
**/DS_Store
```
이렇게 작성하면 모든 경로의 DS_Store를 예외처리 할 수 있다.