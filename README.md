# n8n + Ollama 로컬 AI 챗봇

Docker Compose를 이용해 **n8n** 워크플로우 자동화 도구와 **Ollama** 로컬 LLM 서버를 연동한 완전한 로컬 AI 챗봇 환경입니다.
인터넷 없이도 자체 서버에서 LLM(예: llama3.2)을 실행하고, n8n으로 챗봇 워크플로우를 구성할 수 있습니다.

---

## 아키텍처

```mermaid
flowchart LR
    User["사용자\n(브라우저)"]
    n8n["n8n\n워크플로우 엔진\nlocalhost:5678"]
    Ollama["Ollama\nLLM 서버\nlocalhost:11434"]
    Model["LLM 모델\n(llama3.2:1b 등)"]
    n8n_vol[("n8n_data\n볼륨")]
    ollama_vol[("ollama_data\n볼륨")]

    User -->|"HTTP :5678"| n8n
    n8n -->|"REST API :11434"| Ollama
    Ollama --> Model
    n8n --- n8n_vol
    Ollama --- ollama_vol
```

---

## 구성 요소

| 서비스 | 이미지 | 포트 | 설명 |
|--------|--------|------|------|
| `ollama` | `ollama/ollama:latest` | 11434 | 로컬 LLM 추론 서버 |
| `n8n` | `n8nio/n8n:latest` | 5678 | 워크플로우 자동화 / 챗봇 UI |

### 데이터 영속성
- `n8n_data` : n8n 워크플로우, 자격증명, 설정 저장
- `ollama_data` : 다운로드된 LLM 모델 파일 저장

### 환경 설정
| 변수 | 값 | 설명 |
|------|----|------|
| `N8N_HOST` | `localhost` | n8n 바인딩 호스트 |
| `N8N_PORT` | `5678` | n8n 포트 |
| `N8N_PROTOCOL` | `http` | 통신 프로토콜 |
| `WEBHOOK_URL` | `http://localhost:5678/` | 웹훅 기본 URL |
| `GENERIC_TIMEZONE` | `Asia/Seoul` | 타임존 |

---

## 빠른 시작

### 1. 컨테이너 실행

```bash
docker compose up -d
```

### 2. LLM 모델 다운로드

Ollama 컨테이너 내부에서 원하는 모델을 pull합니다.

```bash
# 경량 모델 (약 1GB)
docker exec -it ollama ollama pull llama3.2:1b

# 더 강력한 모델 (약 2GB)
docker exec -it ollama ollama pull llama3.2:3b
```

### 3. n8n 접속

브라우저에서 아래 URL로 접속합니다.

```
http://localhost:5678
```

최초 접속 시 관리자 계정을 생성합니다.

---

## n8n에서 Ollama 연결 방법

1. n8n 좌측 메뉴 → **Credentials** → **Add Credential**
2. `Ollama` 검색 후 선택
3. **Base URL** 에 `http://ollama:11434` 입력 (컨테이너 내부 네트워크 사용)
4. 워크플로우에서 **Ollama Chat Model** 노드 추가 후 연결

> **주의:** n8n에서 Ollama에 접근할 때는 `localhost` 대신 컨테이너 이름인 `http://ollama:11434`를 사용해야 합니다.

---

## 컨테이너 관리

```bash
# 상태 확인
docker compose ps

# 로그 확인
docker compose logs -f

# 중지
docker compose down

# 중지 + 볼륨 삭제 (데이터 초기화)
docker compose down -v
```

---

## 사전 요구사항

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) 설치
- 권장 여유 디스크 공간: 10GB 이상 (모델 크기에 따라 다름)
- GPU 가속 원할 경우: NVIDIA GPU + CUDA 드라이버 (선택 사항)
