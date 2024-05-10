준비



A. JDK 다운로드

아래 사이트에 접속하여 대상 플랫폼에 맞는 설치 파일을 다운로드 한다.이 과정은 대상 서버에 이미 JDK가 설치되어 있다면 건너뛸 수 있지만 설치되어 있는 JDK버전이 6이하일 경우에는 7이상을 다운로드 받아야 한다.



중계 솔루션은 JDK8 이상의 가상머신을 권장한다.SSL 을 사용하기 위해서는 반드시 JDK7 버전 이상을 사용해야 한다.

B. JCO( Java Connector ) 다운로드

적용 서버가 SAP이라면 RFC 통신을 위한 라이브러리를 직접 다운로드 해야 한다. (해당 라이브러리는 OS와 CPU 아키텍처마다 파일이 다르다.) 추가적으로 서버의 환경에 따라 Microsoft Visual C++ 2010 재배포 가능 패키지를 설치해야 하는 경우도 있다.

C. SQL 스크립트 다운로드

고객사 DBMS환경에 맞는 SQL 스크립트를 다운로드 한다. 현재 상황으로는 데모 서버에 존재하는 DBMS를 복사하거나(MS-SQL), 이전 설치 매뉴얼이 저장되어 있는 공유 디렉토리에서 복사한다.

JDK 버전 별 설치 파일



 

 

JDBC 드라이버 배치



SBMS 는 최소 하나 이상의 데이터베이스를 필요로 하며 현재 지원하는 데이터베이스 종류는 다음과 같다.

Oracle

MS-SQL

MySQL

Tibero

  파일을 다운로드 받은 후 압축을 해제, 고객 사에 맞는 DBMS 시스템과 동일한 디렉토리에 있는 jar 파일들을 SBMS_HOME/lib 디렉토리에 복사 해 넣는다.

Oracle의 경우 jar 파일이 두 개이다.

JCO 배치



ERP가 SAP인 경우 JCO라이브러리 (NT인 경우 dll)는 라이선스 문제 상 직접 배치해야 한다.

SBMS_HOME/lib 디렉토리에 위치에 lib 디렉토리(없다면 생성한다)에 dll 파일을 복사 해 넣는다.

삭제



A. 서비스 삭제

관리자 권한으로 CMD를 실행한다.

 sc delete "smartbillservice" 명령어를 이용하여 서비스를 제거한다.

서비스가 실행 중이라면 서비스 목록에서 즉시 삭제되지 않고 서비스가 내려간 이후 자동 삭제된다.

SBMS_HOME 파일 데이터나 데이터베이스는 삭제 되지 않으며 필요한 경우 직접 삭제해야 한다.

부록



A. MariaDB 암호화

MariaDBMS 가 지원하는 암호화 방식을 이용하는 XML Mapper를 사용할 수 있다. XML 파일에 SQL문장이 들어가 있는 관계로 대상 필드가 변경될 필요가 있을 경우 개발 팀에 요청해야 한다.

이 기능은 NONSAP 만 해당되며, SAP의 경우 별도의 ERP DBMS가 없으므로 의미가 없다.

1.4.0 버전 이후로 적용된 기능이다.

${SBMS_HOME}/conf/adapter/ 디렉토리를 탐색하면 dti.datasource.*.xml 파일이 존재한다.

위 파일을 편집기로 열어 두 부분을 수정한다.

# 원형은 아래와 유사하다. 
    <!-- SQL Session Factory ( Datasource : SB_DTI ) -->
    <bean id="sqlSessionFactoryDTI-mysql" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="environment" value="mysql"/>
        <property name="dataSource" ref="dataSourceDTI-mysql"/>
        <property name="configLocation" value="WEB-INF/mybatis-config.xml"/>
        <property name="typeAliasesPackage" value="com.bizon.sbms.server.dti.common.dto"/>
        <property name="mapperLocations" value="classpath:com/bizon/sqlmap/persistence/mysql/*.xml"/>
        <property name="transactionFactory">
            <bean class="org.mybatis.spring.transaction.SpringManagedTransactionFactory"/>
        </property>
    </bean>
 
 
 
# 이하 내용으로 변경 해야 한다.
<!-- SQL Session Factory ( Datasource : SB_DTI ) -->
    <bean id="sqlSessionFactoryDTI-mysql" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="environment" value="mysql"/>
        <property name="dataSource" ref="dataSourceDTI-mysql"/>
        <property name="configLocation" value="WEB-INF/mybatis-config.xml"/>
        <property name="typeAliasesPackage" value="com.bizon.sbms.server.dti.common.dto"/>
        <property name="mapperLocations" value="classpath:com/bizon/sqlmap/persistence/mysql-cipher/*.xml"/>
        <property name="configurationProperties">
            <props>
                <prop key="cipher.key">KOREA</prop>
            </props>
        </property>
        <property name="transactionFactory">
            <bean class="org.mybatis.spring.transaction.SpringManagedTransactionFactory"/>
        </property>
    </bean>

첫번째 수정 해야 하는 항목은 mapperLocations 의 value 로, 기존에 mysql/.xml 로 되어 있는 부분을 mysql-cipher/.xml 로 변경해야 한다. 두번째로 configurationProperties 항목을 적절한 위치에 붙여 넣으면 된다. 이때 cipher.key 값이 대칭 암호화에 사용되는 키가 된다.

기본적으로 암호화에 사용되는 쿼리문은 INSERT 혹은 UPDATE 시,

TOBASE64(AESENCRYPT(#{supEmpName}, '${cipher.key}'))

와 같은 식을 사용하여 BASE64 인코딩을 통해 저장됨에 유의해야 하며 이를 복호화 할 경우

AESDECRYPT(FROMBASE64(SUPEMPNAME), '${cipher.key}')

와 같이 BASE64 디코딩을 먼저 수행 한 후 데이터를 복호화 해야한다.

B. 국세청 전송 결과 데몬 설정

SBMS 는 cron 표현식으로 표현된 스케쥴에 따라 국세청 전송 결과를 스마트빌 openAPI를 통하여 질의하고 결과를 자동으로 고객사의 테이블에 저장한다. 기본적으로 모든 중계는 이 기능이 활성화 되어 있고 현재 이 기능을 제거하는 방법은 없으며, 불필요한 경우 스케줄을 조정해야한다 (예> 100년 후 실행)

1.4.0 버전 이후로 적용된 기능이다.

해당 기능은 자동으로 탑재되지만 설정 값이 없는 경우 스케줄은 하루에 두 번, 오전 8시, 오후 8시 로 고정된다. 이 기본 스케줄은 변경 하려는 경우에는, ${SBMS_HOME}/sbms.propertis 파일을 편집해야 한다. 초 분 시 일 월 매일 매주 년(option) <file properties> # 아래의 표현 식은 cron 표현 식으로 이는 매일 오전 9시 41분에 수행됨을 뜻한다. sbms.interval.ntssync=0 41 9 * * * # 기본적으로 SBMS 는 0 0 8,20 * * * 스케쥴이 적용되어 있다. (매일 오전8시, 오후8시 수행) </file> 설정이 수정된 경우 서비스를 재 시작 해야만 적용된다.