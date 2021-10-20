## UI 설계 과정
Do!nation UI는 "기부하기", "확인하기"라는 두개의 use case를 가정하고 설계했다.   
**간단함**이 핵심 가치인만큼 UI 설계에서 불필요한 구성은 빼고 **처음 보는 사람도 앱의 사용 방법을 이해할 수 있게 만드는 것에** 중점을 뒀다.

### Use case #1 [기부하기]
---
<img src="https://user-images.githubusercontent.com/23148907/138097588-e63921b9-76cd-4c3b-adef-19eb63e53844.png" width="250" height="450">
<img src="https://user-images.githubusercontent.com/23148907/138097604-d21072e0-d454-4a52-8ea3-afc66fca9ac1.png" width="250" height="450">
<img src="https://user-images.githubusercontent.com/23148907/138097616-f0304385-c5c0-42b8-b5ad-2fb9ea120ff8.png" width="250" height="450">   

**기부하기** use case를 따라 진행되는 화면 구성이다.
#### 2번화면 구성요소
- 펀딩이 진행되고 있는 상품들을 리스트 형태로 확인할 수 있다.
- 개별 진행 상황을 한눈에 확인할 수 있다.   
- 필수 요소는 대표 이미지, 사연 제목, 목표 금액, 진행 상황이 있다.   
#### 3번화면 (개별 항목을 선택한 페이지) 구성요소
- 기부 대상의 이미지가 확대된다.
- 등록된 기부자들을 확인할 수 있다.
- 기부 참여 버튼이 명확하게 확인 돼야한다.
- 기부 등록/삭제는 추가 dialog를 통해 구현한다.

#### Change log
- 리스트에서 목표 금액은 굳이 표현할 필요가 없다.
- 3번 화면에서는 정확한 금액으로 진행 상황이 표현되므로 progress bar를 사용할 필요가 없다.
- 펀딩의 중간 목표를 생성할 수 있으면 좋겠다.

### Use case #2 [기부내역 확인하기]
---
<img src="https://user-images.githubusercontent.com/23148907/138097588-e63921b9-76cd-4c3b-adef-19eb63e53844.png" width="250" height="450">
<img src="https://user-images.githubusercontent.com/23148907/138099734-2bd1b79d-3af8-47cf-8cb4-0182b9c51a4f.png" width="250" height="450">
<img src="https://user-images.githubusercontent.com/23148907/138099744-42846975-7f30-4c99-a2d2-350f656712d7.png" width="250" height="450">   

**기부 확인하기** use case를 따라 진행되는 화면 구성이다.
#### 2번화면 구성요소
- 펀딩이 완료된 항목들을 리스트 형태로 확인할 수 있다.
- 진행상황, 중간 목표 등을 확인할 필요가 없으니 기존에 설계된 component를 conditional render하는 형태로 구현한다.
#### 3번화면 (개별 항목을 선택한 페이지) 구성요소
- 기부자들의 내역과 메세지를 확인할 수 있다.
- 기부 내역을 터치할 시 해당 기부금이 어디에 사용되었는지 상단의 이미지에 표시된다.
- 기부 내역 뿐만 아니라 장병들의 감사 메세지를 확인할 수 있어야 한다.
- 감사 메세지를 작성하는 dialog를 생성할 수 있어야 한다.

#### Change log
- 기부 내역과 감사 메세지를 한 화면에 렌더링 하면 사람들이 확인하기 어렵고 조작이 이해하기 난해해진다.<br>expansionpanel을 이용해 두개의 항목을 각각 확인할 수 있게 한다.
- 상단의 이미지 공간을 변형하여 전체적인 레이아웃은 그대로 둔 채로 3D, AR 시각화 기능을 추가하도록 한다.

### General Idea
use case에 속하지 않는 UI 설계 중점 사항들을 정리한다.
- 앱의 메인 이미지를 고생하는 장병의 모습을 사용하여 기부 동기를 유발한다.