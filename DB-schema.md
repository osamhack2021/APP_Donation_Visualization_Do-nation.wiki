![DB Schema Diagram](https://user-images.githubusercontent.com/23148907/137943468-04394de2-a0d1-4952-9059-3f02a36260ca.png)


## Tables
### Target
---
**기부 사연들을 저장하는 table입니다.**   
- name: 기부 사연의 제목
- description: 장병이 보낸 기부 사연
- image_url: 기부 프로젝트를 잘 나타낼 수 있는 대표 이미지
- objective_won: 모금 목표금액 (단위 원)
- isFinished: 모금이 완료됐는지 표시
- lat/lng: 지도상에 대상의 위치를 표시하는 기능을 추가하기 위한 데이터. (현재 미사용)

### Donation
---
**사람들의 기부 목록을 저장하는 table입니다.**   
- donor_name: 기부자 이름
- message: 기부하면서 남기고싶은 메세지
- phone: 기부자 전화번호
- pay_won: 기부 금액 (단위: 원)
- password: 삭제시 사용할 비밀번호
- (~~)_coord: 기부 내역을 시각화 할 때 박스를 그리기 위해 사용되는 좌표.   
(픽셀값을 전체 그림 크기로 나눠서 0~1 범위의 상대 좌표를 저장.)

### Feedback
---
**장병들의 피드백을 저장하는 table입니다.**
- name: 피드백 남기는 장병의 이름
- message: 감사 메세지
- password: 피드백 삭제시 사용할 비밀번호
- image_url: 사진 남기기 기능을 추가하기 위한 데이터 (현재 미사용)

### Goal
---
**펀딩 미완료시 달성 가능한 중간 목표를 저장하는 table입니다.**
- goal: 중간 목표 (짧은 키워드)
- objective_won: 중간 목표 금액 (단위 원)