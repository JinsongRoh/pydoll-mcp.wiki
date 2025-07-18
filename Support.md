# 📞 지원 - 도움받는 방법

PyDoll MCP Server v1.1.3 사용 중 문제가 발생했거나 도움이 필요하신가요? 이 페이지에서 다양한 지원 방법을 제공합니다.

## 🔍 문제 해결 순서

### 1. 📚 먼저 확인해야 할 것들

문제를 보고하기 전에 다음 사항들을 먼저 확인해주세요:

- **최신 버전 사용**: 현재 최신 버전은 v1.1.3입니다
- **설치 요구사항**: Python 3.8+ 버전이 필요합니다
- **브라우저 호환성**: Chrome 또는 Edge 브라우저가 설치되어 있는지 확인

### 2. 🛠️ 자가 진단 도구

PyDoll MCP Server는 다양한 진단 도구를 제공합니다:

```bash
# 설치 상태 확인
python -m pydoll_mcp.cli test-installation --verbose

# 브라우저 테스트
python -m pydoll_mcp.cli test-browser --browser chrome

# 서버 상태 확인
python -m pydoll_mcp.cli status --logs --stats

# MCP 서버 연결 테스트
python -m pydoll_mcp.server --test
```

## 🐛 자주 발생하는 문제들

### 설치 관련 문제

**문제**: 설치가 실패하는 경우
```bash
# Python 버전 확인 (3.8+ 필요)
python --version

# pip 업그레이드
python -m pip install --upgrade pip

# 상세 출력과 함께 재설치
pip install pydoll-mcp -v
```

**문제**: 한국어 Windows 환경에서 인코딩 오류 (v1.1.3에서 해결됨!)
```bash
# 환경 변수 설정
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server

# 또는 Claude Desktop 설정에서:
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

### 브라우저 관련 문제

**문제**: 브라우저가 시작되지 않는 경우
```bash
# 브라우저 설치 확인
python -c "from pydoll.browser import Chrome; print('브라우저 확인 완료')"

# 기본 기능 테스트
python -m pydoll_mcp.cli test-browser

# 권한 확인 (Linux)
ls -la /usr/bin/google-chrome
```

### MCP 연결 문제 (v1.1.3에서 수정됨!)

**문제**: JSON 파싱 오류가 발생하는 경우
```bash
# v1.1.3으로 업그레이드 (문제 해결됨)
pip install --upgrade pydoll-mcp

# 수정 확인
python -m pydoll_mcp.server --test

# 서버 출력 확인 (깔끔한 JSON이어야 함)
python -m pydoll_mcp.cli status
```

### Claude Desktop 설정 문제

**문제**: Claude Desktop과 연결되지 않는 경우
```bash
# 자동 설정 재실행
python -m pydoll_mcp.cli auto-setup --force

# 설정 상태 확인
python -m pydoll_mcp.cli status

# 수동 설정 파일 생성
python -m pydoll_mcp.cli generate-config --auto-setup
```

## 🆘 도움 요청 방법

### 1. [GitHub Issues](https://github.com/JinsongRoh/pydoll-mcp/issues) (공식 지원 채널)

가장 효과적인 지원 방법입니다:

**🔗 링크**: [GitHub Issues](https://github.com/JinsongRoh/pydoll-mcp/issues)

**버그 신고 시 포함할 정보**:
- 운영 체제 및 버전
- Python 버전
- PyDoll MCP Server 버전
- 오류 메시지 전문
- 재현 가능한 단계
- 기대했던 동작과 실제 동작

**버그 리포트 템플릿**:
```markdown
## 🐛 버그 리포트

### 환경 정보
- OS: [예: Windows 11, macOS 14.0, Ubuntu 22.04]
- Python 버전: [예: Python 3.9.7]
- PyDoll MCP Server 버전: [예: v1.1.3]
- 브라우저: [예: Chrome 115.0]

### 문제 설명
[문제에 대한 명확하고 간결한 설명]

### 재현 단계
1. [첫 번째 단계]
2. [두 번째 단계]
3. [세 번째 단계]

### 기대 동작
[예상했던 결과]

### 실제 동작
[실제 발생한 결과]

### 스크린샷
[가능하다면 스크린샷 첨부]

### 추가 정보
[기타 관련 정보]
```

### 2. 커뮤니티 지원

**GitHub Discussions**: [[토론 게시판](https://github.com/JinsongRoh/pydoll-mcp/discussions)](https://github.com/JinsongRoh/pydoll-mcp/discussions)
- 질문과 답변
- 사용 팁 공유
- 기능 제안
- 일반적인 토론

### 3. 문서 및 자료

**Wiki 문서**: [[PyDoll MCP Wiki](https://github.com/JinsongRoh/pydoll-mcp/wiki)](https://github.com/JinsongRoh/pydoll-mcp/wiki)
- 상세한 사용법 가이드
- 문제 해결 가이드
- 모범 사례
- 예제 코드

**참고 자료**:
- [[PyDoll 라이브러리 문서](https://autoscrape-labs.github.io/pydoll/)](https://autoscrape-labs.github.io/pydoll/)
- [[MCP 프로토콜 명세](https://modelcontextprotocol.io/)](https://modelcontextprotocol.io/)
- [[예제 저장소](https://github.com/JinsongRoh/pydoll-mcp/tree/main/examples)](https://github.com/JinsongRoh/pydoll-mcp/tree/main/examples)

## 🤝 프로젝트 기여하기

PyDoll MCP Server는 오픈소스 프로젝트입니다. 다음과 같은 방법으로 기여할 수 있습니다:

### 코드 기여
```bash
# 저장소 포크 및 클론
git clone https://github.com/JinsongRoh/pydoll-mcp.git
cd pydoll-mcp

# 개발 환경 설정
python -m venv venv
source venv/bin/activate  # Linux/macOS
# 또는 venv\Scripts\activate  # Windows

# 개발 의존성 설치
pip install -e ".[dev]"

# 테스트 실행
python -m pytest tests/ -v

# pre-commit 훅 설정
pre-commit install
```

### 기여 유형
- **🐛 버그 수정**: 문제점 발견 및 수정
- **✨ 새 기능**: 유용한 기능 추가
- **📚 문서 개선**: 가이드, 예제, API 문서 개선
- **🧪 테스트 추가**: 테스트 커버리지 향상
- **🌍 번역**: 다국어 지원

**기여 가이드**: [[CONTRIBUTING.md](https://github.com/JinsongRoh/pydoll-mcp/blob/main/CONTRIBUTING.md)](https://github.com/JinsongRoh/pydoll-mcp/blob/main/CONTRIBUTING.md)

## 📋 지원 우선순위

### 즉시 대응 (Critical)
- 서버 시작 실패
- 보안 관련 문제
- 데이터 손실 위험

### 신속 대응 (High)
- 주요 기능 오작동
- 성능 저하 문제
- 브라우저 호환성 문제

### 일반 대응 (Medium)
- 기능 개선 요청
- 사용성 문제
- 문서 개선

### 장기 계획 (Low)
- 새로운 플랫폼 지원
- 고급 기능 추가
- UI/UX 개선

## 🔒 보안 관련 문제

보안과 관련된 취약점을 발견한 경우:

1. **공개하지 마세요**: 즉시 공개하지 말고 비공개로 신고해주세요
2. **이메일 연락**: 저장소 소유자에게 직접 연락
3. **상세 정보 제공**: 취약점에 대한 자세한 정보와 재현 방법 제공

## 💝 프로젝트 지원

PyDoll MCP Server가 유용하다고 생각하신다면:

- ⭐ **GitHub 스타**: [[저장소에 스타 주기](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp)
- 🐛 **문제 신고**: 발견한 문제점이나 개선사항 제안
- 💰 **후원**: [[GitHub 스폰서](https://github.com/sponsors/JinsongRoh)] (https://github.com/sponsors/JinsongRoh) 를 통한 프로젝트 후원
- 📢 **홍보**: 네트워크에 프로젝트 공유
- 📝 **콘텐츠 작성**: 튜토리얼, 블로그 포스트 작성

## 📞 연락처

- **GitHub Issues**: [[문제 신고 및 기능 요청](https://github.com/JinsongRoh/pydoll-mcp/issues)](https://github.com/JinsongRoh/pydoll-mcp/issues)
- **GitHub Discussions**: [[커뮤니티 토론](https://github.com/JinsongRoh/pydoll-mcp/discussions)](https://github.com/JinsongRoh/pydoll-mcp/discussions)
- **프로젝트 페이지**: [[PyDoll MCP Server](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp)

---

**💡 팁**: 문제를 신고하기 전에 [[FAQ](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ)] (https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ) 와 [[문제 해결 가이드](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting)] (https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting) 를 먼저 확인해보세요. 대부분의 일반적인 문제들에 대한 해결책을 찾을 수 있습니다.

*이 문서는 지속적으로 업데이트됩니다. 최신 정보는 [[GitHub Wiki] (https://github.com/JinsongRoh/pydoll-mcp/wiki)](https://github.com/JinsongRoh/pydoll-mcp/wiki) 에서 확인하세요.*