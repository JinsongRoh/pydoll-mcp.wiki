<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌐 브라우저 관리</h1>
<p>PyDoll MCP Server는 강력한 브라우저 관리 기능을 제공하여 Chrome과 Edge 브라우저를 완전히 제어할 수 있습니다. 이 가이드에서는 브라우저 인스턴스를 생성, 관리, 모니터링하는 방법을 설명합니다.</p>
<h2>📋 개요</h2>
<p>PyDoll MCP Server의 브라우저 관리 시스템은 다음과 같은 핵심 기능을 제공합니다:</p>
<ul>
<li><strong>브라우저 라이프사이클 관리</strong>: 브라우저 인스턴스의 생성, 시작, 중지</li>
<li><strong>탭 관리</strong>: 새 탭 생성, 닫기, 활성 탭 전환</li>
<li><strong>리소스 모니터링</strong>: 성능 통계 및 상태 모니터링</li>
<li><strong>자동 정리</strong>: 유휴 브라우저 자동 정리 및 리소스 최적화</li>
</ul>
<h2>🚀 브라우저 시작하기</h2>
<h3>기본 브라우저 시작</h3>
<p>가장 간단한 방법으로 Chrome 브라우저를 시작할 수 있습니다:</p>
<pre><code>브라우저를 시작해주세요
</code></pre>
<h3>고급 설정으로 브라우저 시작</h3>
<p>다양한 옵션을 설정하여 브라우저를 시작할 수 있습니다:</p>
<pre><code>헤드리스 모드로 Chrome 브라우저를 시작하고, 
창 크기는 1280x720으로 설정해주세요
</code></pre>
<h4>사용 가능한 브라우저 옵션:</h4>

옵션 | 타입 | 기본값 | 설명
-- | -- | -- | --
browser_type | string | "chrome" | 브라우저 타입 ("chrome" 또는 "edge")
headless | boolean | false | 헤드리스 모드 실행
window_width | integer | 1920 | 브라우저 창 너비 (픽셀)
window_height | integer | 1080 | 브라우저 창 높이 (픽셀)
stealth_mode | boolean | true | 탐지 회피 모드 활성화
proxy_server | string | - | 프록시 서버 (host:port 형식)
user_agent | string | - | 사용자 정의 User Agent
disable_images | boolean | false | 이미지 로딩 비활성화
block_ads | boolean | true | 광고 차단
custom_args | array | - | 추가 브라우저 인수


<h3>예시 시나리오</h3>
<p><strong>고성능 스크래핑용 브라우저:</strong></p>
<pre><code>이미지 로딩을 비활성화하고 광고 차단을 활성화한 헤드리스 Chrome 브라우저를 시작해주세요
</code></pre>
<p><strong>개발/테스트용 브라우저:</strong></p>
<pre><code>스텔스 모드를 비활성화하고 창 크기를 800x600으로 설정한 Edge 브라우저를 시작해주세요
</code></pre>
<h2>🗂️ 탭 관리</h2>
<h3>새 탭 생성</h3>
<p>브라우저에서 새 탭을 생성할 수 있습니다:</p>
<pre><code>새 탭을 만들어주세요
</code></pre>
<p>특정 URL로 즉시 이동하는 탭 생성:</p>
<pre><code>https://example.com으로 이동하는 새 탭을 만들어주세요
</code></pre>
<h3>탭 목록 확인</h3>
<p>현재 열린 모든 탭을 확인할 수 있습니다:</p>
<pre><code>현재 열린 탭 목록을 보여주세요
</code></pre>
<h3>활성 탭 전환</h3>
<p>특정 탭으로 전환할 수 있습니다:</p>
<pre><code>tab_123으로 전환해주세요
</code></pre>
<h3>탭 닫기</h3>
<p>불필요한 탭을 닫을 수 있습니다:</p>
<pre><code>tab_123을 닫아주세요
</code></pre>
<h2>📊 브라우저 상태 모니터링</h2>
<h3>브라우저 목록 확인</h3>
<p>실행 중인 모든 브라우저를 확인할 수 있습니다:</p>
<pre><code>현재 실행 중인 브라우저 목록을 보여주세요
</code></pre>
<p>반환되는 정보:</p>
<ul>
<li>브라우저 ID</li>
<li>브라우저 타입 (Chrome/Edge)</li>
<li>생성 시간 및 가동 시간</li>
<li>유휴 시간</li>
<li>열린 탭 수</li>
<li>성능 통계</li>
</ul>
<h3>특정 브라우저 상태 확인</h3>
<p>특정 브라우저의 상세 상태를 확인할 수 있습니다:</p>
<pre><code>browser_abc123의 상태를 확인해주세요
</code></pre>
<h2>🛑 브라우저 종료</h2>
<h3>일반 종료</h3>
<p>브라우저를 안전하게 종료할 수 있습니다:</p>
<pre><code>browser_abc123을 종료해주세요
</code></pre>
<h3>강제 종료</h3>
<p>열린 탭이 있어도 강제로 종료할 수 있습니다:</p>
<pre><code>browser_abc123을 강제로 종료해주세요
</code></pre>
<h2>⚙️ 환경 변수 설정</h2>
<p>PyDoll MCP Server는 다음 환경 변수를 통해 브라우저 동작을 제어할 수 있습니다:</p>
<h3>기본 설정</h3>
<pre><code class="language-bash"># 기본 브라우저 타입
PYDOLL_BROWSER_TYPE=chrome

# 최대 동시 실행 브라우저 수
PYDOLL_MAX_BROWSERS=3

# 브라우저당 최대 탭 수
PYDOLL_MAX_TABS_PER_BROWSER=10

# 유휴 브라우저 정리 주기 (초)
PYDOLL_CLEANUP_INTERVAL=300

# 유휴 타임아웃 (초)
PYDOLL_IDLE_TIMEOUT=1800
</code></pre>
<h3>브라우저 옵션</h3>
<pre><code class="language-bash"># 헤드리스 모드
PYDOLL_HEADLESS=false

# 창 크기
PYDOLL_WINDOW_WIDTH=1920
PYDOLL_WINDOW_HEIGHT=1080

# 스텔스 모드
PYDOLL_STEALTH_MODE=true

# 이미지 비활성화
PYDOLL_DISABLE_IMAGES=false

# 프록시 서버
PYDOLL_PROXY_SERVER=127.0.0.1:8080

# 사용자 정의 User Agent
PYDOLL_USER_AGENT="Custom User Agent"
</code></pre>
<h2>🔧 고급 기능</h2>
<h3>자동 리소스 정리</h3>
<p>PyDoll MCP Server는 다음과 같은 자동 정리 기능을 제공합니다:</p>
<ul>
<li><strong>유휴 브라우저 정리</strong>: 30분 이상 사용하지 않은 브라우저 자동 종료</li>
<li><strong>주기적 정리</strong>: 5분마다 유휴 리소스 검사 및 정리</li>
<li><strong>메모리 최적화</strong>: 브라우저 인스턴스 제한을 통한 메모리 사용량 제어</li>
</ul>
<h3>성능 모니터링</h3>
<p>각 브라우저 인스턴스는 다음 통계를 추적합니다:</p>
<ul>
<li>생성된 총 탭 수</li>
<li>총 네비게이션 수</li>
<li>총 스크린샷 수</li>
<li>실행된 총 스크립트 수</li>
<li>가동 시간 및 유휴 시간</li>
</ul>
<h3>오류 처리</h3>
<p>브라우저 관리 중 발생할 수 있는 오류들:</p>
<ul>
<li><strong>최대 브라우저 수 초과</strong>: <code>Maximum number of browsers (3) reached</code></li>
<li><strong>최대 탭 수 초과</strong>: <code>Maximum tabs per browser (10) reached</code></li>
<li><strong>브라우저 인스턴스 없음</strong>: <code>Browser instance {id} not found</code></li>
<li><strong>PyDoll 라이브러리 없음</strong>: <code>PyDoll library not available</code></li>
</ul>
<h2>💡 사용 팁</h2>
<h3>1. 효율적인 리소스 사용</h3>
<pre><code># 스크래핑용 최적화 브라우저
이미지 로딩을 비활성화하고 헤드리스 모드로 Chrome 브라우저를 시작해주세요

# 작업 완료 후 정리
작업이 완료되면 브라우저를 종료해주세요
</code></pre>
<h3>2. 멀티 브라우저 워크플로우</h3>
<pre><code># 여러 브라우저로 동시 작업
Chrome 브라우저 하나와 Edge 브라우저 하나를 시작해주세요

# 브라우저별 작업 분리
Chrome에서는 사이트 A를, Edge에서는 사이트 B를 처리하겠습니다
</code></pre>
<h3>3. 디버깅 및 모니터링</h3>
<pre><code># 정기적인 상태 확인
현재 실행 중인 모든 브라우저의 상태를 확인해주세요

# 성능 통계 확인
각 브라우저의 성능 통계를 포함해서 목록을 보여주세요
</code></pre>
<h2>🚨 주의사항</h2>
<ol>
<li><strong>리소스 제한</strong>: 기본적으로 최대 3개의 브라우저와 브라우저당 10개의 탭으로 제한됩니다</li>
<li><strong>자동 정리</strong>: 30분 이상 사용하지 않은 브라우저는 자동으로 종료됩니다</li>
<li><strong>메모리 사용량</strong>: 많은 탭을 열어둘 경우 시스템 메모리 사용량이 증가할 수 있습니다</li>
<li><strong>PyDoll 의존성</strong>: PyDoll 라이브러리가 설치되어 있어야 브라우저 기능을 사용할 수 있습니다</li>
</ol>
<h2>📚 관련 문서</h2>
<ul>
<li><a href="https://claude.ai/chat/Navigation-Guide">네비게이션 가이드</a> - 페이지 이동 및 로딩 관리</li>
<li><a href="https://claude.ai/chat/Element-Interaction">요소 조작 가이드</a> - 웹 요소 찾기 및 조작</li>
<li><a href="https://claude.ai/chat/Screenshot-Guide">스크린샷 가이드</a> - 화면 캡처 및 저장</li>
<li><a href="https://claude.ai/chat/Advanced-Automation">고급 자동화 가이드</a> - 복잡한 자동화 시나리오</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🌐 브라우저 관리

PyDoll MCP Server는 강력한 브라우저 관리 기능을 제공하여 Chrome과 Edge 브라우저를 완전히 제어할 수 있습니다. 이 가이드에서는 브라우저 인스턴스를 생성, 관리, 모니터링하는 방법을 설명합니다.

## 📋 개요

PyDoll MCP Server의 브라우저 관리 시스템은 다음과 같은 핵심 기능을 제공합니다:

- **브라우저 라이프사이클 관리**: 브라우저 인스턴스의 생성, 시작, 중지
- **탭 관리**: 새 탭 생성, 닫기, 활성 탭 전환
- **리소스 모니터링**: 성능 통계 및 상태 모니터링
- **자동 정리**: 유휴 브라우저 자동 정리 및 리소스 최적화

## 🚀 브라우저 시작하기

### 기본 브라우저 시작

가장 간단한 방법으로 Chrome 브라우저를 시작할 수 있습니다:

```
브라우저를 시작해주세요
```

### 고급 설정으로 브라우저 시작

다양한 옵션을 설정하여 브라우저를 시작할 수 있습니다:

```
헤드리스 모드로 Chrome 브라우저를 시작하고, 
창 크기는 1280x720으로 설정해주세요
```

#### 사용 가능한 브라우저 옵션:

| 옵션 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `browser_type` | string | "chrome" | 브라우저 타입 ("chrome" 또는 "edge") |
| `headless` | boolean | false | 헤드리스 모드 실행 |
| `window_width` | integer | 1920 | 브라우저 창 너비 (픽셀) |
| `window_height` | integer | 1080 | 브라우저 창 높이 (픽셀) |
| `stealth_mode` | boolean | true | 탐지 회피 모드 활성화 |
| `proxy_server` | string | - | 프록시 서버 (host:port 형식) |
| `user_agent` | string | - | 사용자 정의 User Agent |
| `disable_images` | boolean | false | 이미지 로딩 비활성화 |
| `block_ads` | boolean | true | 광고 차단 |
| `custom_args` | array | - | 추가 브라우저 인수 |

### 예시 시나리오

**고성능 스크래핑용 브라우저:**
```
이미지 로딩을 비활성화하고 광고 차단을 활성화한 헤드리스 Chrome 브라우저를 시작해주세요
```

**개발/테스트용 브라우저:**
```
스텔스 모드를 비활성화하고 창 크기를 800x600으로 설정한 Edge 브라우저를 시작해주세요
```

## 🗂️ 탭 관리

### 새 탭 생성

브라우저에서 새 탭을 생성할 수 있습니다:

```
새 탭을 만들어주세요
```

특정 URL로 즉시 이동하는 탭 생성:
```
https://example.com으로 이동하는 새 탭을 만들어주세요
```

### 탭 목록 확인

현재 열린 모든 탭을 확인할 수 있습니다:

```
현재 열린 탭 목록을 보여주세요
```

### 활성 탭 전환

특정 탭으로 전환할 수 있습니다:

```
tab_123으로 전환해주세요
```

### 탭 닫기

불필요한 탭을 닫을 수 있습니다:

```
tab_123을 닫아주세요
```

## 📊 브라우저 상태 모니터링

### 브라우저 목록 확인

실행 중인 모든 브라우저를 확인할 수 있습니다:

```
현재 실행 중인 브라우저 목록을 보여주세요
```

반환되는 정보:
- 브라우저 ID
- 브라우저 타입 (Chrome/Edge)
- 생성 시간 및 가동 시간
- 유휴 시간
- 열린 탭 수
- 성능 통계

### 특정 브라우저 상태 확인

특정 브라우저의 상세 상태를 확인할 수 있습니다:

```
browser_abc123의 상태를 확인해주세요
```

## 🛑 브라우저 종료

### 일반 종료

브라우저를 안전하게 종료할 수 있습니다:

```
browser_abc123을 종료해주세요
```

### 강제 종료

열린 탭이 있어도 강제로 종료할 수 있습니다:

```
browser_abc123을 강제로 종료해주세요
```

## ⚙️ 환경 변수 설정

PyDoll MCP Server는 다음 환경 변수를 통해 브라우저 동작을 제어할 수 있습니다:

### 기본 설정

```bash
# 기본 브라우저 타입
PYDOLL_BROWSER_TYPE=chrome

# 최대 동시 실행 브라우저 수
PYDOLL_MAX_BROWSERS=3

# 브라우저당 최대 탭 수
PYDOLL_MAX_TABS_PER_BROWSER=10

# 유휴 브라우저 정리 주기 (초)
PYDOLL_CLEANUP_INTERVAL=300

# 유휴 타임아웃 (초)
PYDOLL_IDLE_TIMEOUT=1800
```

### 브라우저 옵션

```bash
# 헤드리스 모드
PYDOLL_HEADLESS=false

# 창 크기
PYDOLL_WINDOW_WIDTH=1920
PYDOLL_WINDOW_HEIGHT=1080

# 스텔스 모드
PYDOLL_STEALTH_MODE=true

# 이미지 비활성화
PYDOLL_DISABLE_IMAGES=false

# 프록시 서버
PYDOLL_PROXY_SERVER=127.0.0.1:8080

# 사용자 정의 User Agent
PYDOLL_USER_AGENT="Custom User Agent"
```

## 🔧 고급 기능

### 자동 리소스 정리

PyDoll MCP Server는 다음과 같은 자동 정리 기능을 제공합니다:

- **유휴 브라우저 정리**: 30분 이상 사용하지 않은 브라우저 자동 종료
- **주기적 정리**: 5분마다 유휴 리소스 검사 및 정리
- **메모리 최적화**: 브라우저 인스턴스 제한을 통한 메모리 사용량 제어

### 성능 모니터링

각 브라우저 인스턴스는 다음 통계를 추적합니다:

- 생성된 총 탭 수
- 총 네비게이션 수
- 총 스크린샷 수
- 실행된 총 스크립트 수
- 가동 시간 및 유휴 시간

### 오류 처리

브라우저 관리 중 발생할 수 있는 오류들:

- **최대 브라우저 수 초과**: `Maximum number of browsers (3) reached`
- **최대 탭 수 초과**: `Maximum tabs per browser (10) reached`
- **브라우저 인스턴스 없음**: `Browser instance {id} not found`
- **PyDoll 라이브러리 없음**: `PyDoll library not available`

## 💡 사용 팁

### 1. 효율적인 리소스 사용

```
# 스크래핑용 최적화 브라우저
이미지 로딩을 비활성화하고 헤드리스 모드로 Chrome 브라우저를 시작해주세요

# 작업 완료 후 정리
작업이 완료되면 브라우저를 종료해주세요
```

### 2. 멀티 브라우저 워크플로우

```
# 여러 브라우저로 동시 작업
Chrome 브라우저 하나와 Edge 브라우저 하나를 시작해주세요

# 브라우저별 작업 분리
Chrome에서는 사이트 A를, Edge에서는 사이트 B를 처리하겠습니다
```

### 3. 디버깅 및 모니터링

```
# 정기적인 상태 확인
현재 실행 중인 모든 브라우저의 상태를 확인해주세요

# 성능 통계 확인
각 브라우저의 성능 통계를 포함해서 목록을 보여주세요
```

## 🚨 주의사항

1. **리소스 제한**: 기본적으로 최대 3개의 브라우저와 브라우저당 10개의 탭으로 제한됩니다
2. **자동 정리**: 30분 이상 사용하지 않은 브라우저는 자동으로 종료됩니다
3. **메모리 사용량**: 많은 탭을 열어둘 경우 시스템 메모리 사용량이 증가할 수 있습니다
4. **PyDoll 의존성**: PyDoll 라이브러리가 설치되어 있어야 브라우저 기능을 사용할 수 있습니다

## 📚 관련 문서

- [[네비게이션 가이드](https://claude.ai/chat/Navigation-Guide)](Navigation-Guide) - 페이지 이동 및 로딩 관리
- [[요소 조작 가이드](https://claude.ai/chat/Element-Interaction)](Element-Interaction) - 웹 요소 찾기 및 조작
- [[스크린샷 가이드](https://claude.ai/chat/Screenshot-Guide)](Screenshot-Guide) - 화면 캡처 및 저장
- [[고급 자동화 가이드](https://claude.ai/chat/Advanced-Automation)](Advanced-Automation) - 복잡한 자동화 시나리오