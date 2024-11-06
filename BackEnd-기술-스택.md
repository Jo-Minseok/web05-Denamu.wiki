## Server

### `NestJS`

- 박무성
    
    express는 자유도가 너무 높다. 
    
    Opinionated Framework → 여러 명이 협업할 때 형식을 강제하기 좋음.
    만약 우리가 실력자라면 Express를 사용하면서 최적화를 하기 좋을 수 있겠지만…
    
- 안성윤
    
    디자인 패턴, 구조 같은 것들이 협업할 때 장점으로 다가온다.
    
- 조민석
    
    취업적으로 봤을 때, NodeJS 기반 프레임워크를 쓴다면 NestJS가 expressJS에 비해서 메리트가 조금 더 있을 것 같다고 생각을 했어요. 결국 Spring과 비교했을 때, NodeJS에서 Spring 느낌이라 취업을 할 때 조금 더 좋지 않을까 라고 생각을 했어요.
    
    Controller, Service라는 구조 자체를 프레임워크에서 제공을 해주기 때문에 구조 자체가 정해져 있다면 코드를 적을 때 서로 이해하기 쉬울 것 같다고 생각을 했어요.
    

### `Type ORM`

- 공통

`Type ORM` vs `Prisma` 를 고민하게 되었음.

일단은 모두가 Node.js 환경 ORM 경험이 없어서, 일단은 `Type ORM` 을 활용해보자는 결론을 내림.

Prisma의 DB 로직과 비즈니스 로직의 분리가 이해가 잘 안 됨.

추상화 자체는 Prisma가 개발자 친화적으로 잘 되어 있다는 사실은 인정.

### `Redis`

인메모리 DB를 활용할 때가 생기면 Redis를 사용하자. Memcached라는 애도 있지만 많이 사용되는 Redis 사용

## DBMS
- Oracle Database ❌ (도커 안 쓰면 극혐)
- **`MySQL`**
- MariaDB ❌
- PostgreSQL ❌

## DB 툴

- 안성윤
    
    mysql workbench
    
- 조민석
    
    DBeaver or TablePlus
    
- 박무성
    
    데이터그립? 인텔리제이 내장?
    

## 배포 Infra Architecture

- **DB는 3306 포트를 안 열려면 어떻게 해야할까?**
    - Bastion
    1. 개발할 때만 로컬에 Docker로 올린다 → 그럼 서비스 런칭하면 못 본다.
    2. 배스천 호스트를 판다. → 중간 프록시 서버를 둬서 통신하는 방법으로 인스턴스 2개를 생성하여 하나를 배스천 호스트로 수행하게 하고 하나는 서버로 수행하게 한다.
    - VPN
    1. VPN을 활용해 DB접속이 필요할때는 VPN에 접속해서 사용할 수 있도록 운용
- **백엔드 WAS를 Nginx 를 써야하나 안 써야하나?**
    
    프론트는 Nginx를 쓴다고 해도, NodeJS는 과연 필요한가? 라는 의문이 생겼다. Spring 같은 경우 톰캣을 쓰는데, NodeJS는 그런 게 없으니까, PM2라는 걸 이용을 하면 바로 JS 파일을 PM2를 이용해서 배포를 하면 되지 않을까? 라는 생각이다. 하지만 Nginx를 PM2 앞에 두는 경우도 있다고 해서 이 부분에 대해 고민이 생겼다.
    
    두 공통점은 로드밸런싱을 지원한다.
    
    Nginx 싱글 스레드, PM2 다중 프로세스를 지원한다.
    
    Nginx를 썼을 때의 장점? SSL, TLS 지원되는 게 가장 크다?
    
    PM2을 썼을 때의 장점? 서버가 다중 프로세스라서 들어오는 요청을 분배할 수 있다?
    

## Left Hook

깃훅 써보싈?