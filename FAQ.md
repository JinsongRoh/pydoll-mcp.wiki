# ❓ 자주 묻는 질문 (FAQ)

PyDoll MCP Server에 대해 자주 묻는 질문들과 답변을 정리했습니다.

## 📋 목차

- [[🚀 설치 및 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%84%A4%EC%A0%95)](#-설치-및-설정)
- [[🔗 Claude Desktop 연동](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-claude-desktop-%EC%97%B0%EB%8F%99)](#-claude-desktop-연동)
- [[🌐 브라우저 자동화](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EC%9E%90%EB%8F%99%ED%99%94)](#-브라우저-자동화)
- [[🛡️ 보안 및 캡차](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#%EF%B8%8F-%EB%B3%B4%EC%95%88-%EB%B0%8F-%EC%BA%A1%EC%B0%A8)](#️-보안-및-캡차)
- [[📊 성능 및 최적화](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EC%84%B1%EB%8A%A5-%EB%B0%8F-%EC%B5%9C%EC%A0%81%ED%99%94)](#-성능-및-최적화)
- [[🔧 문제 해결](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)](#-문제-해결)
- [[💰 라이선스 및 사용](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EB%9D%BC%EC%9D%B4%EC%84%A0%EC%8A%A4-%EB%B0%8F-%EC%82%AC%EC%9A%A9)](#-라이선스-및-사용)
- [[🔄 업데이트 및 지원](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ#-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EB%B0%8F-%EC%A7%80%EC%9B%90)](#-업데이트-및-지원)

## 🚀 설치 및 설정

### Q: PyDoll MCP Server를 설치하는 가장 쉬운 방법은 무엇인가요?

**A:** 가장 간단한 방법은 pip를 사용하는 것입니다:

```bash
pip install pydoll-mcp
python -m pydoll_mcp.cli auto-setup
```

이 명령어는 PyDoll MCP Server를 설치하고 Claude Desktop과 자동으로 연동합니다.

### Q: 어떤 Python 버전이 필요한가요?

**A:** Python 3.8 이상이 필요합니다. 최적의 성능을 위해서는 Python 3.9 이상을 권장합니다.

```bash
python --version  # 3.8.0 이상이어야 함
```

### Q: 시스템 요구사항은 무엇인가요?

**A:** 
- **Python**: 3.8 이상
- **메모리**: 최소 4GB (권장 8GB)
- **저장공간**: 500MB 여유 공간
- **브라우저**: Chrome 또는 Edge
- **운영체제**: Windows 10+, macOS 10.14+, Linux (Ubuntu 18.04+)

### Q: 가상환경을 사용해야 하나요?

**A:** 권장합니다. 가상환경을 사용하면 패키지 충돌을 방지할 수 있습니다:

```bash
python -m venv pydoll-env
source pydoll-env/bin/activate  # Linux/macOS
pydoll-env\Scripts\activate     # Windows
pip install pydoll-mcp
```

## 🔗 Claude Desktop 연동

### Q: Claude Desktop에서 PyDoll MCP Server가 인식되지 않아요.

**A:** 다음 단계를 시도해보세요:

1. **자동 재설정**:
   ```bash
   python -m pydoll_mcp.cli auto-setup --force
   ```

2. **Claude Desktop 완전 재시작** (중요!)

3. **설정 파일 확인**:
   ```bash
   python -m pydoll_mcp.cli status --config
   ```

### Q: MCP 아이콘이 Claude Desktop에 나타나지 않아요.

**A:** 
1. Claude Desktop을 완전히 종료하고 재시작하세요
2. 설정 파일이 올바른 위치에 있는지 확인하세요:
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Linux: `~/.config/Claude/claude_desktop_config.json`

### Q: JSON 파싱 오류가 발생해요.

**A:** v1.1.3에서 해결된 문제입니다. 최신 버전으로 업그레이드하세요:

```bash
pip install --upgrade pydoll-mcp
```

### Q: 설정 파일을 수동으로 만들어야 하나요?

**A:** 아니요. 자동 설정을 사용하는 것이 가장 안전합니다:

```bash
python -m pydoll_mcp.cli generate-config --auto-setup
```

## 🌐 브라우저 자동화

### Q: 어떤 브라우저가 지원되나요?

**A:** 현재 Chrome과 Edge를 완전히 지원합니다. Firefox 지원은 v1.2.0에서 추가될 예정입니다.

### Q: 브라우저가 시작되지 않아요.

**A:** 
1. **브라우저 설치 확인**:
   ```bash
   google-chrome --version  # Linux
   chrome.exe --version     # Windows
   ```

2. **브라우저 테스트**:
   ```bash
   python -m pydoll_mcp.cli test-browser --browser chrome
   ```

3. **권한 문제 해결** (Linux/macOS):
   ```bash
   chmod +x /usr/bin/google-chrome
   ```

### Q: 헤드리스 모드와 일반 모드의 차이점은 무엇인가요?

**A:**
- **헤드리스 모드**: 브