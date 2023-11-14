![동네설정 드롭다운 메뉴](https://github.com/masters2023-2nd-project-05/second-hand/assets/88966578/0b77ca89-c51a-4029-bf80-9342aa1de891)

## 🔩 Tech Stack 
- CollectionView 
- DiffableDataSource 
- RxSwift 

## ✒️ Description 
- 행정구역명으로 해당지역을 검색하고, "내 동네" 를 해당 지역으로 변경할 수 있습니다. 
- 문자열이 입력이 되면, GET요청을 통해 해당 문자열을 포함하거나, 해당 문자열과 완벽히 일치하지 않아도 일치에 가까운 후보군 지역들을 CollectionView에 보여줍니다.
- 로그온 상태에서 CollectionView의 Cell을 터치후, 지역변경성공 메세지가 뜨면, "내 동네" 가 변경이 되고, 홈화면 좌측상단의 UI가 업데이트 됩니다. 

<img width="376" alt="스크린샷 2023-11-14 오후 7 09 00" src="https://github.com/masters2023-2nd-project-05/second-hand/assets/88966578/3e00d40a-5bd4-4508-9cdb-e4a591605a3c">

<img width="376" alt="스크린샷 2023-11-14 오후 7 09 17" src="https://github.com/masters2023-2nd-project-05/second-hand/assets/88966578/8d7774a4-4896-46ce-adac-06dab8017b72">
