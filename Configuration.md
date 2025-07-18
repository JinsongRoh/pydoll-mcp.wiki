# 🔧 설정 - Claude Desktop 연동 설정

PyDoll MCP Server를 Claude Desktop과 연동하여 AI 어시스턴트가 브라우저 자동화 기능을 사용할 수 있도록 설정하는 방법을 안내합니다.

## 🚀 자동 설정 (권장)

### v1.1.0 이후 버전 - 원클릭 자동 설정

PyDoll MCP Server v1.1.0부터는 설치 후 자동으로 Claude Desktop 설정을 제공합니다.

```bash
# pip 설치 후 자동 설정 실행
pip install pydoll-mcp
python -m pydoll_mcp.cli auto-setup
```

설치 후 다음과 같은 옵션이 제공됩니다:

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

### 자동 설정이 수행하는 작업

- ✅ 설치 테스트
- ✅ Claude Desktop 설정 파일 위치 자동 탐지
- ✅ 기존 설정 파일 백업
- ✅ PyDoll MCP Server 설정 추가
- ✅ 모든 작업 검증

## 🛠️ 수동 설정 방법

### 1. 설정 파일 위치 확인

각 운영체제별 Claude Desktop 설정 파일 위치:

#### Windows
```
%APPDATA%\Claude\claude_desktop_config.json
```

#### macOS
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

#### Linux
```
~/.config/Claude/claude_desktop_config.json
```

### 2. 기본 설정 추가

Claude Desktop 설정 파일(`claude_desktop_config.json`)에 다음 내용을 추가:

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO"
      }
    }
  }
}
```

### 3. 고급 설정 옵션

#### 디버그 모드 활성화
```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "DEBUG",
        "PYDOLL_DEBUG": "1"
      }
    }
  }
}
```

#### 한국어 Windows 시스템용 인코딩 설정
```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "PYDOLL_LOG_LEVEL": "INFO"
      }
    }
  }
}
```

## 🔧 자동화 스크립트를 통한 설정

### Windows 자동 설정 스크립트

```batch
# 설정 스크립트 다운로드 및 실행
curl -o setup_claude.bat https://raw.githubusercontent.com/JinsongRoh/pydoll-mcp/main/setup/setup_claude_windows.bat
setup_claude.bat
```

### Linux/macOS 자동 설정 스크립트

```bash
# 설정 스크립트 다운로드 및 실행
curl -o setup_claude.sh https://raw.githubusercontent.com/JinsongRoh/pydoll-mcp/main/setup/setup_claude_unix.sh
chmod +x setup_claude.sh
./setup_claude.sh
```

## 📋 설정 파일 생성 도구

### CLI를 통한 설정 파일 생성

```bash
# 기본 설정 파일 생성
python -m pydoll_mcp.cli generate-config

# 자동 설정과 함께 생성
python -m pydoll_mcp.cli generate-config --auto-setup

# 다양한 형식으로 생성
python -m pydoll_mcp.cli generate-config --format yaml
python -m pydoll_mcp.cli generate-config --format env
```

### 대화형 빠른 시작 가이드

```bash
# 대화형 설정 가이드 실행
python -m pydoll_mcp.cli quick-start
```

## 🧪 설정 검증 및 테스트

### 설치 상태 확인

```bash
# 설치 테스트 (상세 정보 포함)
python -m pydoll_mcp.cli test-installation --verbose

# 브라우저 자동화 테스트
python -m pydoll_mcp.cli test-browser --browser chrome --headless

# 서버 상태 및 로그 확인
python -m pydoll_mcp.cli status --logs --stats
```

### MCP 서버 연결 테스트

```bash
# MCP 서버 연결 테스트
python -m pydoll_mcp.server --test

# 서버 상태 확인
python -m pydoll_mcp.cli status
```

## 🐛 문제 해결

### 일반적인 문제와 해결방법

#### 1. 설치 문제
```bash
# Python 버전 확인 (3.8+ 필요)
python --version

# pip 업그레이드
python -m pip install --upgrade pip

# 상세 출력과 함께 설치
pip install pydoll-mcp -v
```

#### 2. 브라우저 문제
```bash
# 브라우저 설치 확인
python -c "from pydoll.browser import Chrome; print('Browser check passed')"

# 기본 기능 테스트
python -m pydoll_mcp.cli test-browser

# Linux에서 브라우저 권한 확인
ls -la /usr/bin/google-chrome
```

#### 3. 연결 문제
```bash
# MCP 서버 연결 테스트
python -m pydoll_mcp.server --test

# 로그 확인
python -m pydoll_mcp.cli status --logs

# Claude Desktop 설정 검증
python -m pydoll_mcp.cli generate-config
```

#### 4. JSON 파싱 오류 (v1.1.3에서 수정됨)
```bash
# v1.1.3으로 업그레이드
pip install --upgrade pydoll-mcp

# 수정 확인
python -m pydoll_mcp.server --test

# 서버 출력 확인 (깨끗한 JSON이어야 함)
python -m pydoll_mcp.cli status
```

#### 5. 한국어 Windows 인코딩 문제
```bash
# 임시 해결책
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server

# UTF-8 명령 프롬프트 사용
chcp 65001
python -m pydoll_mcp.server
```

### 설정 재설정

```bash
# 강제 재설정
python -m pydoll_mcp.cli auto-setup --force

# 설정 상태 확인
python -m pydoll_mcp.cli status

# 수동 설정 파일 생성
python -m pydoll_mcp.cli generate-config --auto-setup
```

### 디버그 모드

```bash
# 디버그 로깅 활성화
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG

# 상세 출력으로 실행
python -m pydoll_mcp.server --debug
```

## 🔧 고급 설정

### 성능 최적화 설정

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_BROWSER_CONFIG": "{\"headless\": true, \"disable_images\": true, \"block_ads\": true}",
        "PYDOLL_NETWORK_TIMEOUT": "30",
        "PYDOLL_MAX_CONCURRENT_TABS": "5"
      }
    }
  }
}
```

### 스텔스 모드 설정

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_STEALTH_MODE": "true",
        "PYDOLL_RANDOMIZE_FINGERPRINT": "true",
        "PYDOLL_HUMANIZE_TIMING": "true"
      }
    }
  }
}
```

### 캡차 우회 설정

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_AUTO_SOLVE_CLOUDFLARE": "true",
        "PYDOLL_AUTO_SOLVE_RECAPTCHA": "true",
        "PYDOLL_CAPTCHA_TIMEOUT": "30"
      }
    }
  }
}
```

## 🚀 Claude Desktop 재시작

설정 완료 후 Claude Desktop을 재시작하여 변경사항을 적용합니다:

1. Claude Desktop 완전 종료
2. 설정 파일 저장 확인
3. Claude Desktop 재시작
4. 새로운 대화에서 PyDoll MCP Server 기능 테스트

## ✅ 설정 완료 확인

Claude Desktop에서 다음과 같은 명령어로 PyDoll MCP Server가 제대로 연동되었는지 확인할 수 있습니다:

```
"브라우저를 시작하고 example.com으로 이동해주세요"
"현재 페이지의 스크린샷을 찍어주세요"
"PyDoll MCP Server 상태를 확인해주세요"
```

설정이 완료되면 Claude를 통해 강력한 브라우저 자동화 기능을 사용할 수 있습니다! 🎉