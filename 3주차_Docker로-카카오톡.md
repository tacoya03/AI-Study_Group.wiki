 카카오톡은 공식적인 자동화 API를 제공하지 않기 때문에 우회적인 방법을 사용<br>

docker desktop에서 편리하게 실행할 수 있도록 컨테이너 생성하는 코드

```
docker run -d --name n8n -p 5678:5678 -e N8N_BASIC_AUTH_ACTIVE=true -e N8N_BASIC_AUTH_USER=admin -e N8N_BASIC_AUTH_PASSWORD=admin123 -e TZ=Asia/Seoul -v n8n_data:/home/node/.n8n --restart unless-stopped n8nio/n8n
```

docker ps cmd에 쳐서 CLI에서 포트 매핑 확인<br>
http://localhost:5678 접속