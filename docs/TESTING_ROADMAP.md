# Open-LLM-VTuber Testing Roadmap

> **문서 버전**: v0.1.0 (2024-12-06 작성)
> **목적**: 프로젝트에 테스트 커버리지를 체계적으로 도입하기 위한 분석 결과 및 로드맵
> **상태**: Draft - 메인테이너 리뷰 전

---

## 1. 프로젝트 현황 분석

### 1.1 규모 요약

| 항목 | 수치 |
|------|------|
| Python 파일 | 107개 |
| 총 코드 라인 (LOC) | ~15,600 줄 |
| 실제 코드 (공백/주석 제외) | ~12,750 줄 |
| 총 커밋 | 904개 |
| 현재 테스트 커버리지 | **0%** |

### 1.2 모듈별 코드량

```
Agent 시스템          : 3,235 LOC  ← 가장 큼
Root 파일들           : 3,034 LOC  (websocket_handler, service_context 등)
Config Manager        : 2,502 LOC
TTS 엔진 (19개)       : 2,008 LOC
MCP 통합              : 1,227 LOC
Conversations         : 1,324 LOC
ASR 엔진 (7개)        :   956 LOC
```

### 1.3 가장 자주 변경되는 파일 (Hot Spots)

Git log 분석 결과 (2024년 이후):

| 파일 | 변경 횟수 | 중요도 |
|------|----------|--------|
| `service_context.py` | 59회 | **Critical** |
| `basic_memory_agent.py` | 55회 | **Critical** |
| `routes.py` | 52회 | High |
| `agent_factory.py` | 26회 | High |
| `config_manager/tts.py` | 24회 | Medium |
| `websocket_handler.py` | 23회 | **Critical** |
| `tts_factory.py` | 21회 | Medium |

---

## 2. 아키텍처 의존성 맵

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              server.py                                   │
│                     (FastAPI Entry Point)                               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              routes.py      service_context.py   config_manager/
                    │               │               │
                    ▼               ▼               │
          websocket_handler.py ◄────┘               │
                    │                               │
        ┌───────────┼───────────┬───────────┐      │
        ▼           ▼           ▼           ▼      ▼
   conversations/  chat_*.py  message_    proxy_  Pydantic
        │          handler.py  handler.py Models
        │
        ▼
┌───────────────────────────────────────────────────────────────┐
│                    Engine Layer (Factory Pattern)             │
├───────────┬───────────┬───────────┬───────────┬──────────────┤
│   agent/  │   asr/    │   tts/    │   vad/    │  translate/  │
│           │           │           │           │              │
│ Interface │ Interface │ Interface │ Interface │  Interface   │
│     ↓     │     ↓     │     ↓     │     ↓     │      ↓       │
│  Factory  │  Factory  │  Factory  │  Factory  │   Factory    │
│     ↓     │     ↓     │     ↓     │     ↓     │      ↓       │
│ 4 Impls   │  7 Impls  │ 19 Impls  │  1 Impl   │   2 Impls    │
└───────────┴───────────┴───────────┴───────────┴──────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │  External APIs  │
                    │ (OpenAI, Azure, │
                    │  Claude, etc.)  │
                    └─────────────────┘
```

---

## 3. 테스트 용이성 분류

### 3.1 Tier 1: EXCELLENT (바로 테스트 가능)

**순수 함수들** - 외부 의존성 없음, 입출력만 존재

| 파일 | 테스트 가능한 함수 | 난이도 |
|------|-------------------|--------|
| `utils/sentence_divider.py` | `is_complete_sentence()`, `contains_comma()`, `comma_splitter()`, `has_punctuation()`, `segment_text_by_regex()` | Very Low |
| `utils/tts_preprocessor.py` | `remove_special_characters()`, `filter_brackets()`, `filter_parentheses()`, `filter_angle_brackets()`, `filter_asterisks()` | Very Low |
| `utils/stream_audio.py` | `_get_volume_by_chunks()`, `prepare_audio_payload()` | Low |
| `config_manager/utils.py` | `_is_safe_filename()`, `_sanitize_path_component()`, validation functions | Low |
| `chat_history_manager.py` | `_is_safe_filename()`, `_sanitize_path_component()`, `_get_safe_history_path()` | Low |

**예상 테스트 수**: 50+ unit tests
**예상 소요 시간**: 2-3시간

### 3.2 Tier 2: GOOD (인터페이스/팩토리)

**Interface + Factory Pattern** - 모킹이 쉬움

| 컴포넌트 | 인터페이스 | 팩토리 | 구현체 수 |
|---------|-----------|--------|----------|
| Agent | `AgentInterface` | `AgentFactory` | 4개 |
| LLM | `StatelessLLMInterface` | `LLMFactory` | 5개 |
| ASR | `ASRInterface` | `ASRFactory` | 7개 |
| TTS | `TTSInterface` | `TTSFactory` | 19개 |
| VAD | `VADInterface` | `VADFactory` | 1개 |
| Translate | `TranslateInterface` | `TranslateFactory` | 2개 |

**테스트 전략**:
```python
# 팩토리 테스트 예시
def test_agent_factory_creates_basic_memory_agent():
    config = {"conversation_agent_choice": "basic_memory_agent", ...}
    agent = AgentFactory.create_agent(config, mock_llm, mock_live2d, ...)
    assert isinstance(agent, BasicMemoryAgent)
```

**예상 테스트 수**: 30+ unit tests
**예상 소요 시간**: 3-4시간

### 3.3 Tier 3: MODERATE (설정 & 엔진)

**Config Classes (Pydantic Models)**

```
config_manager/
├── tts.py          (816 LOC) - 19개 TTS 설정 클래스
├── asr.py          (361 LOC) - 7개 ASR 설정 클래스
├── stateless_llm.py (285 LOC) - 5개 LLM 설정 클래스
├── agent.py        (226 LOC) - Agent 설정 클래스
└── ...
```

**테스트 전략**:
```python
# Config 검증 테스트 예시
def test_claude_config_validation():
    config = ClaudeConfig(model="claude-3-opus", llm_api_key="test-key")
    assert config.model == "claude-3-opus"

def test_invalid_config_raises_error():
    with pytest.raises(ValidationError):
        ClaudeConfig(model="")  # model은 필수
```

**예상 테스트 수**: 40+ unit tests
**예상 소요 시간**: 5-6시간

### 3.4 Tier 4: DIFFICULT (핵심 로직)

**복잡한 상태 관리 컴포넌트**

| 파일 | LOC | 복잡도 | 주요 어려움 |
|------|-----|--------|------------|
| `basic_memory_agent.py` | 702 | Very High | 스트리밍, 메모리, MCP 툴 호출 |
| `websocket_handler.py` | 612 | Very High | 비동기 상태머신, 다중 연결 |
| `service_context.py` | 572 | High | 전체 엔진 초기화, DI |
| `group_conversation.py` | 394 | High | 다중 사용자, 동기화 |

**테스트 전략**:
- 모든 외부 의존성 모킹
- `AsyncMock` 사용
- 개별 메서드 단위 테스트 후 통합 테스트

**예상 테스트 수**: 30+ tests
**예상 소요 시간**: 15-20시간

---

## 4. 권장 로드맵

### Phase 1: Foundation PR (토대)

**목표**: 테스트 인프라 구축 + 컨벤션 확립

```
tests/
├── conftest.py              # 공용 fixtures
├── pytest.ini               # pytest 설정
├── unit/
│   └── utils/
│       ├── test_sentence_divider.py
│       └── test_tts_preprocessor.py
└── fixtures/
    ├── configs/             # 테스트용 YAML 파일들
    └── audio/               # 테스트용 오디오 샘플
```

**포함 내용**:
1. `pytest`, `pytest-asyncio`, `pytest-cov` 의존성 추가
2. 기본 `conftest.py` (공용 fixtures)
3. 순수 함수 테스트 5-10개 (sentence_divider, tts_preprocessor)
4. 테스트 네이밍 컨벤션 문서화

**PR 설명 예시**:
```markdown
## Summary
- Add pytest infrastructure for the project
- Create initial test suite for pure utility functions
- Establish testing conventions

## Test Coverage Added
- `utils/sentence_divider.py`: 8 tests
- `utils/tts_preprocessor.py`: 6 tests

## How to Run
`uv run pytest tests/ -v`
```

**예상 소요**: 4-6시간

---

### Phase 2: Config & Factory Tests

**목표**: Config 검증 + Factory 로직 테스트

```
tests/
├── unit/
│   ├── config_manager/
│   │   ├── test_tts_configs.py
│   │   ├── test_asr_configs.py
│   │   └── test_agent_configs.py
│   └── factories/
│       ├── test_agent_factory.py
│       ├── test_tts_factory.py
│       └── test_asr_factory.py
```

**포함 내용**:
1. Pydantic 모델 검증 테스트
2. 각 Factory의 생성 로직 테스트
3. 잘못된 설정 처리 테스트

**예상 소요**: 6-8시간

---

### Phase 3: Engine Contract Tests

**목표**: 각 엔진 구현체가 인터페이스 계약을 준수하는지 검증

> **중요**: 모든 테스트는 네트워크 접근이나 모델 다운로드 없이 실행되어야 함.
> 실제 엔진 클래스 인스턴스화는 API 키나 heavy dependencies가 필요하므로,
> **stub/fake 구현체**를 사용하거나 **인터페이스 계약만 정적으로 검증**해야 함.

```
tests/
├── unit/
│   └── engines/
│       ├── test_tts_interface_contract.py
│       ├── test_asr_interface_contract.py
│       └── test_llm_interface_contract.py
│   └── stubs/
│       ├── fake_tts.py          # 테스트용 TTS stub
│       ├── fake_asr.py          # 테스트용 ASR stub
│       └── fake_llm.py          # 테스트용 LLM stub
```

**테스트 전략** (네트워크 없이 실행):
```python
import inspect
from open_llm_vtuber.tts.tts_interface import TTSInterface
from open_llm_vtuber.tts import azure_tts, edge_tts, melo_tts  # 모듈만 import

# 방법 1: 클래스가 인터페이스를 상속하는지 정적 검증
@pytest.mark.parametrize("module,class_name", [
    (azure_tts, "AzureTTS"),
    (edge_tts, "EdgeTTS"),
    (melo_tts, "MeloTTS"),
])
def test_tts_class_inherits_interface(module, class_name):
    """엔진 클래스가 TTSInterface를 상속하는지 검증 (인스턴스화 없음)"""
    engine_class = getattr(module, class_name)
    assert issubclass(engine_class, TTSInterface)

# 방법 2: 필수 메서드 시그니처 검증
def test_tts_interface_has_required_methods():
    """인터페이스가 필수 메서드를 정의하는지 검증"""
    assert hasattr(TTSInterface, 'async_generate_audio')
    assert hasattr(TTSInterface, 'generate_audio')

    # 메서드가 async인지 확인
    sig = inspect.signature(TTSInterface.async_generate_audio)
    assert 'text' in sig.parameters

# 방법 3: Stub 구현체로 계약 테스트
class FakeTTS(TTSInterface):
    """테스트용 TTS stub - 실제 API 호출 없음"""
    async def async_generate_audio(self, text: str) -> bytes:
        return b"fake_audio_data"

    def generate_audio(self, text: str) -> bytes:
        return b"fake_audio_data"

async def test_tts_contract_with_stub():
    """Stub으로 인터페이스 계약 검증"""
    tts = FakeTTS()
    result = await tts.async_generate_audio("test")
    assert isinstance(result, bytes)
```

**예상 소요**: 8-10시간

---

### Phase 4: Core Logic Tests

**목표**: 핵심 비즈니스 로직 테스트

```
tests/
├── unit/
│   └── core/
│       ├── test_basic_memory_agent.py
│       ├── test_service_context.py
│       └── test_conversation_utils.py
├── integration/
│   └── test_single_conversation.py
```

**포함 내용**:
1. BasicMemoryAgent 메서드별 단위 테스트
2. ServiceContext 초기화 테스트
3. Conversation 유틸리티 함수 테스트

**예상 소요**: 15-20시간

---

### Phase 5: CI Integration

**목표**: GitHub Actions에 테스트 통합

```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install uv
        uses: astral-sh/setup-uv@v4
      - name: Install dependencies
        run: uv sync
      - name: Run tests
        run: uv run pytest tests/ -v --cov=src/open_llm_vtuber
```

**예상 소요**: 2-3시간

---

## 5. 우선순위 요약

| Phase | 내용 | 난이도 | 예상 시간 | ROI |
|-------|------|--------|----------|-----|
| **1** | Foundation + Utils | Low | 4-6h | **High** |
| **2** | Config & Factory | Low-Medium | 6-8h | **High** |
| **3** | Engine Contracts | Medium | 8-10h | Medium |
| **4** | Core Logic | High | 15-20h | Medium |
| **5** | CI Integration | Low | 2-3h | **High** |

**권장 순서**: Phase 1 → Phase 5 → Phase 2 → Phase 3 → Phase 4

(CI를 일찍 도입하면 이후 PR마다 자동 검증 가능)

---

## 6. 공용 Fixtures 설계 (conftest.py)

```python
# tests/conftest.py
import pytest
from pathlib import Path
from unittest.mock import AsyncMock, MagicMock

# === Config Fixtures ===
@pytest.fixture
def partial_system_config():
    """
    Partial system config for unit tests.
    NOTE: 이 fixture는 완전한 Config 검증을 통과하지 않음.
    개별 컴포넌트 테스트용으로만 사용.
    """
    return {
        "host": "localhost",
        "port": 12393,
        "config_alts_dir": "characters",
    }

@pytest.fixture
def sample_config_yaml(tmp_path):
    """
    Create a minimal valid config YAML for testing.
    NOTE: 전체 Config 검증에는 더 많은 필드가 필요함.
    실제 사용시 config_templates/conf.default.yaml 참조.
    """
    config_content = """
system_config:
  conf_version: 'v1.2.1'
  host: 'localhost'
  port: 12393
  config_alts_dir: 'characters'
  tool_prompts:
    live2d_expression_prompt: 'test_prompt'

character_config:
  conf_name: 'test_character'
  conf_uid: 'test_001'
  live2d_model_name: 'test_model'
  character_name: 'TestBot'
  persona_prompt: 'You are a test bot.'

  agent_config:
    conversation_agent_choice: 'basic_memory_agent'
    agent_settings:
      basic_memory_agent:
        llm_provider: 'ollama_llm'
        faster_first_response: true
        segment_method: 'pysbd'
        use_mcpp: false
    llm_configs:
      ollama_llm:
        base_url: 'http://localhost:11434/v1'
        model: 'test'

  asr_config:
    asr_model: 'sherpa_onnx_asr'
    sherpa_onnx_asr:
      model_type: 'transducer'

  tts_config:
    tts_model: 'pyttsx3_tts'
    pyttsx3_tts: {}

  vad_config:
    vad_model: 'silero_vad'

  tts_preprocessor_config:
    remove_special_char: true
"""
    config_file = tmp_path / "conf.yaml"
    config_file.write_text(config_content)
    return config_file

# === Mock Engine Fixtures ===
@pytest.fixture
def mock_tts_engine():
    """Mock TTS engine that returns dummy audio bytes."""
    engine = AsyncMock()
    engine.async_generate_audio.return_value = b"dummy_audio_data"
    return engine

@pytest.fixture
def mock_asr_engine():
    """Mock ASR engine that returns dummy transcription."""
    engine = AsyncMock()
    engine.async_transcribe_np.return_value = "Hello, world!"
    return engine

@pytest.fixture
def mock_llm():
    """Mock LLM that yields controlled responses."""
    async def mock_chat_completion(*args, **kwargs):
        yield "This is "
        yield "a test "
        yield "response."

    llm = MagicMock()
    llm.chat_completion = mock_chat_completion
    return llm

@pytest.fixture
def mock_live2d_model():
    """Mock Live2D model."""
    model = MagicMock()
    model.get_expression_list.return_value = ["happy", "sad", "neutral"]
    return model

# === Audio Fixtures ===
@pytest.fixture
def sample_audio_bytes():
    """16-bit PCM audio sample for testing."""
    import numpy as np
    sample_rate = 16000
    duration = 0.1  # 100ms
    samples = np.zeros(int(sample_rate * duration), dtype=np.int16)
    return samples.tobytes()
```

---

## 7. 테스트 네이밍 컨벤션

```
tests/
├── unit/                    # 단위 테스트 (외부 의존성 모킹)
│   ├── test_<module>.py
│   └── <subdir>/
│       └── test_<module>.py
├── integration/             # 통합 테스트 (여러 컴포넌트 연동)
│   └── test_<feature>.py
└── fixtures/                # 테스트 데이터
    ├── configs/
    └── audio/
```

**함수 네이밍**:
```python
def test_<function_name>_<scenario>_<expected_result>():
    # 예시
    def test_is_complete_sentence_with_period_returns_true():
    def test_filter_brackets_with_nested_brackets_removes_all():
    def test_agent_factory_with_invalid_choice_raises_error():
```

---

## 8. 다음 단계

이 문서를 기반으로:

1. **Phase 1 PR 준비**: 이 문서의 Phase 1 내용을 바탕으로 첫 PR 작성
2. **메인테이너와 논의**: 테스트 컨벤션, 디렉토리 구조에 대해 이슈 생성하여 논의
3. **점진적 확장**: 각 Phase를 작은 PR로 나누어 기여

---

*이 문서는 Open-LLM-VTuber 프로젝트에 테스트를 기여하기 위한 분석 결과입니다.*
