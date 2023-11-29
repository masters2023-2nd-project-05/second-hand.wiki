## 1:1 채팅방 
![Simulator Screen Recording - iPhone 14 Pro - 2023-11-21 at 17 35 45](https://github.com/masters2023-2nd-project-05/second-hand/assets/88966578/9274c407-8872-404e-905a-a429863186e7)

## 🔩 Tech Stack 
- CollectionView 
- DiffableDataSource 
- Web Socket 통신 (Stomp)

## ✒️ Description 
- 상대방과 1:1 채팅을 할 수 있는 채팅방입니다. 
- connect -> subscribe 이후, 서버로부터 수신되는 메세지(published message)를 받으면 , 말풍선으로 보여줍니다.  
- SwiftStomp[[link](https://github.com/Romixery/SwiftStomp)] 라이브러리를 사용하였습니다.
   - Connect 요청을 할 때, 서버에서 로그인 정보를 확인하기 위해 로그인토큰을 헤더에 포함해야 할 필요가 생겨서 요청헤더에 로그인토큰을 포함하는 connect 메소드를 재구현하여 사용하였습니다.   