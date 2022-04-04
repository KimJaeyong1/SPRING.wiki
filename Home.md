# 1. STS 설치
* 이클립스 상단 메뉴 - help - Eclipse Marketplace 실행
* 검색 창에 STS 입력 표시된 검색 결과에서 Spring Tools 3 (Standalone Edition) 3.9.14.RELEASE 설치
* 다 체크 하고 confirm 클릭하여 설치 (중간에 trust창 나오면 trust확인)
* 설치 후 license accept 화면에서 accept 클릭하면 이클립스 하단메뉴와 Progress와 우하단에 install 진행 표시됨

## 스프링 project 생성
* 메뉴 File-New-spring-Spring Legacy PJ(없으면 other에서 찾기)
* PJ name 정하고 중간 Templates: 에서 Spring MVC PJ 선택
* 3.5 다운로드 확인창 나오면 Ok.
* 패키지명 정해주기 ( ex. com.shenwoo.springtest)<br>
※ PJ 생성 시 에러 발생하는 경우 (프로젝트 아이콘들에 X 표시가 떠있는 상태) : 이클립스 설치경로 내/.m2/repository/ 폴더 내용 전부 삭제 후 재시작

## 스프링 버전 변경
* Project 안에 있는 pom.xml 파일 열기
* pom.xml 수정<br><br>
`<properties>`<br>
`<java-version>1.6</java-version>`<br>
`<org.springframework-version>3.1.1.RELEASE</org.springframework-version>` << 이부분을<br>
`<org.springframework-version>5.0.7.RELEASE</org.springframework-version>` << 이렇게 수정<br><br>
			수정후 ctrl+s 저장하고 나면 이클립스 우하단에 다운로드가 몇초간 진행되는게 보임

## 자바 버전 수정
* Project 안에 있는 pom.xml 파일 열기<br><br>
`<artifactId>maven-compiler-plugin</artifactId>	`<br>
`<version>2.5.1</version>`<br>
`<configuration>`<br>
`<source>1.6</source>`		<< 여기를<br>
`<source>1.8</source>`		<< 이렇게 수정<br>
`<target>1.6</target>`		<< 여기를<br>
`<target>1.8</target>`		<< 이렇게 수정<br>
<br>

## maven update
* Project 폴더 우클릭 - Maven - Update Project 현재 project 체크하고 Ok 클릭

## Tomcat을 사용하여 Project 실행 확인
* Project 폴더 우클릭 Run As - Run on Server 헬로 월드! 를 확인 (초기 실행시 한글 깨짐)