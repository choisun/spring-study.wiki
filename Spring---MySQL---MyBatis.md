### 1. MySQL, MyBatis 모듈 설치하기
```xml
<!-- MyBatis -->
<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis</artifactId>
	<version>3.4.4</version>
</dependency>
<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis-spring</artifactId>
	<version>1.3.1</version>
</dependency>

<!-- DB 연결 -->
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-jdbc</artifactId>
	<version>${org.springframework-version}</version>
</dependency>
<dependency>
	<groupId>commons-dbcp</groupId>
	<artifactId>commons-dbcp</artifactId>
	<version>1.4</version>
</dependency>
<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
	<version>5.1.43</version>
</dependency>
```


### 2. DB연결
* SqlSessionFactory: 데이터베이스와의 연결과 SQL의 실행에 대한 모든 것을 가진 중요한 객체

```xml
<!-- JDBC 연결 -->
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">
	<property name="driverClassName" value="com.mysql.jdbc.Driver" />
	<property name="url" value="jdbc:mysql://127.0.0.1:3306/sun" />
	<property name="username" value="choisun" />
	<property name="password" value="1234" />
</bean>

<!-- SqlSessionFactoryBean 생성 -->
<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
	<property name="dataSource" ref="dataSource" />
	<property name="mapperLocations" value="classpath*:sql/sql-*.xml" />
</bean>

<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
	<constructor-arg ref="sqlSessionFactory" />
</bean>
```

### MyBatis란
* MyBatis는 JDBC보다 좀 더 편하게 사용하기 위해 개발
* SQL문이 애플리케이션 소스 코드로부터 완전 분리
* 간단한 퍼시스턴트 프레임워크
* 생산성: 62%정도 줄어드는 코드, 간단한 설정
* 성능: 구조적 강점 (데이터 접근 속도를 높여주는 join 매핑)
* 이식성: 어떤 프로그래밍 언어로도 구현 가능


> **today's error** 👎 
> - @Autowired를 이용했는데 계속 에러 발생.
> - mysql-connector-java 6.0.x 버전 사용 -> 타임존 에러