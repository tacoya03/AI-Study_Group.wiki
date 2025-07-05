# 🎯 Docker 활용하여 카카오톡 사용하기
## ⭐ 카카오톡은 공식적인 자동화 API를 제공하지 않음
**챗봇을 사용해 우회해서 하는 방법이 있음**

---
---
# 🎯 docker를 사용하여 공공데이터 정보 받아오기

## ⭐ 공공데이터 활용 미세먼지 정보 표시
공공데이터 포털에서 정보를 받아온 미세먼지 농도 값 정보를 docker를 사용하여 **매일 정해진 시간에 미세먼지 농도를 알려주는 활동**

---
### ✅노드 구성

![스크린샷 2025-07-05 230740](https://github.com/user-attachments/assets/3b5553e8-175a-4ce2-895d-910288fc6567)

---
### ✅실습과정
1. "docker desktop" 프로그램에서 **"n8n" 컨테이너 생성**
```
docker run -d --name n8n -p 5678:5678 -e N8N_BASIC_AUTH_ACTIVE=true -e N8N_BASIC_AUTH_USER=admin -e N8N_BASIC_AUTH_PASSWORD=admin123 -e TZ=Asia/Seoul -v n8n_data:/home/node/.n8n --restart unless-stopped n8nio/n8n
```

![스크린샷 2025-06-09 194953](https://github.com/user-attachments/assets/4258b27c-de48-48eb-a17e-8a72cda13eb0)

---
2. 명령 프롬포트 창에서 "docker ps" 입력해, **포트매핑 확인**

![스크린샷 2025-06-09 195035](https://github.com/user-attachments/assets/32a5cffa-aadf-4db0-888b-8fc78384545d)

---
3. "Schedule Trigger" 테스트를 위해 임시로, **매일 오후 7시 30분에 미세먼지 상태를 "Gmail"로 받도록 설정**<br>
* Trigger Interval: **Days**
* Days Between Triggers: **1**
* Trigger at Hour: **7pm**
* Trigger at Minute: **30**

![스크린샷 2025-06-09 194432](https://github.com/user-attachments/assets/4af43891-a013-4a8e-98db-29769a3f97f3)

---
4. **"https://www.data.go.kr/" 공공데이터 포털에서, "한국환경공단_에어코리아_대기오염정보" 활용 신청**을 진행한다

![스크린샷 2025-06-04 144359](https://github.com/user-attachments/assets/61008ea9-c6a2-45a4-8d4e-f4c7d7dd0e11)

---
5. 활용목적: **연구(논문 등) / docker 활용 개인공부**<br>
우리는 이번 활동에서 **"측정소별 실시간 측정정보 조회"를 사용**합니다.

![스크린샷 2025-06-04 1721362](https://github.com/user-attachments/assets/d9292d00-f026-4777-aefd-5f11f3d17ac8)

---
6. 아래와 같이 입력하고 **"미리보기" 클릭**
* serviceKey: **(일반 인증키)**
* returnType: **json**
* numOfRows: **1**
* pageNo: **1**
* stationName: **(측정소 위치)**
* dataTerm: **DAILY**
* ver: **1.0**

![스크린샷 2025-06-09 213454](https://github.com/user-attachments/assets/f95e398e-0a64-4acd-9e76-78b3ea1247e8)

---
7. 작성 후, **미리보기**를 보면 각각의 정보를 알 수 있습니다
* pm10Value: **미세먼지 농도**
* pm25Value: **초미세먼지 농도**
* dataTime: **정보 받아 온 시간대**

---
8. **"HTTP Request"** 정보를 아래와 같이 입력한다
* Method: **GET**
* URL: **(End Point) + (/getMsrstnAcctoRltmMesureDnsty)**
* Authentication: **None**
* Send Query Parameters: **(On)**
* Specify Query Parameters: **Using Fields Below**
* Query Parameters
   * Name: **serviceKey**
   * Value: **(일반 인증키 Decoding 값 입력)**<br>
   * Name: **returnType**
   * Value: **json**<br>
   * Name: **stationName**
   * Value: **교문동**<br>
   * Name: **numOfRows**
   * Value: **1**<br>
   * Name: **pageNo**
   * Value: **1**<br>
   * Name: **dataTerm**
   * Value: **DAILY**<br>
   * Name: **ver**
   * Value: **1.0**<br>

![스크린샷 2025-06-09 220632](https://github.com/user-attachments/assets/26e3052c-f8d3-40b8-9d19-febe4516b127)

![스크린샷 2025-06-09 220650](https://github.com/user-attachments/assets/93279bc7-3f82-4c43-9b7d-6d16df389412)

---
**8-1. "/getMsrstnAcctoRltmMesureDnsty" 왜 붙여야 하는가?**<br>
붙이는 이유: **"측정소에 따른 실시간 측정 농도"를 가져오는 API 라는 의미**

<br>8-2. "serviceKey" 에서 인코딩이 아닌 **디코딩**을 사용하는 이유?<br>
n8n의 HTTP Request 노드는 Query Parameters에서 입력한 값을 **자동으로 URL 인코딩**해줍니다.<br>
따라서 **인코딩된 키를 또 인코딩하게 되어 오류 발생**(즉, 이중 인코딩 문제가 생깁니다)
상황 | 어떤 키 사용? | 이유
-- | -- | --
브라우저에서 직접 API 호출할 때 (주소창에서 테스트) | ✅ 인코딩된 키 | URL 특수문자 문제 방지
프로그램 내에서 파라미터를 따로 전달할 때 (n8n, Python, Postman 등) | ✅ 디코딩된 키 | 프레임워크(n8n 등)가 자동으로 URL 인코딩 처리하기 때문

---
**9. "Send Email" 아래와 같이 입력한다**
* Credential to connect with: **SMTP account**
* Operation: **Send**
* From Email: **(받을 이메일)**
* To Email: **(보낼 이메일)**
* Subject: **(메일 제목)**
* Email Format: **Text**
* Text: <br>
```
안녕하세요!

오늘 "교문동"의 미세먼지 농도는 다음과 같습니다.

미세먼지(PM10): {{$json["response"]["body"]["items"][0]["pm10Value"]}} ㎍/㎥
초미세먼지(PM2.5): {{$json["response"]["body"]["items"][0]["pm25Value"]}} ㎍/㎥
측정 시간: {{$json["response"]["body"]["items"][0]["dataTime"]}}

좋은 하루 보내세요 :)
```

![스크린샷 2025-06-09 220908](https://github.com/user-attachments/assets/141cf51b-fa72-4453-aad4-5bb329476c86)

---
9-1. **$json["response"]["body"]["items"][0]** 붙여야 하는 이유?<br>
**정확한 위치값을 입력해야 하기 때문**에 꼭 사용해야 한다.

![스크린샷 2025-06-09 180838](https://github.com/user-attachments/assets/bbb73d27-e69e-4bb2-9f75-ae3c76342afd)

---
### 🔥실습결과
**미세먼지 농도를 설정해둔 "오후 7시 30분"에 받아온 것을 확인할 수 있다**

![스크린샷 2025-06-09 222527](https://github.com/user-attachments/assets/3dcdc19d-8367-4e1a-bbf6-7c4a55f3eed8)
