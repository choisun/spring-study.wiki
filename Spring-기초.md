# Spring 시작하기

### 기본개념
[링크](https://www.slideshare.net/hanmomhanda/spring-mvc-fullflow)

### 설치

| | 다운로드 링크 |
| ------ | ------ |
| Tool | [STS 3.9.0](https://spring.io/tools/sts/all) |
| Was | [tomcat8.5](http://tomcat.apache.org/download-80.cgi) |
| Java | [Java8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) |

### 기본 구조
 - Java Source 디렉토리
 - Logging 설정 파일
 - Servlet 설정 파일
 - JSP 디렉토리
 - 서블릿 배포 기술자
 - 빌드 결과 출력 디렉토리
 - Maven 관련 파일

### 구조 설명
 - web.xml - 설정을 위한 설정 파일. was가 구동될 때, WEB0INF 디렉토리에 존재하는 web.xml을 읽고 웹 어플리케이션 설정을 구성

> * Dispatcher Servlet - 클라이언트 요청을 핸들링하기 위해 앞단에서
> * init-param - 초기화 파라미터 설정

 - servlet-context.xml - 서블릿 관련 설정

> * annotation-driven - 어노테이션 기반
> * resource - static 디렉토리 매핑
> * ViewResolver - prefix, suffix (tiles 사용)
> * base-package - bean을 일일이 선언하지 않고 어노테이션으로 인식하게 함

### 동작 원리
![](http://cfile28.uf.tistory.com/image/24636835551216741514B9)
 - @Controller - 서버가 시작할 때 RequestMappingHadlerMapping에 의해서 자동으로 등록
 - InternalresourceViewResolver - 접두사, 접미사 연결해서 jsp 파일 리턴

### Maven
 - pom.xml - 프로젝트의 root에 존재하는 xml파일. 프로젝트에 대한 정보 및 dependency 등을 기술하여 관리

# Interceptor
### 1. interceptor 설정
```xml
<mvc:annotation-driven/>
<mvc:interceptors>
	<mvc:interceptor>
		<mvc:mapping path="/data/**" />
		<mvc:exclude-mapping path="/data/dbtest.do" />
		<bean class="com.interpark.springstudy.interceptors.HomeInterceptor" />
	</mvc:interceptor>
</mvc:interceptors>
```
### 2. interceptor 정의
```java
public class HomeInterceptor extends HandlerInterceptorAdapter {

	public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
			throws Exception {

		System.out.println("TestInterceptor{preHandle}............................................ start");
		return true;

	}

	public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
			ModelAndView modelAndView) throws Exception {

		System.out.println("TestInterceptor{postHandle}............................................ end");

	}

}
```

# DI
* type 기준 매핑이 먼저이고, 같은 type을 구현한 여러 개의 클래스가 있다면 그 때 bean id로 구분해서 매핑시킨다.

# AOP
* Spring DI가 의존성에 대한 주입이라면 Spring AOP는 로직 주입
* bean이 설정되는 이유는 객체의 생성을 스프링 프레임워크가 관여하기 위한 필수조건
* Spring AOP는 interface 기반이다
* Spring AOP는 Proxy 기반이다
* Spring AOP는 runtime 기반이다

## 용어 정리
### PointCut
* Aspect 적용 위치 지정자, target class의 target method 지정자 (토비: 메소드 선정 알고리즘)
* [public] void [com.interpark.springstudy.aop.step2.Boy.]housework()[throws Exception]

### Joinpoint
* Aspect 적용 가능한 모든 지점 (pointcut의 후보가 되는 모든 method)
* 좁은 의미의 JoinPoint는 호출된 객체의 method

### Advice
* pointcut에 **언제, 무엇을** 적용할 지를 정의한 method (토비: 타겟 객체의 타겟 메서드에 적용될 부가 기능)

### Aspect
* Advice들(언제, 무엇을) + Pointcut들(어디에)
* housework() 시작전에 before()를 실행해라

### Advisor
* 한개의 Advice + 한개의 Pointcut

### annotation
* @ResponseBody - 리턴되는 값은 view를 통해서 출력되지 않고 http response body에 직접 쓰임

# TODO
* ~~intercepter / filter~~
* tiles
* ~~db~~
* api
* spring-batch
* ~~maven~~
* ~~DI/AOP~~
* Transaction/logging
* ~~junit~~
* pull request