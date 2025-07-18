# 🧩 API 참조 - 개발자용 API 문서

PyDoll MCP Server v1.1.3의 완전한 API 참조 문서입니다. 총 **77개의 도구**가 **6개 카테고리**로 구성되어 있습니다.

## 📋 목차

- [[🌐 브라우저 관리 (8개)](https://github.com/JinsongRoh/pydoll-mcp/wiki/API-Reference#-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EA%B4%80%EB%A6%AC-8%EA%B0%9C)](#-브라우저-관리-8개)
- [[🧭 네비게이션 및 페이지 제어 (10개)](https://github.com/JinsongRoh/pydoll-mcp/wiki/API-Reference#-%EB%84%A4%EB%B9%84%EA%B2%8C%EC%9D%B4%EC%85%98-%EB%B0%8F-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A0%9C%EC%96%B4-10%EA%B0%9C)](#-네비게이션-및-페이지-제어-10개)
- [[🎯 엘리먼트 찾기 및 상호작용 (15개)](https://github.com/JinsongRoh/pydoll-mcp/wiki/API-Reference#-%EC%97%98%EB%A6%AC%EB%A8%BC%ED%8A%B8-%EC%B0%BE%EA%B8%B0-%EB%B0%8F-%EC%83%81%ED%98%B8%EC%9E%91%EC%9A%A9-15%EA%B0%9C)](#-엘리먼트-찾기-및-상호작용-15개)
- [[📸 스크린샷 및 미디어 (6개)](https://github.com/JinsongRoh/pydoll-mcp/wiki/API-Reference#-%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7-%EB%B0%8F-%EB%AF%B8%EB%94%94%EC%96%B4-6%EA%B0%9C)](#-스크린샷-및-미디어-6개)
- [[⚡ JavaScript 및 고급 스크립팅 (8개)](https://github.com/JinsongRoh/pydoll-mcp/wiki/API-Reference#-javascript-%EB%B0%8F-%EA%B3%A0%EA%B8%89-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8C%85-8%EA%B0%9C)](#-javascript-및-고급-스크립팅-8개)
- [[🔧 고급 도구 (30개)](https://github.com/JinsongRoh/pydoll-mcp/wiki/API-Reference#-%EA%B3%A0%EA%B8%89-%EB%8F%84%EA%B5%AC-30%EA%B0%9C)](#-고급-도구-30개)

---

## 🌐 브라우저 관리 (8개)

브라우저 생명주기 및 탭 관리를 위한 핵심 도구입니다.

### `start_browser`
새로운 브라우저 인스턴스를 시작합니다.

**매개변수:**
- `browser_type` (string, default: "chrome"): 브라우저 타입 ("chrome", "edge")
- `headless` (boolean, default: false): 헤드리스 모드 실행
- `window_width` (integer, default: 1920): 브라우저 창 너비 (100-7680px)
- `window_height` (integer, default: 1080): 브라우저 창 높이 (100-4320px)
- `stealth_mode` (boolean, default: true): 스텔스 모드 활성화
- `proxy_server` (string): 프록시 서버 (host:port 형식)
- `user_agent` (string): 사용자 정의 User Agent
- `disable_images` (boolean, default: false): 이미지 로딩 비활성화
- `block_ads` (boolean, default: true): 광고 차단
- `custom_args` (array): 추가 브라우저 명령행 인수

**반환값:**
```json
{
  "success": true,
  "message": "Browser started successfully",
  "data": {
    "browser_id": "browser_uuid",
    "browser_type": "chrome",
    "configuration": {...}
  }
}
```

### `stop_browser`
브라우저 인스턴스를 중지하고 리소스를 정리합니다.

**매개변수:**
- `browser_id` (string, required): 중지할 브라우저 인스턴스 ID
- `force` (boolean, default: false): 열린 탭이 있어도 강제 중지

### `list_browsers`
모든 활성 브라우저 인스턴스와 상태를 나열합니다.

**매개변수:**
- `include_stats` (boolean, default: true): 성능 통계 포함

### `get_browser_status`
특정 브라우저의 상세 상태 정보를 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID

### `new_tab`
브라우저 인스턴스에 새 탭을 생성합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `url` (string): 즉시 이동할 URL (선택사항)
- `background` (boolean, default: false): 백그라운드에서 열기

### `close_tab`
브라우저의 특정 탭을 닫습니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string, required): 닫을 탭 ID

### `list_tabs`
브라우저 인스턴스의 모든 탭을 나열합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `include_content` (boolean, default: false): 페이지 콘텐츠 정보 포함

### `set_active_tab`
브라우저의 특정 탭으로 전환합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string, required): 활성화할 탭 ID

---

## 🧭 네비게이션 및 페이지 제어 (10개)

페이지 이동과 URL 관리를 위한 도구입니다.

### `navigate_to`
브라우저 탭에서 특정 URL로 이동합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `url` (string, required): 이동할 URL
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `wait_for_load` (boolean, default: true): 페이지 로딩 완료 대기
- `timeout` (integer, default: 30): 네비게이션 타임아웃 (초)
- `referrer` (string): 리퍼러 URL

### `refresh_page`
현재 페이지를 새로고침합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `ignore_cache` (boolean, default: false): 캐시 무시하고 강제 새로고침
- `wait_for_load` (boolean, default: true): 페이지 리로드 대기

### `go_back`
브라우저 히스토리에서 뒤로 이동합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `steps` (integer, default: 1): 뒤로 갈 단계 수 (1-10)

### `go_forward`
브라우저 히스토리에서 앞으로 이동합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `steps` (integer, default: 1): 앞으로 갈 단계 수 (1-10)

### `get_current_url`
브라우저 탭의 현재 URL을 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)

### `get_page_title`
현재 페이지의 제목을 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)

### `get_page_source`
현재 페이지의 HTML 소스 코드를 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `include_resources` (boolean, default: false): 페이지 리소스 정보 포함

### `wait_for_page_load`
페이지가 완전히 로드될 때까지 대기합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `condition` (string, default: "load"): 로드 조건 ("domcontentloaded", "load", "networkidle", "custom")
- `timeout` (integer, default: 30): 대기 타임아웃 (초, 1-300)
- `custom_condition` (string): 사용자 정의 JavaScript 조건 (condition="custom"일 때)

### `get_page_info`
현재 페이지에 대한 종합적인 정보를 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `include_meta` (boolean, default: true): 메타 태그 정보 포함
- `include_links` (boolean, default: false): 페이지 내 모든 링크 포함
- `include_forms` (boolean, default: false): 폼 정보 포함

### `set_viewport_size`
브라우저 탭의 뷰포트 크기를 설정합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `width` (integer, required): 뷰포트 너비 (100-7680px)
- `height` (integer, required): 뷰포트 높이 (100-4320px)
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `device_scale_factor` (number, default: 1): 고해상도 디스플레이용 배율 (0.1-5)

---

## 🎯 엘리먼트 찾기 및 상호작용 (15개)

웹 요소를 찾고 상호작용하기 위한 혁신적인 도구들입니다.

### `find_element`
자연어 속성이나 전통적인 선택자를 사용하여 웹 요소를 찾습니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)

**자연어 속성 선택자:**
- `id` (string): 요소 ID 속성
- `class_name` (string): CSS 클래스명
- `tag_name` (string): HTML 태그명 (div, button, input 등)
- `text` (string): 요소 텍스트 콘텐츠
- `name` (string): 요소 name 속성
- `value` (string): 요소 value 속성
- `placeholder` (string): 입력 필드 placeholder 텍스트
- `type` (string): 요소 type 속성 (입력 필드용)
- `aria_label` (string): aria-label 속성
- `aria_role` (string): aria-role 속성
- `data_testid` (string): data-testid 속성
- `data_id` (string): data-id 속성

**전통적인 선택자:**
- `css_selector` (string): CSS 선택자 문자열
- `xpath` (string): XPath 표현식

**옵션:**
- `timeout` (integer, default: 10): 요소 검색 타임아웃 (1-300초)
- `wait_for_visible` (boolean, default: true): 요소가 보일 때까지 대기
- `find_all` (boolean, default: false): 일치하는 모든 요소 찾기

### `click_element`
인간과 같은 동작으로 웹 요소를 클릭합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자 (find_element와 동일한 매개변수)
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `click_type` (string, default: "left"): 클릭 타입 ("left", "right", "double", "middle")
- `human_like` (boolean, default: true): 자연스러운 타이밍의 인간적 클릭 동작
- `scroll_to_element` (boolean, default: true): 클릭 전 요소로 스크롤
- `force` (boolean, default: false): 클릭 불가능한 요소도 강제 클릭
- `offset_x` (integer): 요소 중심에서 X축 오프셋
- `offset_y` (integer): 요소 중심에서 Y축 오프셋

### `type_text`
현실적인 인간 타이핑으로 입력 요소에 텍스트를 입력합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `text` (string, required): 입력할 텍스트
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `clear_first` (boolean, default: true): 입력 전 기존 텍스트 지우기
- `human_like` (boolean, default: true): 자연스러운 지연과 가끔 실수를 포함한 인간적 타이핑
- `typing_speed` (string, default: "normal"): 타이핑 속도 시뮬레이션 ("slow", "normal", "fast", "instant")

### `get_element_text`
요소의 텍스트 콘텐츠를 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `include_children` (boolean, default: true): 하위 요소의 텍스트 포함
- `normalize_whitespace` (boolean, default: true): 추출된 텍스트의 공백 정규화

### `get_element_attribute`
요소에서 속성 값을 가져옵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `attribute_name` (string): 가져올 속성명
- `all_attributes` (boolean, default: false): true일 경우 모든 속성 반환 (attribute_name 무시)

### `hover_element`
요소 위에 마우스를 올려 호버 효과를 발생시킵니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `duration` (number, default: 1): 호버 지속 시간 (초, 0.1-10)

### `scroll_to_element`
요소가 보이도록 스크롤합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `behavior` (string, default: "smooth"): 스크롤 동작 ("auto", "smooth", "instant")
- `block` (string, default: "center"): 수직 정렬 ("start", "center", "end", "nearest")
- `inline` (string, default: "nearest"): 수평 정렬 ("start", "center", "end", "nearest")

### `wait_for_element`
요소가 나타나거나 특정 조건을 만족할 때까지 대기합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `condition` (string, default: "visible"): 대기 조건 ("visible", "hidden", "enabled", "disabled", "attached", "detached")
- `timeout` (integer, default: 30): 대기 타임아웃 (1-300초)
- `check_interval` (number, default: 0.5): 체크 간격 (0.1-5초)

### `select_option`
드롭다운이나 select 요소에서 옵션을 선택합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): select 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `option_value` (string): 선택할 옵션 값
- `option_text` (string): 선택할 옵션 텍스트 (값 대신 사용)
- `option_index` (integer): 선택할 옵션 인덱스 (값/텍스트 대신 사용)
- `multiple` (boolean, default: false): 다중 선택 허용

### `drag_and_drop`
요소 간 드래그 앤 드롭 작업을 수행합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `source_selector` (object, required): 소스 요소 선택자
- `target_selector` (object, required): 타겟 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `drag_duration` (number, default: 1): 드래그 작업 지속 시간 (0.1-10초)
- `steps` (integer, default: 10): 드래그 동작의 단계 수 (1-100)

### `check_element_visibility`
요소가 보이고 상호작용 가능한지 확인합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `check_interactable` (boolean, default: true): 요소가 클릭/상호작용 가능한지도 확인
- `check_in_viewport` (boolean, default: false): 요소가 뷰포트 내에 있는지 확인

### `upload_file`
파일 입력 요소에 파일을 업로드합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 파일 입력 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `file_path` (string): 업로드할 파일 경로
- `multiple_files` (array): 다중 파일 업로드용 파일 경로 배열

### `press_key`
요소나 페이지에서 키보드 키를 누릅니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `key` (string, required): 누를 키 (예: 'Enter', 'Tab', 'Escape', 'F1')
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `element_selector` (object): 키를 누르기 전 포커스할 요소 (선택사항)
- `key_sequence` (string): 키 시퀀스 (단일 키 대신 사용)
- `modifiers` (array): 함께 누를 수식키 배열 (["Shift", "Control", "Alt", "Meta"])

### `double_click_element`
요소를 더블클릭합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `scroll_to_element` (boolean, default: true): 더블클릭 전 요소로 스크롤

---

## 📸 스크린샷 및 미디어 (6개)

스크린샷 캡처와 미디어 생성을 위한 도구입니다.

### `take_screenshot`
현재 페이지나 뷰포트의 스크린샷을 촬영합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `full_page` (boolean, default: false): 전체 페이지 콘텐츠 캡처
- `viewport_only` (boolean, default: true): 현재 뷰포트만 캡처
- `format` (string, default: "png"): 이미지 형식 ("png", "jpeg", "jpg")
- `quality` (integer): JPEG 품질 (1-100, JPEG 형식에만 해당)
- `clip_area` (object): 캡처할 특정 영역 (x, y, width, height)
- `hide_scrollbars` (boolean, default: true): 스크린샷에서 스크롤바 숨기기
- `file_name` (string): 저장된 스크린샷의 사용자 정의 파일명
- `save_to_file` (boolean, default: true): 파일로 스크린샷 저장
- `return_base64` (boolean, default: false): base64 인코딩된 문자열로 스크린샷 반환

### `take_element_screenshot`
특정 요소의 스크린샷을 촬영합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `element_selector` (object, required): 요소 선택자
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `format` (string, default: "png"): 이미지 형식 ("png", "jpeg", "jpg")
- `quality` (integer): JPEG 품질 (1-100, JPEG 형식에만 해당)
- `padding` (integer, default: 0): 요소 주변 추가 패딩 (0-100px)
- `scroll_into_view` (boolean, default: true): 캡처 전 요소를 뷰로 스크롤
- `file_name` (string): 저장된 스크린샷의 사용자 정의 파일명
- `save_to_file` (boolean, default: true): 파일로 스크린샷 저장
- `return_base64` (boolean, default: false): base64 인코딩된 문자열로 스크린샷 반환

### `generate_pdf`
현재 페이지의 PDF를 생성합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `format` (string, default: "A4"): 페이지 형식 ("A4", "A3", "A5", "Letter", "Legal", "Tabloid")
- `orientation` (string, default: "portrait"): 페이지 방향 ("portrait", "landscape")
- `include_background` (boolean, default: true): 배경 그래픽 포함
- `print_media` (boolean, default: false): 인쇄 미디어 CSS 사용
- `scale` (number, default: 1): PDF 생성용 배율 (0.1-2)
- `margins` (object): 페이지 여백 (top, bottom, left, right)
- `display_header_footer` (boolean, default: false): 헤더 및 푸터 표시
- `header_template` (string): 페이지 헤더용 HTML 템플릿
- `footer_template` (string): 페이지 푸터용 HTML 템플릿
- `file_name` (string): PDF용 사용자 정의 파일명 (확장자 제외)

### `save_page_content`
리소스를 포함한 완전한 페이지 콘텐츠를 저장합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `format` (string, default: "html"): 출력 형식 ("html", "mhtml", "pdf")
- `include_resources` (boolean, default: true): CSS, JS, 이미지 리소스 포함
- `inline_resources` (boolean, default: false): 리소스를 HTML 파일에 인라인화
- `file_name` (string): 사용자 정의 파일명 (확장자 제외)

### `capture_video`
브라우저 상호작용의 비디오를 녹화합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `action` (string, required): 녹화 작업 ("start", "stop", "pause", "resume")
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `format` (string, default: "webm"): 비디오 형식 ("webm", "mp4")
- `quality` (string, default: "medium"): 비디오 품질 ("low", "medium", "high", "ultra")
- `frame_rate` (integer, default: 30): 프레임 레이트 (10-60 FPS)
- `duration_limit` (integer): 최대 녹화 시간 (초)
- `file_name` (string): 비디오용 사용자 정의 파일명

### `extract_images`
현재 페이지에서 모든 이미지를 추출합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `download_images` (boolean, default: false): 이미지를 로컬 파일로 다운로드
- `formats` (array): 포함할 이미지 형식 (["jpg", "jpeg", "png", "gif", "webp", "svg"])
- `min_width` (integer, default: 0): 포함할 최소 이미지 너비
- `min_height` (integer, default: 0): 포함할 최소 이미지 높이
- `include_background_images` (boolean, default: true): CSS 배경 이미지 포함

---

## ⚡ JavaScript 및 고급 스크립팅 (8개)

브라우저 컨텍스트에서 JavaScript 실행과 고급 스크립팅을 위한 도구입니다.

### `execute_javascript`
브라우저 컨텍스트에서 JavaScript 코드를 실행합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `script` (string, required): 실행할 JavaScript 코드
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `context` (string, default: "page"): 실행 컨텍스트 ("page", "isolated")
- `timeout` (integer, default: 30): 실행 타임아웃 (1-300초)
- `wait_for_execution` (boolean, default: true): 스크립트 실행 완료 대기
- `return_result` (boolean, default: true): 스크립트 실행 결과 반환

### `execute_automation_script`
사전 정의된 자동화 스크립트를 실행합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `script_name` (string, required): 사전 정의된 자동화 스크립트명
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `parameters` (object): 자동화 스크립트에 전달할 매개변수
- `step_by_step` (boolean, default: false): 확인과 함께 단계별 자동화 실행
- `wait_for_completion` (boolean, default: true): 자동화 완료 대기

### `inject_script_library`
페이지에 JavaScript 라이브러리를 주입합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `library` (string, required): 주입할 JavaScript 라이브러리 ("jquery", "lodash", "axios", "moment", "custom")
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `version` (string): 라이브러리의 특정 버전 (선택사항)
- `custom_url` (string): 사용자 정의 라이브러리 주입용 URL (library="custom"일 때 필요)
- `wait_for_load` (boolean, default: true): 라이브러리가 완전히 로드될 때까지 대기

### `create_data_extractor`
사용자 정의 데이터 추출 스크립트를 생성하고 실행합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `extraction_rules` (array, required): 데이터 추출 규칙 배열
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `output_format` (string, default: "json"): 추출된 데이터의 출력 형식 ("json", "csv", "xml")
- `save_to_file` (boolean, default: false): 추출된 데이터를 파일로 저장
- `file_name` (string): 저장된 데이터용 사용자 정의 파일명

### `automate_form_filling`
제공된 데이터로 폼 작성을 자동화합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `form_data` (object, required): 키가 필드 선택자인 폼 데이터
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `form_selector` (string): 폼 요소의 CSS 선택자
- `clear_before_fill` (boolean, default: true): 작성 전 기존 값 지우기
- `submit_form` (boolean, default: false): 작성 후 자동으로 폼 제출
- `wait_between_fields` (integer, default: 100): 필드 작성 간 대기 시간 (0-5000ms)
- `validate_fields` (boolean, default: true): 필드가 올바르게 작성되었는지 검증

### `monitor_page_changes`
DOM 변경사항을 모니터링하고 콜백을 트리거합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `monitor_type` (string, required): 모니터링할 변경사항 타입 ("dom_changes", "element_changes", "text_changes", "attribute_changes")
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `target_selector` (string): 모니터링할 요소의 CSS 선택자
- `callback_script` (string): 변경사항 감지 시 실행할 JavaScript 코드
- `max_duration` (integer, default: 60): 최대 모니터링 시간 (1-3600초)
- `debounce_delay` (integer, default: 500): 변경사항 감지용 디바운스 지연 (0-5000ms)

### `execute_script_sequence`
조건부 로직과 함께 스크립트 시퀀스를 실행합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `script_sequence` (array, required): 실행할 스크립트 시퀀스
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `stop_on_first_error` (boolean, default: true): 첫 번째 오류에서 실행 중지
- `return_all_results` (boolean, default: true): 실행된 모든 스크립트의 결과 반환

### `create_custom_function`
사용자 정의 JavaScript 함수를 생성하고 등록합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `function_name` (string, required): 사용자 정의 함수명
- `function_code` (string, required): 함수용 JavaScript 코드
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `parameters` (array): 함수 매개변수명
- `namespace` (string): 함수용 네임스페이스 (예: 'MyLib')
- `register_globally` (boolean, default: false): 전역 스코프에 함수 등록

---

## 🔧 고급 도구 (30개)

복잡한 브라우저 자동화와 분석을 위한 고급 도구들입니다.

### 성능 및 분석 도구

#### `analyze_performance`
페이지 성능 메트릭을 분석하고 최적화 제안을 제공합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `metrics_to_collect` (array, default: ["timing", "navigation", "paint"]): 수집할 성능 메트릭
- `include_suggestions` (boolean, default: true): 최적화 제안 포함
- `save_report` (boolean, default: false): 성능 보고서를 파일로 저장
- `export_format` (string, default: "json"): 성능 데이터 내보내기 형식 ("json", "csv", "html")

#### `intercept_network_requests`
네트워크 요청과 응답을 가로채고 수정합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `action` (string, required): 가로채기 작업 ("start", "stop", "configure")
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `patterns` (array): 가로챌 URL 패턴 (정규식 지원)
- `modify_requests` (boolean, default: false): 요청 수정 활성화
- `modify_responses` (boolean, default: false): 응답 수정 활성화
- `log_requests` (boolean, default: true): 가로챈 요청 로깅
- `block_patterns` (array): 완전히 차단할 패턴
- `modification_rules` (array): 요청/응답 수정 규칙

#### `debug_javascript_errors`
JavaScript 오류를 모니터링하고 디버그합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `action` (string, required): 디버깅 작업 ("start", "stop", "get_logs")
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `log_levels` (array, default: ["error", "warning"]): 캡처할 콘솔 로그 레벨
- `include_stack_traces` (boolean, default: true): 오류의 스택 트레이스 포함
- `auto_fix_suggestions` (boolean, default: false): 일반적인 오류에 대한 자동 수정 제안
- `filter_patterns` (array): 로그 메시지 필터링 패턴 (정규식 지원)

### 보안 및 우회 도구

#### `bypass_cloudflare`
Cloudflare Turnstile 챌린지를 자동으로 해결합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `timeout` (integer, default: 30): 우회 타임아웃 (초)
- `retry_attempts` (integer, default: 3): 실패 시 재시도 횟수
- `human_behavior` (boolean, default: true): 인간 행동 시뮬레이션

#### `bypass_recaptcha`
reCAPTCHA v3를 지능적으로 우회합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `recaptcha_type` (string, default: "v3"): reCAPTCHA 타입 ("v2", "v3")
- `timeout` (integer, default: 30): 우회 타임아웃 (초)
- `human_simulation` (boolean, default: true): 인간 상호작용 시뮬레이션

#### `enable_stealth_mode`
고급 안티 탐지 기법을 활성화합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `stealth_level` (string, default: "high"): 스텔스 레벨 ("low", "medium", "high", "maximum")
- `randomize_fingerprint` (boolean, default: true): 브라우저 지문 무작위화
- `human_behavior` (boolean, default: true): 인간 행동 패턴
- `anti_webrtc` (boolean, default: true): WebRTC 누출 방지

### 다중 탭 및 워크플로우 도구

#### `orchestrate_multi_tab`
여러 브라우저 탭에서 작업을 조율합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `orchestration_plan` (array, required): 탭 간 작업 조율 계획
- `execution_mode` (string, default: "sequential"): 조율 실행 모드 ("sequential", "parallel", "conditional")
- `error_handling` (string, default: "stop_on_error"): 오류 처리 전략
- `max_retries` (integer, default: 3): 실패한 작업의 최대 재시도 횟수

#### `create_automation_workflow`
복잡한 자동화 워크플로우를 생성하고 실행합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `workflow_definition` (object, required): 완전한 워크플로우 정의
- `execution_mode` (string, default: "execute"): 워크플로우 실행 모드 ("execute", "validate", "dry_run")
- `save_workflow` (boolean, default: false): 향후 사용을 위해 워크플로우 저장
- `workflow_name` (string): 워크플로우를 저장할 이름

### 콘텐츠 분석 및 AI 도구

#### `analyze_content_with_ai`
AI를 사용하여 페이지 콘텐츠를 분석하고 인사이트와 권장사항을 제공합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `analysis_type` (string, required): 수행할 AI 분석 타입 ("sentiment", "keywords", "summary", "accessibility", "seo", "readability", "structure")
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `content_selector` (string): 분석할 특정 콘텐츠의 CSS 선택자 (선택사항)
- `custom_prompt` (string): AI 분석용 사용자 정의 프롬프트
- `generate_report` (boolean, default: true): 종합적인 분석 보고서 생성
- `include_images` (boolean, default: false): 콘텐츠 분석에 이미지 분석 포함
- `language` (string, default: "auto"): 콘텐츠 언어 (지정하지 않으면 자동 감지)

### 테스트 및 모니터링 도구

#### `generate_test_suite`
웹 애플리케이션용 자동화된 테스트 스위트를 생성합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `test_config` (object, required): 테스트 생성 구성
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `output_directory` (string): 생성된 테스트 파일을 저장할 디렉토리
- `analyze_existing_tests` (boolean, default: false): 기존 테스트 분석 및 개선 제안

#### `monitor_real_time_changes`
실시간 변경사항을 모니터링하고 알림을 생성합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `monitoring_config` (object, required): 실시간 모니터링 구성
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `duration` (integer, default: 300): 모니터링 기간 (1-86400초)
- `sampling_interval` (integer, default: 1000): 샘플링 간격 (100-60000ms)
- `alert_config` (object): 알림 전달 구성

#### `profile_memory_usage`
메모리 사용량을 프로파일링하고 메모리 누수를 탐지합니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `profiling_duration` (integer, default: 60): 프로파일링 기간 (10-3600초)
- `sampling_interval` (integer, default: 1000): 메모리 샘플링 간격 (100-10000ms)
- `detect_leaks` (boolean, default: true): 메모리 누수 탐지 시도
- `generate_report` (boolean, default: true): 메모리 프로파일링 보고서 생성
- `include_heap_snapshots` (boolean, default: false): 프로파일링에 힙 스냅샷 포함

### 데이터 처리 및 내보내기 도구

#### `export_comprehensive_data`
페이지에서 다양한 형식으로 종합적인 데이터를 내보냅니다.

**매개변수:**
- `browser_id` (string, required): 브라우저 인스턴스 ID
- `tab_id` (string): 탭 ID (미지정 시 활성 탭 사용)
- `output_format` (string, default: "json"): 내보낸 데이터의 출력 형식 ("json", "xml", "csv", "html", "markdown", "pdf")
- `export_config` (object): 데이터 내보내기 구성
- `file_name` (string): 내보내기용 사용자 정의 파일명
- `include_timestamp` (boolean, default: true): 파일명에 타임스탬프 포함
- `compression` (string, default: "none"): 내보내기용 압축 형식 ("none", "gzip", "zip")

---

## 🔄 공통 응답 형식

모든 도구는 다음과 같은 일관된 JSON 형식으로 응답합니다:

```json
{
  "success": boolean,
  "message": string,
  "data": object | null,
  "error": string | null,
  "timestamp": string,
  "execution_time": number
}
```

**필드 설명:**
- `success`: 작업이 성공적으로 완료되었는지 여부
- `message`: 작업 결과에 대한 인간이 읽을 수 있는 설명
- `data`: 작업별 결과 데이터 (있는 경우)
- `error`: 오류 메시지 (실패 시)
- `timestamp`: 작업 완료 시간 (ISO 8601 형식)
- `execution_time`: 작업 실행 시간 (밀리초)

## 🚨 오류 처리

API는 다음과 같은 일반적인 오류 유형을 처리합니다:

- **ValidationError**: 잘못된 매개변수나 누락된 필수 필드
- **BrowserNotFoundError**: 지정된 브라우저 인스턴스를 찾을 수 없음
- **TabNotFoundError**: 지정된 탭을 찾을 수 없음
- **ElementNotFoundError**: 지정된 요소를 찾을 수 없음
- **TimeoutError**: 작업 타임아웃
- **NetworkError**: 네트워크 관련 오류
- **ScriptExecutionError**: JavaScript 실행 오류
- **PermissionError**: 권한 관련 오류

## 📊 사용 통계

PyDoll MCP Server는 다음과 같은 성능 메트릭을 제공합니다:

- **총 도구 수**: 77개
- **카테고리 수**: 6개
- **설정 시간**: 30초 미만
- **캡차 성공률**: 95%+
- **탐지 회피율**: 98%+
- **메모리 사용량**: 기존 도구 대비 50% 절약
- **속도**: 기존 도구 대비 3배 빠름
- **안정성**: 99%+

## 🔧 설정 옵션

### 브라우저 설정
```json
{
  "browser_config": {
    "headless": true,
    "disable_images": true,
    "disable_css": false,
    "block_ads": true,
    "enable_compression": true,
    "max_concurrent_tabs": 5
  }
}
```

### 네트워크 설정
```json
{
  "network_config": {
    "timeout": 30,
    "retry_attempts": 3,
    "enable_caching": true,
    "throttle_requests": false
  }
}
```

### 스텔스 설정
```json
{
  "stealth_config": {
    "randomize_fingerprint": true,
    "rotate_user_agents": true,
    "humanize_timing": true,
    "evade_webrtc": true,
    "spoof_timezone": true,
    "mask_canvas": true
  }
}
```

### 캡차 우회 설정
```json
{
  "captcha_config": {
    "auto_solve_cloudflare": true,
    "auto_solve_recaptcha": true,
    "solve_timeout": 30,
    "retry_failed_attempts": 3,
    "human_behavior_simulation": true
  }
}
```

## 📚 사용 예시

### 기본 웹사이트 탐색
```
"브라우저를 시작하고 https://example.com으로 이동"
"현재 페이지의 스크린샷을 촬영"
"검색 상자를 찾고 '브라우저 자동화'를 검색"
```

### 고급 폼 자동화
```
"사용자명 'test@example.com'과 비밀번호 'secure123'으로 로그인 폼 작성"
"파일 입력에 'document.pdf' 파일 업로드"
"폼을 제출하고 성공 메시지 대기"
```

### 보안 우회
```
"Cloudflare 우회를 활성화하고 보호된 사이트로 이동"
"나타나는 모든 캡차 챌린지를 자동으로 해결"
"보안 우회 후 보호된 콘텐츠 추출"
```

### 데이터 추출 및 모니터링
```
"이 이커머스 사이트를 탐색하는 동안 모든 네트워크 요청 모니터링"
"모든 보이는 아이템에서 제품 정보 추출"
"가격 데이터가 포함된 API 응답 캡처"
```

---

이 API 참조 문서는 PyDoll MCP Server v1.1.3의 모든 기능을 포괄적으로 다룹니다. 각 도구는 강력한 브라우저 자동화 기능을 제공하며, 혁신적인 캡차 우회와 안티 탐지 기능을 통해 현대적인 웹 보호 시스템을 효과적으로 처리할 수 있습니다.