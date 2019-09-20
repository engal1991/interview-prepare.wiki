# Spring Boot
- 독립 실행이 가능한 스프링 기반 어플리케이션을 쉽게 생성할 수 있다.
- 스프링 플랫폼과 third-part 라이브러리에 대한 독선적인 안목이 있기 때문에, 쉽게 시작할 수 있다.
  - 가능한 경우 자동으로 스프링과 third-part 라이브러리 설정한다.
- 대부분의 Spring boot 프로젝트들은 설정이 거의 필요 없다.

### Feature
- 독립 실행가능한 스프링 어플리케이션을 생성할 수 있다.
- Embedded tomcat/jetty/Undertowfmf 를 지원하기 때문에 War 배포가 필요 없다.
- Starter를 통해 build 설정을 단순화할 수 있다.
- production-ready(metric, heath check, 외부화 설정 )을 지원한다.
- xml 설정이 필요 없다.

------------------------------------------

# Spring Framework
- 광범위한 프로그래밍을 지원하고, 현재 자바 기반 어플리케이션을 위한 설정 모델을 지원한다.
- 스프링의 중요한 요소는 어플리케이션 레벨에서 인프라를 지원하는것이다. 
  - 어플리케이션의 'pumbing'에 중점을 두어서, 특정 개발 환경에 불필요한 연계 없이 비즈니스로직에 집중할 수 있다.

### Feature
| 종류 | 프로젝트 |
| ---- | ------- |
| Core technologies | dependency injection, events, resources, i18n, validation, data binding, type conversion, SpEL, AOP. |
| Testing | mock objects, TestContext framework, Spring MVC Test, WebTestClient. |
| Data Access | transactions, DAO support, JDBC, ORM, Marshalling XML. |
| Spring MVC and Spring WebFlux web frameworks. | - |
| Integration | remoting, JMS, JCA, JMX, email, tasks, scheduling, cache. |
| Languages | Kotlin, Groovy, dynamic languages. |

----------------------------------------
# Spring cloud Data Flow
Spring XD 라는 프로젝트에서 발전된 프로젝트로, 데이터파이프라인을 구축 기능을 제공하는 Pivotal 의 오픈소스 프로젝트이다. 다양한 런타임 환경에서 스프링 부트 애플리케이션을 결합하여 실시간 데이터 통합 또는 실시간 데이터 처리 등의 기능을 수행한다. (https://brunch.co.kr/@springboot/61)

----------------------------------
# Spring Cloud
분산 시트템의 몇몇 패턴들을 빠르게 생성할 수 있는 툴을 제공한다.

### Feature
- 분산/버전 설정
- 라우팅 / 로드밸런싱
- 서비스-서비스 호출
- Circuit Breakers
  - 한 서비스에 장애가 발생하더라도 다른 서비스에 영향을 주지 않도록 설정한 패턴
- Global locks
- 리더 설정 및 클러스터 상태 확인
- 분산 메시징

----------------------------------
# Spring Data
기본 데이터 저장소의 특수한 특성을 유지하면서 데이터 엑세스를 위한 친숙하고 일관된 Spring 기본 프로그래밍 모델을 제공한다.
관계형/비관계형 DB, mar-reduce 프레임워크, 클라우드 기반 데이터 서비스들로부터 데이터 접근하는 기술을 쉽게 만들어준다.

### Features
- 강력한 repository와 사용자 정의 object-mapping 추상화
- repository 메서드 이름에서 동적 쿼리 유도
- 기본 속성을 제공하는 기본 도메인 클래스 구현
- 투명한 감시를 지원 (생성, 수정일)
- 사용자 정의 repository 코드 통합이 가능
- 자바 설정 및 사용자 정의 xml namespace를 통해 통합이 쉬움
- Spring mvc controller를 통한 향상된 통합
- Experimental support for cross-store persistence

### Main Module
| Module | Description | 
| ------ | ------------ |
| Spring Data Commons | 모든 Spring Data 모듈들의 기본 컨셉 |
| Spring Data JDBC | JDBC를 지원 |  
| Spring Data JDBC EXT | JDBC확장. Oracle RAC face connection failover, AQ JMS , 향상된 데이터 타입 지원 | 
| Spring Data Jpa | JPA 지원 | 
| Spring Data KeyValue | Map 기반 저장소. key-value 저장으로 spring data 모듈을 쉡게 구축하기위한 SPI(service provider inferface)  |
| Spring Data LDPA | Spring LDPA를 지원하기위한 repsitory |
| Spring Data MongoDB | Spring 기반, Object-Document 지원, MongoDB 저장소를 위한 repository |
| Spring Data Redis | 쉬운 설정 및 redis 접근 지원 |
| Spring Data REST |  hypermedia-driven RESTful resources로 Spring Data Repository를 추출 |
| Spring Data For Apache Cassandra | 쉬운 설정 및 카산드라 접속 혹은 큰 스케일, 고가용성, 데이터 지향 성 스프링 어플리케이션 |
| Spring Data For Apache Geode | 쉬운 설정 및 Geode 접속 지원. 일관성있고 지연시간이 짧은 데이터 지향 성 스프링 어플리케이션  | 
| Spring Data Form Apache Solr | 쉬운 설정 및 Solr 접속 지원. 검색 지향 성 스프링 어플리케이션 | 
| Spring Data For Pivotal GemFire | 쉬운 설정 및 Pivotal GemFire 접속 지원. 일관성있고 지연시간이 짧은/빠른 응답 데이터 지향 성 스프링 어플리케이션 |

### Community Modules
- Spring Data Aerospike
- Spring Data ArangoDB
- Spring Data Couchbase
- Spring Data Azure Cosmos DB
- Spring Data Cloud Datastore
- Spring Data Cloud Spanner
- Spring Data DynamoDB
- Spring Data Elasticsearch
- Spring Data Hazelcast 
- Spring Data Jest
- Spring Data Neo4j
- Spring Data Vault

### Related Module
- Spring Data JDBC Extensions
- Spring for Apache Hadoop
- Spring Content

-------------------------------------------------
# Spring Integration
스프링 기반 어플리케이션 내에 가벼운 메시징 기반 서비스를 제공하고 선언적 어뎁터를 사용해 외부 시스템과의 통합을 쉽게 해준다. 이런 어뎁터들은 리모팅, 메시징, 스케쥴링과 같이 스프링이 제공하는 기능들을 추상화하고 있다.

Spring Integration 은 스프링 프레임웍의 기본 기능에 Messages, Message Channel, EndPoint 라는 3가지 핵심 컴포넌트를 추가로 제공해 준다.
(https://springsource.tistory.com/47)

# Spring Batch
