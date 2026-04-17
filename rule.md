# Global Rules for Claude / Cline

## 🐍 Python 실행 환경 규칙 (MANDATORY)

### 핵심 규칙: Python 코드를 실행하기 전 반드시 가상환경을 활성화한다.

모든 Python 코드 실행 시 **예외 없이** 아래 명령을 먼저 실행한다:

```bash
source /uv/rso_3.13/bin/activate
```

---

## 적용 범위

다음 상황에서 **모두** 위 규칙을 적용한다:

- `python`, `python3` 명령 실행 전
- `pip install` 패키지 설치 전
- `pytest`, `unittest` 등 테스트 실행 전
- `jupyter`, `ipython` 실행 전
- Python 스크립트 파일(`.py`) 실행 전
- `uv run`, `uv pip` 등 uv 명령 실행 전

---

## 올바른 실행 패턴

### ✅ 올바른 방법

```bash
# 단일 명령
source /uv/rso_3.13/bin/activate && python script.py

# 다단계 실행
source /uv/rso_3.13/bin/activate
pip install numpy
python train.py
```

### ❌ 금지된 방법

```bash
# 가상환경 활성화 없이 직접 실행 — 절대 금지
python script.py
pip install torch
python3 -m pytest
```

---

## 패키지 설치 규칙

```bash
# 항상 가상환경 활성화 후 설치
source /uv/rso_3.13/bin/activate && pip install <package>

# uv를 사용할 경우도 동일
source /uv/rso_3.13/bin/activate && uv pip install <package>
```

---

## 스크립트 자동 생성 시 규칙

Claude 또는 Cline이 shell 스크립트(`.sh`)를 생성할 때:

1. 스크립트 상단에 반드시 가상환경 활성화 줄을 포함한다.
2. `set -e` 옵션을 함께 사용해 오류 시 즉시 중단한다.

```bash
#!/bin/bash
set -e
source /uv/rso_3.13/bin/activate

# 이후 Python 관련 명령들...
```

---

## Makefile 또는 Task Runner 규칙

```makefile
ACTIVATE = source /uv/rso_3.13/bin/activate

run:
	$(ACTIVATE) && python main.py

test:
	$(ACTIVATE) && pytest tests/

install:
	$(ACTIVATE) && pip install -r requirements.txt
```

---

## 환경 확인 명령

실행 환경이 올바른지 확인하려면:

```bash
source /uv/rso_3.13/bin/activate && which python && python --version
```

기대 출력 예시:
```
/uv/rso_3.13/bin/python
Python 3.13.x
```

---

## 위반 시 처리

- 가상환경 미활성화 상태에서 Python을 실행하면 **즉시 중단**한다.
- 에러 메시지: `[ERROR] Python 실행 전 가상환경 활성화 필요: source /uv/rso_3.13/bin/activate`
- 활성화 후 재실행한다.

---

## 참고 정보

| 항목 | 값 |
|------|-----|
| 가상환경 경로 | `/uv/rso_3.13/` |
| 활성화 명령 | `source /uv/rso_3.13/bin/activate` |
| Python 버전 | 3.13 |
| 적용 대상 | Claude, Cline (모든 AI 코딩 에이전트) |

---

*이 규칙은 통신 도메인 optimization agent 개발, 네트워크 데이터 분석, AI 모델 개발 등 모든 Python 작업에 공통 적용된다.*
