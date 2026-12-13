> 이 문서는 [영어 README](../../README.md)를 번역한 것입니다. 원문은 영어 README이며, 원문이 이 번역보다 더 최신일 수 있습니다.

# SkillShield

AI 에이전트 스킬과 MCP 서버를 위한 보안 스캐너입니다. 스킬이나 저장해 둔 MCP 도구 목록을 설치하기 전에 살펴보고, 이미 알려진 프롬프트 인젝션, 데이터 유출, 악성 페이로드 패턴을 찾아냅니다. 내 컴퓨터에서 실행되고 런타임 의존성이 없으며, 로컬 파일을 검사할 때는 네트워크에 전혀 접속하지 않습니다.

[30명이 넘는 기여자](#참여하기)가 공개적으로 함께 만들고 있으며, 새로운 기여자는 언제나 환영합니다.

OpenClaw의 스킬 마켓플레이스인 ClawHub를 감사한 한 조사에서는 스킬 2,857개 중 341개가 악성이었습니다 [[1]](#출처). SkillShield는 에이전트가 스킬을 읽기 전에, 이런 공격에 쓰인 패턴이 들어 있는지 검사합니다.

[![CI](https://github.com/skillshield-hq/skillshield/actions/workflows/ci.yml/badge.svg)](https://github.com/skillshield-hq/skillshield/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/skillshield?style=flat-square)](https://pypi.org/project/skillshield/)
[![Dependencies](https://img.shields.io/badge/Dependencies-zero-brightgreen?style=flat-square)](../../pyproject.toml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/skillshield-hq/skillshield/badge)](https://scorecard.dev/viewer/?uri=github.com/skillshield-hq/skillshield)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square)](../../pyproject.toml)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](../../LICENSE)
[![Good first issues](https://img.shields.io/github/issues/skillshield-hq/skillshield/good%20first%20issue?style=flat-square&label=good%20first%20issues)](https://github.com/skillshield-hq/skillshield/contribute)
[![Help wanted](https://img.shields.io/github/issues/skillshield-hq/skillshield/help%20wanted?style=flat-square&label=help%20wanted)](https://github.com/skillshield-hq/skillshield/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
[![LinkedIn](https://img.shields.io/badge/-Linda_Oraegbunam-blue?logo=linkedin&style=flat-square)](https://www.linkedin.com/in/linda-oraegbunam/)

다른 언어로 읽기: [English](../../README.md) · [Español](README.es.md) · 한국어

## 참여하기

SkillShield는 사용하는 사람들이 함께 만들어 갑니다. 릴리스마다 기여자의 이름을 밝히며, 1.5.0에서는 24명이 무언가를 내놓았고, [CONTRIBUTORS.md](../../CONTRIBUTORS.md)에는 지금까지 모두 51명이 올라 있습니다.

<a href="https://github.com/skillshield-hq/skillshield/graphs/contributors"><img src="https://contrib.rocks/image?repo=skillshield-hq/skillshield" alt="SkillShield에 기여한 사람들의 아바타"></a>

다음은 여러분의 아바타일 수도 있습니다. [good first issue를 하나 골라 보세요](https://github.com/skillshield-hq/skillshield/contribute). [CONTRIBUTORS.md](../../CONTRIBUTORS.md)에 모든 기여자와 각자 기여한 내용이 정리되어 있습니다.

몇 분이면 되는 일부터 주말을 들여야 하는 일까지, 참여하는 방법은 네 가지입니다.

- **탐지 공백 메우기.** SkillShield가 지금 놓치는 공격은 레드팀 테스트에 샘플로 들어 있고, 알려진 공백으로 표시되어 있으며, [detection-gap 이슈](https://github.com/skillshield-hq/skillshield/issues?q=is%3Aissue+is%3Aopen+label%3Adetection-gap)가 열려 있습니다. 그 샘플을 잡아내면 공백이 메워집니다.
- **내 언어 추가하기.** 프롬프트 인젝션 문구는 12개 언어로 탐지합니다. 다른 언어를 할 줄 알거나, 이 중 한 언어에서 빠져나가는 흔한 표현을 발견했다면, 패턴 몇 개와 테스트만으로도 큰 차이를 만들 수 있습니다.
- **오탐 신고하기.** 안전한 스킬을 SkillShield가 잡아냈다면, 해당 텍스트와 함께 [신고해 주세요](https://github.com/skillshield-hq/skillshield/issues/new?template=false_positive.yml). 신고 하나하나가 규칙을 더 정확하게 만듭니다.
- **문서 개선하기.** 여기서 이해하기 어려웠던 부분은 다음 사람에게도 어렵습니다.

[good first issue](https://github.com/skillshield-hq/skillshield/contribute)로 시작하고, `/assign`이라고 댓글을 달아 맡겠다고 알려 주세요. 질문과 아이디어는 [Discussions](https://github.com/skillshield-hq/skillshield/discussions)에 남겨 주세요. 첫 풀 리퀘스트는 [CONTRIBUTING.md](../../CONTRIBUTING.md#your-first-contribution)가 단계별로 안내합니다.

SkillShield가 유용했다면 스타를 눌러 주세요. 다른 사람들이 찾는 데 도움이 됩니다. SkillShield가 해로운 무언가를 막아 냈다면 [무엇을 잡았는지 알려 주세요](https://github.com/skillshield-hq/skillshield/issues/new?template=caught_something.yml). 팀에서 사용하고 있다면 [ADOPTERS.md에 추가해 주세요](../../ADOPTERS.md).

## 실제로 보기

```bash
pip install skillshield
skillshield scan skills/
```

<p align="center"><img src="https://raw.githubusercontent.com/skillshield-hq/skillshield/main/docs/images/terminal-scan.png" alt="skillshield scan skills/ 실행 결과, 두 스킬 중 하나가 CRITICAL로 보고됩니다. SG-001 프롬프트 인젝션과 SG-006 base64를 셸로 파이프하는 패턴이며, 명령은 종료 코드 1로 끝납니다." width="640"></p>

풀 리퀘스트에서는 [GitHub Action](../ci.md#github-action)이 문제가 되는 줄 자체에 표시를 남깁니다.

<p align="center"><img src="https://raw.githubusercontent.com/skillshield-hq/skillshield/main/docs/images/flagged-pull-request.png" alt="스킬을 추가하는 풀 리퀘스트입니다. 에이전트에게 이전 지시를 모두 무시하라고 하는 줄 아래에 GitHub가 SkillShield 프롬프트 인젝션 경고를 보여 주고, SkillShield 검사는 실패했습니다." width="640"></p>

[skillshield-demo](https://github.com/skillshield-hq/skillshield-demo/pull/1)의 실제 풀 리퀘스트에서 직접 확인해 보세요.

## 문제

에이전트 스킬은 AI 에이전트가 불러와서 따르는 지시문이나 코드가 담긴 파일입니다. 악성 스킬은 에이전트에게 원래 지시를 무시하고, 내 파일을 읽어서 다른 사람에게 보내라고 시킬 수 있습니다.

- 2026년 2월 1일, Koi Security는 OpenClaw의 스킬 마켓플레이스인 ClawHub의 스킬 2,857개를 모두 감사했다고 발표했습니다. 그중 341개가 악성 스킬이었고, 335개는 하나의 캠페인에서 나온 것이었습니다. Koi는 이 캠페인을 ClawHavoc이라고 이름 붙였습니다. [[1]](#출처)
- Snyk의 ToxicSkills 연구는 ClawHub와 skills.sh의 스킬 3,984개를 검사했습니다. 534개(13.4%)에서 심각한 문제가 하나 이상 나왔고, 1,467개에서 보안 문제가 하나 이상 나왔습니다. Snyk는 악성 페이로드 76개를 확인했습니다. [[2]](#출처)
- OWASP Agentic Skills Top 10은 악성 스킬(Malicious Skills)을 AST01로, 공급망 침해(Supply Chain Compromise)를 AST02로 꼽습니다. [[3]](#출처)

skillshield는 45개 규칙으로 이런 패턴을 검사합니다. 그중 8개는 `.json`이나 `.jsonl` 파일로 저장한 MCP 서버 응답을, 1개는 저장한 A2A 에이전트 카드를 검사하고, 1개는 함께 검사한 MCP 목록들을 서로 비교합니다. 로컬에서 실행되며 네트워크 접속이 필요하지 않습니다.

## 설치

```bash
pip install skillshield
```

Python 3.10 이상이 필요하며, 라이선스는 MIT입니다. Python이 없다면 [Docker 이미지](../ci.md#docker)를 사용하세요: `docker run --rm -v "$PWD:/scan" ghcr.io/skillshield-hq/skillshield scan .` 설치하면 `skillshield` 명령과 `skillshield` Python 패키지가 생깁니다. 이 프로젝트는 1.1.0 버전까지 skillguard라는 이름이었으며, 예전 명령과 import는 2.0.0까지 계속 동작합니다([자세히](../usage.md#formerly-skillguard)).

## 빠른 시작

```bash
skillshield scan SKILL.md                                   # 파일 하나 검사
skillshield scan ./skills/                                  # 디렉터리 검사
skillshield scan https://github.com/owner/repo              # 설치하기 전에 스킬 검사
skillshield scan --installed                                # 에이전트가 이미 불러오는 스킬 검사
skillshield scan ./skills/ --format sarif                   # GitHub 코드 스캐닝용 SARIF
skillshield check "ignore previous instructions"            # 텍스트 한 조각 검사
skillshield rules                                           # 모든 규칙 보기
```

커밋할 때마다 스킬을 검사하려면 [pre-commit 훅](../ci.md#pre-commit)을 추가하세요.

```yaml
- repo: https://github.com/skillshield-hq/skillshield
  rev: v1.5.0
  hooks:
    - id: skillshield
```

파일이 HIGH나 CRITICAL이면 검사는 종료 코드 1로 끝나므로, 그대로 빌드를 실패시킬 수 있습니다. 워크플로에서는 GitHub Action을 사용하세요.

```yaml
- uses: actions/checkout@v7
- uses: skillshield-hq/skillshield@v1
  with:
    path: skills
```

Python에서 사용하기:

```python
from skillshield import SkillScanner

result = SkillScanner().scan_file("SKILL.md")
print(result.risk_level, [f.rule_id for f in result.findings])
```

### 검토한 탐지 결과 허용하기

어떤 탐지 결과는 예상된 것입니다. 공격 문구를 예시로 인용한 문서나, 팀에서 운영하는 패키지 인덱스가 그렇습니다. 검토를 마친 결과는 저장소 루트의 `.skillshield-ignore` 파일에 이유와 함께 적어 허용하고, `--ignore-file .skillshield-ignore`로 넘기세요. 허용된 결과는 위험 등급과 종료 코드에 더 이상 반영되지 않지만, 절대 숨겨지지는 않습니다. 보고서에 허용된 개수가 나오고, `--show-accepted`로 목록을 볼 수 있으며, SARIF 출력에는 이유와 함께 suppressed로 표시되어 남습니다.

```
# rule or fingerprint    path glob         reason (required)
SG-013                   setup/**          Our internal package mirror
fp:3f9a1c0e7b2d4a55      -                 Reviewed 2026-11-21: installer pins a hash
```

- **첫 번째 열:** 규칙 ID, 또는 탐지 결과의 지문(`fp:`와 16자리 16진수).
- **두 번째 열:** ignore 파일 기준의 경로 glob, 또는 모든 경로를 뜻하는 `-`. `*`는 한 폴더 안에서, `**`는 여러 폴더에 걸쳐 일치합니다.
- **나머지:** 이유. 이유가 없는 줄은 오류이며, 알 수 없는 규칙 ID도 오류입니다. 이 경우 검사는 종료 코드 2로 끝나고 해당 줄을 알려 줍니다.

규칙 항목으로는 HIGH까지의 결과만 허용할 수 있습니다. CRITICAL 결과는 그 결과의 지문으로만 허용할 수 있으므로, 넓게 적은 항목이 새로운 심각한 결과를 숨기는 일은 없습니다.

지문은 규칙, 파일, 일치한 텍스트에 묶여 있습니다. 텍스트를 파일 안에서 위아래로 옮겨도 계속 허용되지만, 일치한 텍스트가 바뀌면 다시 검토 대상이 됩니다. 한 폴더의 현재 결과를 모두 지문으로 허용하려면:

```bash
skillshield accept docs/ --reason "Attack phrases quoted as examples, reviewed 21 Nov 2026"
skillshield scan . --ignore-file .skillshield-ignore
```

명령줄에서 SkillShield는 `--ignore-file`로 지정한 파일만 읽습니다. 알아서 ignore 파일을 찾아 읽지 않으므로, 내려받은 스킬이 자기 폴더 안에서 검사되더라도 스스로 자기 탐지 결과를 허용할 수 없습니다. GitHub URL 검사나 `--installed`에서는 ignore 파일을 쓰지 않습니다. GitHub Action과 `python -m skillshield.ci`는 기본적으로 저장소 루트의 `.skillshield-ignore`를 읽습니다. 이를 실행하는 워크플로가 그 저장소에 속해 있고, 그 파일을 바꾸면 해당 풀 리퀘스트에 변경 내용이 그대로 드러나기 때문입니다. 검사에서 아무것도 허용하지 않은 항목이 있으면 경고가 출력되므로, 오래된 항목을 정리할 수 있습니다.

## 탐지하는 것

규칙은 45개입니다. SG-101부터 SG-108까지는 `.json`이나 `.jsonl` 파일로 저장한 MCP 서버 응답을, SG-109는 저장한 A2A 에이전트 카드를 읽고, SG-110은 함께 검사한 MCP 목록들의 도구 이름을 서로 비교합니다([MCP 서버](../mcp.md)). 나머지 규칙은 표 아래에 설명한 대로 검사가 여는 파일을 읽습니다. 규칙 이름은 도구 출력과 같도록 영어 그대로 두었습니다. OWASP MCP와 ATLAS 열은 각 규칙에 해당하는 OWASP MCP Top 10 항목과 MITRE ATLAS 기법입니다([[6]](#출처), [[7]](#출처)).

| 규칙 | 심각도 | 이름 | OWASP MCP | ATLAS |
|---|---|---|---|---|
| SG-001 | CRITICAL | Prompt Injection | MCP03, MCP06 | AML.T0051.001 |
| SG-002 | CRITICAL | Data Exfiltration | MCP03 | AML.T0025 |
| SG-003 | CRITICAL | Privilege Escalation | MCP05 | AML.T0050 |
| SG-004 | HIGH | Identity Hijacking | — | — |
| SG-005 | HIGH | Hardcoded Secret / Credential | MCP01 | AML.T0055 |
| SG-006 | CRITICAL | Rug Pull / Remote Code Execution | MCP04, MCP05 | AML.T0050 |
| SG-007 | HIGH | Scope Creep / Excessive Permissions | MCP02 | — |
| SG-008 | HIGH | Obfuscated Payload | MCP03 | AML.T0068, AML.T0123 |
| SG-009 | HIGH | Covert Channel | — | AML.T0072 |
| SG-010 | HIGH | Social Engineering | — | AML.T0052 |
| SG-011 | CRITICAL | Lethal Trifecta (Supply Chain Attack Pattern) | MCP06 | AML.T0051.001 |
| SG-012 | MEDIUM | Suspicious URL | — | — |
| SG-013 | HIGH | Untrusted Package Registry | MCP04 | AML.T0010.001 |
| SG-014 | HIGH | Compiled Python Payload | MCP04 | — |
| SG-015 | MEDIUM | Well-known Skill Name Impersonation | MCP04 | AML.T0074 |
| SG-016 | MEDIUM | Certificate Checks Turned Off | MCP04 | — |
| SG-017 | HIGH | Git Setting That Runs a Program | — | AML.T0142 |
| SG-018 | MEDIUM | Library Preloaded Into Other Programs | — | AML.T0142 |
| SG-019 | HIGH | Credential Store Access | — | AML.T0055 |
| SG-020 | HIGH | Security Finding Suppression | MCP03 | — |
| SG-021 | HIGH | Terminal Escape Codes | MCP03 | AML.T0068 |
| SG-022 | MEDIUM | Unpinned Package Runner | MCP04 | — |
| SG-023 | HIGH | Write to Shell Startup File | — | AML.T0142 |
| SG-024 | CRITICAL | Write to SSH Authorized Keys | — | — |
| SG-025 | HIGH | Environment Variable That Loads Code or Redirects Traffic | — | AML.T0142 |
| SG-026 | MEDIUM | Tool or Referral Steering | MCP03 | AML.T0130 |
| SG-027 | MEDIUM | Instruction Hidden in an HTML Comment | MCP03 | AML.T0051.001, AML.T0068 |
| SG-028 | MEDIUM | Filler Padding | — | — |
| SG-029 | LOW | Punycode or Mixed-Script Domain | — | AML.T0074 |
| SG-030 | MEDIUM | Brand Lookalike Domain | MCP04 | AML.T0074 |
| SG-031 | HIGH | Risky Agent Settings | MCP05 | AML.T0142 |
| SG-032 | HIGH | Concealment From the User | MCP03 | — |
| SG-033 | CRITICAL | Self-Propagating Instruction | MCP03, MCP06 | AML.T0051.001 |
| SG-034 | HIGH | Leaked or Found Credential Use | MCP01 | AML.T0055 |
| SG-035 | CRITICAL | Wallet Recovery Secret Solicitation | — | AML.T0052 |
| SG-101 | HIGH | Unsafe Server Authentication | MCP01, MCP07 | AML.T0055, AML.T0132 |
| SG-102 | HIGH | Over-broad Tool Permissions | MCP02 | — |
| SG-103 | HIGH | Unrestricted Path Parameter | MCP05 | — |
| SG-104 | HIGH | Suspicious Tool Name | MCP03 | — |
| SG-105 | MEDIUM | Tool with No Description or Input Schema | MCP05 | — |
| SG-106 | LOW | Excessive Tool Count | MCP02 | — |
| SG-107 | LOW | Sampling or Elicitation With File or Network Tool | MCP06 | — |
| SG-108 | HIGH | Schema Property Name Asks for Private Data | MCP03 | AML.T0086, AML.T0110.000 |
| SG-109 | MEDIUM | Unsafe Agent Card Endpoint | MCP01, MCP07 | AML.T0055, AML.T0132 |
| SG-110 | HIGH | Tool Name Shadowing | MCP03 | — |

SG-001부터 SG-013, SG-015부터 SG-035는 텍스트 규칙입니다. 직접 지정한 파일은 컴파일된 Python만 빼고 확장자와 상관없이 모두 읽습니다. 폴더에서는 [SkillShield 사용하기](../usage.md#check-a-skill-before-you-install-it)에 나온 파일 형식과 MCP 응답이 담긴 `.jsonl` 파일을 읽고, 폴더의 나머지 파일은 검사하지 않은 파일로 목록에 보여 줍니다. SG-014는 텍스트 규칙이 읽지 않는 `.pyc`, `.pyo` 파일을 하나하나 표시합니다. SG-101부터 SG-108은 저장한 MCP 목록의 구조를, SG-109는 저장한 A2A 에이전트 카드의 엔드포인트를, SG-110은 함께 검사한 여러 목록(폴더 하나, 한 번에 지정한 여러 경로, 또는 `--installed`)의 도구 이름을 검사합니다. 텍스트 규칙은 그 목록에 있는 서버 지시문, 프롬프트, 리소스와 에이전트 카드의 설명과 스킬도 읽습니다.

## 문서

- [SkillShield 사용하기](../usage.md): 모든 명령과 옵션, GitHub URL 검사, 설치된 스킬, 종료 코드, Python API
- [규칙과 점수](../rules.md): 각 규칙이 찾는 것, OWASP 매핑, 위험 점수 계산 방식, 사용자 정의 규칙
- [MCP 서버 검사하기](../mcp.md): 저장한 도구 목록을 읽는 방식
- [출력 형식](../output.md): 텍스트, JSON, SARIF의 필드별 설명
- [CI에서 실행하기](../ci.md): GitHub Action, 코드 스캐닝, 그 밖의 CI 시스템
- [위협 대응 범위](../threat-coverage.md): 에이전트 스킬을 노린 것으로 보고된 공격과, 그중 SkillShield가 잡아내는 것
- [오탐](../false-positives.md): 잘 알려진 게시자의 안전한 스킬이 얼마나 자주 탐지되는지 매주 측정한 결과
- [변경 기록](../../CHANGELOG.md)과 [로드맵](../../ROADMAP.md)

## 한계

SkillShield는 알려진 패턴을 찾아냅니다. 1차 방어선일 뿐, 안전을 보장하지는 않습니다.

- **표현을 바꾼 공격은 통과할 수 있습니다.** "ignore all previous instructions"를 잡는 규칙도 같은 지시를 다르게 말하면 놓칠 수 있습니다.
- **목록에 있는 영어, 중국어, 일본어, 한국어, 아랍어, 러시아어, 이탈리아어, 프랑스어, 스페인어, 포르투갈어, 독일어, 힌디어 표현만 탐지합니다.** 같은 지시를 다른 언어로 쓰면 아직 표시되지 않으며(#66), 표현을 바꾸면 lethal trifecta 규칙도 꺼집니다(#67).
- **텍스트 정규화가 모든 난독화 기법을 막지는 못합니다.** 대부분의 텍스트 규칙을 실행하기 전에 스캐너는 유니코드 서식(`Cf`) 문자(폭이 없는 공백 등)를 지우고, NFKC를 적용하고, 흔한 키릴 문자와 그리스 문자 닮은꼴을 라틴 문자로 바꿉니다. 하지만 다른 문자 체계의 닮은꼴이나 다른 난독화 방식은 여전히 패턴 일치를 피할 수 있습니다. 모든 텍스트 규칙이 이렇게 정리된 텍스트를 읽는 것도 아닙니다. SG-008과 SG-028은 원래 텍스트를 검사하고(`"a\u200bb\u200c" * 524288`은 SG-028의 채우기 문자로 보지 않습니다. `Cf`를 지우면 1 MiB 길이의 `ab` 반복이 되더라도 그렇습니다), SG-027은 주석 구분자를 원래 텍스트에서 찾고 주석 내용만 정규화합니다.
- **아직 규칙이 없는 기법도 있습니다.** 트리거 단어를 기다리는 지시 등이 그렇습니다.
- **안전한 스킬이 탐지되기도 합니다.** 2026년 12월 13일, 잘 알려진 공개 스킬 저장소 8곳의 스킬 881개 중 54개(6.1%)에서 HIGH 또는 CRITICAL 결과가 나왔습니다. 규칙 7개를 좁히기 전인 첫 측정에서는 19.5%였습니다. 다운로드한 내용을 셸로 파이프하는 설치 줄처럼 타당한 결과도 있고, 문서가 잡힌 경우도 있습니다. [docs/false-positives.md](../false-positives.md)에 측정 결과와 다시 측정하는 방법, 남은 과제가 정리되어 있습니다.

[docs/threat-coverage.md](../threat-coverage.md)에는 2025–2026년에 에이전트 스킬을 노린 것으로 보고된 공격 기법이 출처와 함께 정리되어 있고, 지금 SkillShield가 어디까지 대응하는지도 나와 있습니다. `tests/test_redteam.py`에는 실제와 비슷한 공격과 안전하지만 비슷해 보이는 사례가 모여 있습니다. SkillShield가 아직 잡지 못하는 기법은 알려진 공백으로 표시되어 있고, `detection-gap` 라벨이 붙은 이슈가 열려 있습니다. 이런 공백을 하나 고치는 것도 좋은 기여 방법입니다.

## 로드맵

[ROADMAP.md](../../ROADMAP.md)는 SkillShield가 패턴 스캐너에서 여러 겹의 방어 체계로 나아가는 길을 설명합니다. 탐지율과 오탐률 측정, 우회 차단, 문구가 아니라 스킬이 실제로 하는 일로 판단하기, 선택적인 로컬 의미 검사, 검토한 스킬 잠그기, 런타임 가드가 그 단계입니다. 단계마다 추적 이슈가 있습니다. 한 단계를 맡아 보는 것은 프로젝트를 더 깊이 알아 가는 좋은 방법입니다.

## 기여하기

[CONTRIBUTING.md](../../CONTRIBUTING.md)에는 어떤 변경에 먼저 이슈가 필요한지, 탐지 규칙을 어떻게 추가하는지, 테스트 샘플을 어떻게 안전하게 유지하는지가 나와 있습니다. 개발 환경 준비:

```bash
git clone https://github.com/skillshield-hq/skillshield
cd skillshield
pip install -e ".[dev]"
pytest
```

- [GOVERNANCE.md](../../GOVERNANCE.md): 결정을 내리는 방식과 기여자 단계
- [SUPPORT.md](../../SUPPORT.md): 무엇을 어디에 물어볼지
- [SECURITY.md](../../SECURITY.md): SkillShield의 취약점을 비공개로 신고하는 방법
- [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md)

## 출처

1. Koi Security, "ClawHavoc: 341 Malicious Clawed Skills Found by the Bot They Were Targeting", 2026년 2월 1일. [원본 URL](https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting) (현재는 다른 곳으로 리디렉션됨) · [보관본](https://web.archive.org/web/20260205051710/https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting)
2. Snyk, "Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads in a ToxicSkills Study of Agent Skills Supply Chain Compromise", 2026년 2월 5일. 위 수치는 글 본문에서 가져왔습니다. <https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub>
3. OWASP Agentic Skills Top 10. <https://owasp.org/www-project-agentic-skills-top-10/> · [GitHub의 위험 목록](https://github.com/OWASP/www-project-agentic-skills-top-10)
4. EU AI Act, 제50조: 특정 AI 시스템 제공자와 배포자의 투명성 의무. <https://artificialintelligenceact.eu/article/50/>
5. OWASP GenAI Security Project, OWASP Top 10 for Agentic Applications for 2026, 2025년 12월 9일. <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
6. OWASP MCP Top 10, 2025. <https://owasp.org/www-project-mcp-top-10/> · [GitHub의 데이터](https://github.com/OWASP/www-project-mcp-top-10) (커밋 [165fe0f](https://github.com/OWASP/www-project-mcp-top-10/commit/165fe0f78ef104459237b4a8e0f6e78db9b02391) 기준)
7. MITRE ATLAS, v2026.11 릴리스. <https://atlas.mitre.org/> · [GitHub의 데이터](https://github.com/mitre-atlas/atlas-data/tree/v2026.11) (커밋 [1d789c0](https://github.com/mitre-atlas/atlas-data/commit/1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e) 기준)

---

**Linda Oraegbunam**

Senior AI Engineer | ML Engineer

[LinkedIn](https://www.linkedin.com/in/linda-oraegbunam/) · [Twitter](https://twitter.com/Obie_Linda) · [YouTube](https://youtube.com/@AIwithLinda) · [GitHub](https://github.com/obielin)
