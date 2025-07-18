# 🎨 사용자 정의 설정 (Customization)

PyDoll MCP Server는 다양한 사용 사례와 환경에 맞게 세밀하게 조정할 수 있는 포괄적인 사용자 정의 옵션을 제공합니다. 이 가이드는 서버를 최적화하고 특정 요구사항에 맞게 구성하는 방법을 설명합니다.

## 📋 목차

- [[환경 변수 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#%EA%B8%B0%EB%B3%B8-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98)](#환경-변수-설정)
- [[Claude Desktop 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#%EF%B8%8F-claude-desktop-%EC%84%A4%EC%A0%95)](#claude-desktop-설정)
- [[브라우저 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#-%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EC%84%A4%EC%A0%95)](#브라우저-설정)
- [[성능 최적화](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)](#성능-최적화)
- [[스텔스 모드 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#%EF%B8%8F-%EC%8A%A4%ED%85%94%EC%8A%A4-%EB%AA%A8%EB%93%9C-%EC%84%A4%EC%A0%95)](#스텔스-모드-설정)
- [[캡차 우회 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#%EF%B8%8F-%EC%BA%A1%EC%B0%A8-%EC%9A%B0%ED%9A%8C-%EC%84%A4%EC%A0%95)](#캡차-우회-설정)
- [[네트워크 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%84%A4%EC%A0%95)](#네트워크-설정)
- [[로깅 및 디버깅](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#-%EB%A1%9C%EA%B9%85-%EB%B0%8F-%EB%94%94%EB%B2%84%EA%B9%85)](#로깅-및-디버깅)
- [[Docker 환경 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#-docker-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)](#docker-환경-설정)
- [[개발 환경 설정](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization#%EF%B8%8F-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)](#개발-환경-설정)

## 🌐 환경 변수 설정

PyDoll MCP Server는 환경 변수를 통해 다양한 동작을 제어할 수 있습니다.

### 기본 환경 변수

```bash
# 로그 레벨 설정 (DEBUG, INFO, WARNING, ERROR, CRITICAL)
export PYDOLL_LOG_LEVEL=INFO

# 디버그 모드 활성화 (0 또는 1)
export PYDOLL_DEBUG=0

# 로그 파일 경로 지정
export PYDOLL_LOG_FILE=/path/to/logfile.log

# 브라우저 타입 설정 (chrome, edge)
export PYDOLL_BROWSER_TYPE=chrome

# 헤드리스 모드 설정 (true 또는 false)
export PYDOLL_HEADLESS=true

# 스텔스 모드 활성화 (true 또는 false)
export PYDOLL_STEALTH_MODE=true

# 자동 캡차 우회 활성화 (true 또는 false)
export PYDOLL_AUTO_CAPTCHA_BYPASS=true

# 최대 브라우저 인스턴스 수
export PYDOLL_MAX_BROWSERS=3

# 브라우저당 최대 탭 수
export PYDOLL_MAX_TABS_PER_BROWSER=10

# 정리 간격 (초)
export PYDOLL_CLEANUP_INTERVAL=300

# 유휴 타임아웃 (초)
export PYDOLL_IDLE_TIMEOUT=1800

# 문자 인코딩 설정 (한국어 시스템용)
export PYTHONIOENCODING=utf-8
```

### Windows 시스템 환경 변수 설정

```batch
# Windows Command Prompt
set PYDOLL_LOG_LEVEL=INFO
set PYTHONIOENCODING=utf-8

# Windows PowerShell
$env:PYDOLL_LOG_LEVEL="INFO"
$env:PYTHONIOENCODING="utf-8"
```

## ⚙️ Claude Desktop 설정

### 기본 설정

Claude Desktop 설정 파일 위치:
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_DEBUG": "0",
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

### 고급 Claude Desktop 설정

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "DEBUG",
        "PYDOLL_DEBUG": "1",
        "PYDOLL_BROWSER_TYPE": "chrome",
        "PYDOLL_HEADLESS": "true",
        "PYDOLL_STEALTH_MODE": "true",
        "PYDOLL_AUTO_CAPTCHA_BYPASS": "true",
        "PYDOLL_MAX_BROWSERS": "5",
        "PYDOLL_MAX_TABS_PER_BROWSER": "15",
        "PYTHONIOENCODING": "utf-8",
        "PYDOLL_LOG_FILE": "/tmp/pydoll-mcp.log"
      }
    }
  }
}
```

## 🌐 브라우저 설정

### 성능 최적화 설정

```json
{
  "browser_config": {
    "headless": true,
    "disable_images": true,
    "disable_css": false,
    "block_ads": true,
    "enable_compression": true,
    "max_concurrent_tabs": 5,
    "memory_limit": "2GB",
    "timeout": 30,
    "viewport": {
      "width": 1920,
      "height": 1080,
      "device_scale_factor": 1
    },
    "user_agent": "custom-agent-string",
    "proxy": {
      "server": "proxy-server:port",
      "username": "proxy-user",
      "password": "proxy-pass"
    }
  }
}
```

### 브라우저 인수 사용자 정의

```python
# 개발 환경에서 브라우저 인수 사용자 정의
browser_args = [
    "--no-sandbox",
    "--disable-dev-shm-usage",
    "--disable-gpu",
    "--disable-extensions",
    "--disable-plugins",
    "--disable-images",
    "--disable-javascript",
    "--disk-cache-size=0",
    "--memory-pressure-off",
    "--max_old_space_size=4096"
]
```

## ⚡ 성능 최적화

### 메모리 최적화

```json
{
  "performance_config": {
    "memory_optimization": {
      "enable_memory_monitor": true,
      "max_memory_usage_mb": 2048,
      "cleanup_threshold_mb": 1500,
      "garbage_collection_interval": 60
    },
    "browser_optimization": {
      "max_concurrent_browsers": 3,
      "max_tabs_per_browser": 10,
      "tab_idle_timeout": 1800,
      "browser_idle_timeout": 3600
    }
  }
}
```

### 네트워크 최적화

```json
{
  "network_config": {
    "timeout": 30,
    "retry_attempts": 3,
    "enable_caching": true,
    "throttle_requests": false,
    "connection_pool_size": 10,
    "max_redirects": 5,
    "user_agent_rotation": true,
    "request_delay": {
      "min": 1000,
      "max": 3000
    }
  }
}
```

## 🕵️ 스텔스 모드 설정

### 고급 스텔스 설정

```json
{
  "stealth_config": {
    "randomize_fingerprint": true,
    "rotate_user_agents": true,
    "humanize_timing": true,
    "evade_webrtc": true,
    "spoof_timezone": true,
    "mask_canvas": true,
    "disable_webgl": true,
    "randomize_fonts": true,
    "mouse_movement": {
      "enable_random_movement": true,
      "movement_speed": "human",
      "click_delay": {
        "min": 100,
        "max": 500
      }
    },
    "typing_behavior": {
      "typing_speed": "human",
      "random_pauses": true,
      "typo_probability": 0.02
    }
  }
}
```

### 사용자 에이전트 로테이션

```json
{
  "user_agent_config": {
    "rotation_enabled": true,
    "user_agents": [
      "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
      "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36",
      "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36"
    ],
    "random_selection": true,
    "update_interval": 3600
  }
}
```

## 🛡️ 캡차 우회 설정

### Cloudflare 및 reCAPTCHA 설정

```json
{
  "captcha_config": {
    "auto_solve_cloudflare": true,
    "auto_solve_recaptcha": true,
    "solve_timeout": 30,
    "retry_failed_attempts": 3,
    "human_behavior_simulation": true,
    "cloudflare": {
      "challenge_timeout": 60,
      "turnstile_solver": "auto",
      "retry_on_failure": true
    },
    "recaptcha": {
      "v2_solver": "auto",
      "v3_solver": "auto",
      "score_threshold": 0.3,
      "audio_fallback": true
    }
  }
}
```

### 캡차 해결 전략

```json
{
  "captcha_strategies": {
    "primary_strategy": "ai_vision",
    "fallback_strategies": [
      "audio_processing",
      "human_simulation",
      "delay_retry"
    ],
    "confidence_threshold": 0.8,
    "max_attempts": 5
  }
}
```

## 🌐 네트워크 설정

### 프록시 및 네트워크 제어

```json
{
  "network_advanced": {
    "proxy_rotation": {
      "enabled": true,
      "proxy_list": [
        "proxy1.example.com:8080",
        "proxy2.example.com:8080"
      ],
      "rotation_interval": 300,
      "authentication": {
        "username": "proxy_user",
        "password": "proxy_pass"
      }
    },
    "request_interception": {
      "enabled": true,
      "block_resources": [
        "image",
        "stylesheet",
        "font",
        "media"
      ],
      "modify_headers": {
        "Accept-Language": "ko-KR,ko;q=0.9,en;q=0.8",
        "Accept-Encoding": "gzip, deflate, br"
      }
    },
    "traffic_monitoring": {
      "log_requests": true,
      "capture_responses": true,
      "filter_patterns": [
        "*.js",
        "*.css",
        "*.png"
      ]
    }
  }
}
```

## 📊 로깅 및 디버깅

### 로깅 설정

```json
{
  "logging_config": {
    "level": "INFO",
    "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    "handlers": {
      "console": {
        "enabled": true,
        "level": "INFO"
      },
      "file": {
        "enabled": true,
        "level": "DEBUG",
        "filename": "/var/log/pydoll-mcp.log",
        "max_size": "10MB",
        "backup_count": 5
      },
      "rotating": {
        "enabled": true,
        "level": "WARNING",
        "filename": "/var/log/pydoll-mcp-error.log",
        "when": "midnight",
        "interval": 1,
        "backup_count": 30
      }
    },
    "loggers": {
      "pydoll_mcp": "DEBUG",
      "pydoll": "INFO",
      "mcp": "WARNING"
    }
  }
}
```

### 디버그 모드 활성화

```bash
# 개발 환경에서 상세 디버깅
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG

# 서버 실행
python -m pydoll_mcp.server --debug
```

## 🐳 Docker 환경 설정

### Docker Compose 사용자 정의

```yaml
version: '3.8'

services:
  pydoll-mcp:
    image: pydoll-mcp:latest
    container_name: pydoll-mcp-custom
    restart: unless-stopped
    
    environment:
      # 사용자 정의 환경 변수
      - PYDOLL_LOG_LEVEL=DEBUG
      - PYDOLL_BROWSER_TYPE=chrome
      - PYDOLL_HEADLESS=true
      - PYDOLL_STEALTH_MODE=true
      - PYDOLL_AUTO_CAPTCHA_BYPASS=true
      - PYDOLL_MAX_BROWSERS=5
      - PYDOLL_MAX_TABS_PER_BROWSER=15
      - PYDOLL_CLEANUP_INTERVAL=600
      - PYDOLL_IDLE_TIMEOUT=3600
      
    volumes:
      # 사용자 정의 볼륨 마운트
      - ./custom/logs:/app/logs
      - ./custom/screenshots:/app/screenshots
      - ./custom/downloads:/app/downloads
      - ./custom/config:/app/config
      - ./custom/chrome-data:/home/pydoll/.config/google-chrome
      
    ports:
      - "8080:8080"
      
    deploy:
      resources:
        limits:
          memory: 4G
          cpus: '2.0'
        reservations:
          memory: 1G
          cpus: '1.0'
```

## 🛠️ 개발 환경 설정

### 개발자 설정

```bash
# 개발 환경 변수
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG
export PYDOLL_BROWSER_TYPE=chrome
export PYDOLL_HEADLESS=false

# 추가 개발 옵션
export PYDOLL_ENABLE_DEVTOOLS=true
export PYDOLL_SLOW_MO=100
export PYDOLL_TRACE_ENABLED=true
```

### 테스트 환경 설정

```json
{
  "test_config": {
    "browser_pool_size": 2,
    "test_timeout": 30,
    "headless_mode": true,
    "screenshot_on_failure": true,
    "video_recording": false,
    "trace_collection": true,
    "cleanup_after_test": true
  }
}
```

## 🔧 CLI를 통한 설정

### 설정 생성 및 관리

```bash
# 기본 설정 파일 생성
python -m pydoll_mcp.cli generate-config

# YAML 형식으로 설정 생성
python -m pydoll_mcp.cli generate-config --format yaml

# 환경 변수 형식으로 설정 생성
python -m pydoll_mcp.cli generate-config --format env

# 자동 설정 및 구성
python -m pydoll_mcp.cli auto-setup --advanced
```

### 설정 검증

```bash
# 설정 상태 확인
python -m pydoll_mcp.cli status --logs --stats

# 브라우저 테스트
python -m pydoll_mcp.cli test-browser --browser chrome --headless

# 설치 검증
python -m pydoll_mcp.cli test-installation --verbose
```

## 📋 설정 예제

### 최소 설정 (경량 모드)

```json
{
  "minimal_config": {
    "browser_config": {
      "headless": true,
      "disable_images": true,
      "disable_css": true,
      "block_ads": true,
      "max_concurrent_tabs": 2
    },
    "performance": {
      "memory_limit": "512MB",
      "timeout": 15
    },
    "logging": {
      "level": "WARNING"
    }
  }
}
```

### 최대 성능 설정

```json
{
  "high_performance_config": {
    "browser_config": {
      "headless": true,
      "max_concurrent_tabs": 20,
      "memory_limit": "4GB",
      "enable_compression": true
    },
    "network": {
      "connection_pool_size": 50,
      "parallel_requests": 10
    },
    "stealth": {
      "minimal_stealth": true,
      "fast_mode": true
    }
  }
}
```

### 보안 중심 설정

```json
{
  "security_focused_config": {
    "stealth_config": {
      "randomize_fingerprint": true,
      "rotate_user_agents": true,
      "humanize_timing": true,
      "evade_webrtc": true,
      "spoof_timezone": true,
      "mask_canvas": true
    },
    "proxy": {
      "rotation_enabled": true,
      "secure_protocols_only": true
    },
    "captcha": {
      "auto_solve_enabled": true,
      "human_simulation": true
    }
  }
}
```

## 🔍 문제 해결

### 일반적인 설정 문제

```bash
# 설정 파일 검증
python -m pydoll_mcp.cli validate-config

# 권한 문제 해결
sudo chown -R $USER:$USER ~/.config/Claude/

# 인코딩 문제 해결 (한국어 Windows)
chcp 65001
set PYTHONIOENCODING=utf-8
```

### 성능 최적화 확인

```bash
# 메모리 사용량 모니터링
python -m pydoll_mcp.cli monitor --memory

# 네트워크 성능 테스트
python -m pydoll_mcp.cli test-network --verbose

# 브라우저 성능 벤치마크
python -m pydoll_mcp.cli benchmark --iterations 10
```

## 📚 추가 리소스

- [[PyDoll 라이브러리 문서](https://autoscrape-labs.github.io/pydoll/)](https://autoscrape-labs.github.io/pydoll/)
- [[MCP 프로토콜 사양](https://modelcontextprotocol.io/)](https://modelcontextprotocol.io/)
- [[GitHub 저장소](https://github.com/JinsongRoh/pydoll-mcp)](https://github.com/JinsongRoh/pydoll-mcp)
- [[이슈 및 버그 리포트](https://github.com/JinsongRoh/pydoll-mcp/issues)](https://github.com/JinsongRoh/pydoll-mcp/issues)

---

이 설정 가이드를 통해 PyDoll MCP Server를 귀하의 특정 요구사항에 맞게 최적화할 수 있습니다. 추가 도움이 필요하거나 질문이 있으시면 [[GitHub Discussions](https://github.com/JinsongRoh/pydoll-mcp/discussions)](https://github.com/JinsongRoh/pydoll-mcp/discussions)에서 커뮤니티와 소통하세요.