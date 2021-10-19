![Project Architecture](https://user-images.githubusercontent.com/23148907/137897486-5919875b-20ac-47f3-837a-4de87853e781.png)

## Front-end
### Flutter
---
Do!nation은 Flutter 기반 UI 제작을 통해 크로스플랫폼 모바일 앱을 개발합니다.

## Back-end
### EC2
---
Do!nation은 서버 제공을 위해 AWS EC2 서비스를 사용합니다.   
[donationvisualization.ml](donationvisualization.ml)에서 실제 개발에 사용되고있는 서버에 접속할 수 있습니다.   
(추후 Flutter app 또한 EC2 서비스를 통해 호스팅할 계획에 있습니다.)

### Server
---
Do!nation은 Node.js 엔진 기반의 Express 프레임워크를 사용한 서버를 사용합니다.   
서버 개발은 순수 Typescript만을 이용해 개발했습니다.   
API는 swagger를 통해 실시간으로 [확인](https://donationvisualization.ml/docs) 가능합니다.

### Database
---
데이터베이스로 MySQL을 사용하며 EC2 내부에서 구동되는 mysql 컨테이너를 사용합니다.   
[TypeORM](https://typeorm.io/#/)을 통해 Express 서버와 연동하고있습니다.   
DB 설계는 위키의 [DB Schema](https://github.com/osamhack2021/APP_Donation_Visualization_Do-nation/wiki/DB-schema)를 참조해주세요.   
