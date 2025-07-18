# 🤝 기여하기 - PyDoll MCP Server 프로젝트 기여 방법

PyDoll MCP Server 프로젝트에 관심을 가져주셔서 감사합니다! 이 가이드는 프로젝트에 기여하는 방법을 안내합니다.

## 🌟 기여 방법 개요

### 기여 유형

다양한 형태의 기여를 환영합니다:

- **🐛 버그 리포트**: 문제점 발견 및 제보
- **✨ 기능 제안**: 새로운 기능 아이디어 제안
- **💻 코드 기여**: 기능 구현 또는 버그 수정
- **📚 문서 개선**: 가이드, 예제, API 문서 개선
- **🧪 테스트 추가**: 테스트 코드 작성 및 커버리지 향상
- **🎨 UI/UX 개선**: 사용자 경험 향상
- **🌍 번역**: 프로젝트의 국제화 지원

### 시작하기

1. **저장소 포크하기**
   ```bash
   git clone https://github.com/JinsongRoh/pydoll-mcp.git
   cd pydoll-mcp
   ```

2. **개발 환경 설정**
   ```bash
   # 가상환경 생성
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   venv\\Scripts\\activate   # Windows
   
   # 종속성 설치
   pip install -r requirements.txt
   pip install -e ".[dev]"
   ```

3. **Pre-commit 훅 설치**
   ```bash
   pre-commit install
   pre-commit install --hook-type commit-msg
   ```

4. **테스트 실행**
   ```bash
   pytest tests/ -v
   ```

## 🐛 버그 리포트

### 버그 리포트 제출 전 확인사항

1. **기존 이슈 확인** - 중복 제보 방지
2. **최신 버전 업데이트** - 문제가 여전히 존재하는지 확인
3. **최소 설정으로 테스트** - 문제 격리

### 버그 리포트 템플릿

```markdown
**환경 정보:**
- PyDoll MCP Server: v1.1.3
- Python: 3.11.0
- OS: Windows 11 / macOS 14 / Ubuntu 22.04
- 브라우저: Chrome 120.0.6099.109

**버그 설명:**
발생한 버그에 대한 명확한 설명

**재현 단계:**
1. 첫 번째 단계
2. 두 번째 단계
3. 세 번째 단계

**예상 동작:**
예상했던 결과

**실제 동작:**
실제 발생한 결과

**에러 로그:**
```
에러 로그를 여기에 붙여넣기
```

**추가 정보:**
기타 관련 정보
```

## ✨ 기능 제안

### 기능 제안 템플릿

```markdown
**기능 요약:**
제안하는 기능에 대한 간단한 설명

**문제 정의:**
이 기능이 해결하고자 하는 문제는?

**제안된 해결책:**
이 기능이 어떻게 작동했으면 하는지?

**대안 솔루션:**
고려한 다른 접근 방법들

**사용 사례:**
- 사용 사례 1: ...
- 사용 사례 2: ...

**구현 아이디어:**
기술적 제안사항 (선택사항)

**우선순위:**
낮음 / 보통 / 높음
```

## 💻 코드 기여

### 개발 워크플로우

1. **기능 브랜치 생성**
   ```bash
   git checkout -b feature/your-feature-name
   git checkout -b bugfix/issue-number
   ```

2. **변경사항 작성**
   - 코딩 표준 준수
   - 새 기능에 대한 테스트 추가
   - 문서 업데이트
   - 모든 테스트 통과 확인

3. **커밋 작성**
   ```bash
   git add .
   git commit -m "feat: 새로운 브라우저 자동화 기능 추가"
   ```

4. **푸시 및 풀 리퀘스트 생성**
   ```bash
   git push origin feature/your-feature-name
   ```

### 코딩 표준

#### Python 코드 스타일

코드 품질을 위해 다음 도구들을 사용합니다:

- **Black**: 코드 포맷팅
- **Ruff**: 린팅 및 코드 분석
- **MyPy**: 타입 체킹
- **isort**: import 정렬

```bash
# 코드 포맷팅
black .

# 린팅 체크
ruff check .

# 타입 체킹
mypy pydoll_mcp/

# import 정렬
isort .
```

#### 문서화 스타일

Google 스타일 독스트링 사용:

```python
def function_example(param1: str, param2: int = 0) -> bool:
    """한 문장으로 요약하는 설명.
    
    필요한 경우 더 긴 설명. 여러 줄에 걸쳐 작성할 수 있으며
    함수에 대한 추가적인 정보를 제공해야 합니다.
    
    Args:
        param1: 첫 번째 매개변수 설명.
        param2: 두 번째 매개변수 설명. 기본값은 0.
        
    Returns:
        반환값에 대한 설명.
        
    Raises:
        ValueError: 이 예외가 발생하는 조건.
        RuntimeError: 이 예외가 발생하는 조건.
        
    Example:
        기본 사용 예제:
        
        ```python
        result = function_example("test", 5)
        print(result)  # True
        ```
    """
    if not param1:
        raise ValueError("param1은 비어있을 수 없습니다")
    
    return len(param1) > param2
```

### 테스트 가이드라인

#### 테스트 실행

```bash
# 모든 테스트 실행
pytest

# 특정 테스트 카테고리 실행
pytest -m unit
pytest -m integration
pytest -m browser

# 커버리지와 함께 실행
pytest --cov=pydoll_mcp --cov-report=html

# 성능 테스트 실행
pytest -m performance --benchmark-only
```

### 풀 리퀘스트 가이드라인

#### 제출 전 체크리스트

- [ ] 모든 테스트 통과
- [ ] 코드가 적절히 포맷팅됨
- [ ] 문서가 업데이트됨
- [ ] 변경 로그 업데이트 (해당하는 경우)
- [ ] 머지 충돌 없음

#### 풀 리퀘스트 템플릿

```markdown
## 설명

변경사항에 대한 간단한 설명.

## 변경 유형

- [ ] 버그 수정 (기존 기능을 손상시키지 않는 문제 해결)
- [ ] 새 기능 (기존 기능을 손상시키지 않는 기능 추가)
- [ ] 호환성 깨는 변경 (기존 기능이 예상대로 작동하지 않게 하는 수정 또는 기능)
- [ ] 문서 업데이트

## 관련 이슈

Fixes #123
Closes #456

## 변경 내용

- 기능 X 추가
- 버그 Y 수정
- 문서 Z 업데이트

## 테스트

- [ ] 단위 테스트 추가
- [ ] 통합 테스트 추가
- [ ] 수동 테스트 수행
- [ ] 기존 테스트 모두 통과

## 체크리스트

- [ ] 프로젝트의 코딩 표준을 따름
- [ ] 코드 자체 검토 수행
- [ ] 이해하기 어려운 부분에 주석 추가
- [ ] 문서에 해당 변경사항 반영
- [ ] 새로운 경고 생성하지 않음
- [ ] 수정 또는 기능이 작동함을 증명하는 테스트 추가
- [ ] 변경사항과 함께 새로운 테스트와 기존 단위 테스트가 로컬에서 통과
```

## 📚 문서 기여

### 문서 유형

- **API 문서**: 함수/클래스 독스트링
- **사용자 가이드**: 설치, 설정, 사용법
- **예제**: 코드 예제 및 튜토리얼
- **개발자 문서**: 아키텍처, 기여 가이드라인

### 문서 표준

- 명확하고 간결한 언어 사용
- 실용적인 예제 제공
- 에러 처리 포함
- 코드 변경사항과 문서 동기화 유지

### 문서 빌드

```bash
# 문서 종속성 설치
pip install -e ".[docs]"

# 로컬에서 문서 빌드
mkdocs serve

# http://localhost:8000 에서 확인
```

## 🧪 테스트 기여

### 테스트 추가

1. **테스트되지 않은 코드 식별**:
   ```bash
   pytest --cov=pydoll_mcp --cov-report=html
   open htmlcov/index.html
   ```

2. **포괄적인 테스트 작성**:
   - 정상 작동 테스트
   - 에러 조건 테스트
   - 엣지 케이스 테스트

3. **중요한 경로에 대한 성능 테스트 추가**

### 테스트 환경

```bash
# 테스트 환경 설정
export PYDOLL_TEST_MODE=true
export PYDOLL_HEADLESS=true

# 특정 테스트 유형 실행
pytest tests/unit/
pytest tests/integration/
pytest tests/browser/
```

## 🚀 릴리스 프로세스

### 버전 관리

[[Semantic Versioning](https://semver.org/)](https://semver.org/) 을 따릅니다:

- **MAJOR**: 호환성을 깨는 변경
- **MINOR**: 새 기능 (하위 호환)
- **PATCH**: 버그 수정 (하위 호환)

### 릴리스 체크리스트

- [ ] `pyproject.toml`에서 버전 업데이트
- [ ] `pydoll_mcp/__init__.py`에서 버전 업데이트
- [ ] `CHANGELOG.md` 업데이트
- [ ] 릴리스 노트 작성
- [ ] 릴리스 태그: `git tag v1.0.0`
- [ ] 태그 푸시: `git push --tags`

## 🤝 커뮤니티 가이드라인

### 행동 강령

포용적이고 환영하는 환경을 제공하기 위해 다음을 준수해주세요:

- **다른 관점과 경험을 존중**하세요
- **협력적이고** 다른 사람의 학습을 도와주세요
- **초심자에게 인내심**을 가져주세요
- **건설적인** 피드백과 비판을 해주세요

### 소통 채널

- **GitHub Issues**: 버그 리포트 및 기능 요청
- **GitHub Discussions**: 일반적인 질문 및 커뮤니티 채팅
- **Pull Requests**: 코드 리뷰 및 기술적 토론

### 인정

기여자들은 다음과 같이 인정받습니다:

- 프로젝트 README에 나열
- 릴리스 노트에 언급
- 중요한 기여에 대해 기여자 팀 초대

## 🛠️ 개발 도구

### 권장 도구

- **IDE**: VS Code, PyCharm 또는 유사한 도구
- **Git GUI**: GitKraken, SourceTree 또는 명령줄
- **터미널**: Windows Terminal, iTerm2 또는 유사한 도구
- **브라우저**: 디버깅을 위한 Chrome DevTools

### VS Code 설정

권장 확장 프로그램:

```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.black-formatter",
    "charliermarsh.ruff",
    "ms-python.mypy-type-checker",
    "ms-python.pylint",
    "ms-toolsai.jupyter"
  ]
}
```

### 환경 변수

```bash
# 개발 환경
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG
export PYDOLL_BROWSER_TYPE=chrome
export PYDOLL_HEADLESS=false
```

## 📋 문제 해결

### 일반적인 개발 문제

#### Import 에러
```bash
# 해결책: 편집 가능 모드로 설치
pip install -e .
```

#### 테스트 실패
```bash
# 해결책: 환경 확인
pytest tests/test_specific.py -v -s
```

#### 브라우저 문제
```bash
# 해결책: 브라우저 설치 확인
python -c "from pydoll.browser import Chrome; print('OK')"
```

### 도움 받기

1. **기존 문서 확인**
2. **GitHub 이슈 검색**
3. **GitHub Discussions에서 질문**
4. **상세한 이슈 생성**

## 🎉 감사합니다!

PyDoll MCP Server에 기여해주셔서 감사합니다! 여러분의 기여가 브라우저 자동화를 모든 사람에게 더 접근 가능하고 강력하게 만들어 줍니다.

### 라이선스

기여함으로써 귀하의 기여가 MIT 라이선스 하에 라이선스됨에 동의하는 것입니다.

---

**행복한 기여를! 🚀**

더 많은 정보는 [[GitHub 저장소](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp) 를 방문해주세요.