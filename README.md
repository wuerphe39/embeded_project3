# n8n + Ollama Local Chatbot

Docker로 n8n과 Ollama를 실행하고 llama 모델과 연동한 로컬 챗봇

## 실행 방법
```bash
docker compose up -d
```

## 모델 다운로드
```bash
docker exec -it ollama ollama pull llama3.2:1b
```

## 접속
http://localhost:5678
