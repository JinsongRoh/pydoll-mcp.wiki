# 🔍 문제 해결 가이드

PyDoll MCP Server 사용 중 발생할 수 있는 일반적인 문제들과 해결 방법을 정리한 종합 가이드입니다.

## 📋 목차

- [[🚨 긴급 해결책](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-%EA%B8%B4%EA%B8%89-%ED%95%B4%EA%B2%B0%EC%B1%85)](#-긴급-해결책)
- [[⚙️ 설치 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshootingb#%EF%B8%8F-%EC%84%A4%EC%B9%98-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#️-설치-관련-문제)
- [[🔗 Claude Desktop 연동 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-claude-desktop-%EC%97%B0%EB%8F%99-%EB%AC%B8%EC%A0%9C)](#-claude-desktop-연동-문제)
- [[🌐 브라우저 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#-브라우저-관련-문제)
- [[🔤 인코딩 및 언어 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-%EC%9D%B8%EC%BD%94%EB%94%A9-%EB%B0%8F-%EC%96%B8%EC%96%B4-%EB%AC%B8%EC%A0%9C)](#-인코딩-및-언어-문제)
- [[🚀 성능 관련 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-%EC%84%B1%EB%8A%A5-%EA%B4%80%EB%A0%A8-%EB%AC%B8%EC%A0%9C)](#-성능-관련-문제)
- [[🛡️ 보안 및 접근 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#%EF%B8%8F-%EB%B3%B4%EC%95%88-%EB%B0%8F-%EC%A0%91%EA%B7%BC-%EB%AC%B8%EC%A0%9C)](#️-보안-및-접근-문제)
- [[📱 플랫폼별 문제](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-%ED%94%8C%EB%9E%AB%ED%8F%BC%EB%B3%84-%EB%AC%B8%EC%A0%9C)](#-플랫폼별-문제)
- [[🔧 고급 문제 해결](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting#-%EA%B3%A0%EA%B8%89-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)](#-고급-문제-해결)

## 🚨 긴급 해결책

### 가장 자주 발생하는 문제 Top 5

#### 1. 브라우저가 시작되지 않음
**빠른 해결:**
```bash
# 브라우저 경로 확인
python -c "from pydoll.browser import Chrome; print('브라우저 확인 성공')"

# 권한 확인 후 재시도
python -m pydoll_mcp.cli test-browser --browser chrome
```

#### 2. Claude Desktop에서 MCP 연결 안됨
**빠른 해결:**
```bash
# 자동 재설정
python -m pydoll_mcp.cli auto-setup --force

# Claude Desktop 재시작 필수
```

#### 3. JSON 파싱 오류 (v1.1.3에서 해결됨)
**빠른 해결:**
```bash
# 최신 버전으로 업그레이드
pip install --upgrade pydoll-mcp

# 설정 확인
python -m pydoll_mcp.server --test
```

#### 4. 한국어 Windows 인코딩 문제
**빠른 해결:**
```batch
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server
```

#### 5. 권한 부족 오류
**빠른 해결:**
```bash
# 사용자 설치
pip install --user pydoll-mcp

# 또는 관리자 권한으로 실행
```

## ⚙️ 설치 관련 문제

### Python 버전 문제

#### 증상
- `Python 3.8+ required` 오류
- 구 버전 Python 경고

#### 해결 방법
```bash
# Python 버전 확인
python --version

# Python 3.8 미만인 경우 업그레이드 필요
# Windows: python.org에서 최신 버전 설치
# macOS: brew install python@3.9
# Linux: sudo apt install python3.9
```

### pip 업그레이드 필요

#### 증상
- `pip is outdated` 경고
- 설치 실패

#### 해결 방법
```bash
# pip 업그레이드
python -m pip install --upgrade pip

# 설치 재시도
pip install pydoll-mcp

# 상세 로그로 설치
pip install pydoll-mcp -v
```

### 네트워크 연결 문제

#### 증상
- `Connection timeout` 오류
- `Failed to download` 메시지

#### 해결 방법
```bash
# 타임아웃 증가
pip install --timeout 120 pydoll-mcp

# 다른 인덱스 사용
pip install -i https://pypi.org/simple/ pydoll-mcp

# 프록시 사용 (필요한 경우)
pip install --proxy http://proxy.company.com:8080 pydoll-mcp
```

### 의존성 충돌

#### 증상
- `Dependency conflict` 오류
- 패키지 버전 호환성 문제

#### 해결 방법
```bash
# 가상환경 생성 (권장)
python -m venv pydoll-env
source pydoll-env/bin/activate  # Linux/macOS
pydoll-env\Scripts\activate     # Windows

# 클린 설치
pip install pydoll-mcp

# 의존성 강제 업그레이드
pip install --upgrade --force-reinstall pydoll-mcp
```

## 🔗 Claude Desktop 연동 문제

### MCP 서버가 인식되지 않음

#### 증상
- Claude Desktop에 MCP 아이콘이 나타나지 않음
- 브라우저 자동화 명령이 작동하지 않음

#### 진단
```bash
# 설정 파일 위치 확인
python -m pydoll_mcp.cli status --config

# 설정 파일 내용 확인
cat ~/.config/Claude/claude_desktop_config.json  # Linux
cat ~/Library/Application\ Support/Claude/claude_desktop_config.json  # macOS
type %APPDATA%\Claude\claude_desktop_config.json  # Windows
```

#### 해결 방법
```bash
# 1. 자동 재설정
python -m pydoll_mcp.cli auto-setup --force

# 2. 수동 설정 확인
python -m pydoll_mcp.cli generate-config --check

# 3. 백업 복원 (필요한 경우)
python -m pydoll_mcp.cli restore-config

# 4. Claude Desktop 완전 재시작
```

### 설정 파일 형식 오류

#### 증상
- `Invalid JSON format` 오류
- Claude Desktop 시작 실패

#### 해결 방법
```bash
# JSON 형식 검증
python -m json.tool ~/.config/Claude/claude_desktop_config.json

# 설정 파일 재생성
python -m pydoll_mcp.cli generate-config --backup

# 기본 설정으로 복원
python -m pydoll_mcp.cli reset-config
```

### 권한 문제

#### 증상
- `Permission denied` 오류
- 설정 파일 쓰기 실패

#### 해결 방법
```bash
# 파일 권한 확인
ls -la ~/.config/Claude/claude_desktop_config.json

# 권한 수정 (Linux/macOS)
chmod 644 ~/.config/Claude/claude_desktop_config.json

# 디렉토리 권한 확인
chmod 755 ~/.config/Claude/
```

## 🌐 브라우저 관련 문제

### Chrome 브라우저 시작 실패

#### 증상
- `ChromeDriver not found` 오류
- 브라우저 창이 열리지 않음

#### 진단
```bash
# Chrome 설치 확인
google-chrome --version          # Linux
chrome.exe --version             # Windows
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version  # macOS

# 브라우저 경로 확인
python -c "
from pydoll.browser import Chrome
browser = Chrome()
print(f'Chrome path: {browser.executable_path}')
"
```

#### 해결 방법
```bash
# 1. Chrome 재설치 (필요한 경우)
# Windows: Google 공식 사이트에서 다운로드
# macOS: brew install --cask google-chrome
# Linux: wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -

# 2. 브라우저 테스트
python -m pydoll_mcp.cli test-browser --browser chrome --verbose

# 3. 대체 브라우저 사용
python -m pydoll_mcp.cli test-browser --browser edge
```

### 헤드리스 모드 문제

#### 증상
- 헤드리스 모드에서 일부 기능 작동 안함
- 스크린샷이 비어있음

#### 해결 방법
```bash
# 헤드리스 모드 비활성화 테스트
python -c "
from pydoll.browser import Chrome
browser = Chrome(headless=False)
browser.start()
browser.navigate('https://example.com')
browser.take_screenshot('test.png')
browser.stop()
"

# 가상 디스플레이 사용 (Linux)
sudo apt install xvfb
export DISPLAY=:99
Xvfb :99 -screen 0 1920x1080x24 &
```

### 브라우저 충돌 및 좀비 프로세스

#### 증상
- 브라우저가 응답하지 않음
- 여러 Chrome 프로세스가 남아있음

#### 해결 방법
```bash
# 1. 모든 브라우저 프로세스 종료
# Windows
taskkill /F /IM chrome.exe
taskkill /F /IM msedge.exe

# Linux/macOS
pkill -f chrome
pkill -f "Google Chrome"

# 2. 브라우저 데이터 디렉토리 정리
python -m pydoll_mcp.cli cleanup --browser-data

# 3. 새로운 프로필로 시작
python -c "
from pydoll.browser import Chrome
browser = Chrome(user_data_dir='/tmp/chrome_test')
browser.start()
"
```

## 🔤 인코딩 및 언어 문제

### 한국어 Windows CP949 문제

#### 증상
- `UnicodeEncodeError: 'cp949'` 오류
- 한글 출력이 깨짐

#### 해결 방법 (v1.1.3에서 해결됨)
```batch
# 1. 환경 변수 설정
set PYTHONIOENCODING=utf-8
set LANG=ko_KR.UTF-8

# 2. 코드 페이지 변경
chcp 65001

# 3. Claude Desktop 설정에 환경 변수 추가
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "LANG": "ko_KR.UTF-8"
      }
    }
  }
}

# 4. 영구 설정
setx PYTHONIOENCODING "utf-8"
```

### 기타 국제화 문제

#### 증상
- 비영어 문자가 표시되지 않음
- 다국어 웹사이트에서 문제 발생

#### 해결 방법
```bash
# 1. 시스템 로케일 확인
locale  # Linux/macOS
echo $LANG

# 2. UTF-8 로케일 설정
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8

# 3. 브라우저 언어 설정
python -c "
from pydoll.browser import Chrome
browser = Chrome()
browser.set_preference('intl.accept_languages', 'ko-KR,ko,en-US,en')
"
```

## 🚀 성능 관련 문제

### 느린 응답 시간

#### 증상
- 페이지 로딩이 매우 느림
- 명령어 실행에 시간이 오래 걸림

#### 진단
```bash
# 성능 분석
python -m pydoll_mcp.cli analyze-performance

# 네트워크 속도 테스트
python -c "
from pydoll.browser import Chrome
browser = Chrome()
browser.start()
import time
start = time.time()
browser.navigate('https://www.google.com')
print(f'Load time: {time.time() - start:.2f}s')
"
```

#### 해결 방법
```bash
# 1. 성능 최적화 설정
python -c "
from pydoll.browser import Chrome
browser = Chrome(
    headless=True,
    disable_images=True,
    disable_css=False,
    block_ads=True,
    enable_compression=True
)
"

# 2. 네트워크 조건 확인
# 3. 시스템 리소스 확인
python -m pydoll_mcp.cli status --system
```

### 메모리 사용량 과다

#### 증상
- 시스템이 느려짐
- 메모리 부족 오류

#### 해결 방법
```bash
# 1. 메모리 사용량 모니터링
python -m pydoll_mcp.cli status --memory

# 2. 브라우저 옵션 조정
python -c "
from pydoll.browser import Chrome
browser = Chrome(
    max_memory_mb=512,
    disable_extensions=True,
    single_process=True
)
"

# 3. 가비지 컬렉션 강제 실행
python -c "
import gc
gc.collect()
"
```

## 🛡️ 보안 및 접근 문제

### 캡차 해결 실패

#### 증상
- Cloudflare 캡차가 해결되지 않음
- reCAPTCHA 우회 실패

#### 해결 방법
```bash
# 1. 스텔스 모드 활성화
python -c "
from pydoll.browser import Chrome
browser = Chrome(stealth_mode=True)
browser.enable_stealth_mode()
"

# 2. 인간 행동 시뮬레이션 강화
python -c "
browser.simulate_human_behavior(
    mouse_movement=True,
    typing_delays=True,
    scroll_behavior=True
)
"

# 3. 사용자 에이전트 회전
python -c "
browser.rotate_user_agent()
browser.randomize_fingerprint()
"
```

### 봇 탐지 당함

#### 증상
- "자동화된 트래픽 감지" 메시지
- 접근 차단됨

#### 해결 방법
```bash
# 1. 완전한 스텔스 모드
python -c "
browser.enable_full_stealth_mode()
browser.evade_detection()
"

# 2. 프록시 사용
python -c "
browser.set_proxy('proxy.example.com:8080')
browser.rotate_proxy()
"

# 3. 요청 간격 조정
python -c "
import time
time.sleep(2)  # 요청 사이에 대기
"
```

## 📱 플랫폼별 문제

### Windows 전용 문제

#### PowerShell 실행 정책 문제
```powershell
# 실행 정책 확인
Get-ExecutionPolicy

# 실행 정책 변경
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### Windows Defender 간섭
```batch
# Windows Defender 예외 추가
# 설정 > 업데이트 및 보안 > Windows 보안 > 바이러스 및 위협 방지
# Python 설치 디렉토리를 예외에 추가
```

### macOS 전용 문제

#### Gatekeeper 문제
```bash
# 시스템 무결성 보호 확인
csrutil status

# 개발자 도구 권한 허용
sudo xcode-select --install
```

#### 권한 문제
```bash
# 터미널 전체 디스크 접근 권한 부여
# 시스템 환경설정 > 보안 및 개인정보 보호 > 개인정보 보호 > 전체 디스크 접근 권한
```

### Linux 전용 문제

#### 디스플레이 서버 문제
```bash
# X11 디스플레이 서버 확인
echo $DISPLAY

# Wayland에서 X11으로 전환
sudo apt install xorg
# 로그아웃 후 X11 세션으로 로그인
```

#### 라이브러리 의존성
```bash
# 필요한 라이브러리 설치
sudo apt update
sudo apt install -y \
    libnss3-dev \
    libgconf-2-4 \
    libxrandr2 \
    libasound2-dev \
    libpangocairo-1.0-0 \
    libatk1.0-dev \
    libcups2-dev \
    libdrm2 \
    libgtk-3-dev \
    libxss1
```

## 🔧 고급 문제 해결

### 디버그 모드 활성화

#### 상세 로깅 설정
```bash
# 환경 변수 설정
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG

# 또는 Python 코드에서
import logging
logging.basicConfig(level=logging.DEBUG)
```

#### 로그 파일 분석
```bash
# 로그 파일 위치 확인
python -m pydoll_mcp.cli status --logs

# 실시간 로그 모니터링
tail -f ~/.pydoll/logs/pydoll.log
```

### 네트워크 문제 진단

#### 연결 테스트
```bash
# 기본 연결 테스트
curl -I https://www.google.com

# DNS 해결 테스트
nslookup google.com

# 포트 연결 테스트
telnet google.com 80
```

#### 프록시 설정 확인
```bash
# 프록시 환경 변수 확인
echo $HTTP_PROXY
echo $HTTPS_PROXY
echo $NO_PROXY

# 프록시 설정 해제 테스트
unset HTTP_PROXY HTTPS_PROXY
```

### 심층 시스템 진단

#### 시스템 리소스 확인
```bash
# CPU 사용률
top

# 메모리 사용률
free -h

# 디스크 공간
df -h

# 프로세스 확인
ps aux | grep chrome
ps aux | grep python
```

#### 파일 시스템 권한
```bash
# 파일 권한 확인
ls -la ~/.pydoll/
ls -la ~/.config/Claude/

# 권한 수정
chmod -R 755 ~/.pydoll/
chmod 644 ~/.config/Claude/claude_desktop_config.json
```

## 📞 추가 도움받기

### 1. 자동 진단 도구
```bash
# 종합 진단 실행
python -m pydoll_mcp.cli diagnose --full

# 문제별 진단
python -m pydoll_mcp.cli diagnose --browser
python -m pydoll_mcp.cli diagnose --network
python -m pydoll_mcp.cli diagnose --config
```

### 2. 문제 신고
문제가 해결되지 않는 경우:
- [[GitHub Issues](https://github.com/JinsongRoh/pydoll-mcp/issues)](https://github.com/JinsongRoh/pydoll-mcp/issues)에 신고
- [[토론 포럼](https://github.com/JinsongRoh/pydoll-mcp/discussions)](https://github.com/JinsongRoh/pydoll-mcp/discussions) 활용
- 진단 정보와 로그 파일 첨부

### 3. 커뮤니티 지원
- [[FAQ](https://claude.ai/chat/FAQ)](FAQ) 페이지 확인
- [[사용자 가이드](https://claude.ai/chat/Basic-Usage)](Basic-Usage) 재검토
- [[예제 코드](https://claude.ai/chat/Script-Examples)](Script-Examples) 참조

---

<p align="center">
  <strong>문제가 해결되지 않나요? 🤔</strong><br>
  <a href="FAQ">FAQ</a> |
  <a href="Support">지원</a> |
  <a href="https://github.com/JinsongRoh/pydoll-mcp/issues">버그 신고</a>
</p>

<p align="center">
  <em>대부분의 문제는 최신 버전 업그레이드로 해결됩니다! 🚀</em>
</p>