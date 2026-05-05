# 1주차 학습 기록

개인사정으로.. 3주차가 되서야 1주차부터 과제를 다시 하게 되어 차근차근 기록하기 위해 작성해 보았습니당

## 주제

Servlet 기반 웹 서버 구현과 강의 API 만들기

## 학습 목표

- 내장 Tomcat을 사용해 웹 서버를 실행한다.
- Servlet을 등록하고 HTTP 요청을 처리한다.
- GET 요청으로 강의 목록을 조회한다.
- POST 요청으로 강의를 등록한다.
- JSP를 이용해 강의 목록 화면을 렌더링한다.

## 현재 프로젝트 구조 분석

### 1. LectureApplication : 애플리케이션의 시작점

- `LectureApplication`은 강의 애플리케이션을 실행하기 위한 main 메서드를 가지고 있다.  
- 내장 Tomcat 서버를 생성하고, 요청을 처리할 Servlet을 등록한 뒤 서버를 시작한다.

관련 파일:

- `src/main/java/com/diy/app/LectureApplication.java`

### 2. TomcatWebServer : 내장 Tomcat을 설정하고 실행

- 이 프로젝트에서는 코드 안에서 Tomcat을 직접 생성하고 실행한다.  
- 이는 별도의 서버 설치 없이 Java 애플리케이션처럼 웹 서버를 실행할 수 있게 한다.

관련 파일:

- `src/main/java/com/diy/framework/web/server/TomcatWebServer.java`

### 3. DispatcherServlet : HTTP 요청을 받아 처리하는 servlet

- Servlet이란 요청과 응답을 직접 다루는 구조이다.
- Servlet은 `HttpServletRequest`를 통해 요청 정보를 읽고, `HttpServletResponse`를 통해 응답을 만든다.



관련 파일:

- `src/main/java/com/diy/framework/web/servlet/DispatcherServlet.java`

### 4. Lecture : 강의 데이터를 표현하는 도메인 객체

- 강의 이름, 가격, 식별자 같은 정보를 가진다.  
- POST 요청으로 전달된 JSON 데이터를 `Lecture` 객체로 변환하고, 저장소에 보관한다.

관련 파일:

- `src/main/java/com/diy/app/Lecture.java`

### 5. JSP : 강의 목록 화면을 렌더링하기 위한 View 파일

- Servlet에서 강의 목록 데이터를 request attribute에 담고, JSP로 forward하면 JSP가 해당 데이터를 화면에 출력한다.

관련 파일:

- `src/main/resources/lecture-list.jsp`
- `src/main/resources/lecture-registration.jsp`

## 실행 검증

### 빌드

다음 명령어로 프로젝트가 정상적으로 컴파일되는지 확인했다.

    ./gradlew build

결과:

    BUILD SUCCESSFUL

### 서버 실행

`./gradlew run` 태스크는 현재 프로젝트에 설정되어 있지 않았다.  
그래서 IntelliJ에서 `LectureApplication.main()`을 직접 실행했다.

서버 실행 후 브라우저에서 다음 주소에 접속했다.

    http://localhost:8080/lectures

### 강의 목록 조회

브라우저에서 `/lectures`에 접속했을 때 강의 목록 페이지가 열리는 것을 확인했다.

    GET /lectures



### 강의 등록

새 터미널에서 다음 요청을 보내 강의를 등록했다.

    curl -i -X POST http://localhost:8080/lectures \
      -H "Content-Type: application/json" \
      -d '{"name":"spring diy","price":10000}'

강의 등록 후 다시 브라우저에서 `/lectures`를 새로고침했고, 등록한 강의가 목록에 보이는 것을 확인했다.

## 1주차 학습 정리

Servlet은 HTTP 요청과 응답을 직접 다루는 가장 기본적인 웹 프로그래밍 방식이다.

`HttpServletRequest`를 사용하면 요청 URI, HTTP 메서드, 헤더, 바디, 파라미터 같은 정보를 읽을 수 있다.  
`HttpServletResponse`를 사용하면 상태 코드, 헤더, 응답 바디, redirect 같은 응답을 만들 수 있다.

내장 Tomcat을 사용하면 외부 WAS에 배포하지 않고도 Java 코드만으로 웹 서버를 실행할 수 있다.  
이를 통해 웹 서버가 실행되고 Servlet이 요청을 처리하는 흐름을 직접 확인할 수 있었다.
