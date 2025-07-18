# 📊 데이터 추출 - 웹 데이터 추출 방법

PyDoll MCP Server는 현대적인 웹사이트에서 데이터를 추출하는 강력한 도구들을 제공합니다. 이 가이드는 다양한 시나리오에서 효과적으로 데이터를 추출하는 방법을 안내합니다.

## 🎯 데이터 추출 도구 개요

### 기본 추출 도구
- **🔍 element_tools**: 페이지 요소 찾기 및 텍스트 추출
- **📝 script_tools**: JavaScript 실행을 통한 동적 데이터 추출
- **🌐 advanced_tools**: 고급 분석 및 네트워크 모니터링

### 주요 기능
- **🚫 제로 웹드라이버**: Chrome DevTools Protocol 직접 사용
- **🛡️ 보안 우회**: Cloudflare, reCAPTCHA 자동 해결
- **🔄 동적 콘텐츠**: JavaScript 렌더링 후 데이터 추출
- **📡 네트워크 모니터링**: API 호출 및 응답 캡처

## 🛠️ 데이터 추출 방법

### 1. 기본 텍스트 추출

#### 단일 요소 텍스트 추출
```
"이 페이지의 제목을 추출해주세요"
"가격 정보를 찾아서 텍스트로 가져와주세요"
"제품 설명 부분의 텍스트를 추출해주세요"
```

#### 여러 요소 텍스트 추출
```
"모든 제품 이름을 추출해주세요"
"페이지의 모든 링크 텍스트를 가져와주세요"
"리뷰 목록의 모든 텍스트를 추출해주세요"
```

### 2. 속성 값 추출

#### 링크 URL 추출
```
"이 페이지의 모든 링크 URL을 추출해주세요"
"제품 이미지의 src 속성을 가져와주세요"
"다운로드 링크의 href 속성을 추출해주세요"
```

#### 데이터 속성 추출
```
"data-price 속성의 값을 모두 추출해주세요"
"id 속성이 'product-'로 시작하는 요소들의 데이터를 가져와주세요"
```

### 3. 구조화된 데이터 추출

#### 테이블 데이터 추출
```javascript
// JavaScript를 사용한 테이블 데이터 추출
const tableData = [];
const rows = document.querySelectorAll('table tbody tr');

rows.forEach(row => {
    const cells = row.querySelectorAll('td');
    const rowData = {
        name: cells[0]?.textContent.trim(),
        price: cells[1]?.textContent.trim(),
        description: cells[2]?.textContent.trim()
    };
    tableData.push(rowData);
});

return tableData;
```

#### 카드 형태 데이터 추출
```javascript
// 상품 카드 데이터 추출
const products = [];
const cards = document.querySelectorAll('.product-card');

cards.forEach(card => {
    const product = {
        title: card.querySelector('.product-title')?.textContent.trim(),
        price: card.querySelector('.price')?.textContent.trim(),
        image: card.querySelector('img')?.src,
        rating: card.querySelector('.rating')?.textContent.trim(),
        link: card.querySelector('a')?.href
    };
    products.push(product);
});

return products;
```

### 4. 동적 콘텐츠 추출

#### 무한 스크롤 처리
```
"페이지를 끝까지 스크롤하면서 모든 제품 데이터를 추출해주세요"
"스크롤할 때마다 로드되는 콘텐츠를 모두 수집해주세요"
```

#### AJAX 로딩 대기
```javascript
// AJAX 콘텐츠 로딩 대기 후 추출
await new Promise(resolve => setTimeout(resolve, 2000));

// 동적으로 로드된 콘텐츠 추출
const dynamicContent = document.querySelectorAll('.dynamic-content');
const data = Array.from(dynamicContent).map(el => ({
    text: el.textContent.trim(),
    html: el.innerHTML
}));

return data;
```

### 5. 네트워크 API 데이터 추출

#### API 응답 모니터링
```
"네트워크 요청 모니터링을 시작하고 API 응답 데이터를 수집해주세요"
"검색 결과를 로드할 때 발생하는 API 호출을 캡처해주세요"
```

#### 특정 API 엔드포인트 추적
```
"'/api/products' 경로의 API 요청을 모니터링해주세요"
"JSON 응답에서 제품 데이터를 추출해주세요"
```

## 🔧 고급 추출 기법

### 1. 사용자 정의 데이터 추출기

#### 맞춤형 추출 규칙
```javascript
// 복합 데이터 추출 함수
function extractPageData() {
    const data = {
        meta: {
            title: document.title,
            url: window.location.href,
            timestamp: new Date().toISOString()
        },
        content: {
            headings: Array.from(document.querySelectorAll('h1, h2, h3')).map(h => ({
                level: h.tagName.toLowerCase(),
                text: h.textContent.trim()
            })),
            paragraphs: Array.from(document.querySelectorAll('p')).map(p => p.textContent.trim()),
            links: Array.from(document.querySelectorAll('a[href]')).map(a => ({
                text: a.textContent.trim(),
                url: a.href
            })),
            images: Array.from(document.querySelectorAll('img')).map(img => ({
                src: img.src,
                alt: img.alt
            }))
        }
    };
    
    return data;
}

return extractPageData();
```

### 2. 폼 데이터 추출

#### 입력 필드 분석
```javascript
// 폼 필드 정보 추출
const forms = Array.from(document.querySelectorAll('form'));
const formData = forms.map(form => ({
    action: form.action,
    method: form.method,
    fields: Array.from(form.querySelectorAll('input, select, textarea')).map(field => ({
        name: field.name,
        type: field.type,
        placeholder: field.placeholder,
        required: field.required
    }))
}));

return formData;
```

### 3. 성능 메트릭 추출

#### 페이지 로딩 성능 데이터
```
"페이지 성능 분석을 실행하고 로딩 시간 데이터를 추출해주세요"
"네트워크 요청 응답 시간을 측정하고 분석해주세요"
```

## 📋 실제 사용 예제

### 전자상거래 사이트 데이터 추출

```
1. "브라우저를 시작하고 https://example-shop.com으로 이동해주세요"
2. "제품 목록 페이지로 이동해주세요"
3. "모든 제품의 이름, 가격, 이미지 URL을 추출해주세요"
4. "다음 페이지로 이동하며 모든 제품 데이터를 수집해주세요"
```

### 뉴스 사이트 콘텐츠 추출

```
1. "뉴스 사이트를 열고 메인 페이지로 이동해주세요"
2. "헤드라인, 요약, 게시 날짜를 추출해주세요"
3. "각 기사의 링크를 클릭하여 전체 내용을 수집해주세요"
```

### 소셜 미디어 데이터 추출

```
1. "소셜 미디어 사이트에 로그인해주세요"
2. "타임라인을 스크롤하며 포스트 데이터를 수집해주세요"
3. "좋아요, 댓글, 공유 수를 함께 추출해주세요"
```

## 🛡️ 보안 우회 및 특수 상황 처리

### Cloudflare 보호 사이트

```
"Cloudflare 보호 우회를 활성화하고 보호된 사이트에 접근해주세요"
"Turnstile 챌린지를 자동으로 해결하고 데이터를 추출해주세요"
```

### reCAPTCHA 처리

```
"reCAPTCHA가 나타나면 자동으로 해결하고 진행해주세요"
"인증 후 숨겨진 콘텐츠 영역의 데이터를 추출해주세요"
```

### 로그인 필요 사이트

```
"로그인 폼을 찾아서 자동으로 로그인하고 데이터를 추출해주세요"
"세션 유지하며 여러 페이지의 데이터를 수집해주세요"
```

## 📊 데이터 포맷 및 내보내기

### JSON 형태로 데이터 구조화

```javascript
const structuredData = {
    metadata: {
        source: window.location.href,
        extractedAt: new Date().toISOString(),
        totalItems: items.length
    },
    data: items.map(item => ({
        id: item.id,
        title: item.title,
        content: item.content,
        attributes: {
            price: item.price,
            category: item.category
        }
    }))
};

return structuredData;
```

### CSV 형태로 데이터 준비

```javascript
const csvData = items.map(item => ({
    'Product Name': item.name,
    'Price': item.price,
    'Category': item.category,
    'Rating': item.rating,
    'URL': item.url
}));

return csvData;
```

## 🎯 베스트 프랙티스

### 1. 효율적인 추출 전략
- **선택자 최적화**: 구체적이고 안정적인 CSS 선택자 사용
- **대기 시간 설정**: 콘텐츠 로딩 완료 후 추출
- **오류 처리**: 누락된 요소에 대한 예외 처리

### 2. 성능 최적화
- **배치 처리**: 여러 요소를 한 번에 추출
- **메모리 관리**: 큰 데이터셋 처리 시 청크 단위로 처리
- **네트워크 효율성**: 불필요한 리소스 차단

### 3. 데이터 품질 관리
- **검증**: 추출된 데이터의 유효성 검사
- **정규화**: 일관된 데이터 형식 유지
- **중복 제거**: 중복 데이터 필터링

## 🔍 트러블슈팅

### 일반적인 문제들

#### 요소를 찾을 수 없음
```
"요소가 로드될 때까지 대기한 후 다시 시도해주세요"
"다른 선택자나 XPath를 사용해 요소를 찾아주세요"
```

#### 동적 콘텐츠 로딩 실패
```
"페이지 로딩 완료를 기다린 후 추출을 시도해주세요"
"JavaScript 실행 후 콘텐츠가 생성되는지 확인해주세요"
```

#### 접근 차단
```
"스텔스 모드를 활성화하고 탐지를 회피해주세요"
"사용자 에이전트를 변경하고 재시도해주세요"
```

## 📚 추가 자료

- [[PyDoll MCP Server GitHub](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp)
- [[브라우저 관리 가이드](https://github.com/JinsongRoh/pydoll-mcp/wiki/Browser-Management)](https://github.com/JinsongRoh/pydoll-mcp/wiki/Browser-Management)
- [[요소 조작 가이드](https://github.com/JinsongRoh/pydoll-mcp/wiki/Element-Manipulation)](https://github.com/JinsongRoh/pydoll-mcp/wiki/Element-Manipulation)
- [[스크립트 실행 가이드](https://github.com/JinsongRoh/pydoll-mcp/wiki/Script-Execution)](https://github.com/JinsongRoh/pydoll-mcp/wiki/Script-Execution)

---

이 가이드를 통해 PyDoll MCP Server의 강력한 데이터 추출 기능을 최대한 활용하시기 바랍니다. 추가 질문이나 고급 사용법이 필요하시면 언제든지 문의해주세요! 🚀