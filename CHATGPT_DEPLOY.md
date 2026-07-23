# ChatGPT용 Yahoo Finance MCP 배포 가이드

이 프로젝트는 ChatGPT가 접속할 수 있는 원격 MCP 서버로 설정되어 있습니다.
배포 후 ChatGPT에 넣을 주소는 `https://<서비스-주소>/mcp`입니다.

## 1. 준비물

- GitHub 계정
- [Render](https://render.com) 계정 (GitHub 연결)
- ChatGPT 웹의 개발자 모드 접근 권한

ChatGPT는 PC에서 실행 중인 MCP 서버에는 직접 연결하지 않습니다. 따라서 이 서버를
공개 HTTPS 주소로 배포해야 합니다.

## 2. 내 GitHub 저장소 만들기

GitHub에서 새 빈 저장소를 만듭니다. 예: `my-yahoo-finance-mcp`.
그 다음 이 폴더에서 아래를 실행합니다. `<내 GitHub 사용자명>`은 본인 값으로 바꿉니다.

```bash
git remote rename origin upstream
git remote add origin https://github.com/<내 GitHub 사용자명>/my-yahoo-finance-mcp.git
git add server.py pyproject.toml uv.lock Dockerfile .dockerignore CHATGPT_DEPLOY.md
git commit -m "Deploy Yahoo Finance MCP over HTTP"
git push -u origin main
```

## 3. 선택: 내 컴퓨터에서 먼저 확인

```bash
uv sync --frozen --no-dev
uv run --no-sync server.py
```

다른 터미널에서 MCP Inspector를 실행하고 `http://127.0.0.1:8000/mcp`에 연결합니다.

```bash
npx -y @modelcontextprotocol/inspector
```

도구 목록에 `get_stock_info` 등 9개 도구가 보이면 정상입니다. 종료는 첫 터미널에서
`Ctrl+C`입니다.

## 4. Render에 배포

1. Render 대시보드에서 **New + → Web Service**를 선택합니다.
2. 위에서 올린 GitHub 저장소를 연결합니다.
3. Runtime은 **Docker**를 선택합니다.
4. Branch는 `main`, Instance Type은 개인 테스트용으로 가장 작은 것으로 선택합니다.
5. **Create Web Service**를 누릅니다. 이 저장소의 `Dockerfile`이 의존성 설치와 실행을
   처리하므로 Build Command나 Start Command는 비워 둡니다.
6. 배포가 완료되면 Render가 제공한 주소 뒤에 `/mcp`를 붙입니다.

예를 들어 서비스 주소가 `https://my-yahoo-finance-mcp.onrender.com`이면 ChatGPT에 넣을
주소는 아래입니다.

```text
https://my-yahoo-finance-mcp.onrender.com/mcp
```

Render의 무료 또는 저가 인스턴스는 오랫동안 사용하지 않으면 잠들 수 있습니다. 첫 도구
호출은 재기동 때문에 느릴 수 있습니다.

## 5. ChatGPT에 연결

1. ChatGPT **웹**에서 본인 워크스페이스를 엽니다.
2. **Settings → Apps → Advanced Settings → Developer mode**를 켭니다.
3. **Settings → Apps → Create**를 선택합니다.
4. Endpoint에 `https://<Render 주소>/mcp`를 입력합니다.
5. 인증은 이 서버에 로그인 기능이 없으므로 **No authentication**을 선택합니다.
6. **Scan Tools**를 누릅니다. 9개 도구가 표시되면 **Create**합니다.
7. 새 대화에서 앱을 선택한 뒤 아래처럼 요청합니다.

```text
Yahoo Finance 앱으로 AAPL의 최근 1개월 일봉과 핵심 지표를 보여줘.
```

Business 워크스페이스에서는 관리자/소유자가 앱을 게시해야 다른 구성원도 사용할 수
있습니다. 개인용/Pro 계정과 워크스페이스별 지원 범위는 ChatGPT 화면의 Developer mode
표시를 따릅니다.

## 보안 및 운영 메모

- 이 버전은 Yahoo Finance 공개 데이터를 읽기만 하고, API 키나 계좌 정보를 요구하지
  않습니다.
- 엔드포인트는 인터넷에서 접근 가능하므로 민감한 도구나 비공개 데이터를 추가하지
  마세요. 그런 경우 OAuth 기반 인증을 먼저 구현해야 합니다.
- Yahoo Finance 데이터는 지연·누락·정정될 수 있으므로 투자 주문의 단독 근거로 쓰지
  마세요.
- 도구를 변경한 뒤에는 Render가 새 버전을 배포한 후 ChatGPT 앱에서 도구를 새로
  스캔/갱신해야 합니다.
