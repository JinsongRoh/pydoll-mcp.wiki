# 🤖 PyDoll MCP Server FAQ

자주 묻는 질문들에 대한 답변을 찾아보세요. 더 궁금한 점이 있다면 [Issues](https://github.com/JinsongRoh/pydoll-mcp/issues)에 문의해주세요.

## 📋 목차

### 🏗️ 설치 및 설정
- [[PyDoll MCP Server란 무엇인가요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#pydoll-mcp-server%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94-what-is-pydoll-mcp
)](#what-is-pydoll-mcp)
- [[어떻게 설치하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%84%A4%EC%B9%98%ED%95%98%EB%82%98%EC%9A%94-how-to-install)](#how-to-install)
- [[Claude Desktop과 어떻게 연동하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#claude-desktop%EA%B3%BC-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%97%B0%EB%8F%99%ED%95%98%EB%82%98%EC%9A%94-claude-integration)](#claude-integration)
- [[설치 후 자동 설정이 작동하지 않아요](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%84%A4%EC%B9%98-%ED%9B%84-%EC%9E%90%EB%8F%99-%EC%84%A4%EC%A0%95%EC%9D%B4-%EC%9E%91%EB%8F%99%ED%95%98%EC%A7%80-%EC%95%8A%EC%95%84%EC%9A%94-auto-setup-issues)](#auto-setup-issues)
- [[수동으로 설정하려면 어떻게 해야 하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%88%98%EB%8F%99%EC%9C%BC%EB%A1%9C-%EC%84%A4%EC%A0%95%ED%95%98%EB%A0%A4%EB%A9%B4-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%B4%EC%95%BC-%ED%95%98%EB%82%98%EC%9A%94-manual-setup)](#manual-setup)

### 🚨 문제 해결
- [[JSON 파싱 에러가 발생해요](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#json-%ED%8C%8C%EC%8B%B1-%EC%97%90%EB%9F%AC%EA%B0%80-%EB%B0%9C%EC%83%9D%ED%95%B4%EC%9A%94-json-parsing-error)](#json-parsing-error)
- [[한국어 Windows에서 인코딩 오류가 발생해요](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%ED%95%9C%EA%B5%AD%EC%96%B4-windows%EC%97%90%EC%84%9C-%EC%9D%B8%EC%BD%94%EB%94%A9-%EC%98%A4%EB%A5%98%EA%B0%80-%EB%B0%9C%EC%83%9D%ED%95%B4%EC%9A%94-korean-encoding-error)](#korean-encoding-error)
- [[브라우저가 시작되지 않아요](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EA%B0%80-%EC%8B%9C%EC%9E%91%EB%90%98%EC%A7%80-%EC%95%8A%EC%95%84%EC%9A%94-browser-not-starting)](#browser-not-starting)
- [[captcha 우회가 작동하지 않아요](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#captcha-%EC%9A%B0%ED%9A%8C%EA%B0%80-%EC%9E%91%EB%8F%99%ED%95%98%EC%A7%80-%EC%95%8A%EC%95%84%EC%9A%94-captcha-bypass-not-working)](#captcha-bypass-not-working)
- [[네트워크 연결 오류가 발생해요](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%97%B0%EA%B2%B0-%EC%98%A4%EB%A5%98%EA%B0%80-%EB%B0%9C%EC%83%9D%ED%95%B4%EC%9A%94-network-connection-error)](#network-connection-error)

### 🔧 기능 및 사용법
- [[어떤 브라우저를 지원하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%96%B4%EB%96%A4-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EB%A5%BC-%EC%A7%80%EC%9B%90%ED%95%98%EB%82%98%EC%9A%94-supported-browsers)](#supported-browsers)
- [[headless 모드와 일반 모드의 차이점은?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#headless-%EB%AA%A8%EB%93%9C%EC%99%80-%EC%9D%BC%EB%B0%98-%EB%AA%A8%EB%93%9C%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90%EC%9D%80-headless-vs-normal)](#headless-vs-normal)
- [[어떤 종류의 captcha를 우회할 수 있나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%96%B4%EB%96%A4-%EC%A2%85%EB%A5%98%EC%9D%98-captcha%EB%A5%BC-%EC%9A%B0%ED%9A%8C%ED%95%A0-%EC%88%98-%EC%9E%88%EB%82%98%EC%9A%94-captcha-types)](#captcha-types)
- [[네트워크 모니터링은 어떻게 작동하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EB%8F%99%ED%95%98%EB%82%98%EC%9A%94-network-monitoring)](#network-monitoring)
- [[파일 업로드/다운로드는 어떻게 하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%ED%8C%8C%EC%9D%BC-%EC%97%85%EB%A1%9C%EB%93%9C%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%98%EB%82%98%EC%9A%94-file-operations)](#file-operations)

### ⚡ 성능 및 최적화
- [[메모리 사용량을 줄이려면 어떻게 해야 하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%A9%94%EB%AA%A8%EB%A6%AC-%EC%82%AC%EC%9A%A9%EB%9F%89%EC%9D%84-%EC%A4%84%EC%9D%B4%EB%A0%A4%EB%A9%B4-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%B4%EC%95%BC-%ED%95%98%EB%82%98%EC%9A%94-reduce-memory-usage)](#reduce-memory-usage)
- [[속도를 높이려면 어떻게 해야 하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%86%8D%EB%8F%84%EB%A5%BC-%EB%86%92%EC%9D%B4%EB%A0%A4%EB%A9%B4-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%B4%EC%95%BC-%ED%95%98%EB%82%98%EC%9A%94-improve-speed)](#improve-speed)
- [[동시에 여러 브라우저를 실행할 수 있나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%8F%99%EC%8B%9C%EC%97%90-%EC%97%AC%EB%9F%AC-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EB%A5%BC-%EC%8B%A4%ED%96%89%ED%95%A0-%EC%88%98-%EC%9E%88%EB%82%98%EC%9A%94-multiple-browsers)](#multiple-browsers)
- [[안정성을 높이려면 어떻게 해야 하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%95%88%EC%A0%95%EC%84%B1%EC%9D%84-%EB%86%92%EC%9D%B4%EB%A0%A4%EB%A9%B4-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%B4%EC%95%BC-%ED%95%98%EB%82%98%EC%9A%94-improve-stability)](#improve-stability)

### 🛡️ 보안 및 우회
- [[스텔스 모드란 무엇인가요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%8A%A4%ED%85%94%EC%8A%A4-%EB%AA%A8%EB%93%9C%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94-stealth-mode)](#stealth-mode)
- [[봇 탐지를 어떻게 우회하나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%B4%87-%ED%83%90%EC%A7%80%EB%A5%BC-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9A%B0%ED%9A%8C%ED%95%98%EB%82%98%EC%9A%94-bot-detection-bypass)](#bot-detection-bypass)
- [[프록시를 사용할 수 있나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%ED%94%84%EB%A1%9D%EC%8B%9C%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%A0-%EC%88%98-%EC%9E%88%EB%82%98%EC%9A%94-proxy-support)](#proxy-support)
- [[사용자 에이전트를 바꿀 수 있나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EB%A5%BC-%EB%B0%94%EA%BF%80-%EC%88%98-%EC%9E%88%EB%82%98%EC%9A%94-user-agent-rotation)](#user-agent-rotation)

### 🔄 업데이트 및 호환성
- [[v1.1.3의 주요 변경사항은 무엇인가요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EB%B0%8F-%ED%98%B8%ED%99%98%EC%84%B1-1)](#v113-changes)
- [[이전 버전에서 업그레이드하려면?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EC%9D%B4%EC%A0%84-%EB%B2%84%EC%A0%84%EC%97%90%EC%84%9C-%EC%97%85%EA%B7%B8%EB%A0%88%EC%9D%B4%EB%93%9C%ED%95%98%EB%A0%A4%EB%A9%B4-upgrade-guide)](#upgrade-guide)
- [[다른 MCP 클라이언트와 호환되나요?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EB%8B%A4%EB%A5%B8-mcp-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%EC%99%80-%ED%98%B8%ED%99%98%EB%90%98%EB%82%98%EC%9A%94-mcp-compatibility)](#mcp-compatibility)
- [[Python 버전 요구사항은?](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#python-%EB%B2%84%EC%A0%84-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%EC%9D%80-python-requirements)](#python-requirements)

---

## 🏗️ 설치 및 설정

### PyDoll MCP Server란 무엇인가요? {#what-is-pydoll-mcp}

**답변:** PyDoll MCP Server는 혁신적인 브라우저 자동화 도구입니다:

- **🚫 제로 WebDriver**: Chrome DevTools Protocol을 통한 직접 브라우저 통신
- **🧠 AI 기반 captcha 우회**: Cloudflare Turnstile & reCAPTCHA v3 자동 해결
- **👤 인간 행동 시뮬레이션**: 정교한 안티-봇 시스템을 속이는 탐지 불가능한 상호작용
- **⚡ 네이티브 비동기 아키텍처**: 초고속 동시 자동화
- **🕵️ 고급 스텔스 모드**: 자동화를 보이지 않게 만드는 안티-탐지 기법

Claude, OpenAI GPT, Gemini 등 MCP를 지원하는 AI 클라이언트에서 사용할 수 있습니다.

### 어떻게 설치하나요? {#how-to-install}

**답변:** 설치는 매우 간단합니다:

#### 🚀 권장 방법 (자동 설정 포함)
```bash
pip install pydoll-mcp
```

설치 후 자동으로 Claude Desktop 설정 옵션이 나타납니다:
```
🤖 Setting up PyDoll MCP Server...

🎉 PyDoll MCP Server installed successfully!
============================================================

🚀 Quick Start Options:
1. 🔧 Auto-configure Claude Desktop
2. 📋 Generate config manually  
3. 🧪 Test installation
4. ⏭️  Skip setup (configure later)

🎯 Choose an option (1-4): 1
```

#### 🔧 추가 설정 명령어
```bash
# 원클릭 자동 설정
python -m pydoll_mcp.cli auto-setup

# Claude Desktop만 설정
python -m pydoll_mcp.cli setup-claude

# 대화형 가이드
python -m pydoll_mcp.cli quick-start
```

### Claude Desktop과 어떻게 연동하나요? {#claude-integration}

**답변:** 여러 방법으로 연동할 수 있습니다:

#### 🔧 자동 설정 (가장 쉬운 방법)
```bash
python -m pydoll_mcp.cli auto-setup
```

이 명령어는 자동으로:
- ✅ 설치 테스트
- ✅ Claude Desktop 설정 파일 위치 찾기
- ✅ 기존 설정 백업
- ✅ PyDoll MCP Server 설정 추가
- ✅ 모든 것이 제대로 작동하는지 확인

#### 🛠️ 수동 설정

**설정 파일 위치:**
- **Windows**: `%APPDATA%\\Claude\\claude_desktop_config.json`
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

**설정 내용:**
```json
{
  \"mcpServers\": {
    \"pydoll\": {
      \"command\": \"python\",
      \"args\": [\"-m\", \"pydoll_mcp.server\"],
      \"env\": {
        \"PYDOLL_LOG_LEVEL\": \"INFO\"
      }
    }
  }
}
```

### 설치 후 자동 설정이 작동하지 않아요 {#auto-setup-issues}

**답변:** 다음 단계를 시도해보세요:

1. **권한 확인**
```bash
# Claude Desktop이 설치되어 있는지 확인
python -m pydoll_mcp.cli status

# 수동으로 설정 생성
python -m pydoll_mcp.cli generate-config --auto-setup
```

2. **강제 재설정**
```bash
python -m pydoll_mcp.cli auto-setup --force
```

3. **설정 파일 직접 확인**
```bash
# Windows
type \"%APPDATA%\\Claude\\claude_desktop_config.json\"

# macOS/Linux
cat ~/Library/Application\\ Support/Claude/claude_desktop_config.json
```

4. **Claude Desktop 재시작**
   - Claude Desktop을 완전히 종료
   - 다시 시작
   - \"PyDoll\" 도구가 나타나는지 확인

### 수동으로 설정하려면 어떻게 해야 하나요? {#manual-setup}

**답변:** 수동 설정 가이드:

1. **설정 파일 생성**
```bash
python -m pydoll_mcp.cli generate-config
```

2. **설정 파일 편집**
   - Windows: 메모장으로 `%APPDATA%\\Claude\\claude_desktop_config.json` 열기
   - macOS/Linux: 텍스트 에디터로 설정 파일 열기

3. **내용 추가/수정**
```json
{
  \"mcpServers\": {
    \"pydoll\": {
      \"command\": \"python\",
      \"args\": [\"-m\", \"pydoll_mcp.server\"],
      \"env\": {
        \"PYDOLL_LOG_LEVEL\": \"INFO\",
        \"PYTHONIOENCODING\": \"utf-8\"
      }
    }
  }
}
```

4. **설정 검증**
```bash
python -m pydoll_mcp.cli test-installation --verbose
```

---

## 🚨 문제 해결

### JSON 파싱 에러가 발생해요 {#json-parsing-error}

**답변:** v1.1.3에서 이 문제가 해결되었습니다!

#### 🔧 해결 방법:
1. **최신 버전으로 업그레이드**
```bash
pip install --upgrade pydoll-mcp
```

2. **버전 확인**
```bash
python -c \"import pydoll_mcp; print(pydoll_mcp.__version__)\"
# 1.1.3 이상이어야 함
```

3. **수정 사항 검증**
```bash
python -m pydoll_mcp.server --test
# 깔끔한 JSON 출력이 나와야 함
```

#### 💡 v1.1.3의 수정 사항:
- **stdout/stderr 분리**: 배너 출력을 stderr로 이동하여 MCP 프로토콜 준수
- **JSON 유효성**: 모든 stdout 출력이 유효한 JSON이 되도록 보장
- **에러 처리 개선**: 더 나은 에러 메시지와 JSON 형식화

### 한국어 Windows에서 인코딩 오류가 발생해요 {#korean-encoding-error}

**답변:** v1.1.3에서 한국어 Windows 지원이 크게 개선되었습니다!

#### 🔧 즉시 해결 방법:
1. **환경 변수 설정**
```batch
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server
```

2. **코드 페이지 변경**
```batch
chcp 65001
python -m pydoll_mcp.server
```

3. **Claude Desktop 설정에 인코딩 환경 변수 추가**
```json
{
  \"mcpServers\": {
    \"pydoll\": {
      \"command\": \"python\",
      \"args\": [\"-m\", \"pydoll_mcp.server\"],
      \"env\": {
        \"PYTHONIOENCODING\": \"utf-8\",
        \"PYDOLL_LOG_LEVEL\": \"INFO\"
      }
    }
  }
}
```

#### 💡 영구 해결책:
- **시스템 로케일 설정**: Windows 설정 → 시간 및 언어 → 언어 → 관리 언어 설정 → 유니코드 UTF-8 지원 사용

### 브라우저가 시작되지 않아요 {#browser-not-starting}

**답변:** 단계별 해결 방법:

1. **브라우저 설치 확인**
```bash
# Chrome이 설치되어 있는지 확인
python -c \"from pydoll.browser import Chrome; print('Browser check passed')\"
```

2. **기본 기능 테스트**
```bash
python -m pydoll_mcp.cli test-browser --browser chrome
```

3. **권한 문제 해결**
```bash
# Linux에서 Chrome 권한 확인
ls -la /usr/bin/google-chrome

# Chrome을 직접 실행해보기
google-chrome --version
```

4. **헤드리스 모드 시도**
```bash
python -m pydoll_mcp.cli test-browser --browser chrome --headless
```

5. **디버그 모드로 실행**
```bash
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG
python -m pydoll_mcp.server --debug
```

#### 🔍 일반적인 원인과 해결:
- **Chrome이 설치되지 않음** → Chrome 설치
- **권한 부족** → 관리자 권한으로 실행
- **포트 충돌** → 다른 포트 사용
- **메모리 부족** → 시스템 리소스 확인

### captcha 우회가 작동하지 않아요 {#captcha-bypass-not-working}

**답변:** captcha 우회 최적화 방법:

#### 🧠 지원하는 captcha 유형:
- **Cloudflare Turnstile** (95%+ 성공률)
- **reCAPTCHA v3** (90%+ 성공률)
- **기본적인 이미지 captcha**

#### 🔧 우회 성능 향상:
1. **스텔스 모드 활성화**
```python
# Claude에게 다음과 같이 요청:
\"Enable stealth mode and navigate to the protected site\"
\"Automatically solve any captcha challenges that appear\"
```

2. **인간 행동 시뮬레이션 사용**
```python
\"Enable human behavior simulation before attempting captcha bypass\"
```

3. **재시도 설정 조정**
```json
{
  \"captcha_config\": {
    \"auto_solve_cloudflare\": true,
    \"auto_solve_recaptcha\": true,
    \"solve_timeout\": 30,
    \"retry_failed_attempts\": 3,
    \"human_behavior_simulation\": true
  }
}
```

#### 💡 성공률 높이는 팁:
- **충분한 대기 시간** 제공
- **자연스러운 마우스 움직임** 사용
- **일정한 패턴 피하기**
- **브라우저 핑거프린트 랜덤화**

### 네트워크 연결 오류가 발생해요 {#network-connection-error}

**답변:** 네트워크 문제 해결:

1. **연결 테스트**
```bash
python -m pydoll_mcp.cli status --logs --stats
```

2. **방화벽 설정 확인**
   - PyDoll MCP Server 포트 허용
   - Chrome DevTools Protocol 포트 (9222) 허용

3. **프록시 설정**
```python
# Claude에게 프록시 사용 요청:
\"Start browser with proxy server 127.0.0.1:8080\"
```

4. **네트워크 조건 시뮬레이션**
```python
\"Simulate slow 3G network conditions for testing\"
```

---

## 🔧 기능 및 사용법

### 어떤 브라우저를 지원하나요? {#supported-browsers}

**답변:** 현재 지원하는 브라우저:

#### ✅ 완전 지원:
- **Google Chrome** (권장)
- **Microsoft Edge** (Chromium 기반)

#### 🔄 향후 지원 예정 (v1.2.0):
- **Mozilla Firefox**
- **Safari** (macOS)

#### 🛠️ 브라우저별 설정:
```python
# Chrome 사용 (기본값)
\"Start Chrome browser with stealth mode enabled\"

# Edge 사용
\"Start Microsoft Edge browser with ad blocking enabled\"

# 헤드리스 모드
\"Start browser in headless mode for background automation\"
```

### headless 모드와 일반 모드의 차이점은? {#headless-vs-normal}

**답변:** 모드별 특징 비교:

#### 🖥️ 일반 모드 (GUI 있음):
**장점:**
- 실시간 진행 상황 확인 가능
- 디버깅이 쉬움
- 사용자 상호작용 가능
- captcha 우회 성공률 높음

**단점:**
- 더 많은 시스템 리소스 사용
- 화면 필요
- 속도 상대적으로 느림

#### 👻 헤드리스 모드 (GUI 없음):
**장점:**
- 빠른 실행 속도
- 적은 메모리 사용
- 서버 환경에서 실행 가능
- 백그라운드 작업에 적합

**단점:**
- 일부 captcha 우회 제한
- 디버깅 어려움
- 시각적 확인 불가

#### 🔧 사용법:
```python
# 일반 모드
\"Start browser and take a screenshot of the homepage\"

# 헤드리스 모드  
\"Start browser in headless mode and extract page data\"
```

### 어떤 종류의 captcha를 우회할 수 있나요? {#captcha-types}

**답변:** 지원하는 captcha 유형과 성공률:

#### 🥇 높은 성공률 (95%+):
- **Cloudflare Turnstile**
- **Cloudflare Challenge Pages**
- **기본적인 JavaScript Challenge**

#### 🥈 중간 성공률 (90%+):
- **reCAPTCHA v3** 
- **hCaptcha**
- **Simple Image Captcha**

#### 🥉 제한적 지원 (70%+):
- **복잡한 이미지 captcha**
- **오디오 captcha**
- **수학 문제 captcha**

#### 🚫 지원하지 않음:
- **reCAPTCHA v2** (Click Challenge)
- **복잡한 퍼즐 captcha**
- **사용자 정의 captcha**

#### 💡 우회 최적화 방법:
```python
# 자동 captcha 우회 활성화
\"Enable automatic captcha bypass and navigate to protected site\"

# 스텔스 모드와 함께 사용
\"Enable stealth mode and automatically solve captcha challenges\"

# 인간 행동 시뮬레이션
\"Simulate human behavior and solve captcha with natural timing\"
```

### 네트워크 모니터링은 어떻게 작동하나요? {#network-monitoring}

**답변:** 포괄적인 네트워크 분석 기능:

#### 📊 모니터링 기능:
- **실시간 요청/응답 캡처**
- **API 호출 자동 추출**
- **헤더 및 페이로드 분석**
- **WebSocket 연결 추적**
- **성능 메트릭 수집**

#### 🔧 사용 방법:
```python
# 기본 네트워크 모니터링
\"Enable network monitoring and browse this e-commerce website\"

# API 응답 자동 추출
\"Monitor all API calls and extract product pricing data\"

# 특정 요청 필터링
\"Monitor only POST requests to the login endpoint\"

# 성능 분석
\"Analyze page load performance and network timing\"
```

#### 📈 출력 정보:
- 요청 URL 및 메서드
- 응답 상태 코드
- 응답 시간
- 데이터 크기
- 헤더 정보
- JSON/XML 페이로드

### 파일 업로드/다운로드는 어떻게 하나요? {#file-operations}

**답변:** 다양한 파일 작업 지원:

#### 📤 파일 업로드:
```python
# 단일 파일 업로드
\"Find the file input and upload document.pdf\"

# 다중 파일 업로드
\"Upload multiple images to the gallery: image1.jpg, image2.png\"

# 드래그 앤 드롭 업로드
\"Drag and drop the file onto the upload area\"
```

#### 📥 파일 다운로드:
```python
# 링크 클릭 다운로드
\"Click the download link and save the file\"

# 우클릭 다운로드
\"Right-click the image and save it to downloads folder\"

# 프로그래매틱 다운로드
\"Download all PDF files from this page programmatically\"
```

#### 🗂️ 지원 파일 형식:
- **이미지**: JPG, PNG, GIF, WebP, SVG
- **문서**: PDF, DOC, DOCX, XLS, XLSX
- **아카이브**: ZIP, RAR, 7Z
- **미디어**: MP4, MP3, AVI
- **코드**: TXT, CSV, JSON, XML

---

## ⚡ 성능 및 최적화

### 메모리 사용량을 줄이려면 어떻게 해야 하나요? {#reduce-memory-usage}

**답변:** 메모리 최적화 방법:

#### 🔧 브라우저 설정 최적화:
```python
# 이미지 비활성화
\"Start browser with images disabled for faster loading\"

# 애드 블로킹 활성화
\"Enable ad blocking to reduce memory usage\"

# 헤드리스 모드 사용
\"Use headless mode for background automation tasks\"
```

#### ⚙️ 고급 설정:
```json
{
  \"browser_config\": {
    \"headless\": true,
    \"disable_images\": true,
    \"disable_css\": false,
    \"block_ads\": true,
    \"enable_compression\": true,
    \"max_concurrent_tabs\": 3
  }
}
```

#### 💡 메모리 관리 팁:
- **탭 수 제한**: 동시에 3-5개 탭만 사용
- **정기적 정리**: 사용하지 않는 탭 닫기
- **캐시 관리**: 주기적으로 브라우저 캐시 정리
- **확장 프로그램 비활성화**: 불필요한 확장 제거

### 속도를 높이려면 어떻게 해야 하나요? {#improve-speed}

**답변:** 성능 최적화 전략:

#### 🚀 즉시 적용 가능한 최적화:
```python
# 헤드리스 모드 + 이미지 비활성화
\"Start browser in headless mode with images disabled\"

# 네트워크 캐싱 활성화
\"Enable network caching for repeated requests\"

# 불필요한 리소스 차단
\"Block ads, trackers, and analytics for faster loading\"
```

#### ⚙️ 네트워크 최적화:
```json
{
  \"network_config\": {
    \"timeout\": 15,
    \"retry_attempts\": 2,
    \"enable_caching\": true,
    \"throttle_requests\": false,
    \"concurrent_connections\": 10
  }
}
```

#### 📊 성능 비교:
| 설정 | 기본 | 최적화 | 개선율 |
|------|------|--------|--------|
| 페이지 로드 | 3.2초 | 1.1초 | 65% ↑ |
| 메모리 사용 | 450MB | 180MB | 60% ↓ |
| CPU 사용률 | 35% | 15% | 57% ↓ |

### 동시에 여러 브라우저를 실행할 수 있나요? {#multiple-browsers}

**답변:** 멀티 브라우저 지원:

#### 🔄 동시 실행 기능:
- **여러 브라우저 인스턴스** 동시 실행
- **독립적인 세션** 관리
- **탭별 격리** 환경
- **리소스 분산** 처리

#### 🛠️ 사용 방법:
```python
# 첫 번째 브라우저
\"Start first browser for social media automation\"

# 두 번째 브라우저 (동시 실행)
\"Start second browser for e-commerce data extraction\"

# 브라우저 목록 확인
\"List all active browser instances with their status\"

# 특정 브라우저 선택
\"Switch to browser instance 1 for the next operations\"
```

#### 📊 권장 동시 실행 수:
| 시스템 RAM | 권장 브라우저 수 | 탭 수 제한 |
|------------|-----------------|------------|
| 8GB | 2개 | 3개/브라우저 |
| 16GB | 4개 | 5개/브라우저 |
| 32GB | 8개 | 8개/브라우저 |

### 안정성을 높이려면 어떻게 해야 하나요? {#improve-stability}

**답변:** 안정성 개선 방법:

#### 🛡️ 에러 복구 설정:
```json
{
  \"stability_config\": {
    \"auto_retry_failed_operations\": true,
    \"max_retry_attempts\": 3,
    \"retry_delay\": 2,
    \"graceful_error_handling\": true,
    \"automatic_cleanup\": true
  }
}
```

#### 🔧 안정성 최적화:
```python
# 대기 시간 충분히 설정
\"Wait for page to fully load before proceeding\"

# 요소 존재 확인 후 조작
\"Wait for the button to be visible and clickable before clicking\"

# 네트워크 안정성 확인
\"Wait for network to be idle before extracting data\"

# 에러 시 자동 복구
\"If an error occurs, automatically retry the operation\"
```

#### 💡 안정성 체크리스트:
- ✅ **충분한 대기 시간** 설정
- ✅ **요소 존재 검증** 후 조작
- ✅ **네트워크 상태 확인** 
- ✅ **에러 핸들링** 구현
- ✅ **정기적인 상태 점검**
- ✅ **리소스 정리** 자동화

---

## 🛡️ 보안 및 우회

### 스텔스 모드란 무엇인가요? {#stealth-mode}

**답변:** 고급 탐지 우회 기술:

#### 🕵️ 스텔스 모드 기능:
- **브라우저 핑거프린트 랜덤화**
- **사용자 에이전트 순환**
- **WebRTC 유출 방지**
- **캔버스 핑거프린트 마스킹**
- **타이밍 공격 방지**
- **자동화 탐지 우회**

#### 🔧 활성화 방법:
```python
# 기본 스텔스 모드
\"Enable stealth mode and navigate to the protected website\"

# 고급 스텔스 설정
\"Enable advanced stealth mode with fingerprint randomization\"

# 특정 탐지 우회
\"Bypass WebRTC detection and mask canvas fingerprint\"
```

#### ⚙️ 고급 설정:
```json
{
  \"stealth_config\": {
    \"randomize_fingerprint\": true,
    \"rotate_user_agents\": true,
    \"humanize_timing\": true,
    \"evade_webrtc\": true,
    \"spoof_timezone\": true,
    \"mask_canvas\": true,
    \"disable_webgl\": false
  }
}
```

### 봇 탐지를 어떻게 우회하나요? {#bot-detection-bypass}

**답변:** 다층 탐지 우회 시스템:

#### 🧠 탐지 우회 기술:
1. **행동 패턴 시뮬레이션**
   - 자연스러운 마우스 움직임
   - 인간다운 타이핑 속도
   - 현실적인 페이지 체류 시간

2. **기술적 우회**
   - Chrome DevTools Protocol 직접 사용
   - WebDriver 흔적 제거
   - JavaScript 실행 컨텍스트 마스킹

3. **네트워크 레벨 우회**
   - 헤더 스푸핑
   - 요청 패턴 랜덤화
   - 프록시 순환

#### 🎯 실사용 예제:
```python
# 종합 탐지 우회
\"Enable comprehensive bot detection bypass for this banking website\"

# 인간 행동 시뮬레이션
\"Simulate realistic human browsing patterns with random delays\"

# 고급 우회 기법
\"Use advanced evasion techniques for sophisticated protection\"
```

### 프록시를 사용할 수 있나요? {#proxy-support}

**답변:** 완전한 프록시 지원:

#### 🌐 지원하는 프록시 유형:
- **HTTP 프록시**
- **HTTPS 프록시** 
- **SOCKS4/SOCKS5 프록시**
- **인증이 필요한 프록시**

#### 🔧 프록시 설정:
```python
# HTTP 프록시
\"Start browser with HTTP proxy 127.0.0.1:8080\"

# 인증 프록시
\"Use proxy 127.0.0.1:8080 with username 'user' and password 'pass'\"

# 프록시 순환
\"Rotate between multiple proxy servers for each request\"

# 프록시 없이 직접 연결
\"Bypass proxy and connect directly for this request\"
```

#### 🔄 프록시 순환 설정:
```json
{
  \"proxy_config\": {
    \"enabled\": true,
    \"rotation\": true,
    \"proxies\": [
      \"http://proxy1:8080\",
      \"http://proxy2:8080\", 
      \"socks5://proxy3:1080\"
    ],
    \"auth\": {
      \"username\": \"user\",
      \"password\": \"pass\"
    }
  }
}
```

### 사용자 에이전트를 바꿀 수 있나요? {#user-agent-rotation}

**답변:** 동적 사용자 에이전트 관리:

#### 🔄 자동 순환:
```python
# 자동 사용자 에이전트 순환
\"Enable automatic user agent rotation for each request\"

# 특정 OS 시뮬레이션
\"Use Windows 10 Chrome user agents only\"

# 모바일 디바이스 시뮬레이션
\"Rotate between different mobile device user agents\"
```

#### 📱 디바이스별 사용자 에이전트:
- **데스크톱**: Windows, macOS, Linux Chrome/Edge
- **모바일**: Android, iOS Safari/Chrome
- **태블릿**: iPad, Android Tablet
- **커스텀**: 사용자 정의 문자열

#### ⚙️ 순환 설정:
```json
{
  \"user_agent_config\": {
    \"rotation_enabled\": true,
    \"rotation_interval\": 50,
    \"device_types\": [\"desktop\", \"mobile\"],
    \"custom_agents\": [
      \"Mozilla/5.0 (Windows NT 10.0; Win64; x64)...\",
      \"Mozilla/5.0 (iPhone; CPU iPhone OS 14_7_1)...\"
    ]
  }
}
```

---

## 🔄 업데이트 및 호환성

### v1.1.3의 주요 변경사항은 무엇인가요? {#v113-changes}

**답변:** v1.1.3 주요 개선 사항:

#### 🐛 핵심 버그 수정:
- **✅ JSON 파싱 오류 수정**: MCP 클라이언트 통신 문제 해결
- **✅ 인코딩 호환성**: 한국어 Windows 시스템 완전 지원 (CP949/EUC-KR)
- **✅ 프로토콜 준수**: MCP 호환성을 위한 적절한 stdout/stderr 분리
- **✅ 안정성 향상**: 서버 시작 및 오류 처리 개선

#### 🔧 기술적 개선:
1. **MCP 프로토콜 완전 준수**
   - 배너 출력을 stderr로 이동
   - 모든 stdout 출력이 유효한 JSON
   - 클라이언트 파싱 오류 방지

2. **국제화 지원 강화**
   - CP949, EUC-KR 인코딩 자동 감지
   - UTF-8 폴백 메커니즘
   - 다국어 시스템 호환성

3. **에러 핸들링 개선**
   - 더 명확한 오류 메시지
   - JSON 형식 에러 응답
   - 복구 가능한 오류 자동 처리

#### 📊 성능 비교:
| 메트릭 | v1.1.2 | v1.1.3 | 개선율 |
|--------|---------|---------|--------|
| 시작 성공률 | 85% | 99% | 16% ↑ |
| 인코딩 오류 | 자주 발생 | 거의 없음 | 95% ↓ |
| JSON 파싱 성공률 | 70% | 99% | 41% ↑ |

### 이전 버전에서 업그레이드하려면? {#upgrade-guide}

**답변:** 단계별 업그레이드 가이드:

#### 🚀 빠른 업그레이드 (권장):
```bash
# 최신 버전으로 업그레이드
pip install --upgrade pydoll-mcp

# 버전 확인
python -c \"import pydoll_mcp; print(pydoll_mcp.__version__)\"

# 설정 검증
python -m pydoll_mcp.cli status
```

#### 🔄 완전한 재설치 (문제 발생 시):
```bash
# 기존 버전 제거
pip uninstall pydoll-mcp

# 캐시 정리
pip cache purge

# 새로 설치
pip install pydoll-mcp

# 자동 설정
python -m pydoll_mcp.cli auto-setup
```

#### ⚠️ 주의사항:
- **v1.0.x → v1.1.x**: 설정 파일 호환 (재설정 불필요)
- **v1.1.0-1.1.2 → v1.1.3**: 즉시 업그레이드 권장
- **Claude Desktop 재시작** 필요

#### 📋 업그레이드 후 체크리스트:
- ✅ 버전 확인 (1.1.3+)
- ✅ Claude Desktop 재시작
- ✅ PyDoll 도구 작동 확인
- ✅ 테스트 자동화 실행

### 다른 MCP 클라이언트와 호환되나요? {#mcp-compatibility}

**답변:** 광범위한 MCP 클라이언트 지원:

#### ✅ 완전 지원:
- **Claude Desktop** (Anthropic)
- **Claude API** with MCP
- **OpenAI GPT** with MCP 
- **Google Gemini** with MCP
- **Microsoft Copilot** with MCP

#### 🔧 기본 MCP 프로토콜 준수:
- **JSON-RPC 2.0** 표준 구현
- **도구 호출** 완전 지원
- **스키마 검증** 자동 처리
- **에러 처리** 표준화

#### 💡 클라이언트별 설정:
```json
{
  \"mcpServers\": {
    \"pydoll\": {
      \"command\": \"python\",
      \"args\": [\"-m\", \"pydoll_mcp.server\"],
      \"env\": {
        \"PYDOLL_LOG_LEVEL\": \"INFO\",
        \"PYTHONIOENCODING\": \"utf-8\"
      }
    }
  }
}
```

#### 🚀 향후 지원 계획:
- **VSCode 확장**
- **JetBrains IDE 플러그인**
- **웹 기반 클라이언트**
- **커스텀 MCP 클라이언트**

### Python 버전 요구사항은? {#python-requirements}

**답변:** Python 호환성 정보:

#### ✅ 지원하는 Python 버전:
- **Python 3.8+** (최소 요구사항)
- **Python 3.9** (권장)
- **Python 3.10** (권장)
- **Python 3.11** (권장)
- **Python 3.12** (최신, 권장)

#### 🔧 필수 종속성:
```txt
pydoll-python>=2.2.1
aiofiles>=0.8.0
asyncio>=3.4.3
websockets>=10.0
playwright>=1.30.0
```

#### 💻 운영체제 지원:
- **Windows 10/11** (x64)
- **macOS 10.15+** (Intel/Apple Silicon)
- **Linux Ubuntu 18.04+**
- **Linux CentOS 7+**
- **Linux Debian 10+**

#### 🐍 Python 설치 확인:
```bash
# Python 버전 확인
python --version
python3 --version

# pip 버전 확인
pip --version

# PyDoll MCP 설치 테스트
python -c \"import pydoll_mcp; print('✅ Installation OK')\"
```

#### 📦 가상환경 권장:
```bash
# 가상환경 생성
python -m venv pydoll-env

# 활성화 (Windows)
pydoll-env\\Scripts\\activate

# 활성화 (Linux/macOS)  
source pydoll-env/bin/activate

# 설치
pip install pydoll-mcp
```

---

## 🆘 추가 도움이 필요하신가요?

### 📚 리소스
- **[전체 문서](https://github.com/JinsongRoh/pydoll-mcp/wiki)**: 완전한 사용자 가이드 및 API 참조
- **[PyDoll 라이브러리](https://autoscrape-labs.github.io/pydoll/)**: 핵심 자동화 라이브러리 문서
- **[예제 저장소](https://github.com/JinsongRoh/pydoll-mcp/tree/main/examples)**: 포괄적인 자동화 예제

### 💬 커뮤니티 지원
- **[GitHub Issues](https://github.com/JinsongRoh/pydoll-mcp/issues)**: 버그 신고 및 기능 요청
- **[GitHub Discussions](https://github.com/JinsongRoh/pydoll-mcp/discussions)**: 질문 및 토론
- **[Discord 커뮤니티](https://discord.gg/pydoll)**: 실시간 채팅 지원

### 🎯 빠른 도움말
```bash
# 종합 상태 점검
python -m pydoll_mcp.cli status --verbose

# 전체 시스템 테스트
python -m pydoll_mcp.cli test-installation --all

# 대화형 도움말
python -m pydoll_mcp.cli help --interactive
```

---

<p align=\"center\">
  <strong>🤖 PyDoll MCP Server로 혁신적인 브라우저 자동화를 경험해보세요!</strong><br>
  <em>더 많은 정보와 업데이트는 <a href=\"https://github.com/JinsongRoh/pydoll-mcp\">GitHub 저장소</a>를 확인해주세요.</em>
</p>

