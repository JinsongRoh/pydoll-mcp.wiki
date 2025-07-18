# 🚨 알려진 문제

이 페이지는 PyDoll MCP Server v1.1.3에서 현재 알려진 문제들과 해결 방법을 정리한 문서입니다.

## 📋 목차

- [[설치 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#-%EC%84%A4%EC%B9%98-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#설치-관련-문제)
- [[브라우저 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#브라우저-관련-문제)
- [[연결 및 통신 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#-%EC%97%B0%EA%B2%B0-%EB%B0%8F-%ED%86%B5%EC%8B%A0-%EB%AC%B8%EC%A0%9C)](#연결-및-통신-문제)
- [[인코딩 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#-%EC%9D%B8%EC%BD%94%EB%94%A9-%EB%AC%B8%EC%A0%9C)](#인코딩-문제)
- [[설정 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#%EF%B8%8F-%EC%84%A4%EC%A0%95-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#설정-관련-문제)
- [[성능 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#-%EC%84%B1%EB%8A%A5-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#성능-관련-문제)
- [[플랫폼별 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Known-Issues#-%EC%84%B1%EB%8A%A5-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#플랫폼별-문제)

---

## 🔧 설치 관련 문제

### Python 버전 호환성 문제

**문제**: Python 3.7 이하 버전에서 설치 실패
```bash
ERROR: Package requires Python 3.8+
```

**해결방법**:
```bash
# Python 버전 확인
python --version

# Python 3.8+ 설치 후 재시도
pip install pydoll-mcp
```

### pip 버전 문제

**문제**: 오래된 pip 버전으로 인한 의존성 설치 실패

**해결방법**:
```bash
# pip 업그레이드
python -m pip install --upgrade pip

# 자세한 출력으로 재설치
pip install pydoll-mcp -v
```

### 권한 문제 (Linux/macOS)

**문제**: 권한 부족으로 인한 설치 실패

**해결방법**:
```bash
# 사용자 설치
pip install --user pydoll-mcp

# 또는 가상환경 사용
python -m venv venv
source venv/bin/activate
pip install pydoll-mcp
```

---

## 🌐 브라우저 관련 문제

### Chrome/Chromium 경로 문제

**문제**: 시스템에서 Chrome 브라우저를 찾을 수 없음
```bash
BrowserNotFoundError: Chrome browser not found
```

**해결방법**:
```bash
# Linux: Chrome 설치 확인
which google-chrome
ls -la /usr/bin/google-chrome

# macOS: Chrome 경로 확인
ls "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

# Windows: Chrome 설치 확인
where chrome.exe
```

### 브라우저 권한 문제

**문제**: 브라우저 실행 권한 부족 (주로 Linux 서버 환경)

**해결방법**:
```bash
# 실행 권한 확인
chmod +x /usr/bin/google-chrome

# 또는 headless 모드로 실행
python -m pydoll_mcp.cli test-browser --headless
```

### 브라우저 프로세스 충돌

**문제**: 기존 브라우저 프로세스와의 충돌

**해결방법**:
```bash
# 브라우저 프로세스 종료
pkill -f chrome
pkill -f chromium

# 테스트 재실행
python -m pydoll_mcp.cli test-browser
```

---

## 🔗 연결 및 통신 문제

### ✅ MCP 통신 문제 (v1.1.3에서 수정됨!)

**문제**: JSON 파싱 오류로 인한 MCP 클라이언트 통신 실패
```json
JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```

**해결방법** (v1.1.3에서 완전히 수정됨):
```bash
# 최신 버전으로 업그레이드
pip install --upgrade pydoll-mcp

# 수정 확인
python -m pydoll_mcp.server --test

# 서버 출력이 깨끗한 JSON인지 확인
python -m pydoll_mcp.cli status
```

### Claude Desktop 연결 실패

**문제**: Claude Desktop에서 PyDoll MCP Server 인식 실패

**해결방법**:
```bash
# 설정 재생성
python -m pydoll_mcp.cli generate-config

# Claude Desktop 재시작 후 연결 확인
python -m pydoll_mcp.cli status --logs
```

### 포트 충돌 문제

**문제**: 다른 프로세스가 사용 중인 포트와의 충돌

**해결방법**:
```bash
# 포트 사용 확인
netstat -tulpn | grep :8080

# 프로세스 종료 후 재시작
kill -9 [PID]
python -m pydoll_mcp.server
```

---

## 🌍 인코딩 문제

### ✅ 한국어 Windows 인코딩 문제 (v1.1.1에서 수정됨!)

**문제**: 한국어 Windows 환경(CP949/EUC-KR)에서 `UnicodeEncodeError` 발생

**해결방법** (v1.1.1에서 완전히 수정됨):
```bash
# 업그레이드로 해결
pip install --upgrade pydoll-mcp

# 환경변수 설정 (추가 보장)
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server
```

### UTF-8 인코딩 문제

**문제**: 국제 문자셋 처리 오류

**해결방법**:
```bash
# Windows: 코드 페이지 변경
chcp 65001

# Claude Desktop 설정에 환경변수 추가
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

---

## ⚙️ 설정 관련 문제

### Claude Desktop 설정 파일 경로 문제

**문제**: 설정 파일 위치를 찾을 수 없음

**해결방법**:
```bash
# 설정 파일 경로 확인
# Windows: %APPDATA%\Claude\claude_desktop_config.json
# macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
# Linux: ~/.config/Claude/claude_desktop_config.json

# 자동 설정 재실행
python -m pydoll_mcp.cli auto-setup --force
```

### 설정 백업 문제

**문제**: 기존 설정 백업 실패

**해결방법**:
```bash
# 수동 백업 생성
cp claude_desktop_config.json claude_desktop_config.json.backup

# 수동 설정 생성
python -m pydoll_mcp.cli generate-config --auto-setup
```

### 환경변수 설정 문제

**문제**: 환경변수가 제대로 적용되지 않음

**해결방법**:
```bash
# 디버그 모드로 확인
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG
python -m pydoll_mcp.server --debug
```

---

## ⚡ 성능 관련 문제

### 메모리 사용량 과다

**문제**: 브라우저 인스턴스가 많은 메모리 사용

**해결방법**:
```bash
# 브라우저 설정 최적화
{
  "browser_config": {
    "headless": true,
    "disable_images": true,
    "max_concurrent_tabs": 3
  }
}

# 정리 명령어 실행
python -m pydoll_mcp.cli cleanup
```

### 느린 응답 시간

**문제**: 웹 페이지 로딩 및 상호작용 지연

**해결방법**:
```bash
# 네트워크 설정 최적화
{
  "network_config": {
    "timeout": 15,
    "retry_attempts": 2,
    "enable_caching": true
  }
}
```

### 브라우저 프로세스 누적

**문제**: 종료되지 않은 브라우저 프로세스 누적

**해결방법**:
```bash
# 프로세스 정리
pkill -f chrome
pkill -f pydoll

# 정리 스크립트 실행
python -m pydoll_mcp.cli cleanup
```

---

## 💻 플랫폼별 문제

### Windows 특정 문제

#### PowerShell 실행 정책 문제
```powershell
# 실행 정책 확인
Get-ExecutionPolicy

# 임시 정책 변경
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### Windows Defender 간섭
- Windows Defender가 브라우저 자동화를 차단할 수 있음
- 제외 목록에 PyDoll MCP Server 경로 추가 필요

### macOS 특정 문제

#### Gatekeeper 보안 문제
```bash
# 보안 설정 확인
spctl --status

# Chrome 실행 권한 허용
xattr -d com.apple.quarantine "/Applications/Google Chrome.app"
```

#### 시스템 권한 문제
- 시스템 환경설정 > 보안 및 개인 정보 보호 > 접근성에서 권한 허용 필요

### Linux 특정 문제

#### 디스플레이 서버 문제
```bash
# X11 서버 확인
echo $DISPLAY

# Wayland 환경에서 X11 모드로 실행
GDK_BACKEND=x11 python -m pydoll_mcp.server
```

#### 라이브러리 의존성 문제
```bash
# 필요한 라이브러리 설치 (Ubuntu/Debian)
sudo apt-get install -y \
    libnss3-dev \
    libgconf-2-4 \
    libxss1 \
    libasound2

# CentOS/RHEL
sudo yum install -y \
    nss \
    atk \
    at-spi2-atk \
    gtk3 \
    gdk-pixbuf2
```

---

## 🔍 디버깅 도구

### 로그 확인
```bash
# 상세 로그 확인
python -m pydoll_mcp.cli status --logs --stats

# 디버그 모드 실행
python -m pydoll_mcp.server --debug
```

### 설치 테스트
```bash
# 설치 상태 검증
python -m pydoll_mcp.cli test-installation --verbose

# 브라우저 테스트
python -m pydoll_mcp.cli test-browser --browser chrome --headless
```

### 네트워크 연결 테스트
```bash
# MCP 서버 연결 테스트
python -m pydoll_mcp.server --test

# 설정 상태 확인
python -m pydoll_mcp.cli status
```

---

## 🆘 추가 지원

### 이슈 신고
문제가 해결되지 않는 경우:

1. **GitHub Issues**: [https://github.com/JinsongRoh/pydoll-mcp/issues](https://github.com/JinsongRoh/pydoll-mcp/issues)
2. **디버그 정보 수집**:
   ```bash
   python -m pydoll_mcp.cli status --logs --stats > debug_info.txt
   ```
3. **환경 정보 포함**:
   - OS 및 버전
   - Python 버전
   - PyDoll MCP Server 버전
   - 브라우저 버전

### 임시 해결책
심각한 문제 발생 시:
```bash
# 완전 재설치
pip uninstall pydoll-mcp
pip install pydoll-mcp

# 설정 초기화
python -m pydoll_mcp.cli auto-setup --force
```

---

**💡 참고**: 이 문서는 v1.1.3 기준으로 작성되었으며, 새로운 버전에서는 일부 문제가 해결되었을 수 있습니다. 최신 정보는 [[GitHub 저장소](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp)를 확인해주세요.