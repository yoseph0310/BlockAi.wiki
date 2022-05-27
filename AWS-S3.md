## [AWS S3](https://aws.amazon.com/ko/s3/?trk=024bf255-8753-410e-9b2f-8015932510e8&sc_channel=ps&sc_campaign=acquisition&sc_medium=ACQ-P|PS-GO|Brand|Desktop|SU|Storage|S3|KR|KR|Text&s_kwcid=AL!4422!3!588924203916!e!!g!!aws%20s3&ef_id=CjwKCAjw4ayUBhA4EiwATWyBrnZZoLn5uTCHETT8VA5W2-0WigT6Y7lmlMPs_KBZl7UjvakN8ot0jBoCY6YQAvD_BwE:G:s&s_kwcid=AL!4422!3!588924203916!e!!g!!aws%20s3)

- Amazon Simple Storage Service는 데이터 가용성, 보안 및 성능을 제공하는 객체 스토리지 서비스입니다.
- 파일 서버의 역할을 하는 서비스입니다.
- **BlockAi**에서는 사용자 안면 이미지, 음성 파일들을 저장하는데 사용됩니다.
- 버킷 구성법은 기술하지 않았습니다.

## S3 버킷 정책 편집

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicRead",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::blockai-bucket-coach/*"
        }
    ]
}
```
- **Resource**는 설정한 이름에 맞게 변경하세요.

## 활용할만한 코드

- [오픈소스 활용 & 확장 가능 코드](https://lab.ssafy.com/ssafy_opensource/5th_blockai/-/wikis/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4-%ED%99%9C%EC%9A%A9-&-%ED%99%95%EC%9E%A5-%EA%B0%80%EB%8A%A5-%EC%BD%94%EB%93%9C)참조