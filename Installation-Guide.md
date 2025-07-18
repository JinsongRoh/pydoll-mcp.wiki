# 🚀 PyDoll MCP Server 설치 가이드

이 종합 가이드는 Windows, macOS, Linux 시스템에서 PyDoll MCP Server를 설치하는 방법을 안내합니다.

## 📋 사전 요구사항

### 시스템 요구사항
- **Python**: 3.8 이상 (권장: 3.9+)
- **운영체제**: Windows 10+, macOS 10.14+, Linux (Ubuntu 18.04+, CentOS 7+)
- **브라우저**: Chrome 또는 Edge (자동 감지)
- **메모리**: 최소 4GB RAM (권장: 8GB)
- **저장공간**: 500MB 여유 공간

### 설치 전 체크리스트
- [ ] Python 3.8+ 설치
- [ ] pip 패키지 매니저 사용 가능
- [ ] Chrome 또는 Edge 브라우저 설치
- [ ] 인터넷 연결 (패키지 다운로드용)
- [ ] 관리자/sudo 권한 (시스템 전체 설치 시)

## 🔧 설치 방법

### 방법 1: pip를 통한 빠른 설치 (권장)

#### Windows
```cmd
# 명령 프롬프트 또는 PowerShell을 관리자 권한으로 실행
# PyDoll MCP Server 설치
pip install pydoll-mcp

# 설치 확인
pydoll-mcp --version
python -m pydoll_mcp.server --test
```

#### macOS
```bash
# 터미널 열기
# PyDoll MCP Server 설치
pip install pydoll-mcp

# 권한 문제 발생 시:
pip install --user pydoll-mcp

# 설치 확인
pydoll-mcp --version
python -m pydoll_mcp.server --test
```

#### Linux (Ubuntu/Debian)
```bash
# 시스템 패키지 업데이트
sudo apt update

# Python pip 설치 (필요한 경우)
sudo apt install python3-pip

# PyDoll MCP Server 설치
pip3 install pydoll-mcp

# 설치 확인
pydoll-mcp --version
python3 -m pydoll_mcp.server --test
```

#### Linux (CentOS/RHEL)
```bash
# EPEL 저장소 활성화
sudo yum install epel-release

# Python pip 설치
sudo yum install python3-pip

# PyDoll MCP Server 설치
pip3 install pydoll-mcp

# 설치 확인
pydoll-mcp --version
python3 -m pydoll_mcp.server --test
```

### 방법 2: 소스에서 개발 설치

#### 저장소 복제
```bash
# 저장소 복제
git clone https://github.com/JinsongRoh/pydoll-mcp.git
cd pydoll-mcp

# 가상환경 생성 (권장)
python -m venv venv

# 가상환경 활성화
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 의존성 설치
pip install -r requirements.txt

# 개발 모드로 설치
pip install -e .
```

### 방법 3: Docker 설치

#### Docker를 사용한 설치
```bash
# Docker 이미지 다운로드 및 실행
docker run -d --name pydoll-mcp -p 8080:8080 jinsongroh/pydoll-mcp:latest

# 컨테이너 상태 확인
docker ps

# 컨테이너 로그 확인
docker logs pydoll-mcp
```

#### Docker Compose 사용
```yaml
# docker-compose.yml
version: '3.8'
services:
  pydoll-mcp:
    image: jinsongroh/pydoll-mcp:latest
    ports:
      - "8080:8080"
    environment:
      - PYDOLL_LOG_LEVEL=INFO
    volumes:
      - ./config:/app/config
```

```bash
# 서비스 시작
docker-compose up -d

# 상태 확인
docker-compose ps
```

## ⚙️ 설정

### 자동 설정 (권장)

#### 원클릭 자동 설정
```bash
# 설치 후 자동 설정 실행
python -m pydoll_mcp.cli auto-setup
```

이 명령어는 다음을 수행합니다:
- ✅ 설치 상태 테스트
- ✅ Claude Desktop 설정 파일 위치 확인
- ✅ 기존 설정 백업
- ✅ PyDoll MCP Server 설정 추가
- ✅ 설정 동작 확인

#### 대화형 설정
```bash
# 단계별 설정 가이드
python -m pydoll_mcp.cli quick-start
```

### 수동 설정

#### Claude Desktop 설정 파일 위치
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

#### 설정 파일 내용
```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

#### 설정 파일 생성
```bash
# 설정 파일 자동 생성
python -m pydoll_mcp.cli generate-config

# 다양한 형식으로 생성
python -m pydoll_mcp.cli generate-config --format yaml
python -m pydoll_mcp.cli generate-config --format env
```

## 🛠️ 설치 후 설정

### 자동 설정 스크립트

#### Windows 자동 설정
```batch
# 설정 스크립트 다운로드 및 실행
curl -o setup_claude.bat https://raw.githubusercontent.com/JinsongRoh/pydoll-mcp/main/setup/setup_claude_windows.bat
setup_claude.bat
```

#### Linux/macOS 자동 설정
```bash
# 설정 스크립트 다운로드 및 실행
curl -o setup_claude.sh https://raw.githubusercontent.com/JinsongRoh/pydoll-mcp/main/setup/setup_claude_unix.sh
chmod +x setup_claude.sh
./setup_claude.sh
```

### 환경 변수 설정

#### Windows
```batch
# 환경 변수 설정
set PYDOLL_LOG_LEVEL=INFO
set PYTHONIOENCODING=utf-8

# 영구 설정
setx PYDOLL_LOG_LEVEL "INFO"
setx PYTHONIOENCODING "utf-8"
```

#### Linux/macOS
```bash
# 현재 세션에 설정
export PYDOLL_LOG_LEVEL=INFO
export PYTHONIOENCODING=utf-8

# 영구 설정 (~/.bashrc 또는 ~/.zshrc에 추가)
echo 'export PYDOLL_LOG_LEVEL=INFO' >> ~/.bashrc
echo 'export PYTHONIOENCODING=utf-8' >> ~/.bashrc
```

## 🧪 설치 확인

### 기본 테스트
```bash
# 전체 설치 테스트
python -m pydoll_mcp.cli test-installation --verbose

# 브라우저 테스트
python -m pydoll_mcp.cli test-browser --browser chrome --headless

# 서버 상태 확인
python -m pydoll_mcp.cli status --logs --stats
```

### 상세 테스트
```bash
# Python 버전 확인
python --version

# 패키지 설치 확인
pip show pydoll-mcp

# 브라우저 감지 확인
python -c "from pydoll.browser import Chrome; print('Chrome 감지 성공')"

# MCP 서버 테스트
python -m pydoll_mcp.server --test
```

## 🔍 문제 해결

### 일반적인 설치 문제

#### 1. Python 버전 문제
```bash
# Python 버전 확인
python --version

# 권장: Python 3.9 이상 사용
# 업그레이드 방법은 OS별로 다름
```

#### 2. pip 업그레이드 필요
```bash
# pip 업그레이드
python -m pip install --upgrade pip

# 상세 설치 로그
pip install pydoll-mcp -v
```

#### 3. 권한 문제
```bash
# 사용자 설치 (Linux/macOS)
pip install --user pydoll-mcp

# 관리자 권한 (Windows)
# PowerShell을 관리자 권한으로 실행
```

#### 4. 네트워크 문제
```bash
# 타임아웃 증가
pip install --timeout 60 pydoll-mcp

# 다른 인덱스 사용
pip install -i https://pypi.org/simple/ pydoll-mcp
```

### 브라우저 관련 문제

#### Chrome 설치 확인
```bash
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --version

# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version

# Linux
google-chrome --version
```

#### Edge 설치 확인
```bash
# Windows
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --version

# macOS
/Applications/Microsoft\ Edge.app/Contents/MacOS/Microsoft\ Edge --version

# Linux
microsoft-edge --version
```

### 인코딩 문제 (한국어 Windows)

#### CP949 인코딩 문제 해결
```batch
# 명령 프롬프트에서 UTF-8 설정
chcp 65001

# 환경 변수 설정
set PYTHONIOENCODING=utf-8

# Claude Desktop 설정에 추가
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

### MCP 통신 문제

#### JSON 파싱 오류 (v1.1.3에서 해결됨)
```bash
# 최신 버전으로 업그레이드
pip install --upgrade pydoll-mcp

# 수정 사항 확인
python -m pydoll_mcp.server --test

# 서버 출력 확인 (JSON 형식이어야 함)
python -m pydoll_mcp.cli status
```

## 🎯 고급 설치 옵션

### 개발 환경 설정
```bash
# 개발 의존성 포함 설치
pip install "pydoll-mcp[dev]"

# 테스트 도구 설치
pip install "pydoll-mcp[test]"

# 전체 의존성 설치
pip install "pydoll-mcp[dev,test]"
```

### 가상환경 설정
```bash
# venv 생성
python -m venv pydoll-env

# 활성화
# Windows:
pydoll-env\Scripts\activate
# Linux/macOS:
source pydoll-env/bin/activate

# 설치
pip install pydoll-mcp
```

### Conda 환경 설정
```bash
# Conda 환경 생성
conda create -n pydoll-env python=3.9

# 환경 활성화
conda activate pydoll-env

# 설치
pip install pydoll-mcp
```

## 🚀 설치 후 다음 단계

### 1. 빠른 시작
[[⚡ 빠른 시작 가이드](https://claude.ai/chat/Quick-Start)](Quick-Start)를 따라 첫 번째 자동화를 실행해보세요.

### 2. 기본 사용법 학습
[[🎯 기본 사용법](https://claude.ai/chat/Basic-Usage)](Basic-Usage)에서 기본 명령어와 예제를 확인하세요.

### 3. 도구 탐색
[[🛠️ 도구 참조](https://claude.ai/chat/Tools-Reference)](Tools-Reference)에서 모든 사용 가능한 도구를 확인하세요.

### 4. 고급 기능
[[⚙️ 고급 설정](https://claude.ai/chat/Advanced-Configuration)](Advanced-Configuration)에서 성능 최적화 방법을 학습하세요.

## 💡 설치 팁

### 최적화 권장사항
1. **가상환경 사용**: 프로젝트별 격리된 환경
2. **최신 Python 사용**: 3.9 이상 권장
3. **정기적 업데이트**: `pip install --upgrade pydoll-mcp`
4. **시스템 리소스 확인**: 충분한 메모리와 저장공간

### 보안 고려사항
1. **신뢰할 수 있는 소스**: 공식 PyPI 저장소 사용
2. **권한 관리**: 필요한 최소 권한만 부여
3. **방화벽 설정**: 필요한 포트만 열기
4. **로그 모니터링**: 정기적인 로그 확인

---

<p align="center">
  <strong>설치 완료! 🎉</strong><br>
  이제 PyDoll MCP Server를 사용할 준비가 되었습니다.
</p>

<p align="center">
  <a href="Quick-Start">빠른 시작</a> |
  <a href="Configuration">설정</a> |
  <a href="Troubleshooting">문제 해결</a>
</p>