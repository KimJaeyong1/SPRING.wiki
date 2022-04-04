# 1. 개발을 위한 준비

## 1. STS 설치
1. 이클립스 상단 메뉴 - help - Eclipse Marketplace 실행
1. 검색 창에 STS 입력 표시된 검색 결과에서 Spring Tools 3 (Standalone Edition) 3.9.14.RELEASE 설치
1. 다 체크 하고 confirm 클릭하여 설치 (중간에 trust창 나오면 trust확인)
1. 설치 후 license accept 화면에서 accept 클릭하면 이클립스 하단메뉴와 Progress와 우하단에 install 진행 표시됨

### 스프링 project 생성
* 메뉴 File-New-spring-Spring Legacy PJ(없으면 other에서 찾기)
* PJ name 정하고 중간 Templates: 에서 Spring MVC PJ 선택
* 3.5 다운로드 확인창 나오면 Ok.
* 패키지명 정해주기 ( ex. com.shenwoo.springtest)<br>
※ PJ 생성 시 에러 발생하는 경우 (프로젝트 아이콘들에 X 표시가 떠있는 상태) : 이클립스 설치경로 내/.m2/repository/ 폴더 내용 전부 삭제 후 재시작

### 스프링 버전 변경
* Project 안에 있는 pom.xml 파일 열기
* pom.xml 수정<br><br>
`<properties>`<br>
`<java-version>1.6</java-version>`<br>
`<org.springframework-version>3.1.1.RELEASE</org.springframework-version>` << 이부분을<br>
`<org.springframework-version>5.0.7.RELEASE</org.springframework-version>` << 이렇게 수정<br><br>
			수정후 ctrl+s 저장하고 나면 이클립스 우하단에 다운로드가 몇초간 진행되는게 보임

### 자바 버전 수정
* Project 안에 있는 pom.xml 파일 열기<br><br>
`<artifactId>maven-compiler-plugin</artifactId>	`<br>
`<version>2.5.1</version>`<br>
`<configuration>`<br>
`<source>1.6</source>`		<< 여기를<br>
`<source>1.8</source>`		<< 이렇게 수정<br>
`<target>1.6</target>`		<< 여기를<br>
`<target>1.8</target>`		<< 이렇게 수정<br>
<br>

### maven update
* Project 폴더 우클릭 - Maven - Update Project 현재 project 체크하고 Ok 클릭

### Tomcat을 사용하여 Project 실행 확인
* Project 폴더 우클릭 Run As - Run on Server 헬로 월드! 를 확인 (초기 실행시 한글 깨짐)

## 2. 롬복 lib 설치
1. 사이트이동:	https://projectlombok.org/download
2. Download 1.18.22 이 형식의 파일은 어쩌고.. 나와도 계속 진행해서 다운 받기
3. d:\ 드라이브 등 간단한 경로에 우선 복사해두고 cmd콘솔창으로 해당 폴더로 이동<br>
* ex. 윈도우 실행(윈도우키 + r) - cmd 입력 - 콘솔창에서 - (d: 에 복사했다고 가정) d: 라고 입력하면 d: 이동됨<br>
* cmd 창에서 폴더 이동
* cd 폴더명 - 하위 폴더로 이동
* cd .. - 상위 폴더로 이동(한칸)
4. 콘솔창에 java -jar lombok.jar	입력 고추 표시된 윈도우형 설치 화면이 뜨면 install/update 버튼을 눌러 설치하고 install successful 확인 후 quit install 하기
* C:\Users\User\eclipse\jee-2021-06\eclipse (기본 경로) 가서 lombok.jar 파일 있는지 확인 (이클립스 바로가기는 삭제하고 다시 생성)

# 2. 스프링의 특징과 의존성 주입

## 1. spring-test 설치
1. Project 안에 있는 pom.xml 파일 열기
2. pom.xml 코드 추가<br>
`<!-- 내가 추가 : spring-test -->`
`<dependency>`<br>
`<groupId>org.springframework</groupId>`<br>
`<artifactId>spring-test</artifactId>`<br>
`<version>${org.springframework-version}</version>`<br>
`</dependency>`<br>

## 2. 롬복 lib 설치
1. Project 안에 있는 pom.xml 파일 열기
2. pom.xml 코드 추가<br>
`<!-- 내가 추가 : 롬복 -->`
`<dependency>`<br>
`<groupId>org.projectlombok</groupId>`<br>
`<artifactId>lombok</artifactId>`<br>
`<version>1.18.0</version>`<br>
`<scope>provided</scope>`<br>
`</dependency>`<br>

## 3. log4j 버전 변경
1. Project 안에 있는 pom.xml 파일 열기
2. pom.xml 코드 추가<br>
`<artifactId>log4j</artifactId>`<br>	
`<version>1.2.15</version>`				<< 여기를<br>
`<version>1.2.17</version><!-- 내가 변경 -->`		<< 이렇게 수정<br>

## 4. junit 버전 변경
1. Project 안에 있는 pom.xml 파일 열기
2. pom.xml 코드 추가<br>
`<artifactId>junit</artifactId>`<br>
`<version>4.7</version>`				<< 여기를<br>
`<version>4.12</version><!-- 내가 변경 -->`		<< 이렇게 수정<br>