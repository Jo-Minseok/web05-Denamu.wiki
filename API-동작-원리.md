# API 동작 원리

Denamu의 API를 하나씩 뜯어, 요청이 `Client → Guard/Interceptor → Controller → Service → Repository → Infra(MySQL / Redis / RabbitMQ)`를 거치는 동안 정확히 어떤 인증·캐시·큐를 건드리는지 카드 단위로 추적한 문서입니다. 전체 구조도·인프라 큐·키 레퍼런스·스케줄러·Socket.IO 이벤트 흐름 등 API 단위를 넘어서는 내용은 [시스템 아키텍처 다이어그램](시스템-아키텍처-다이어그램)에서 이어집니다.

- **18개 도메인 · 133개 API**를 예외 없이 전수 문서화 (+ Swagger에서 의도적으로 제외한 **비문서화 엔드포인트 5개**까지 별도 추적)
- API 카드 1장 = 요청 1건이 거치는 인증 가드부터 실제로 건드리는 **Redis 키·RabbitMQ 큐까지의 side-effect**를 1:1로 매핑한 시퀀스

## 목차

- [공통 API 파이프라인](#global)
- [Activity · 활동 기록 (2개)](#domain-activity)
  - [`[GET] /api/activities/{userId}/years`](#activity-01)
  - [`[GET] /api/activities/{userId}`](#activity-02)
- [Admin · 관리자 (42개)](#domain-admin)
  - [`[POST] /api/admins/login`](#admin-01)
  - [`[POST] /api/admins/logout`](#admin-02)
  - [`[POST] /api/admins/registrations`](#admin-03)
  - [`[POST] /api/admins/email-verifications`](#admin-04)
  - [`[GET] /api/admins/children`](#admin-05)
  - [`[DELETE] /api/admins/children/{id}`](#admin-06)
  - [`[POST] /api/admins/me/deletion-requests`](#admin-07)
  - [`[DELETE] /api/admins/deletion-requests/{token}`](#admin-08)
  - [`[POST] /api/admins/password-resets`](#admin-09)
  - [`[PATCH] /api/admins/password-resets/{uuid}`](#admin-10)
  - [`[GET] /api/admins/me`](#admin-11)
  - [`[PATCH] /api/admins/me`](#admin-12)
  - [`[GET] /api/admins/rss`](#admin-13)
  - [`[POST] /api/admins/rss/{id}/acceptances`](#admin-14)
  - [`[POST] /api/admins/rss/{id}/rejections`](#admin-15)
  - [`[GET] /api/admins/rss/acceptances`](#admin-16)
  - [`[GET] /api/admins/rss/rejections`](#admin-17)
  - [`[GET] /api/admins/feeds/no-summary`](#admin-18)
  - [`[POST] /api/admins/feeds/{feedId}/ai-summary-requests`](#admin-19)
  - [`[POST] /api/admins/images`](#admin-20)
  - [`[GET] /api/admins/chats`](#admin-21)
  - [`[GET] /api/admins/chats/{roomId}`](#admin-22)
  - [`[DELETE] /api/admins/chats/{roomId}/{messageId}`](#admin-23)
  - [`[DELETE] /api/admins/comments/{commentId}`](#admin-24)
  - [`[GET] /api/admins/boards`](#admin-25)
  - [`[POST] /api/admins/boards`](#admin-26)
  - [`[GET] /api/admins/boards/{id}`](#admin-27)
  - [`[PATCH] /api/admins/boards/{id}`](#admin-28)
  - [`[DELETE] /api/admins/boards/{id}`](#admin-29)
  - [`[GET] /api/admins/marketing-emails`](#admin-30)
  - [`[POST] /api/admins/marketing-emails`](#admin-31)
  - [`[GET] /api/admins/marketing-emails/{id}`](#admin-32)
  - [`[GET] /api/admins/qna`](#admin-33)
  - [`[GET] /api/admins/qna/{id}`](#admin-34)
  - [`[POST] /api/admins/qna/{id}/messages`](#admin-35)
  - [`[GET] /api/admins/reports`](#admin-36)
  - [`[POST] /api/admins/reports/{id}/suspensions`](#admin-37)
  - [`[DELETE] /api/admins/reports/{id}`](#admin-38)
  - [`[GET] /api/admins/user-suspensions`](#admin-39)
  - [`[POST] /api/admins/user-suspensions`](#admin-40)
  - [`[PATCH] /api/admins/user-suspensions/{userId}`](#admin-41)
  - [`[DELETE] /api/admins/user-suspensions/{userId}`](#admin-42)
- [Feed · 피드 (8개)](#domain-feed)
  - [`[GET] /api/feeds`](#feed-01)
  - [`[SSE] /api/feeds/trend/sse`](#feed-02)
  - [`[GET] /api/feeds/search`](#feed-03)
  - [`[POST] /api/feeds/{feedId}`](#feed-04)
  - [`[HEAD] /api/feeds/{feedId}`](#feed-05)
  - [`[GET] /api/feeds/{feedId}`](#feed-06)
  - [`[GET] /api/feeds/recent`](#feed-07)
  - [`[GET] /api/feeds/subscriptions`](#feed-08)
- [Comment · 댓글 (5개)](#domain-comment)
  - [`[GET] /api/feeds/{feedId}/comments`](#comment-01)
  - [`[POST] /api/feeds/{feedId}/comments`](#comment-02)
  - [`[PATCH] /api/feeds/{feedId}/comments/{commentId}`](#comment-03)
  - [`[DELETE] /api/feeds/{feedId}/comments/{commentId}`](#comment-04)
  - [`[GET] /api/users/{userId}/comments`](#comment-05)
- [Like · 좋아요 (4개)](#domain-like)
  - [`[GET] /api/feeds/{feedId}/likes`](#like-01)
  - [`[POST] /api/feeds/{feedId}/likes`](#like-02)
  - [`[DELETE] /api/feeds/{feedId}/likes`](#like-03)
  - [`[GET] /api/users/{userId}/likes`](#like-04)
- [RSS · RSS 블로그 (17개)](#domain-rss)
  - [`[POST] /api/rss`](#rss-01)
  - [`[GET] /api/rss`](#rss-02)
  - [`[POST] /api/rss/remove`](#rss-03)
  - [`[DELETE] /api/rss/remove/{code}`](#rss-04)
  - [`[GET] /api/rss/certifications/preview`](#rss-05)
  - [`[POST] /api/rss/certifications`](#rss-06)
  - [`[POST] /api/rss/certifications/verify`](#rss-07)
  - [`[PATCH] /api/rss/certifications/{id}`](#rss-08)
  - [`[DELETE] /api/rss/certifications/{id}`](#rss-09)
  - [`[GET] /api/rss/certifications/{id}/feeds`](#rss-10)
  - [`[PATCH] /api/rss/certifications/{id}/feeds/{feedId}/visibility`](#rss-11)
  - [`[GET] /api/rss/recent`](#rss-12)
  - [`[GET] /api/rss/search`](#rss-13)
  - [`[GET] /api/rss/{rssId}/activities/years`](#rss-14)
  - [`[GET] /api/rss/{rssId}/activities`](#rss-15)
  - [`[GET] /api/rss/{rssId}`](#rss-16)
  - [`[GET] /api/rss/{rssId}/feeds`](#rss-17)
- [Statistic · 통계 (3개)](#domain-statistic)
  - [`[GET] /api/statistics/today`](#statistic-01)
  - [`[GET] /api/statistics/all`](#statistic-02)
  - [`[GET] /api/statistics/platform`](#statistic-03)
- [User · 사용자 (17개)](#domain-user)
  - [`[GET] /api/users/email-availability`](#user-01)
  - [`[GET] /api/users/username-availability`](#user-02)
  - [`[GET] /api/users/search`](#user-03)
  - [`[GET] /api/users/{id}/profile`](#user-04)
  - [`[GET] /api/users/{id}/rss`](#user-05)
  - [`[POST] /api/users/registrations`](#user-06)
  - [`[POST] /api/users/email-verifications`](#user-07)
  - [`[POST] /api/users/login`](#user-08)
  - [`[POST] /api/users/tokens`](#user-09)
  - [`[POST] /api/users/logout`](#user-10)
  - [`[PATCH] /api/users/profile`](#user-11)
  - [`[PATCH] /api/users/profile-image`](#user-12)
  - [`[PATCH] /api/users/password`](#user-13)
  - [`[POST] /api/users/deletion-requests`](#user-14)
  - [`[DELETE] /api/users/deletion-requests/{token}`](#user-15)
  - [`[POST] /api/users/password-resets`](#user-16)
  - [`[PATCH] /api/users/password-resets/{uuid}`](#user-17)
- [OAuth · 소셜 로그인 (6개)](#domain-oauth)
  - [`[GET] /api/oauth`](#oauth-01)
  - [`[GET] /api/oauth/callback`](#oauth-02)
  - [`[POST] /api/oauth/registrations`](#oauth-03)
  - [`[POST] /api/oauth/links`](#oauth-04)
  - [`[GET] /api/oauth/links`](#oauth-05)
  - [`[DELETE] /api/oauth/links/{provider}`](#oauth-06)
- [File · 파일 (2개)](#domain-file)
  - [`[POST] /api/files`](#file-01)
  - [`[DELETE] /api/files/{id}`](#file-02)
- [Prometheus · 모니터링 (1개)](#domain-prometheus)
  - [`[GET] /api/metrics`](#prometheus-01)
- [Tag · 태그 (1개)](#domain-tag)
  - [`[GET] /api/tags`](#tag-01)
- [Board · 게시판 (2개)](#domain-board)
  - [`[GET] /api/boards`](#board-01)
  - [`[GET] /api/boards/{id}`](#board-02)
- [Qna · QnA (5개)](#domain-qna)
  - [`[POST] /api/qna`](#qna-01)
  - [`[GET] /api/qna`](#qna-02)
  - [`[GET] /api/qna/{id}`](#qna-03)
  - [`[POST] /api/qna/{id}/verify`](#qna-04)
  - [`[POST] /api/qna/{id}/messages`](#qna-05)
- [Notification · 알림 (3개)](#domain-notification)
  - [`[GET] /api/notifications/unread-count`](#notification-01)
  - [`[GET] /api/notifications`](#notification-02)
  - [`[PATCH] /api/notifications/{notificationId}/read`](#notification-03)
- [Block · 차단 (6개)](#domain-block)
  - [`[GET] /api/blocks/user`](#block-01)
  - [`[GET] /api/blocks/rss`](#block-02)
  - [`[POST] /api/blocks/rss/{rssId}`](#block-03)
  - [`[DELETE] /api/blocks/rss/{rssId}`](#block-04)
  - [`[POST] /api/blocks/user/{userId}`](#block-05)
  - [`[DELETE] /api/blocks/user/{userId}`](#block-06)
- [Report · 신고 (4개)](#domain-report)
  - [`[POST] /api/reports/users/{userId}`](#report-01)
  - [`[POST] /api/reports/rss/{rssId}`](#report-02)
  - [`[POST] /api/reports/comments/{commentId}`](#report-03)
  - [`[POST] /api/reports/feeds/{feedId}`](#report-04)
- [Subscription · 구독 (5개)](#domain-subscription)
  - [`[GET] /api/rss/{rssId}/subscriptions`](#subscription-01)
  - [`[POST] /api/rss/{rssId}/subscriptions`](#subscription-02)
  - [`[DELETE] /api/rss/{rssId}/subscriptions`](#subscription-03)
  - [`[GET] /api/rss/{rssId}/subscribers`](#subscription-04)
  - [`[GET] /api/users/{userId}/subscriptions`](#subscription-05)
- [비문서화 엔드포인트 (5개, Swagger 제외)](#domain-undocumented)
  - [`[GET] /api/health`](#undocumented-01)
  - [`[GET] /api/feeds/{feedId}/og`](#undocumented-02)
  - [`[GET] /api/rss/{rssId}/og`](#undocumented-03)
  - [`[GET] /api/users/{id}/profile/og`](#undocumented-04)
  - [`[GET] /api/oauth/e2e/callback`](#undocumented-05)

<a id="global"></a>

## 공통 API Middleware, Interceptor, Pipe

![Global 모든 API 글로벌 영역](images/api-architecture/global-interceptors.png)

133개 API 전부가 예외 없이 통과하는 공통 파이프라인입니다.

요청은 LoggingInterceptor·MetricsInterceptor·ValidationPipe를 거쳐 컨트롤러에 도달하고, 예외 발생 시에는 InternalExceptionsFilter·HttpExceptionsFilter가 일관된 에러 응답으로 변환하고 로깅 후 운영진에게 Discord로 알림을 보냅니다.

로깅·모니터링·입력 검증·에러 포맷을 API마다 각자 구현하지 않고 한 곳에서 강제하는 구조입니다.

[목차로 돌아가기](#목차)

<a id="domain-activity"></a>

## Activity · 활동 기록 (2개)

<a id="activity-01"></a>

### `[GET] /api/activities/{userId}/years`

![[GET] /api/activities/{userId}/years](images/api-architecture/cards/activity-01.png)

회원이 활동(게시글 작성 등)한 연도 목록을 조회합니다.

<a id="activity-02"></a>

### `[GET] /api/activities/{userId}`

![[GET] /api/activities/{userId}](images/api-architecture/cards/activity-02.png)

특정 연도의 일자별 활동 데이터를 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-admin"></a>

## Admin · 관리자 (42개)

<a id="admin-01"></a>

### `[POST] /api/admins/login`

![[POST] /api/admins/login](images/api-architecture/cards/admin-01.png)

관리자 로그인입니다. 로그인 시도 횟수를 제한(LoginThrottlerGuard)하고, 성공 시 세션을 발급해 Redis에 저장합니다.

<a id="admin-02"></a>

### `[POST] /api/admins/logout`

![[POST] /api/admins/logout](images/api-architecture/cards/admin-02.png)

관리자 로그아웃입니다. Redis에 저장된 세션을 즉시 삭제해 무효화합니다.

<a id="admin-03"></a>

### `[POST] /api/admins/registrations`

![[POST] /api/admins/registrations](images/api-architecture/cards/admin-03.png)

관리자 가입을 신청합니다. 이메일 인증코드를 Redis에 10분 TTL로 저장하고 인증 메일을 발송합니다.

<a id="admin-04"></a>

### `[POST] /api/admins/email-verifications`

![[POST] /api/admins/email-verifications](images/api-architecture/cards/admin-04.png)

관리자 가입 시 발급된 이메일 인증코드를 검증합니다.

<a id="admin-05"></a>

### `[GET] /api/admins/children`

![[GET] /api/admins/children](images/api-architecture/cards/admin-05.png)

하위 관리자(자식 계정) 목록을 조회합니다.

<a id="admin-06"></a>

### `[DELETE] /api/admins/children/{id}`

![[DELETE] /api/admins/children/{id}](images/api-architecture/cards/admin-06.png)

하위 관리자 계정을 삭제하고 해당 세션을 무효화합니다.

<a id="admin-07"></a>

### `[POST] /api/admins/me/deletion-requests`

![[POST] /api/admins/me/deletion-requests](images/api-architecture/cards/admin-07.png)

관리자 본인 탈퇴를 신청합니다. 인증 토큰을 발급해 이메일로 발송합니다.

<a id="admin-08"></a>

### `[DELETE] /api/admins/deletion-requests/{token}`

![[DELETE] /api/admins/deletion-requests/{token}](images/api-architecture/cards/admin-08.png)

탈퇴 인증 토큰을 검증해 관리자 계정을 실제로 삭제합니다.

<a id="admin-09"></a>

### `[POST] /api/admins/password-resets`

![[POST] /api/admins/password-resets](images/api-architecture/cards/admin-09.png)

관리자 비밀번호 재설정을 요청합니다. 재설정 토큰을 발급해 이메일로 발송합니다.

<a id="admin-10"></a>

### `[PATCH] /api/admins/password-resets/{uuid}`

![[PATCH] /api/admins/password-resets/{uuid}](images/api-architecture/cards/admin-10.png)

재설정 토큰을 검증해 새 비밀번호로 변경하고, 기존 세션을 모두 무효화합니다.

<a id="admin-11"></a>

### `[GET] /api/admins/me`

![[GET] /api/admins/me](images/api-architecture/cards/admin-11.png)

로그인한 관리자 본인 정보를 조회합니다.

<a id="admin-12"></a>

### `[PATCH] /api/admins/me`

![[PATCH] /api/admins/me](images/api-architecture/cards/admin-12.png)

관리자 본인 정보를 수정합니다. 비밀번호를 바꾸면 기존 세션을 무효화합니다.

<a id="admin-13"></a>

### `[GET] /api/admins/rss`

![[GET] /api/admins/rss](images/api-architecture/cards/admin-13.png)

심사 대기 중인 RSS 등록 신청 목록을 조회합니다.

<a id="admin-14"></a>

### `[POST] /api/admins/rss/{id}/acceptances`

![[POST] /api/admins/rss/{id}/acceptances](images/api-architecture/cards/admin-14.png)

RSS 등록 신청을 승인합니다. feed-crawler에 전체 크롤링을 트리거하고 승인 메일을 발송합니다.

<a id="admin-15"></a>

### `[POST] /api/admins/rss/{id}/rejections`

![[POST] /api/admins/rss/{id}/rejections](images/api-architecture/cards/admin-15.png)

RSS 등록 신청을 거절하고 거절 사유 메일을 발송합니다.

<a id="admin-16"></a>

### `[GET] /api/admins/rss/acceptances`

![[GET] /api/admins/rss/acceptances](images/api-architecture/cards/admin-16.png)

승인 처리된 RSS 신청 이력을 조회합니다.

<a id="admin-17"></a>

### `[GET] /api/admins/rss/rejections`

![[GET] /api/admins/rss/rejections](images/api-architecture/cards/admin-17.png)

거절 처리된 RSS 신청 이력을 조회합니다.

<a id="admin-18"></a>

### `[GET] /api/admins/feeds/no-summary`

![[GET] /api/admins/feeds/no-summary](images/api-architecture/cards/admin-18.png)

AI 요약이 아직 생성되지 않은 피드 목록을 조회합니다.

<a id="admin-19"></a>

### `[POST] /api/admins/feeds/{feedId}/ai-summary-requests`

![[POST] /api/admins/feeds/{feedId}/ai-summary-requests](images/api-architecture/cards/admin-19.png)

특정 피드의 AI 요약을 수동으로 재요청합니다. 중복 요청 방지 락을 걸고 feed-crawler에 재처리를 트리거합니다.

<a id="admin-20"></a>

### `[POST] /api/admins/images`

![[POST] /api/admins/images](images/api-architecture/cards/admin-20.png)

공지·QnA 답변 등에 첨부할 관리자 전용 이미지를 업로드합니다.

<a id="admin-21"></a>

### `[GET] /api/admins/chats`

![[GET] /api/admins/chats](images/api-architecture/cards/admin-21.png)

채팅방 목록(이름, 채팅 수, 유저 수)를 조회합니다.

<a id="admin-22"></a>

### `[GET] /api/admins/chats/{roomId}`

![[GET] /api/admins/chats/{roomId}](images/api-architecture/cards/admin-22.png)

특정 채팅방의 메시지 히스토리를 조회합니다.

<a id="admin-23"></a>

### `[DELETE] /api/admins/chats/{roomId}/{messageId}`

![[DELETE] /api/admins/chats/{roomId}/{messageId}](images/api-architecture/cards/admin-23.png)

부적절한 채팅 메시지를 삭제하고, 해당 방에 실시간으로 삭제 사실을 브로드캐스트합니다.

<a id="admin-24"></a>

### `[DELETE] /api/admins/comments/{commentId}`

![[DELETE] /api/admins/comments/{commentId}](images/api-architecture/cards/admin-24.png)

부적절한 댓글을 강제 삭제합니다.

<a id="admin-25"></a>

### `[GET] /api/admins/boards`

![[GET] /api/admins/boards](images/api-architecture/cards/admin-25.png)

공지사항 게시글 목록을 조회합니다.

<a id="admin-26"></a>

### `[POST] /api/admins/boards`

![[POST] /api/admins/boards](images/api-architecture/cards/admin-26.png)

공지사항을 작성합니다. 발행 시 전체 회원에게 알림 메일을 발송합니다.

<a id="admin-27"></a>

### `[GET] /api/admins/boards/{id}`

![[GET] /api/admins/boards/{id}](images/api-architecture/cards/admin-27.png)

공지사항 상세를 조회합니다.

<a id="admin-28"></a>

### `[PATCH] /api/admins/boards/{id}`

![[PATCH] /api/admins/boards/{id}](images/api-architecture/cards/admin-28.png)

공지사항을 수정합니다.

<a id="admin-29"></a>

### `[DELETE] /api/admins/boards/{id}`

![[DELETE] /api/admins/boards/{id}](images/api-architecture/cards/admin-29.png)

공지사항을 삭제합니다.

<a id="admin-30"></a>

### `[GET] /api/admins/marketing-emails`

![[GET] /api/admins/marketing-emails](images/api-architecture/cards/admin-30.png)

발송한 마케팅 이메일 이력을 조회합니다.

<a id="admin-31"></a>

### `[POST] /api/admins/marketing-emails`

![[POST] /api/admins/marketing-emails](images/api-architecture/cards/admin-31.png)

마케팅 이메일을 작성해 수신 대상 전체에게 개별 발송으로 큐잉합니다.

<a id="admin-32"></a>

### `[GET] /api/admins/marketing-emails/{id}`

![[GET] /api/admins/marketing-emails/{id}](images/api-architecture/cards/admin-32.png)

마케팅 이메일 상세를 조회합니다.

<a id="admin-33"></a>

### `[GET] /api/admins/qna`

![[GET] /api/admins/qna](images/api-architecture/cards/admin-33.png)

회원 문의(QnA) 목록을 조회합니다.

<a id="admin-34"></a>

### `[GET] /api/admins/qna/{id}`

![[GET] /api/admins/qna/{id}](images/api-architecture/cards/admin-34.png)

특정 문의의 상세 내용과 대화 내역을 조회합니다.

<a id="admin-35"></a>

### `[POST] /api/admins/qna/{id}/messages`

![[POST] /api/admins/qna/{id}/messages](images/api-architecture/cards/admin-35.png)

문의에 답변을 등록하고, 작성자에게 답변 알림 메일을 발송합니다.

<a id="admin-36"></a>

### `[GET] /api/admins/reports`

![[GET] /api/admins/reports](images/api-architecture/cards/admin-36.png)

신고 목록을 조회합니다.

<a id="admin-37"></a>

### `[POST] /api/admins/reports/{id}/suspensions`

![[POST] /api/admins/reports/{id}/suspensions](images/api-architecture/cards/admin-37.png)

신고 내용을 근거로 대상 유저를 정지 처리하고, 세션을 즉시 무효화합니다.

<a id="admin-38"></a>

### `[DELETE] /api/admins/reports/{id}`

![[DELETE] /api/admins/reports/{id}](images/api-architecture/cards/admin-38.png)

신고를 검토 후 반려(삭제) 처리합니다.

<a id="admin-39"></a>

### `[GET] /api/admins/user-suspensions`

![[GET] /api/admins/user-suspensions](images/api-architecture/cards/admin-39.png)

유저 정지 이력을 조회합니다.

<a id="admin-40"></a>

### `[POST] /api/admins/user-suspensions`

![[POST] /api/admins/user-suspensions](images/api-architecture/cards/admin-40.png)

유저를 정지 처리하고 세션을 즉시 무효화합니다.

<a id="admin-41"></a>

### `[PATCH] /api/admins/user-suspensions/{userId}`

![[PATCH] /api/admins/user-suspensions/{userId}](images/api-architecture/cards/admin-41.png)

정지 기간·사유를 수정합니다. 활성 정지로 전환되면 세션을 무효화합니다.

<a id="admin-42"></a>

### `[DELETE] /api/admins/user-suspensions/{userId}`

![[DELETE] /api/admins/user-suspensions/{userId}](images/api-architecture/cards/admin-42.png)

유저 정지를 해제합니다.

[목차로 돌아가기](#목차)

<a id="domain-feed"></a>

## Feed · 피드 (8개)

<a id="feed-01"></a>

### `[GET] /api/feeds`

![[GET] /api/feeds](images/api-architecture/cards/feed-01.png)

최신 피드 목록을 조회합니다. 비로그인 상태에서도 조회할 수 있습니다.

<a id="feed-02"></a>

### `[SSE] /api/feeds/trend/sse`

![[SSE] /api/feeds/trend/sse](images/api-architecture/cards/feed-02.png)

실시간 트렌드 랭킹을 Server-Sent Events로 스트리밍합니다. 순위 변동이 있을 때만 데이터를 전송합니다.

<a id="feed-03"></a>

### `[GET] /api/feeds/search`

![[GET] /api/feeds/search](images/api-architecture/cards/feed-03.png)

키워드로 피드를 검색합니다. MySQL Full Text Index 기반입니다.

<a id="feed-04"></a>

### `[POST] /api/feeds/{feedId}`

![[POST] /api/feeds/{feedId}](images/api-architecture/cards/feed-04.png)

피드 조회수를 1 증가시킵니다. IP 기반으로 중복 집계를 막고, 트렌드 점수에도 반영합니다.

<a id="feed-05"></a>

### `[HEAD] /api/feeds/{feedId}`

![[HEAD] /api/feeds/{feedId}](images/api-architecture/cards/feed-05.png)

피드 존재 여부만 확인합니다. 존재하지 않으면 관련 캐시를 정리합니다.

<a id="feed-06"></a>

### `[GET] /api/feeds/{feedId}`

![[GET] /api/feeds/{feedId}](images/api-architecture/cards/feed-06.png)

피드 상세 내용을 조회합니다. 비로그인 상태에서도 조회할 수 있습니다.

<a id="feed-07"></a>

### `[GET] /api/feeds/recent`

![[GET] /api/feeds/recent](images/api-architecture/cards/feed-07.png)

feed-crawler가 방금 수집한 최신 피드를 조회합니다. 클라이언트가 30분 간격으로 Polling합니다.

<a id="feed-08"></a>

### `[GET] /api/feeds/subscriptions`

![[GET] /api/feeds/subscriptions](images/api-architecture/cards/feed-08.png)

로그인 유저가 구독 중인 블로그의 피드 목록을 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-comment"></a>

## Comment · 댓글 (5개)

<a id="comment-01"></a>

### `[GET] /api/feeds/{feedId}/comments`

![[GET] /api/feeds/{feedId}/comments](images/api-architecture/cards/comment-01.png)

피드의 댓글 목록을 조회합니다.

<a id="comment-02"></a>

### `[POST] /api/feeds/{feedId}/comments`

![[POST] /api/feeds/{feedId}/comments](images/api-architecture/cards/comment-02.png)

피드에 댓글을 작성합니다.

<a id="comment-03"></a>

### `[PATCH] /api/feeds/{feedId}/comments/{commentId}`

![[PATCH] /api/feeds/{feedId}/comments/{commentId}](images/api-architecture/cards/comment-03.png)

본인이 작성한 댓글을 수정합니다.

<a id="comment-04"></a>

### `[DELETE] /api/feeds/{feedId}/comments/{commentId}`

![[DELETE] /api/feeds/{feedId}/comments/{commentId}](images/api-architecture/cards/comment-04.png)

본인이 작성한 댓글을 삭제합니다.

<a id="comment-05"></a>

### `[GET] /api/users/{userId}/comments`

![[GET] /api/users/{userId}/comments](images/api-architecture/cards/comment-05.png)

특정 유저가 작성한 댓글 목록을 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-like"></a>

## Like · 좋아요 (4개)

<a id="like-01"></a>

### `[GET] /api/feeds/{feedId}/likes`

![[GET] /api/feeds/{feedId}/likes](images/api-architecture/cards/like-01.png)

피드의 좋아요 수·여부를 조회합니다.

<a id="like-02"></a>

### `[POST] /api/feeds/{feedId}/likes`

![[POST] /api/feeds/{feedId}/likes](images/api-architecture/cards/like-02.png)

피드에 좋아요를 등록합니다.

<a id="like-03"></a>

### `[DELETE] /api/feeds/{feedId}/likes`

![[DELETE] /api/feeds/{feedId}/likes](images/api-architecture/cards/like-03.png)

피드 좋아요를 취소합니다.

<a id="like-04"></a>

### `[GET] /api/users/{userId}/likes`

![[GET] /api/users/{userId}/likes](images/api-architecture/cards/like-04.png)

특정 유저가 좋아요를 누른 피드 목록을 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-rss"></a>

## RSS · RSS 블로그 (17개)

<a id="rss-01"></a>

### `[POST] /api/rss`

![[POST] /api/rss](images/api-architecture/cards/rss-01.png)

블로그 RSS 등록을 신청합니다. 신청 접수 메일을 발송함과 동시에 **운영진 Discord 채널로 접수 알림을 전송**해, 관리자가 이메일함을 계속 확인하지 않아도 신규 신청을 즉시 인지하고 심사할 수 있도록 했습니다.

<a id="rss-02"></a>

### `[GET] /api/rss`

![[GET] /api/rss](images/api-architecture/cards/rss-02.png)

등록된 RSS 블로그 목록을 조회합니다.

<a id="rss-03"></a>

### `[POST] /api/rss/remove`

![[POST] /api/rss/remove](images/api-architecture/cards/rss-03.png)

RSS 등록 삭제를 신청합니다. 블로그 소유 확인용 인증코드를 이메일로 발송합니다.

<a id="rss-04"></a>

### `[DELETE] /api/rss/remove/{code}`

![[DELETE] /api/rss/remove/{code}](images/api-architecture/cards/rss-04.png)

발송된 인증코드를 검증해 RSS 등록을 실제로 삭제하고, 관련 피드 캐시를 정리합니다.

<a id="rss-05"></a>

### `[GET] /api/rss/certifications/preview`

![[GET] /api/rss/certifications/preview](images/api-architecture/cards/rss-05.png)

RSS 소유 인증 전, 인증 대상 블로그 정보를 미리보기로 조회합니다.

<a id="rss-06"></a>

### `[POST] /api/rss/certifications`

![[POST] /api/rss/certifications](images/api-architecture/cards/rss-06.png)

RSS 소유 인증을 요청합니다. 가입 이메일과 블로그 이메일이 다르면 별도 인증코드를 메일로 발송합니다.

<a id="rss-07"></a>

### `[POST] /api/rss/certifications/verify`

![[POST] /api/rss/certifications/verify](images/api-architecture/cards/rss-07.png)

발송된 인증코드를 검증해 RSS 소유를 확인합니다.

<a id="rss-08"></a>

### `[PATCH] /api/rss/certifications/{id}`

![[PATCH] /api/rss/certifications/{id}](images/api-architecture/cards/rss-08.png)

RSS 인증 정보를 수정합니다.

<a id="rss-09"></a>

### `[DELETE] /api/rss/certifications/{id}`

![[DELETE] /api/rss/certifications/{id}](images/api-architecture/cards/rss-09.png)

진행 중인 RSS 소유 인증을 취소합니다.

<a id="rss-10"></a>

### `[GET] /api/rss/certifications/{id}/feeds`

![[GET] /api/rss/certifications/{id}/feeds](images/api-architecture/cards/rss-10.png)

인증 대상 RSS 블로그의 피드 목록을 조회합니다.

<a id="rss-11"></a>

### `[PATCH] /api/rss/certifications/{id}/feeds/{feedId}/visibility`

![[PATCH] /api/rss/certifications/{id}/feeds/{feedId}/visibility](images/api-architecture/cards/rss-11.png)

특정 피드의 노출 여부(공개/비공개)를 설정합니다.

<a id="rss-12"></a>

### `[GET] /api/rss/recent`

![[GET] /api/rss/recent](images/api-architecture/cards/rss-12.png)

최근 등록된 RSS 블로그 목록을 조회합니다.

<a id="rss-13"></a>

### `[GET] /api/rss/search`

![[GET] /api/rss/search](images/api-architecture/cards/rss-13.png)

키워드로 RSS 블로그를 검색합니다.

<a id="rss-14"></a>

### `[GET] /api/rss/{rssId}/activities/years`

![[GET] /api/rss/{rssId}/activities/years](images/api-architecture/cards/rss-14.png)

블로그가 활동(게시글 발행)한 연도 목록을 조회합니다.

<a id="rss-15"></a>

### `[GET] /api/rss/{rssId}/activities`

![[GET] /api/rss/{rssId}/activities](images/api-architecture/cards/rss-15.png)

블로그의 연도별 게시 활동 데이터를 조회합니다.

<a id="rss-16"></a>

### `[GET] /api/rss/{rssId}`

![[GET] /api/rss/{rssId}](images/api-architecture/cards/rss-16.png)

RSS 블로그 상세 정보를 조회합니다.

<a id="rss-17"></a>

### `[GET] /api/rss/{rssId}/feeds`

![[GET] /api/rss/{rssId}/feeds](images/api-architecture/cards/rss-17.png)

특정 블로그가 게시한 피드 목록을 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-statistic"></a>

## Statistic · 통계 (3개)

<a id="statistic-01"></a>

### `[GET] /api/statistics/today`

![[GET] /api/statistics/today](images/api-architecture/cards/statistic-01.png)

오늘의 조회수 통계를 조회합니다. Redis 트렌드 랭킹을 함께 활용합니다.

<a id="statistic-02"></a>

### `[GET] /api/statistics/all`

![[GET] /api/statistics/all](images/api-architecture/cards/statistic-02.png)

서비스 전체 누적 조회수 통계를 조회합니다.

<a id="statistic-03"></a>

### `[GET] /api/statistics/platform`

![[GET] /api/statistics/platform](images/api-architecture/cards/statistic-03.png)

블로그 플랫폼별(티스토리·velog 등) 통계를 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-user"></a>

## User · 사용자 (17개)

<a id="user-01"></a>

### `[GET] /api/users/email-availability`

![[GET] /api/users/email-availability](images/api-architecture/cards/user-01.png)

이메일 중복 여부를 확인합니다.

<a id="user-02"></a>

### `[GET] /api/users/username-availability`

![[GET] /api/users/username-availability](images/api-architecture/cards/user-02.png)

닉네임 중복 여부를 확인합니다.

<a id="user-03"></a>

### `[GET] /api/users/search`

![[GET] /api/users/search](images/api-architecture/cards/user-03.png)

닉네임으로 유저를 검색합니다.

<a id="user-04"></a>

### `[GET] /api/users/{id}/profile`

![[GET] /api/users/{id}/profile](images/api-architecture/cards/user-04.png)

유저 프로필을 조회합니다.

<a id="user-05"></a>

### `[GET] /api/users/{id}/rss`

![[GET] /api/users/{id}/rss](images/api-architecture/cards/user-05.png)

유저가 등록한 RSS 블로그 목록을 조회합니다.

<a id="user-06"></a>

### `[POST] /api/users/registrations`

![[POST] /api/users/registrations](images/api-architecture/cards/user-06.png)

회원가입을 신청합니다. 이메일 인증코드를 발급해 메일로 발송합니다.

<a id="user-07"></a>

### `[POST] /api/users/email-verifications`

![[POST] /api/users/email-verifications](images/api-architecture/cards/user-07.png)

회원가입 시 발급된 이메일 인증코드를 검증합니다.

<a id="user-08"></a>

### `[POST] /api/users/login`

![[POST] /api/users/login](images/api-architecture/cards/user-08.png)

로그인합니다. 로그인 시도 횟수를 제한합니다.

<a id="user-09"></a>

### `[POST] /api/users/tokens`

![[POST] /api/users/tokens](images/api-architecture/cards/user-09.png)

Refresh Token으로 Access Token을 재발급합니다.

<a id="user-10"></a>

### `[POST] /api/users/logout`

![[POST] /api/users/logout](images/api-architecture/cards/user-10.png)

로그아웃합니다.

<a id="user-11"></a>

### `[PATCH] /api/users/profile`

![[PATCH] /api/users/profile](images/api-architecture/cards/user-11.png)

프로필 정보(닉네임 등)를 수정합니다.

<a id="user-12"></a>

### `[PATCH] /api/users/profile-image`

![[PATCH] /api/users/profile-image](images/api-architecture/cards/user-12.png)

프로필 이미지를 변경합니다.

<a id="user-13"></a>

### `[PATCH] /api/users/password`

![[PATCH] /api/users/password](images/api-architecture/cards/user-13.png)

비밀번호를 변경합니다. 기존 세션을 모두 무효화합니다.

<a id="user-14"></a>

### `[POST] /api/users/deletion-requests`

![[POST] /api/users/deletion-requests](images/api-architecture/cards/user-14.png)

회원 탈퇴를 신청합니다. 인증 토큰을 이메일로 발송합니다.

<a id="user-15"></a>

### `[DELETE] /api/users/deletion-requests/{token}`

![[DELETE] /api/users/deletion-requests/{token}](images/api-architecture/cards/user-15.png)

탈퇴 인증 토큰을 검증해 계정을 삭제하고 세션을 무효화합니다.

<a id="user-16"></a>

### `[POST] /api/users/password-resets`

![[POST] /api/users/password-resets](images/api-architecture/cards/user-16.png)

비밀번호 재설정을 요청합니다. 재설정 토큰을 이메일로 발송합니다.

<a id="user-17"></a>

### `[PATCH] /api/users/password-resets/{uuid}`

![[PATCH] /api/users/password-resets/{uuid}](images/api-architecture/cards/user-17.png)

재설정 토큰을 검증해 비밀번호를 변경하고, 기존 세션을 무효화합니다.

[목차로 돌아가기](#목차)

<a id="domain-oauth"></a>

## OAuth · 소셜 로그인 (6개)

<a id="oauth-01"></a>

### `[GET] /api/oauth`

![[GET] /api/oauth](images/api-architecture/cards/oauth-01.png)

OAuth 로그인을 시작합니다. CSRF 토큰을 발급해 Provider 인증 페이지로 리다이렉트합니다.

<a id="oauth-02"></a>

### `[GET] /api/oauth/callback`

![[GET] /api/oauth/callback](images/api-architecture/cards/oauth-02.png)

Provider 인증 완료 콜백을 처리합니다. 기존 회원이면 로그인, 신규면 가입 대기 상태로 전환합니다.

<a id="oauth-03"></a>

### `[POST] /api/oauth/registrations`

![[POST] /api/oauth/registrations](images/api-architecture/cards/oauth-03.png)

OAuth로 신규 가입을 완료합니다.

<a id="oauth-04"></a>

### `[POST] /api/oauth/links`

![[POST] /api/oauth/links](images/api-architecture/cards/oauth-04.png)

로그인 중인 계정에 OAuth 제공자를 연결합니다.

<a id="oauth-05"></a>

### `[GET] /api/oauth/links`

![[GET] /api/oauth/links](images/api-architecture/cards/oauth-05.png)

계정에 연결된 OAuth 제공자 목록을 조회합니다.

<a id="oauth-06"></a>

### `[DELETE] /api/oauth/links/{provider}`

![[DELETE] /api/oauth/links/{provider}](images/api-architecture/cards/oauth-06.png)

OAuth 제공자 연결을 해제합니다.

[목차로 돌아가기](#목차)

<a id="domain-file"></a>

## File · 파일 (2개)

<a id="file-01"></a>

### `[POST] /api/files`

![[POST] /api/files](images/api-architecture/cards/file-01.png)

이미지 등 파일을 업로드합니다.

<a id="file-02"></a>

### `[DELETE] /api/files/{id}`

![[DELETE] /api/files/{id}](images/api-architecture/cards/file-02.png)

업로드한 파일을 삭제합니다.

[목차로 돌아가기](#목차)

<a id="domain-prometheus"></a>

## Prometheus · 모니터링 (1개)

<a id="prometheus-01"></a>

### `[GET] /api/metrics`

![[GET] /api/metrics](images/api-architecture/cards/prometheus-01.png)

Prometheus가 스크레이핑하는 서버 메트릭을 노출합니다.

[목차로 돌아가기](#목차)

<a id="domain-tag"></a>

## Tag · 태그 (1개)

<a id="tag-01"></a>

### `[GET] /api/tags`

![[GET] /api/tags](images/api-architecture/cards/tag-01.png)

등록된 태그(카테고리) 목록을 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-board"></a>

## Board · 게시판 (2개)

<a id="board-01"></a>

### `[GET] /api/boards`

![[GET] /api/boards](images/api-architecture/cards/board-01.png)

공지사항 게시글 목록을 조회합니다. 비회원도 볼 수 있습니다.

<a id="board-02"></a>

### `[GET] /api/boards/{id}`

![[GET] /api/boards/{id}](images/api-architecture/cards/board-02.png)

공지사항 상세를 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-qna"></a>

## Qna · QnA (5개)

<a id="qna-01"></a>

### `[POST] /api/qna`

![[POST] /api/qna](images/api-architecture/cards/qna-01.png)

문의를 등록합니다. 비회원도 등록할 수 있습니다. 등록과 동시에 **운영진 Discord 채널로 알림을 전송**해, 답변 담당자가 새 문의를 즉시 확인하고 대응할 수 있도록 UX를 개선했습니다.

<a id="qna-02"></a>

### `[GET] /api/qna`

![[GET] /api/qna](images/api-architecture/cards/qna-02.png)

내가 등록한 문의 목록을 조회합니다.

<a id="qna-03"></a>

### `[GET] /api/qna/{id}`

![[GET] /api/qna/{id}](images/api-architecture/cards/qna-03.png)

문의 상세 내용을 조회합니다.

<a id="qna-04"></a>

### `[POST] /api/qna/{id}/verify`

![[POST] /api/qna/{id}/verify](images/api-architecture/cards/qna-04.png)

비회원이 문의를 조회할 때 필요한 인증 정보를 확인합니다.

<a id="qna-05"></a>

### `[POST] /api/qna/{id}/messages`

![[POST] /api/qna/{id}/messages](images/api-architecture/cards/qna-05.png)

문의에 추가 메시지(후속 질문)를 남깁니다. 이때도 **운영진 Discord 채널로 알림을 전송**해, 대화가 이어지는 동안 담당자가 놓치지 않고 즉시 대응할 수 있도록 했습니다.

[목차로 돌아가기](#목차)

<a id="domain-notification"></a>

## Notification · 알림 (3개)

<a id="notification-01"></a>

### `[GET] /api/notifications/unread-count`

![[GET] /api/notifications/unread-count](images/api-architecture/cards/notification-01.png)

읽지 않은 알림 개수를 조회합니다.

<a id="notification-02"></a>

### `[GET] /api/notifications`

![[GET] /api/notifications](images/api-architecture/cards/notification-02.png)

알림 목록을 조회합니다.

<a id="notification-03"></a>

### `[PATCH] /api/notifications/{notificationId}/read`

![[PATCH] /api/notifications/{notificationId}/read](images/api-architecture/cards/notification-03.png)

알림을 읽음 처리합니다.

[목차로 돌아가기](#목차)

<a id="domain-block"></a>

## Block · 차단 (6개)

<a id="block-01"></a>

### `[GET] /api/blocks/user`

![[GET] /api/blocks/user](images/api-architecture/cards/block-01.png)

차단한 유저 목록을 조회합니다.

<a id="block-02"></a>

### `[GET] /api/blocks/rss`

![[GET] /api/blocks/rss](images/api-architecture/cards/block-02.png)

차단한 RSS 블로그 목록을 조회합니다.

<a id="block-03"></a>

### `[POST] /api/blocks/rss/{rssId}`

![[POST] /api/blocks/rss/{rssId}](images/api-architecture/cards/block-03.png)

특정 블로그를 차단합니다.

<a id="block-04"></a>

### `[DELETE] /api/blocks/rss/{rssId}`

![[DELETE] /api/blocks/rss/{rssId}](images/api-architecture/cards/block-04.png)

블로그 차단을 해제합니다.

<a id="block-05"></a>

### `[POST] /api/blocks/user/{userId}`

![[POST] /api/blocks/user/{userId}](images/api-architecture/cards/block-05.png)

특정 유저를 차단합니다.

<a id="block-06"></a>

### `[DELETE] /api/blocks/user/{userId}`

![[DELETE] /api/blocks/user/{userId}](images/api-architecture/cards/block-06.png)

유저 차단을 해제합니다.

[목차로 돌아가기](#목차)

<a id="domain-report"></a>

## Report · 신고 (4개)

<a id="report-01"></a>

### `[POST] /api/reports/users/{userId}`

![[POST] /api/reports/users/{userId}](images/api-architecture/cards/report-01.png)

유저를 신고합니다. 신고 4종(유저/블로그/댓글/게시글)은 모두 접수와 동시에 **운영진 Discord 채널로 알림을 전송**하는 공통 로직을 거쳐, 운영진이 신고 내용을 이메일이나 관리자 페이지를 열어보지 않고도 즉시 확인해 대응할 수 있도록 UX를 개선했습니다.

<a id="report-02"></a>

### `[POST] /api/reports/rss/{rssId}`

![[POST] /api/reports/rss/{rssId}](images/api-architecture/cards/report-02.png)

블로그를 신고합니다. 신고 접수 시 [`report-01`](#report-01)과 동일하게 **운영진 Discord 채널로 즉시 알림**이 전송됩니다.

<a id="report-03"></a>

### `[POST] /api/reports/comments/{commentId}`

![[POST] /api/reports/comments/{commentId}](images/api-architecture/cards/report-03.png)

댓글을 신고합니다. 신고 접수 시 [`report-01`](#report-01)과 동일하게 **운영진 Discord 채널로 즉시 알림**이 전송됩니다.

<a id="report-04"></a>

### `[POST] /api/reports/feeds/{feedId}`

![[POST] /api/reports/feeds/{feedId}](images/api-architecture/cards/report-04.png)

게시글을 신고합니다. 신고 접수 시 [`report-01`](#report-01)과 동일하게 **운영진 Discord 채널로 즉시 알림**이 전송됩니다.

[목차로 돌아가기](#목차)

<a id="domain-subscription"></a>

## Subscription · 구독 (5개)

<a id="subscription-01"></a>

### `[GET] /api/rss/{rssId}/subscriptions`

![[GET] /api/rss/{rssId}/subscriptions](images/api-architecture/cards/subscription-01.png)

로그인 유저의 해당 블로그 구독 여부를 조회합니다.

<a id="subscription-02"></a>

### `[POST] /api/rss/{rssId}/subscriptions`

![[POST] /api/rss/{rssId}/subscriptions](images/api-architecture/cards/subscription-02.png)

블로그를 구독합니다.

<a id="subscription-03"></a>

### `[DELETE] /api/rss/{rssId}/subscriptions`

![[DELETE] /api/rss/{rssId}/subscriptions](images/api-architecture/cards/subscription-03.png)

블로그 구독을 취소합니다.

<a id="subscription-04"></a>

### `[GET] /api/rss/{rssId}/subscribers`

![[GET] /api/rss/{rssId}/subscribers](images/api-architecture/cards/subscription-04.png)

블로그의 구독자 수를 조회합니다.

<a id="subscription-05"></a>

### `[GET] /api/users/{userId}/subscriptions`

![[GET] /api/users/{userId}/subscriptions](images/api-architecture/cards/subscription-05.png)

유저가 구독 중인 블로그 목록을 조회합니다.

[목차로 돌아가기](#목차)

<a id="domain-undocumented"></a>

## 비문서화 엔드포인트 (5개, Swagger 제외)

실제 라이브 라우트지만 Swagger 문서·API 카운트에서는 의도적으로 제외된 엔드포인트입니다 (`@ApiExcludeEndpoint`). 위 133개 API 총계에는 포함되지 않지만, 헬스체크·OG 메타태그·E2E 테스트용 우회 로그인까지 운영에 실제로 쓰이는 라우트라 빠짐없이 추적해 남겼습니다.

- `/api/health` — 배포·모니터링용 헬스체크
- `/api/feeds/{feedId}/og`, `/api/rss/{rssId}/og`, `/api/users/{id}/profile/og` — 피드/RSS/프로필 공유 시 소셜 미리보기(Open Graph)를 서버 사이드로 렌더링
- `/api/oauth/e2e/callback` — LOCAL/TEST 환경 전용, 실제 OAuth Provider 없이 로그인 플로우를 재현하는 E2E 테스트용 우회 라우트

<a id="undocumented-01"></a>

### `[GET] /api/health`

![[GET] /api/health](images/api-architecture/cards/undocumented-01.png)

배포·모니터링용 헬스체크 엔드포인트입니다.

<a id="undocumented-02"></a>

### `[GET] /api/feeds/{feedId}/og`

![[GET] /api/feeds/{feedId}/og](images/api-architecture/cards/undocumented-02.png)

피드 상세를 소셜 공유했을 때 노출할 Open Graph 메타태그를 서버 사이드로 렌더링합니다.

<a id="undocumented-03"></a>

### `[GET] /api/rss/{rssId}/og`

![[GET] /api/rss/{rssId}/og](images/api-architecture/cards/undocumented-03.png)

RSS 블로그를 소셜 공유했을 때 노출할 Open Graph 메타태그를 서버 사이드로 렌더링합니다.

<a id="undocumented-04"></a>

### `[GET] /api/users/{id}/profile/og`

![[GET] /api/users/{id}/profile/og](images/api-architecture/cards/undocumented-04.png)

프로필을 소셜 공유했을 때 노출할 Open Graph 메타태그를 서버 사이드로 렌더링합니다.

<a id="undocumented-05"></a>

### `[GET] /api/oauth/e2e/callback`

![[GET] /api/oauth/e2e/callback](images/api-architecture/cards/undocumented-05.png)

LOCAL/TEST 환경에서만 활성화되는(`oAuth.controller.ts:131`) E2E 테스트 전용 엔드포인트로, 실제 provider 인증 없이 로그인/가입 플로우 전체를 재현합니다.

[목차로 돌아가기](#목차)
