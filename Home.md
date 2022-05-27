# Welcome to BlockAi Wiki

본 프로젝트(이하 **BlockAi**)의 WIKI는 후임 담당자, 혹은 N기 교육생이 **BlockAi**를 실행 및 테스트를 하거나 **BlockAi**에 사용된 Blockchain Network를 구성하고 외부 서비스를 사용하기 위한 코드 학습과 개선에 도움이 되고 코드를 활용할 수 있도록 하기 위해 작성되었습니다.


## 프로젝트 소개
> 공인인증서를 사용한 본인인증이 번거롭진 않으신가요?
> <br><br>
> 간편 본인인증을 하며 개인정보 유출에 대한 걱정 하신 적 있으신가요?
> <br><br>
> 걱정마세요. 
> <br><br>
> 블록체인과 AI를 활용한 본인인증 솔루션, `BlockAi` 가 도와드릴게요!

<br><br>

## 프로젝트 목차
- [BlockAi](#Welcome-to-BlockAi-Wiki)
- [프로젝트 개발자](#프로젝트-개발자)
- [기술 스택](#기술-스택)
- [아키텍처](#아키텍처)
- [프로젝트 파일 구조](#프로젝트-파일-구조)
  - [Backend](#backend)
  - [Frontend](#frontend)
  - [Blockchain](#blockchain)
- [설치 및 배포 가이드](#설치-및-배포-가이드)

<br><br>

## 프로젝트 개발자
### :crown: Respect to BlockAi Developer Team
- <b>Developer : SSAFY 5기 졸업생</b> 
  - 권기웅(FE)
  - 김예슬(BE & Devops)
  - 박세령(BE & AI)
  - 이지수(BE & AI)
  - 이한울(BE & Blockchain)
  - 임영찬(BE & Blockchain)

### :trophy: Refactoring and Network Develop
- <b>Developer</b>
  - 서울캠퍼스 실습코치 서요셉
  - 서울캠퍼스 실습코치 최나현
  - 대전캠퍼스 실습코치 김경원

<br><br>

## 기술 스택
<div>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=Java&logoColor=white"/> 
<img src="https://img.shields.io/badge/Spring-6ec45c?style=flat-square&logo=Spring&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-6DB33F?style=flat-square&logo=SpringBoot&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-485899?style=flat-square&logo=MySQL&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-gray?style=flat-square&logo=JavaScript&logoColor=yellow"/> 
<img src="https://img.shields.io/badge/Vue-35495e?style=flat-square&logo=Vue.js&logoColor=4FC08D"/>
<img src="https://img.shields.io/badge/Solidity-C0C0C0?style=flat-square&logo=Solidity&logoColor=363636"/>
<img src="https://img.shields.io/badge/Ethereum-white?style=flat-square&logo=Ethereum&logoColor=3c3c3d"/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=Jenkins&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS EC2-232F3E?style=flat-square&logo=AmazonAWS&logoColor=FF9900"/>
<img src="https://img.shields.io/badge/AWS S3-232F3E?style=flat-square&logo=AmazonAWS&logoColor=D24939"/>
<img src="https://img.shields.io/badge/NGINX-CFE1D0?style=flat-square&logo=NGINX&logoColor=009639"/>
<img src="https://img.shields.io/badge/Docker-DAE4EB?style=flat-square&logo=Docker&logoColor=2496ED"/>
</div>
<br>

**Backend** `Java` `SpringBoot` `JPA`

**Frontend**  `Javascript` `Vue.js`

**Blockchain** `Solidity` `Remix`

**Infra** `Jenkins` `AWS EC2` `AWS S3` `NGINX` `Docker`
<br><br>

## 아키텍처
![image](https://user-images.githubusercontent.com/43156636/142981989-b7cb6a58-a91c-46b9-a276-4c9d52996622.png)
<br><br>

## 프로젝트 파일 구조

### Backend

```
com
└── a506
    └── blockai
      ├─ api
      │ ├─ controller
      │ ├─ dto
      │ └─ service
      │
      ├─ common
      │ ├─ file
      │ └─ util
      │
      ├─ config
      │
      ├─ db
      │ ├─ entity
      │ └─ repository
      │
      ├─ exception
      │
      └─ jwt
```

### Frontend

```
src
├─ api
├─ assets
│ ├─ image
│ └─ style
├─ components
├─ router
├─ store
├─ views
├─ App.vue
└─ main.js
```

### Blockchain

```
shared
└─ smartcontract
  ├─ build
  │ └─ contracts
  │   ├─ Blockai.json
  │   ├─ Migrations.json
  │   └─ Ownable.json
  ├─ contracts
  │ ├─ Blockai.sol
  │ ├─ Migrations.sol
  │ └─ Ownable.sol
  ├─ migraions
  │ ├─ 1_initial_migration.js
  │ └─ 2_test_migrations.js
  ├─ node_modules
  ├─ test
  ├─ .secret
  └─ truffle-config.js
```

<br><br>

## 설치 및 배포 가이드

- 가이드들은 우측 탭에서 접근 가능합니다.
- 프로젝트를 로컬에서 실행하고 테스트하기 위해서는 가이드 대로 모든 과정이 선행되어야 합니다.