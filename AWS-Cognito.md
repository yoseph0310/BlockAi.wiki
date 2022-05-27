## [AWS Cognito](https://aws.amazon.com/ko/cognito/)

- Amazon Cognito는 웹과 모바일 앱에 사용자 가입, 로그인 및 액세스 제어 기능을 추가할 수 있는 서비스 입니다.
- Apple, Facebook, Google 및 Amazon과 같은 소셜 자격 증명 공급자와 엔터프라이즈 자격 공급자를 통한 로그인을 지원합니다.
- **BlockAi**에서는 AWS 서비스(S3, Rekognition)에 접근할 수 있는 권한 설정에 사용됩니다.
- [Cognito 자격 증명 풀 생성하기](https://docs.aws.amazon.com/ko_kr/cognito/latest/developerguide/getting-started-with-identity-pools.html)을 참조 하여 진행하면 됩니다.

- frontend의 .env.local 파일에 Pool ID에 사용됩니다.

```
VUE_APP_IDENTITYPOOLID=ap-northeast-2:d431fd07-39bf-4205-81be-f4a3dd7a4faf
```

- 위와 같은 형태의 ID를 기입하면 됩니다.