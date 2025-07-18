# ⚡ 빠른 시작 가이드

PyDoll MCP Server를 5분만에 시작하고 Claude와 함께 브라우저 자동화를 경험해보세요.

## 📋 준비 사항

시작하기 전에 다음이 설치되어 있는지 확인하세요:

- **Python 3.8+** (권장: 3.9 이상)
- **Chrome 또는 Edge 브라우저**
- **Claude Desktop** (최신 버전)
- **인터넷 연결**

## 🚀 1단계: 설치

### 원클릭 설치 (권장)
```bash
pip install pydoll-mcp
```

설치가 완료되면 자동으로 설정 옵션이 표시됩니다:
```
🤖 PyDoll MCP Server 설정 중...

🎉 PyDoll MCP Server 설치 완료!
============================================================

🚀 빠른 시작 옵션:
1. 🔧 Claude Desktop 자동 설정
2. 📋 설정 파일 수동 생성
3. 🧪 설치 테스트
4. ⏭️  나중에 설정

🎯 옵션을 선택하세요 (1-4): 1
```

**권장**: 옵션 1을 선택하여 자동 설정을 진행하세요.

## 🔧 2단계: 자동 설정

### 자동 설정 실행
```bash
python -m pydoll_mcp.cli auto-setup
```

자동 설정이 다음을 수행합니다:
- ✅ 설치 상태 확인
- ✅ Claude Desktop 설정 파일 위치 찾기
- ✅ 기존 설정 백업
- ✅ PyDoll MCP Server 설정 추가
- ✅ 설정 동작 확인

## 🧪 3단계: 테스트

### 설치 테스트
```bash
python -m pydoll_mcp.cli test-installation --verbose
```

예상 출력:
```
✅ Python 버전 확인: 3.9.7
✅ 필수 패키지 설치됨
✅ 브라우저 감지: Chrome 115.0.0.0
✅ MCP 서버 시작 가능
✅ 모든 테스트 통과!
```

### 브라우저 테스트
```bash
python -m pydoll_mcp.cli test-browser --browser chrome
```

## 🎯 4단계: Claude Desktop 연동

### Claude Desktop 재시작
1. Claude Desktop을 완전히 종료합니다
2. Claude Desktop을 다시 시작합니다
3. 하단에 "🔌 MCP" 표시가 나타나는지 확인합니다

### 연동 확인
Claude Desktop에서 다음 메시지를 보내 연동을 확인하세요:

```
브라우저를 시작하고 https://example.com으로 이동해줘
```

성공적으로 연동되면 PyDoll이 브라우저를 시작하고 페이지로 이동합니다.

## 📱 5단계: 첫 번째 자동화

### 기본 탐색
```
브라우저를 시작하고 구글에 접속해줘
```

### 검색 수행
```
구글에서 "PyDoll MCP Server"를 검색해줘
```

### 페이지 스크린샷
```
현재 페이지의 스크린샷을 찍어줘
```

### 데이터 추출
```
이 페이지의 검색 결과 제목들을 추출해줘
```

## 🛠️ 자주 사용하는 명령어

### 브라우저 관리
- `새 브라우저 창을 열어줘`
- `현재 브라우저를 닫아줘`
- `새 탭을 열어줘`

### 페이지 조작
- `[URL]으로 이동해줘`
- `페이지를 새로고침해줘`
- `뒤로 가기를 해줘`
- `앞으로 가기를 해줘`

### 요소 찾기 및 클릭
- `로그인 버튼을 찾아서 클릭해줘`
- `검색창에 "키워드"를 입력해줘`
- `제출 버튼을 클릭해줘`

### 정보 추출
- `페이지 제목을 알려줘`
- `현재 URL을 알려줘`
- `페이지의 모든 링크를 추출해줘`

## 🎨 고급 예제

### 폼 자동 작성
```
네이버 로그인 페이지로 이동해서 아이디에 'test@example.com'을 입력하고 비밀번호 필드에 'password123'을 입력해줘
```

### 쇼핑몰 상품 검색
```
쿠팡에서 "무선 이어폰"을 검색하고 첫 번째 페이지의 상품명과 가격을 추출해줘
```

### 뉴스 기사 수집
```
네이버 뉴스에서 "인공지능" 관련 기사 제목과 링크를 5개 가져와줘
```

### 소셜 미디어 자동화
```
인스타그램에 로그인하고 최신 게시물의 좋아요 수를 확인해줘
```

## 🔍 문제 해결

### 일반적인 문제

#### 1. 브라우저가 시작되지 않음
```bash
# 브라우저 경로 확인
python -c "from pydoll.browser import Chrome; print('브라우저 확인 성공')"

# 권한 확인 (Linux/macOS)
ls -la /usr/bin/google-chrome
```

#### 2. Claude Desktop에서 MCP 연결 안됨
```bash
# 설정 파일 위치 확인
python -m pydoll_mcp.cli status --logs

# 설정 재생성
python -m pydoll_mcp.cli auto-setup --force
```

#### 3. 한국어 Windows 인코딩 문제
```bash
# 인코딩 설정
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server
```

### 디버그 모드
```bash
# 디버그 로그 활성화
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG

# 서버 실행
python -m pydoll_mcp.server --debug
```

## 🌟 다음 단계

### 더 많은 기능 탐색
- [[🛠️ 도구 참조](https://github.com/JinsongRoh/pydoll-mcp/wiki/Tools-Reference)](Tools-Reference) - 모든 도구 상세 설명
- [[🛡️ 보안 우회](https://github.com/JinsongRoh/pydoll-mcp/wiki/Security-Bypass)](Security-Bypass) - 캡차 및 보안 우회
- [[📊 데이터 추출](https://github.com/JinsongRoh/pydoll-mcp/wiki/Data-Extraction)](Data-Extraction) - 웹 데이터 추출 방법
- [[🌐 네트워크 제어](https://github.com/JinsongRoh/pydoll-mcp/wiki/Network-Control)](Network-Control) - 네트워크 모니터링

### 설정 최적화
- [[⚙️ 고급 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Advanced-Configuration)](Advanced-Configuration) - 성능 최적화
- [[🎨 사용자 지정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization)](Customization) - 사용자 정의 설정

### 도움받기
- [[🔍 문제 해결](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting)](Troubleshooting) - 상세한 문제 해결 가이드
- [[❓ FAQ](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ)](FAQ) - 자주 묻는 질문
- [[📞 지원](https://github.com/JinsongRoh/pydoll-mcp/wiki/Support)](Support) - 커뮤니티 지원

## 💡 팁과 요령

### 효율적인 사용법
1. **구체적인 명령어 사용**: "버튼을 클릭해줘" 대신 "로그인 버튼을 클릭해줘"
2. **단계별 접근**: 복잡한 작업은 여러 단계로 나누어 실행
3. **에러 확인**: 각 단계 후 결과 확인하기
4. **스크린샷 활용**: 중요한 단계에서 스크린샷 저장

### 성능 최적화
- 헤드리스 모드 사용 (화면 표시 없음)
- 이미지 로딩 비활성화
- 광고 차단 활성화
- 적절한 대기 시간 설정

### 보안 고려사항
- 개인정보 입력 시 주의
- 공개 계정 사용 권장
- 웹사이트 이용약관 준수
- 과도한 요청 방지

---

<p align="center">
  <strong>축하합니다! 🎉</strong><br>
  PyDoll MCP Server가 성공적으로 설정되었습니다.<br>
  이제 Claude와 함께 강력한 브라우저 자동화를 경험해보세요!
</p>

<p align="center">
  <a href="Basic-Usage">기본 사용법 학습</a> |
  <a href="Tools-Reference">도구 참조</a> |
  <a href="Troubleshooting">문제 해결</a>
</p>