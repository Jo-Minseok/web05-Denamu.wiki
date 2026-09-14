# API 동작 원리

Denamu 서버의 도메인별 API가 `Client → Server → Infra(MySQL / Redis / RabbitMQ 등)` 흐름으로 어떻게 동작하는지 정리한 문서입니다.
원본 다이어그램은 Excalidraw로 작성되었으며, 전체 구조도·인프라 큐·키 레퍼런스·스케줄러·Socket.IO 이벤트 흐름은 [시스템 아키텍처 다이어그램](시스템-아키텍처-다이어그램) 문서에서 확인할 수 있습니다.

총 **133개 API**, **18개 도메인**으로 구성되어 있습니다.

## 목차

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

---

<a id="domain-activity"></a>
## Activity · 활동 기록 (2개)

<a id="activity-01"></a>
### `[GET] /api/activities/{userId}/years`

![[GET] /api/activities/{userId}/years](images/api-architecture/cards/activity-01.png)

<a id="activity-02"></a>
### `[GET] /api/activities/{userId}`

![[GET] /api/activities/{userId}](images/api-architecture/cards/activity-02.png)

[목차로 돌아가기](#목차)

---

<a id="domain-admin"></a>
## Admin · 관리자 (42개)

<a id="admin-01"></a>
### `[POST] /api/admins/login`

![[POST] /api/admins/login](images/api-architecture/cards/admin-01.png)

<a id="admin-02"></a>
### `[POST] /api/admins/logout`

![[POST] /api/admins/logout](images/api-architecture/cards/admin-02.png)

<a id="admin-03"></a>
### `[POST] /api/admins/registrations`

![[POST] /api/admins/registrations](images/api-architecture/cards/admin-03.png)

<a id="admin-04"></a>
### `[POST] /api/admins/email-verifications`

![[POST] /api/admins/email-verifications](images/api-architecture/cards/admin-04.png)

<a id="admin-05"></a>
### `[GET] /api/admins/children`

![[GET] /api/admins/children](images/api-architecture/cards/admin-05.png)

<a id="admin-06"></a>
### `[DELETE] /api/admins/children/{id}`

![[DELETE] /api/admins/children/{id}](images/api-architecture/cards/admin-06.png)

<a id="admin-07"></a>
### `[POST] /api/admins/me/deletion-requests`

![[POST] /api/admins/me/deletion-requests](images/api-architecture/cards/admin-07.png)

<a id="admin-08"></a>
### `[DELETE] /api/admins/deletion-requests/{token}`

![[DELETE] /api/admins/deletion-requests/{token}](images/api-architecture/cards/admin-08.png)

<a id="admin-09"></a>
### `[POST] /api/admins/password-resets`

![[POST] /api/admins/password-resets](images/api-architecture/cards/admin-09.png)

<a id="admin-10"></a>
### `[PATCH] /api/admins/password-resets/{uuid}`

![[PATCH] /api/admins/password-resets/{uuid}](images/api-architecture/cards/admin-10.png)

<a id="admin-11"></a>
### `[GET] /api/admins/me`

![[GET] /api/admins/me](images/api-architecture/cards/admin-11.png)

<a id="admin-12"></a>
### `[PATCH] /api/admins/me`

![[PATCH] /api/admins/me](images/api-architecture/cards/admin-12.png)

<a id="admin-13"></a>
### `[GET] /api/admins/rss`

![[GET] /api/admins/rss](images/api-architecture/cards/admin-13.png)

<a id="admin-14"></a>
### `[POST] /api/admins/rss/{id}/acceptances`

![[POST] /api/admins/rss/{id}/acceptances](images/api-architecture/cards/admin-14.png)

<a id="admin-15"></a>
### `[POST] /api/admins/rss/{id}/rejections`

![[POST] /api/admins/rss/{id}/rejections](images/api-architecture/cards/admin-15.png)

<a id="admin-16"></a>
### `[GET] /api/admins/rss/acceptances`

![[GET] /api/admins/rss/acceptances](images/api-architecture/cards/admin-16.png)

<a id="admin-17"></a>
### `[GET] /api/admins/rss/rejections`

![[GET] /api/admins/rss/rejections](images/api-architecture/cards/admin-17.png)

<a id="admin-18"></a>
### `[GET] /api/admins/feeds/no-summary`

![[GET] /api/admins/feeds/no-summary](images/api-architecture/cards/admin-18.png)

<a id="admin-19"></a>
### `[POST] /api/admins/feeds/{feedId}/ai-summary-requests`

![[POST] /api/admins/feeds/{feedId}/ai-summary-requests](images/api-architecture/cards/admin-19.png)

<a id="admin-20"></a>
### `[POST] /api/admins/images`

![[POST] /api/admins/images](images/api-architecture/cards/admin-20.png)

<a id="admin-21"></a>
### `[GET] /api/admins/chats`

![[GET] /api/admins/chats](images/api-architecture/cards/admin-21.png)

<a id="admin-22"></a>
### `[GET] /api/admins/chats/{roomId}`

![[GET] /api/admins/chats/{roomId}](images/api-architecture/cards/admin-22.png)

<a id="admin-23"></a>
### `[DELETE] /api/admins/chats/{roomId}/{messageId}`

![[DELETE] /api/admins/chats/{roomId}/{messageId}](images/api-architecture/cards/admin-23.png)

<a id="admin-24"></a>
### `[DELETE] /api/admins/comments/{commentId}`

![[DELETE] /api/admins/comments/{commentId}](images/api-architecture/cards/admin-24.png)

<a id="admin-25"></a>
### `[GET] /api/admins/boards`

![[GET] /api/admins/boards](images/api-architecture/cards/admin-25.png)

<a id="admin-26"></a>
### `[POST] /api/admins/boards`

![[POST] /api/admins/boards](images/api-architecture/cards/admin-26.png)

<a id="admin-27"></a>
### `[GET] /api/admins/boards/{id}`

![[GET] /api/admins/boards/{id}](images/api-architecture/cards/admin-27.png)

<a id="admin-28"></a>
### `[PATCH] /api/admins/boards/{id}`

![[PATCH] /api/admins/boards/{id}](images/api-architecture/cards/admin-28.png)

<a id="admin-29"></a>
### `[DELETE] /api/admins/boards/{id}`

![[DELETE] /api/admins/boards/{id}](images/api-architecture/cards/admin-29.png)

<a id="admin-30"></a>
### `[GET] /api/admins/marketing-emails`

![[GET] /api/admins/marketing-emails](images/api-architecture/cards/admin-30.png)

<a id="admin-31"></a>
### `[POST] /api/admins/marketing-emails`

![[POST] /api/admins/marketing-emails](images/api-architecture/cards/admin-31.png)

<a id="admin-32"></a>
### `[GET] /api/admins/marketing-emails/{id}`

![[GET] /api/admins/marketing-emails/{id}](images/api-architecture/cards/admin-32.png)

<a id="admin-33"></a>
### `[GET] /api/admins/qna`

![[GET] /api/admins/qna](images/api-architecture/cards/admin-33.png)

<a id="admin-34"></a>
### `[GET] /api/admins/qna/{id}`

![[GET] /api/admins/qna/{id}](images/api-architecture/cards/admin-34.png)

<a id="admin-35"></a>
### `[POST] /api/admins/qna/{id}/messages`

![[POST] /api/admins/qna/{id}/messages](images/api-architecture/cards/admin-35.png)

<a id="admin-36"></a>
### `[GET] /api/admins/reports`

![[GET] /api/admins/reports](images/api-architecture/cards/admin-36.png)

<a id="admin-37"></a>
### `[POST] /api/admins/reports/{id}/suspensions`

![[POST] /api/admins/reports/{id}/suspensions](images/api-architecture/cards/admin-37.png)

<a id="admin-38"></a>
### `[DELETE] /api/admins/reports/{id}`

![[DELETE] /api/admins/reports/{id}](images/api-architecture/cards/admin-38.png)

<a id="admin-39"></a>
### `[GET] /api/admins/user-suspensions`

![[GET] /api/admins/user-suspensions](images/api-architecture/cards/admin-39.png)

<a id="admin-40"></a>
### `[POST] /api/admins/user-suspensions`

![[POST] /api/admins/user-suspensions](images/api-architecture/cards/admin-40.png)

<a id="admin-41"></a>
### `[PATCH] /api/admins/user-suspensions/{userId}`

![[PATCH] /api/admins/user-suspensions/{userId}](images/api-architecture/cards/admin-41.png)

<a id="admin-42"></a>
### `[DELETE] /api/admins/user-suspensions/{userId}`

![[DELETE] /api/admins/user-suspensions/{userId}](images/api-architecture/cards/admin-42.png)

[목차로 돌아가기](#목차)

---

<a id="domain-feed"></a>
## Feed · 피드 (8개)

<a id="feed-01"></a>
### `[GET] /api/feeds`

![[GET] /api/feeds](images/api-architecture/cards/feed-01.png)

<a id="feed-02"></a>
### `[SSE] /api/feeds/trend/sse`

![[SSE] /api/feeds/trend/sse](images/api-architecture/cards/feed-02.png)

<a id="feed-03"></a>
### `[GET] /api/feeds/search`

![[GET] /api/feeds/search](images/api-architecture/cards/feed-03.png)

<a id="feed-04"></a>
### `[POST] /api/feeds/{feedId}`

![[POST] /api/feeds/{feedId}](images/api-architecture/cards/feed-04.png)

<a id="feed-05"></a>
### `[HEAD] /api/feeds/{feedId}`

![[HEAD] /api/feeds/{feedId}](images/api-architecture/cards/feed-05.png)

<a id="feed-06"></a>
### `[GET] /api/feeds/{feedId}`

![[GET] /api/feeds/{feedId}](images/api-architecture/cards/feed-06.png)

<a id="feed-07"></a>
### `[GET] /api/feeds/recent`

![[GET] /api/feeds/recent](images/api-architecture/cards/feed-07.png)

<a id="feed-08"></a>
### `[GET] /api/feeds/subscriptions`

![[GET] /api/feeds/subscriptions](images/api-architecture/cards/feed-08.png)

[목차로 돌아가기](#목차)

---

<a id="domain-comment"></a>
## Comment · 댓글 (5개)

<a id="comment-01"></a>
### `[GET] /api/feeds/{feedId}/comments`

![[GET] /api/feeds/{feedId}/comments](images/api-architecture/cards/comment-01.png)

<a id="comment-02"></a>
### `[POST] /api/feeds/{feedId}/comments`

![[POST] /api/feeds/{feedId}/comments](images/api-architecture/cards/comment-02.png)

<a id="comment-03"></a>
### `[PATCH] /api/feeds/{feedId}/comments/{commentId}`

![[PATCH] /api/feeds/{feedId}/comments/{commentId}](images/api-architecture/cards/comment-03.png)

<a id="comment-04"></a>
### `[DELETE] /api/feeds/{feedId}/comments/{commentId}`

![[DELETE] /api/feeds/{feedId}/comments/{commentId}](images/api-architecture/cards/comment-04.png)

<a id="comment-05"></a>
### `[GET] /api/users/{userId}/comments`

![[GET] /api/users/{userId}/comments](images/api-architecture/cards/comment-05.png)

[목차로 돌아가기](#목차)

---

<a id="domain-like"></a>
## Like · 좋아요 (4개)

<a id="like-01"></a>
### `[GET] /api/feeds/{feedId}/likes`

![[GET] /api/feeds/{feedId}/likes](images/api-architecture/cards/like-01.png)

<a id="like-02"></a>
### `[POST] /api/feeds/{feedId}/likes`

![[POST] /api/feeds/{feedId}/likes](images/api-architecture/cards/like-02.png)

<a id="like-03"></a>
### `[DELETE] /api/feeds/{feedId}/likes`

![[DELETE] /api/feeds/{feedId}/likes](images/api-architecture/cards/like-03.png)

<a id="like-04"></a>
### `[GET] /api/users/{userId}/likes`

![[GET] /api/users/{userId}/likes](images/api-architecture/cards/like-04.png)

[목차로 돌아가기](#목차)

---

<a id="domain-rss"></a>
## RSS · RSS 블로그 (17개)

<a id="rss-01"></a>
### `[POST] /api/rss`

![[POST] /api/rss](images/api-architecture/cards/rss-01.png)

<a id="rss-02"></a>
### `[GET] /api/rss`

![[GET] /api/rss](images/api-architecture/cards/rss-02.png)

<a id="rss-03"></a>
### `[POST] /api/rss/remove`

![[POST] /api/rss/remove](images/api-architecture/cards/rss-03.png)

<a id="rss-04"></a>
### `[DELETE] /api/rss/remove/{code}`

![[DELETE] /api/rss/remove/{code}](images/api-architecture/cards/rss-04.png)

<a id="rss-05"></a>
### `[GET] /api/rss/certifications/preview`

![[GET] /api/rss/certifications/preview](images/api-architecture/cards/rss-05.png)

<a id="rss-06"></a>
### `[POST] /api/rss/certifications`

![[POST] /api/rss/certifications](images/api-architecture/cards/rss-06.png)

<a id="rss-07"></a>
### `[POST] /api/rss/certifications/verify`

![[POST] /api/rss/certifications/verify](images/api-architecture/cards/rss-07.png)

<a id="rss-08"></a>
### `[PATCH] /api/rss/certifications/{id}`

![[PATCH] /api/rss/certifications/{id}](images/api-architecture/cards/rss-08.png)

<a id="rss-09"></a>
### `[DELETE] /api/rss/certifications/{id}`

![[DELETE] /api/rss/certifications/{id}](images/api-architecture/cards/rss-09.png)

<a id="rss-10"></a>
### `[GET] /api/rss/certifications/{id}/feeds`

![[GET] /api/rss/certifications/{id}/feeds](images/api-architecture/cards/rss-10.png)

<a id="rss-11"></a>
### `[PATCH] /api/rss/certifications/{id}/feeds/{feedId}/visibility`

![[PATCH] /api/rss/certifications/{id}/feeds/{feedId}/visibility](images/api-architecture/cards/rss-11.png)

<a id="rss-12"></a>
### `[GET] /api/rss/recent`

![[GET] /api/rss/recent](images/api-architecture/cards/rss-12.png)

<a id="rss-13"></a>
### `[GET] /api/rss/search`

![[GET] /api/rss/search](images/api-architecture/cards/rss-13.png)

<a id="rss-14"></a>
### `[GET] /api/rss/{rssId}/activities/years`

![[GET] /api/rss/{rssId}/activities/years](images/api-architecture/cards/rss-14.png)

<a id="rss-15"></a>
### `[GET] /api/rss/{rssId}/activities`

![[GET] /api/rss/{rssId}/activities](images/api-architecture/cards/rss-15.png)

<a id="rss-16"></a>
### `[GET] /api/rss/{rssId}`

![[GET] /api/rss/{rssId}](images/api-architecture/cards/rss-16.png)

<a id="rss-17"></a>
### `[GET] /api/rss/{rssId}/feeds`

![[GET] /api/rss/{rssId}/feeds](images/api-architecture/cards/rss-17.png)

[목차로 돌아가기](#목차)

---

<a id="domain-statistic"></a>
## Statistic · 통계 (3개)

<a id="statistic-01"></a>
### `[GET] /api/statistics/today`

![[GET] /api/statistics/today](images/api-architecture/cards/statistic-01.png)

<a id="statistic-02"></a>
### `[GET] /api/statistics/all`

![[GET] /api/statistics/all](images/api-architecture/cards/statistic-02.png)

<a id="statistic-03"></a>
### `[GET] /api/statistics/platform`

![[GET] /api/statistics/platform](images/api-architecture/cards/statistic-03.png)

[목차로 돌아가기](#목차)

---

<a id="domain-user"></a>
## User · 사용자 (17개)

<a id="user-01"></a>
### `[GET] /api/users/email-availability`

![[GET] /api/users/email-availability](images/api-architecture/cards/user-01.png)

<a id="user-02"></a>
### `[GET] /api/users/username-availability`

![[GET] /api/users/username-availability](images/api-architecture/cards/user-02.png)

<a id="user-03"></a>
### `[GET] /api/users/search`

![[GET] /api/users/search](images/api-architecture/cards/user-03.png)

<a id="user-04"></a>
### `[GET] /api/users/{id}/profile`

![[GET] /api/users/{id}/profile](images/api-architecture/cards/user-04.png)

<a id="user-05"></a>
### `[GET] /api/users/{id}/rss`

![[GET] /api/users/{id}/rss](images/api-architecture/cards/user-05.png)

<a id="user-06"></a>
### `[POST] /api/users/registrations`

![[POST] /api/users/registrations](images/api-architecture/cards/user-06.png)

<a id="user-07"></a>
### `[POST] /api/users/email-verifications`

![[POST] /api/users/email-verifications](images/api-architecture/cards/user-07.png)

<a id="user-08"></a>
### `[POST] /api/users/login`

![[POST] /api/users/login](images/api-architecture/cards/user-08.png)

<a id="user-09"></a>
### `[POST] /api/users/tokens`

![[POST] /api/users/tokens](images/api-architecture/cards/user-09.png)

<a id="user-10"></a>
### `[POST] /api/users/logout`

![[POST] /api/users/logout](images/api-architecture/cards/user-10.png)

<a id="user-11"></a>
### `[PATCH] /api/users/profile`

![[PATCH] /api/users/profile](images/api-architecture/cards/user-11.png)

<a id="user-12"></a>
### `[PATCH] /api/users/profile-image`

![[PATCH] /api/users/profile-image](images/api-architecture/cards/user-12.png)

<a id="user-13"></a>
### `[PATCH] /api/users/password`

![[PATCH] /api/users/password](images/api-architecture/cards/user-13.png)

<a id="user-14"></a>
### `[POST] /api/users/deletion-requests`

![[POST] /api/users/deletion-requests](images/api-architecture/cards/user-14.png)

<a id="user-15"></a>
### `[DELETE] /api/users/deletion-requests/{token}`

![[DELETE] /api/users/deletion-requests/{token}](images/api-architecture/cards/user-15.png)

<a id="user-16"></a>
### `[POST] /api/users/password-resets`

![[POST] /api/users/password-resets](images/api-architecture/cards/user-16.png)

<a id="user-17"></a>
### `[PATCH] /api/users/password-resets/{uuid}`

![[PATCH] /api/users/password-resets/{uuid}](images/api-architecture/cards/user-17.png)

[목차로 돌아가기](#목차)

---

<a id="domain-oauth"></a>
## OAuth · 소셜 로그인 (6개)

<a id="oauth-01"></a>
### `[GET] /api/oauth`

![[GET] /api/oauth](images/api-architecture/cards/oauth-01.png)

<a id="oauth-02"></a>
### `[GET] /api/oauth/callback`

![[GET] /api/oauth/callback](images/api-architecture/cards/oauth-02.png)

<a id="oauth-03"></a>
### `[POST] /api/oauth/registrations`

![[POST] /api/oauth/registrations](images/api-architecture/cards/oauth-03.png)

<a id="oauth-04"></a>
### `[POST] /api/oauth/links`

![[POST] /api/oauth/links](images/api-architecture/cards/oauth-04.png)

<a id="oauth-05"></a>
### `[GET] /api/oauth/links`

![[GET] /api/oauth/links](images/api-architecture/cards/oauth-05.png)

<a id="oauth-06"></a>
### `[DELETE] /api/oauth/links/{provider}`

![[DELETE] /api/oauth/links/{provider}](images/api-architecture/cards/oauth-06.png)

[목차로 돌아가기](#목차)

---

<a id="domain-file"></a>
## File · 파일 (2개)

<a id="file-01"></a>
### `[POST] /api/files`

![[POST] /api/files](images/api-architecture/cards/file-01.png)

<a id="file-02"></a>
### `[DELETE] /api/files/{id}`

![[DELETE] /api/files/{id}](images/api-architecture/cards/file-02.png)

[목차로 돌아가기](#목차)

---

<a id="domain-prometheus"></a>
## Prometheus · 모니터링 (1개)

<a id="prometheus-01"></a>
### `[GET] /api/metrics`

![[GET] /api/metrics](images/api-architecture/cards/prometheus-01.png)

[목차로 돌아가기](#목차)

---

<a id="domain-tag"></a>
## Tag · 태그 (1개)

<a id="tag-01"></a>
### `[GET] /api/tags`

![[GET] /api/tags](images/api-architecture/cards/tag-01.png)

[목차로 돌아가기](#목차)

---

<a id="domain-board"></a>
## Board · 게시판 (2개)

<a id="board-01"></a>
### `[GET] /api/boards`

![[GET] /api/boards](images/api-architecture/cards/board-01.png)

<a id="board-02"></a>
### `[GET] /api/boards/{id}`

![[GET] /api/boards/{id}](images/api-architecture/cards/board-02.png)

[목차로 돌아가기](#목차)

---

<a id="domain-qna"></a>
## Qna · QnA (5개)

<a id="qna-01"></a>
### `[POST] /api/qna`

![[POST] /api/qna](images/api-architecture/cards/qna-01.png)

<a id="qna-02"></a>
### `[GET] /api/qna`

![[GET] /api/qna](images/api-architecture/cards/qna-02.png)

<a id="qna-03"></a>
### `[GET] /api/qna/{id}`

![[GET] /api/qna/{id}](images/api-architecture/cards/qna-03.png)

<a id="qna-04"></a>
### `[POST] /api/qna/{id}/verify`

![[POST] /api/qna/{id}/verify](images/api-architecture/cards/qna-04.png)

<a id="qna-05"></a>
### `[POST] /api/qna/{id}/messages`

![[POST] /api/qna/{id}/messages](images/api-architecture/cards/qna-05.png)

[목차로 돌아가기](#목차)

---

<a id="domain-notification"></a>
## Notification · 알림 (3개)

<a id="notification-01"></a>
### `[GET] /api/notifications/unread-count`

![[GET] /api/notifications/unread-count](images/api-architecture/cards/notification-01.png)

<a id="notification-02"></a>
### `[GET] /api/notifications`

![[GET] /api/notifications](images/api-architecture/cards/notification-02.png)

<a id="notification-03"></a>
### `[PATCH] /api/notifications/{notificationId}/read`

![[PATCH] /api/notifications/{notificationId}/read](images/api-architecture/cards/notification-03.png)

[목차로 돌아가기](#목차)

---

<a id="domain-block"></a>
## Block · 차단 (6개)

<a id="block-01"></a>
### `[GET] /api/blocks/user`

![[GET] /api/blocks/user](images/api-architecture/cards/block-01.png)

<a id="block-02"></a>
### `[GET] /api/blocks/rss`

![[GET] /api/blocks/rss](images/api-architecture/cards/block-02.png)

<a id="block-03"></a>
### `[POST] /api/blocks/rss/{rssId}`

![[POST] /api/blocks/rss/{rssId}](images/api-architecture/cards/block-03.png)

<a id="block-04"></a>
### `[DELETE] /api/blocks/rss/{rssId}`

![[DELETE] /api/blocks/rss/{rssId}](images/api-architecture/cards/block-04.png)

<a id="block-05"></a>
### `[POST] /api/blocks/user/{userId}`

![[POST] /api/blocks/user/{userId}](images/api-architecture/cards/block-05.png)

<a id="block-06"></a>
### `[DELETE] /api/blocks/user/{userId}`

![[DELETE] /api/blocks/user/{userId}](images/api-architecture/cards/block-06.png)

[목차로 돌아가기](#목차)

---

<a id="domain-report"></a>
## Report · 신고 (4개)

<a id="report-01"></a>
### `[POST] /api/reports/users/{userId}`

![[POST] /api/reports/users/{userId}](images/api-architecture/cards/report-01.png)

<a id="report-02"></a>
### `[POST] /api/reports/rss/{rssId}`

![[POST] /api/reports/rss/{rssId}](images/api-architecture/cards/report-02.png)

<a id="report-03"></a>
### `[POST] /api/reports/comments/{commentId}`

![[POST] /api/reports/comments/{commentId}](images/api-architecture/cards/report-03.png)

<a id="report-04"></a>
### `[POST] /api/reports/feeds/{feedId}`

![[POST] /api/reports/feeds/{feedId}](images/api-architecture/cards/report-04.png)

[목차로 돌아가기](#목차)

---

<a id="domain-subscription"></a>
## Subscription · 구독 (5개)

<a id="subscription-01"></a>
### `[GET] /api/rss/{rssId}/subscriptions`

![[GET] /api/rss/{rssId}/subscriptions](images/api-architecture/cards/subscription-01.png)

<a id="subscription-02"></a>
### `[POST] /api/rss/{rssId}/subscriptions`

![[POST] /api/rss/{rssId}/subscriptions](images/api-architecture/cards/subscription-02.png)

<a id="subscription-03"></a>
### `[DELETE] /api/rss/{rssId}/subscriptions`

![[DELETE] /api/rss/{rssId}/subscriptions](images/api-architecture/cards/subscription-03.png)

<a id="subscription-04"></a>
### `[GET] /api/rss/{rssId}/subscribers`

![[GET] /api/rss/{rssId}/subscribers](images/api-architecture/cards/subscription-04.png)

<a id="subscription-05"></a>
### `[GET] /api/users/{userId}/subscriptions`

![[GET] /api/users/{userId}/subscriptions](images/api-architecture/cards/subscription-05.png)

[목차로 돌아가기](#목차)

---
