> Amazon SES(Simple Email Service)는 AWS의 메일 발송/수신 서비스이다. 도메인을 등록(identity)하고 DNS에 인증 레코드를 넣으면 그 도메인 주소로 메일을 보낼 수 있다.

SPF·DKIM·DMARC 자체의 동작은 [SMTP의 보안 시스템](<../../Network/L4 appplication layer/SMTP의 보안 시스템.md>)에 정리했다. 여기서는 SES로 실제 도메인을 붙일 때 걸리는 지점들을 적는다.

## identity

- SES는 **검증된 identity** 로만 발송을 허용한다. identity는 두 종류이다.
  - 이메일 주소 identity: 그 주소 하나로만 발송. 해당 주소로 온 확인 메일을 클릭해야 한다.
  - **도메인 identity**: 그 도메인의 모든 로컬파트(`noreply@`, `hello@` …)로 발송 가능하고, 서브도메인(`@mail.example.com`)까지 포함된다. 메일박스가 없어도 되고, 주소를 미리 만들어둘 필요도 없다.
- identity는 **리전마다 따로** 등록한다. 서울에 등록한 도메인을 오레곤 SDK 클라이언트로 보내면 거절된다. 애플리케이션이 어느 리전으로 SES를 호출하는지 먼저 맞춰야 한다.
- 신규 계정은 **샌드박스** 상태라 검증된 주소로만 보낼 수 있다. 아무에게나 보내려면 프로덕션 액세스를 신청해야 한다. 쿼터(일 발송량, 초당 발송률)도 이때 정해진다.
  - 이건 **계정+리전 단위**라 도메인마다 신청하지 않는다. 이미 승인된 계정·리전에 도메인을 하나 더 붙이면 그 승인과 쿼터를 그대로 쓴다. 반대로 같은 계정이라도 **새 리전에서 처음 보낼 때는 다시 신청**해야 한다.
  - 현재 상태는 `aws sesv2 get-account --region {region}` 의 `ProductionAccessEnabled` 로 확인한다.

## Easy DKIM

- 도메인 identity를 만들면 SES가 키 쌍을 만들고 토큰 3개를 돌려준다. 이 토큰으로 CNAME 3개를 DNS에 넣으면 끝이다.

    ```
    {token}._domainkey.example.com  CNAME  {token}.dkim.amazonses.com
    ```

- 레코드를 넣으면 SES가 DNS를 조회해 상태를 `PENDING` → `SUCCESS` 로 바꾼다. 같은 존을 Route53으로 관리하면 보통 1분 안에 끝나고, 외부 DNS면 최대 72시간까지 걸린다.
- 키를 직접 만들어 넣는 BYODKIM도 있지만, 키 교체(rotation)를 직접 해야 해서 특별한 이유가 없으면 Easy DKIM이 낫다.

## MAIL FROM

메일에는 **주소가 두 개** 있다.

| | 어디에 쓰이나 | 누가 보나 |
|-|-|-|
|**From 헤더**|메일 본문 헤더. `noreply@example.com`|사람이 받은편지함에서 본다|
|**envelope sender (MAIL FROM, Return-Path)**|SMTP 대화에서 주고받는 봉투 주소|**SPF 검증과 반송 메일이 이걸 본다**|

- SES 기본값은 envelope sender가 `…@amazonses.com` 이다. 그래서 **내 도메인의 SPF 레코드는 조회되지 않는다.** 루트에 `include:amazonses.com` 을 넣어도 SES 발송에는 영향이 없다는 뜻이다. SPF는 amazonses.com 의 레코드로 통과한다.
- 그런데도 DMARC는 통과한다. DMARC는 SPF **또는** DKIM 중 하나가 통과하고 그 도메인이 From 헤더와 정렬(alignment)되면 되는데, DKIM 서명이 `d=example.com` 으로 나가므로 DKIM 쪽으로 정렬이 맞는다.
- **커스텀 MAIL FROM** 을 설정하면 envelope sender를 내 서브도메인(`ses.example.com`)으로 바꿀 수 있다. 이때 그 서브도메인에 레코드 두 개가 필요하다.

    ```
    ses.example.com  MX   10 feedback-smtp.{region}.amazonses.com
    ses.example.com  TXT  "v=spf1 include:amazonses.com ~all"
    ```

  - MX가 필요한 이유는 **반송 메일을 받기 위해서**다. envelope sender가 반송 주소라서, 그 도메인이 메일을 받을 수 있어야 한다.
  - 이렇게 하면 SPF도 내 도메인으로 정렬되어 DKIM·SPF 양쪽 모두 DMARC를 통과한다. 수신 서버에 노출되는 Return-Path도 `amazonses.com` 대신 내 도메인이 된다.
  - 리전마다 MX 값이 다르므로 멀티 리전 발송이면 리전별 서브도메인을 각각 만든다.

## 발송과 수신

- 위 설정은 전부 **발송** 설정이다. DKIM CNAME이 있어도 그 도메인으로 메일을 **받지는 못한다.** 수신은 루트 도메인에 MX가 있어야 한다.
- 그래서 `no-reply@` 같은 주소로 보내면 받는 사람이 답장해도 아무도 못 읽는다. 답장을 받아야 하면 **Reply-To 헤더**를 실제 받을 수 있는 주소로 지정한다.
- 수신을 붙이는 선택지는 둘이다.
  - **메일 서비스(Google Workspace 등)**: MX를 그쪽으로 돌린다. 사람이 쓰는 받은편지함·웹메일·검색이 그대로 생긴다. 사람이 읽을 거면 이쪽.
  - **SES 수신(email receiving)**: MX를 `inbound-smtp.{region}.amazonaws.com` 으로 돌리고 receipt rule을 만들면 들어온 메일을 S3에 저장하거나 Lambda·SNS로 넘긴다. **받은편지함이 아니다.** 메일을 프로그램이 파싱해야 할 때(티켓 생성, 첨부 수집 등) 쓴다.
- 둘은 같은 도메인에서 동시에 못 쓴다. MX는 하나의 메일 수신처를 가리키기 때문이다.

## 반송(bounce)과 평판

- identity의 **feedback forwarding** 이 기본 ON이다. 반송·스팸신고가 생기면 SES가 **발신 주소로 메일을 보내서** 알려준다. 그런데 수신이 안 되는 도메인이면 그 통보가 그냥 사라진다.
- 제대로 추적하려면 **configuration set** 을 만들어 SNS나 EventBridge를 이벤트 대상으로 붙이고, 발송 시 그 config set을 지정한다.
- **계정 레벨 suppression list** 를 켜두면 하드 바운스·스팸신고가 난 주소로의 재발송을 SES가 알아서 막는다.
- 평판(bounce rate, complaint rate)은 **계정 단위**로 집계된다. 한 도메인에서 반송이 쌓이면 같은 계정의 다른 도메인 발송까지 같이 위험해진다. 도메인별로 계정을 나눌지 판단할 때 근거가 된다.

## 작업 순서

1. 리전 정하기 (애플리케이션이 호출할 리전)
2. 도메인 identity 생성 (Easy DKIM)
3. DKIM CNAME 3개를 DNS에 추가 → 검증 `SUCCESS` 확인
4. 발송 역할의 IAM Resource를 identity ARN으로 지정
5. (선택) 커스텀 MAIL FROM: 서브도메인에 MX + SPF
6. (선택) DMARC 레코드. `p=none` 으로 시작해 리포트를 보고 `quarantine` → `reject` 로 조인다
7. (선택) configuration set + SNS로 반송 이벤트 수집
8. 답장이 필요하면 Reply-To, 또는 메일 서비스로 MX 연결

---
참고

- <https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html>
- <https://docs.aws.amazon.com/ses/latest/dg/mail-from.html>
- <https://docs.aws.amazon.com/ses/latest/dg/receiving-email.html>
- <https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html>
- <https://knowledge.workspace.google.com/admin/security/set-up-spf>
