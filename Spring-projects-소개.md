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