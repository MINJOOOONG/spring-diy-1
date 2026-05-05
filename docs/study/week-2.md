# 2주차 학습 기록

## 주제

프론트 컨트롤러 패턴과 MVC 구조 분리

## 학습 목표

- 프론트 컨트롤러 패턴이 필요한 이유를 이해한다.
- 모든 요청을 하나의 Servlet이 먼저 받도록 구조를 만든다.
- 요청 URL에 맞는 Controller를 찾아 실행한다.
- Controller가 비즈니스 로직을 처리하고 `ModelAndView`를 반환하도록 한다.
- View 렌더링 책임을 Controller가 아니라 Servlet 쪽으로 옮긴다.
- JSP 렌더링과 redirect 처리를 View로 추상화한다.

## 현재 프로젝트 구조 분석

### 1. DispatcherServlet : 프론트 컨트롤러 역할

- 모든 요청을 먼저 받아 요청 URI를 확인한다.
- 요청 URI에 맞는 Controller를 찾아 실행한다.
- Controller가 반환한 `ModelAndView`를 이용해 View를 렌더링한다.
- 이 구조를 통해 공통 요청 흐름과 실제 비즈니스 로직을 분리할 수 있다.

관련 파일:

- `src/main/java/com/diy/framework/web/servlet/DispatcherServlet.java`

### 2. Controller : 요청 처리 규격

- 프레임워크 사용자가 비즈니스 로직을 작성하기 위해 구현해야 하는 인터페이스이다.
- Controller는 요청과 응답을 받아 처리하고, 처리 결과로 `ModelAndView`를 반환한다.
- 프레임워크는 실제 구현체의 내부 로직을 몰라도 `handleRequest()`를 호출해 요청을 처리할 수 있다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/Controller.java`

### 3. LectureController : 강의 API 비즈니스 로직

- `LectureController`는 `Controller` 인터페이스를 구현한 클래스이다.
- GET 요청이면 강의 목록을 조회한다.
- POST 요청이면 요청 body를 읽어 강의를 등록한다.
- 강의 등록 후에는 `/lectures`로 redirect한다.

관련 파일:

- `src/main/java/com/diy/app/LectureController.java`

### 4. LectureApplication : Controller와 URL 매핑

- `/lectures` 요청을 `LectureController`에 매핑한다.
- `DispatcherServlet`은 이 매핑 정보를 이용해 요청 URI에 맞는 Controller를 찾는다.

관련 파일:

- `src/main/java/com/diy/app/LectureApplication.java`

### 5. ModelAndView : View 이름과 Model 데이터

- Controller의 처리 결과를 담는 객체이다.
- `viewName`은 렌더링할 View 이름이다.
- `model`은 View에 전달할 데이터이다.
- Controller는 직접 JSP forward나 redirect를 처리하지 않고 `ModelAndView`를 반환한다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/view/ModelAndView.java`

### 6. View : 렌더링 방식 추상화

- JSP 렌더링, HTML 렌더링, redirect 처리를 같은 방식으로 다루기 위한 인터페이스이다.
- 서로 다른 응답 방식도 `View`라는 같은 규격으로 처리할 수 있다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/view/View.java`

### 7. JspView : JSP 렌더링

- Controller가 반환한 model 데이터를 request attribute에 담는다.
- 지정된 JSP 파일로 forward한다.
- JSP 렌더링 로직을 Controller에서 분리할 수 있다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/view/JspView.java`

### 8. HtmlView : 샘플 템플릿 렌더링

- HTML 파일을 읽어서 응답으로 내려주는 View이다.
- JSP 외의 렌더링 방식도 `View` 인터페이스로 다룰 수 있음을 확인할 수 있다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/view/HtmlView.java`

### 9. RedirectView : redirect 처리

- redirect 응답을 처리하는 View이다.
- `redirect:/lectures` 같은 viewName이 들어오면 `/lectures`로 redirect한다.
- redirect도 View 처리 흐름 안에서 다룰 수 있다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/view/RedirectView.java`

### 10. ViewResolver : View 이름을 실제 View로 변환

- Controller가 반환한 viewName을 실제 View 객체로 바꿔주는 역할을 한다.
- `lecture-list`는 JSP View로 변환된다.
- `redirect:/lectures`는 RedirectView로 변환된다.
- Controller는 실제 JSP 경로나 redirect 처리 방식을 자세히 알 필요 없이 viewName만 반환하면 된다.

관련 파일:

- `src/main/java/com/diy/framework/web/mvc/view/ViewResolver.java`
- `src/main/java/com/diy/framework/web/mvc/view/JspViewResolver.java`
- `src/main/java/com/diy/framework/web/mvc/view/UrlBasedViewResolver.java`
- `src/main/java/com/diy/framework/web/mvc/view/HtmlViewResolver.java`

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

## 2주차 학습 정리

2주차에서는 프론트 컨트롤러 패턴을 중심으로 코드를 살펴봤다.

현재 코드는 이미 2주차 완성본을 복사해 온 상태라 1주차 기록에도 `DispatcherServlet`이 등장한다.  
하지만 학습 흐름상 원래 1주차에서는 `DispatcherServlet` 없이 각 Servlet이 요청을 직접 처리하는 구조였을 것 같다.

아마 1주차 방식에서는 Servlet이 요청을 받고, 파라미터를 읽고, 비즈니스 로직을 실행하고, JSP forward나 redirect까지 직접 처리했을 것이다.

이런 방식은 요청이 적을 때는 단순하지만, 기능이 늘어나면 문제가 생길 수 있다.  
파라미터 파싱, JSON body 읽기, HTTP method 분기, JSP forward, redirect 같은 코드가 여러 Servlet에 반복될 수 있기 때문이다.

또 나중에 인증, 인가, 로그 같은 공통 기능이 필요해지면 모든 Servlet에 같은 코드를 추가해야 할 수도 있다.

이 문제를 줄이기 위해 2주차에서는 `DispatcherServlet`을 도입한 것으로 이해했다.

`DispatcherServlet`은 모든 요청을 먼저 받는 프론트 컨트롤러 역할을 한다.  
요청 URI를 확인해서 알맞은 `Controller`를 찾고, 해당 Controller를 실행한다.

`Controller`는 강의 등록이나 강의 목록 조회 같은 실제 비즈니스 로직을 담당한다.  
그리고 처리 결과로 `ModelAndView`를 반환한다.

`ModelAndView`에는 렌더링할 View 이름과 View에 전달할 model 데이터가 들어 있다.

그 다음 `DispatcherServlet`은 `ViewResolver`를 통해 viewName에 맞는 실제 `View`를 찾고, 해당 View를 렌더링한다.

이 구조 덕분에 Controller가 직접 JSP forward나 redirect를 처리하지 않아도 된다.  
Controller는 비즈니스 로직과 처리 결과에 집중하고, 렌더링 흐름은 프레임워크 쪽에서 처리할 수 있다.

정리하면 2주차의 요청 처리 흐름은 다음과 같다.

```text
요청
  -> DispatcherServlet
  -> Controller
  -> ModelAndView
  -> ViewResolver
  -> View
```

이번 주차를 통해 `DispatcherServlet`, `Controller`, `ModelAndView`, `ViewResolver`, `View`가 각각 어떤 역할을 하는지 이해할 수 있었다.  
또 Spring MVC에서 사용하는 구조가 왜 이런 흐름으로 되어 있는지 조금 감이 잡혔다.