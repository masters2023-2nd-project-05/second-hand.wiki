# 주요 기능

## 1. OAuth2.0을 적용한 회원가입 및 회원 인증 절차
- 사용자 데이터에 대한 보안과 편의성을 위해 OAuth 2.0을 사용하여 회원가입을 할 수 있도록 구현하였습니다.
- OAuth 서버를 통해 사용자 인증을 완료한 후, 잠시 session에 이 데이터를 저장합니다. 사용자로부터 추가로 필요한 지역 정보를 입력받아 회원가입을 완료하고 이 정보를 데이터베이스에 저장합니다.
- OAuth 서버 인증 이후 유효시간 30분 이후에 추가 정보 입력을 시도할 경우, 예외가 발생하여 처음부터 다시 처음부터 가입 절차를 거쳐야 합니다.

#### OAuth 회원가입 및 로그인 Sequence Diagram
```mermaid
sequenceDiagram
    participant User as 사용자
    participant Client as Web server
    participant Server as WAS
    participant OAuthServer as OAuth 서버

    User ->> Client: 인증 요청
    Client ->> User: 리다이렉트 URL 생성
    User -->> Client: 사용자 리다이렉션
    Client ->> OAuthServer: 사용자 인증 및 권한 부여 요청
    OAuthServer -->> Client: 사용자 인증 및 권한 부여 확인
    Client ->> Server: 회원가입 요청
    activate Server
    Server ->> OAuthServer: 회원 정보 요청
    OAuthServer -->> Server: 회원 정보 반환
    Server -->> Server: Server Session에 회원 정보 임시 저장
    Server -->> Client: 추가 지역 정보 필요 요청
    deactivate Server
    Client ->> User: 지역 정보 입력 폼 표시
    User -->> Client: 지역 정보 제출
    Client ->> Server: 지역 정보와 SID 전달
    activate Server
    Server -->> Server: 회원가입 로직 처리
    Server -->> Client: 회원가입 완료 응답
    deactivate Server
    Client -->> User: 로그인 페이지로 리다이렉션
    User ->> Client: 로그인 요청
    Client ->> Server: 로그인 요청
    activate Server
    Server -->> Server: Jwt 토큰 발급
    Server -->> Client: 로그인 완료 및 토큰 응답
    deactivate Server
    Client -->> User: 로그인 완료 및 토큰 응답
```

#### 사용자 권한이 필요한 요청을 했을 때 Sequence Diagram
- 사용자 권한 이 필요한 요청을 했을 때 다음과 같이 요청마다 사용자 정보를 `Authorization` header에서 추출하여 사용합니다.

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Filter as Servlet Filter
    participant Jwt as JwtUtil
    participant Context as Authorization Context
    participant Controller as Controller
    participant Service as Service

    Client ->> Filter: 보호된 페이지 요청
    Filter ->> Jwt: Authorization 헤더에서 토큰 추출
    activate Jwt
    Jwt -->> Jwt: 토큰 유효성 검증
    Jwt -->> Jwt: 클레임 추출
    Jwt -->> Filter: 클레임 전달
    deactivate Jwt
    Filter ->> Context: 클레임 저장
    Context -->> Controller: 사용자 정보 및 권한 추출
    Controller ->> Service: 요청 전달
    activate Service
    Service -->> Controller: 응답 반환
    deactivate Service
    Controller -->> Filter: 응답 반환
    Filter -->> Client: 응답 반환
```

## 2. 실시간 채팅 및 알람 구조

