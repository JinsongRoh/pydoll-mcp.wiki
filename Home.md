# 🤖 PyDoll MCP Server Wiki

<p align="center">
  <img src="https://github.com/user-attachments/assets/219f2dbc-37ed-4aea-a289-ba39cdbb335d" alt="PyDoll Logo" width="200"/>
</p>

<p align="center">
  <strong>최고의 브라우저 자동화 MCP 서버</strong><br>
  혁신적인 제로 웹드라이버 자동화와 지능형 캡차 우회
</p>

## 📖 Wiki 목차

### 🚀 시작하기
- [📋 **홈페이지**](Home) - 프로젝트 소개 및 개요
- [⚡ **빠른 시작**](Quick-Start) - 5분만에 시작하기
- [📥 **설치 가이드**](Installation-Guide) - 상세한 설치 방법
- [🔧 **설정**](Configuration) - Claude Desktop 연동 설정

### 📚 사용자 가이드
- [🎯 **기본 사용법**](Basic-Usage) - 기본 명령어와 예제
- [🛠️ **도구 참조**](Tools-Reference) - 모든 도구 상세 설명
- [🌐 **브라우저 관리**](Browser-Management) - 브라우저 제어 방법
- [🛡️ **보안 우회**](Security-Bypass) - 캡차 및 보안 우회 기능
- [📊 **데이터 추출**](Data-Extraction) - 웹 데이터 추출 방법
- [🌐 **네트워크 제어**](Network-Control) - 네트워크 모니터링 및 제어

### 🔧 고급 기능
- [⚙️ **고급 설정**](Advanced-Configuration) - 성능 최적화 및 스텔스 설정
- [🎨 **사용자 지정**](Customization) - 사용자 정의 설정
- [🧩 **API 참조**](API-Reference) - 개발자용 API 문서
- [📜 **스크립트 예제**](Script-Examples) - 실제 사용 예제들

### 🐛 문제 해결
- [🔍 **문제 해결**](Troubleshooting) - 일반적인 문제와 해결책
- [❓ **FAQ**](FAQ) - 자주 묻는 질문
- [🚨 **알려진 문제**](Known-Issues) - 현재 알려진 문제들
- [📞 **지원**](Support) - 도움받는 방법

### 🔄 업데이트 및 개발
- [📝 **변경 로그**](Changelog) - 버전별 변경 사항
- [🗺️ **로드맵**](Roadmap) - 향후 개발 계획
- [🤝 **기여하기**](Contributing) - 프로젝트 기여 방법
- [📄 **릴리즈 노트**](Release-Notes) - 릴리즈 노트

## 🌟 주요 특징

### 혁신적인 기술
- **🚫 제로 웹드라이버**: Chrome DevTools Protocol을 통한 직접 브라우저 통신
- **🧠 AI 기반 캡차 우회**: Cloudflare Turnstile & reCAPTCHA v3 자동 해결
- **👤 인간 행동 시뮬레이션**: 정교한 안티봇 시스템을 우회하는 탐지 불가능한 상호작용
- **⚡ 네이티브 비동기 아키텍처**: 초고속 동시 자동화
- **🕵️ 고급 스텔스 모드**: 자동화를 감지할 수 없게 만드는 안티 탐지 기술

### 사용자 친화적
- **🔧 원클릭 설정**: Claude Desktop 자동 설정
- **🌍 범용 호환성**: 한국어 Windows를 포함한 모든 시스템에서 작동
- **🐛 MCP 프로토콜 준수**: 안정적인 통신을 위한 JSON 파싱 문제 해결
- **📚 풍부한 문서**: 완전한 사용자 가이드와 API 참조

## 📊 성능 비교

| 지표 | PyDoll MCP | 기존 도구 |
|------|------------|-----------|
| 설정 시간 | < 30초 | 5-15분 |
| 캡차 성공률 | 95%+ | 20-30% |
| 탐지 회피율 | 98%+ | 60-70% |
| 메모리 사용량 | 50% 감소 | 기준 |
| 처리 속도 | 3배 빠름 | 기준 |
| 안정성 | 99%+ | 80-85% |

## 🆕 최신 업데이트 (v1.1.3)

### 🐛 중요 버그 수정
- **✅ JSON 파싱 오류 해결**: MCP 클라이언트 통신 문제 해결
- **✅ 인코딩 호환성**: 한국어 Windows 시스템 완전 지원 (CP949/EUC-KR)
- **✅ 프로토콜 준수**: MCP 호환성을 위한 적절한 stdout/stderr 분리
- **✅ 안정성 향상**: 서버 시작 및 오류 처리 개선

## 🚀 빠른 시작

### 1. 설치
```bash
pip install pydoll-mcp
```

### 2. 자동 설정
```bash
python -m pydoll_mcp.cli auto-setup
```

### 3. 테스트
```bash
python -m pydoll_mcp.cli test-installation
```

## 🔗 유용한 링크

- **[[GitHub 저장소](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp)**
- **[[PyDoll 라이브러리](https://github.com/autoscrape-labs/pydoll)](https://github.com/autoscrape-labs/pydoll)**
- **[[MCP 프로토콜](https://modelcontextprotocol.io/)](https://modelcontextprotocol.io/)**
- **[[버그 신고](https://github.com/JinsongRoh/pydoll-mcp/issues)](https://github.com/JinsongRoh/pydoll-mcp/issues)**

## 📝 최신 릴리즈

### v1.1.3 (2025-06-18)
- JSON 파싱 오류 해결
- 한국어 Windows 시스템 지원
- MCP 프로토콜 준수 개선
- 안정성 및 오류 처리 향상

### v1.1.2
- 서버 안정성 향상
- 성능 최적화
- 메모리 사용량 감소

### v1.1.1
- 한국어 Windows 환경 문제 해결
- 국제 호환성 향상
- 자동 복구 기능 추가

### v1.1.0
- 원클릭 자동 설정 기능
- 향상된 CLI 도구
- 개발자 경험 개선

## 🤝 커뮤니티

- **[[토론](https://github.com/JinsongRoh/pydoll-mcp/discussions)](https://github.com/JinsongRoh/pydoll-mcp/discussions)**: 질문과 아이디어 공유
- **[[이슈](https://github.com/JinsongRoh/pydoll-mcp/issues)](https://github.com/JinsongRoh/pydoll-mcp/issues)**: 버그 신고 및 기능 요청
- **[[기여](https://github.com/sponsors/JinsongRoh)](Contributing)**: 프로젝트 기여 방법

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 [[LICENSE](https://github.com/JinsongRoh/pydoll-mcp/blob/main/LICENSE)](https://github.com/JinsongRoh/pydoll-mcp/blob/main/LICENSE) 파일을 참조하세요.

---

<p align="center">
  <strong>브라우저 자동화를 혁신할 준비가 되셨나요?</strong><br>
  <a href="Installation-Guide">설치 가이드</a> |
  <a href="Quick-Start">빠른 시작</a> |
  <a href="API-Reference">API 참조</a>
</p>

<p align="center">
  <em>PyDoll MCP Server - AI와 혁신적인 브라우저 자동화의 만남! 🤖🚀</em>
</p>
