# 🎯 Docker로 Apache 웹 서버 구축

## 📂 Apache HTTP Server

### 🔍 Apache HTTP Server 정의
**Apache HTTP Server(일반적으로 "아파치"라고 불리는)는 가장 널리 사용되는 웹 서버 중 하나입니다.**<br>
**처음에는 1995년, Apache Software Foundation에 의해 개발되었고, 현재도 활발히 유지·보수되고 있습니다.**<br>
**Apache HTTP Server는 오픈 소스 웹 서버 소프트웨어로, HTTP 프로토콜을 통해 클라이언트(주로 웹 브라우저)의 요청을 받아 HTML, 이미지, 동영상 등 웹 콘텐츠를 제공하는 역할을 합니다.**


---
### 🔍 Apache HTTP Server 특징
* **모듈 기반 구조**<br>
→ 필요에 따라 모듈을 추가/제거하여 기능 확장이 가능 (예: SSL, 리버스 프록시, 인증 등)

* **다양한 운영 체제 지원**<br>
→ Linux, Windows, macOS, Unix 등 대부분의 OS에서 실행 가능

* **가상 호스팅 지원**<br>
→ 하나의 서버에서 여러 개의 도메인을 동시에 운영 가능 (IP 기반, 포트 기반, 도메인 기반)

* **로그 기록 및 분석 기능**<br>
→ 클라이언트 요청 로그, 에러 로그 등 다양한 로깅 기능 제공

* **.htaccess 파일 지원**<br>
→ 디렉토리별로 접근 제어, URL 재작성 등의 설정을 쉽게 적용 가능


---
### 🔍 Apache HTTP Server 장점

항목 | 설명
-- | --
오픈 소스 | 무료 사용 가능, 자유로운 커스터마이징
대규모 커뮤니티 | 문제 해결 자료나 문서가 풍부
유연한 설정 | .conf, .htaccess 파일로 세밀한 설정 가능
안정성과 신뢰성 | 오랜 기간 안정적으로 사용되어온 서버
확장성 | 다양한 모듈 설치로 기능 확장 가능 (예: mod_ssl, mod_rewrite)


---
### 🔍 Apache HTTP Server 단점

항목 | 설명
-- | --
높은 리소스 소비 | 다른 경량 웹 서버(Nginx 등)에 비해 메모리/CPU 사용량이 많을 수 있음
성능 문제 | 높은 동시 접속 처리에선 Nginx보다 효율이 낮을 수 있음
복잡한 설정 | .conf 파일이 복잡해질 수 있고, 실수 시 장애 위험 존재


---
### 🔍 사용 시 주의사항

* **보안 설정 강화 필수**<br>
→ 기본 설정 상태로 두면 보안 취약 가능성 존재 (디렉토리 리스팅, 서버 정보 노출 등)

* **정기적인 패치 적용 필요**<br>
→ 보안 업데이트를 놓치면 공격에 노출될 수 있음

* **리소스 관리**<br>
→ 많은 접속자가 몰리는 상황에선 튜닝 필요 (MaxClients, KeepAlive 등 설정)

* **.htaccess 남용 주의**<br>
→ 너무 많은 .htaccess 파일은 성능 저하의 원인이 될 수 있음


---
### 🔍 주로 사용되는 분야

* **정적 웹 페이지 호스팅**

* **기업 및 정부 기관 웹사이트**

* **PHP 기반 웹 애플리케이션** (ex. 워드프레스, Drupal)

* **백엔드 API 서버** (작은 규모에서는 충분히 사용 가능)

* **내부 인트라넷 서버**


---
### 🔍 Apache HTTP Server와 Docker의 관련성
* **Docker에서 Apache를 사용하는 이유**
   * Apache를 컨테이너화하면 배포, 확장, 테스트가 빠르고 일관성 있게 가능

   * 하나의 Apache 서버 컨테이너에서 여러 앱(혹은 리버스 프록시 설정 등)을 관리할 수 있음

   * 다른 웹 앱 (PHP, Python 등)과 연동할 때, Docker Compose로 쉽게 네트워크 연결 가능<br><br>

* **장점**
   * 손쉬운 배포/버전 관리

   * 로컬 개발 환경에서의 테스트 간편화

   * 컨테이너 간 네트워크 구성으로 마이크로서비스화 가능


---
## 📂 JSON

### 🔍 JSON 정의
**JSON (JavaScript Object Notation)는 데이터를 구조화하여 텍스트로 표현하는 데이터 포맷입니다.**<br>
**원래는 JavaScript에서 파생되었지만, 현재는 언어나 플랫폼에 상관없이 사용됩니다.**<br>
**사람이 읽기 쉽고, 기계도 쉽게 파싱할 수 있도록 설계되었습니다.**


---
### 🔍 JSON 특징

항목 | 설명
-- | --
텍스트 기반 | 순수 텍스트 파일이며, UTF-8 인코딩 사용
키-값 쌍 구조 | key: value 쌍으로 구성된 객체 기반
배열 지원 | 리스트 형태의 데이터도 표현 가능
중첩 가능 | 객체 안에 객체 또는 배열을 중첩 가능
언어 독립적 | 거의 모든 언어에서 파싱 및 생성 지원
가볍고 단순 | XML보다 간결하며 빠른 처리 가능


---
### 🔍 JSON 장점

항목 | 설명
-- | --
사람이 읽기 쉬움 | 직관적인 문법 덕분에 디버깅 및 작성 용이
경량성 | 네트워크 전송 시 부담이 적음
범용성 | 다양한 언어에서 사용 가능 (Python, Java, Go, Node.js 등)
API 통신에 최적화 | RESTful API, AJAX에서 표준처럼 사용
XML 대비 간결함 | 불필요한 태그 없이 핵심 데이터만 표현


---
### 🔍 JSON 단점

항목 | 설명
-- | --
스키마 없음 | 정형화된 데이터 구조 보장이 어렵다 (스키마 유효성 별도 처리 필요)
타입 제한 | 날짜, 정규 표현식 등 복잡한 데이터 타입 직접 표현 불가
주석 불가 | JSON 자체에는 주석을 쓸 수 없음
보안 취약성 | 잘못된 파싱 시 XSS 또는 JSON-injection 문제 가능성 존재


---
### 🔍 사용 시 주의사항
* **주석을 넣지 말 것**<br>
→ JSON은 주석을 지원하지 않으며, 일부 파서가 에러 발생시킴

* **데이터 타입 주의**<br>
→ 숫자, 문자열, 불리언 등을 정확히 구분할 것

* **인코딩 통일**<br>
→ UTF-8 사용 권장, 시스템 간 호환성 문제 방지

* **중첩 깊이 주의**<br>
→ 너무 깊은 중첩은 성능 저하 및 파싱 에러 유발 가능


---
### 🔍 주로 사용되는 분야

* **REST API 통신 (요청/응답 데이터 포맷)**

* **프론트-백엔드 간 데이터 교환**

* **설정 파일** (예: package.json, tsconfig.json)

* **모바일 앱 데이터 처리** (React Native, Flutter 등)

* **데이터 직렬화 및 저장** (로컬 캐시 등)

* **NoSQL DB 문서 형식** (MongoDB 등에서 JSON 기반 구조 사용)


---
### 🔍 Docker와 JSON의 관련성

* **JSON이 Docker에서 어떻게 사용되나?**

사용처 | 설명
-- | --
docker inspect 출력 | 컨테이너, 이미지, 볼륨 등의 상세 정보를 JSON 형태로 반환
Docker API 응답 | Docker 데몬과 통신할 때 JSON으로 주고받음 (REST API)
도구 간 통합 | Kubernetes, CI/CD 도구 등이 Docker와 JSON 기반으로 통신
로그 관리 | json-file 로깅 드라이버를 사용하면 컨테이너 로그가 JSON으로 저장됨


---
# 🎯 Docker로 n8n 제작해보기

## **n8n으로 정해진 시간마다 Gmail로 알림받기 제작**

### ✅ 실습과정
**1. "Docker Desktop" 프로그램을 실행시키고**<br>
**저번 시간에 만들어둔 "n8n" 컨테이너를 실행시킨다.**

![스크린샷 2025-05-29 003802](https://github.com/user-attachments/assets/130fd343-ac53-4df3-bab2-efdad41188be)

<br>**2. "http://localhost:5678" 주소를 인터넷 브라우저에 붙여넣고**<br>
**"Start from scratch" 눌러 workflow 생성한다. 이름은 "Test" 지정했습니다.**

![스크린샷 2025-05-29 005232](https://github.com/user-attachments/assets/cd74abdf-7b43-428c-b912-eb01ca400084)

<br>**3. Add를 눌러 "Schedule Trigger" 생성해서 매일 오전 8시에 알림을 보내도록 설정**

![스크린샷 2025-05-29 010058](https://github.com/user-attachments/assets/812ac8d4-fd00-4239-890c-0790054329d1)

<br>**4. "Schedule Trigger"는 기본 시간 셋팅값이 뉴욕시간을 받아오게 되어있습니다.**<br>
**이를 서울 시간으로 받아오는 코드를 생성하기 위해 Add로 "Code" 생성한다.**<br>

![스크린샷 2025-05-29 014333](https://github.com/user-attachments/assets/0c5ea16b-7f63-40c5-bfc2-e641379cb266)

<br>**5. 서울 시간으로 셋팅하기 위해, 뉴욕과 서울은 13시간 차이나는 문제점을 보완하는 코드를 작성해보았습니다.**

~~~
const now = new Date();
const kst = new Date(now.getTime() + 13 * 60 * 60 * 1000);
return [{
kst_now: kst.toISOString(),
hour: kst.getHours(),
}];
~~~

<br>**6. Add를 눌러 "Send Email" 에서 "Send an Email"로 추가하고 "Credential" 생성한다**
* User: **Gmail 계정**
* Password: **앱 비밀번호**
* Host: **smtp.gmail.com**
* Port: **465**
* SSL/TLS: **ON**

![스크린샷 2025-05-29 013241](https://github.com/user-attachments/assets/6ee88a3f-ff32-461d-adc3-451e4a5c5352)

<br>**7. 내 Gmail로 "Good Morning!" 제목으로 "안녕하세요. 오늘도 좋은 아침입니다!" 받도록 설정**
* Operation: Send
* From Email: 내 Gmail
* To Email: 내 Gmail
* Subject: Good Morning!
* Email Format: Text
* Text: 안녕하세요. 오늘도 좋은 아침입니다!

![스크린샷 2025-05-29 013707](https://github.com/user-attachments/assets/fb75fb58-7d72-4080-93b9-a18644d7511b)

<br>**8. 올바르게 셋팅이 되었는지 확인하기 위해 "Schedule Trigger" 시간을 2분 간격으로 전송하도록 설정**

![스크린샷 2025-05-29 000216](https://github.com/user-attachments/assets/a2c3c8e4-0567-4f28-adc8-36cace0ccfdd)

<br>**9. "Active" 기능 ON 설정하고, 2분마다 메일이 정상적으로 오는지 확인**

![스크린샷 2025-05-29 000151](https://github.com/user-attachments/assets/5bf9d235-6859-4aae-8273-7a73cd3e5ceb)


### ✅ 실습결과
**🔥매일 오전 8시에 Gmail 알림 받도록 설정하기 성공!!🔥**

![스크린샷 2025-05-29 002322](https://github.com/user-attachments/assets/ae04d53a-41a7-415e-a5f9-e1f5813e7210)


---
# 🎯 Docker와 Apache

## **Docker를 사용하여 Apache 실습하기**
* **정적 HTML 페이지 서빙**
   * **Apache HTTP Server를 Docker 컨테이너로 실행해서, 내가 만든 HTML 파일을 웹 브라우저에서 볼 수 있도록 하는 실습**

### ✅ 실습과정
**1. Docker에서 "my-apache" 컨테이너 생성을 위해 아래 코드가 필요하다**

~~~
docker run -d --name my-apache \
  -p 8080:80 \
  -v $PWD/my-site:/usr/local/apache2/htdocs/ \
  httpd
~~~

<br>**2. 명령 프롬포트에서 코드를 실행함으로써, "my-apache" 컨테이너를 생성한다**

![스크린샷 2025-05-29 230634](https://github.com/user-attachments/assets/bdd98e1a-122e-4c1c-a8ba-d30f91f7fc77)

<br>**3. 아래 사진과 같이 Docker에서 컨테이너가 생성이 되었고**<br>
**실행시키고, 인터넷 브라우저에서 "http://localhost:8080/" 접속한다**

![스크린샷 2025-05-30 005955](https://github.com/user-attachments/assets/50e1b19f-be3d-4e24-a5ac-2fe2ada33d9b)

<br>**4. 현재 "index.html" 파일이 존재하지 않기 때문에, "Index of/"가 출력이 된다**

![스크린샷 2025-05-29 184323](https://github.com/user-attachments/assets/6fbf84a9-d49a-4fb5-898f-1d521f237624)

<br>**5. 폴더 경로를 따라가서 "index.html" 파일을 생성해주고, 내부에 간단하게 입력해주었다**<br>


### ✅ 실습결과
**🔥정상적으로 출력되는 것을 확인할 수 있다.🔥**

![스크린샷 2025-05-30 010316](https://github.com/user-attachments/assets/cb56b4d7-7421-436d-bc8d-9945b51ce231)


---
기본 파일 이름 규칙
보통 그 기본 파일이 바로 index.html 입니다.

사용자가 주소창에 http://localhost:8080/ 처럼 폴더 경로까지만 입력해도,

웹 서버는 자동으로 그 폴더 안의 index.html 파일을 찾아서 보여줍니다.

---

---
실행코드
docker run -d --name my-apache \
  -p 8080:80 \
  -v $PWD/my-site:/usr/local/apache2/htdocs/ \
  httpd
---

httpd → 기본 Apache 웹서버 이미지
---

---
ㅔ