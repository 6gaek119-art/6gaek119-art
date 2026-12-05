<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3200&pause=900&color=4F8CFF&center=true&vCenter=true&width=640&lines=AI+Security+%C2%B7+Deepfake+Defense;Privacy-first+AI+Automation;HR+%26+Medical+Chart+Automation+with+AI;AI+vs+AI%3A+protect+your+photos+before+you+post" alt="AI Security · Privacy-first AI Automation">

# Jamie Jung

**AI Security · Data Protection · Privacy-first AI Automation**<br>사진 한 장, 데이터 한 줄로 사람이 다치지 않는 기술을 만듭니다

[![ProtectKit](https://img.shields.io/badge/ProtectKit-대표_프로젝트-0b1220?style=for-the-badge&logo=github&logoColor=white)](https://github.com/6gaek119-art/protectkit)
[![Release](https://img.shields.io/github/v/release/6gaek119-art/protectkit?style=for-the-badge&color=4f8cff&label=latest)](https://github.com/6gaek119-art/protectkit/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/6gaek119-art/protectkit/ci.yml?style=for-the-badge&label=tests)](https://github.com/6gaek119-art/protectkit/actions)

</div>

```text
$ whoami
> AI security builder — using AI to protect people and their data

$ cat focus.txt
> deepfake defense      · 생성형 AI의 사진 악용을 사전에 방해
> data protection       · 개인정보·민감정보 비식별화, 최소 수집, 로컬 처리
> AI HR automation      · 노무 업무(근태·급여·계약 서류) 자동화
> AI medical charting   · 진료 기록 정리·요약 자동화 (의료진 검토 전제)
> media provenance      · 워터마크·전자서명으로 원본 증명
```

## 🛡️ Featured Project

<table>
<tr>
<td width="100%">

### [ProtectKit](https://github.com/6gaek119-art/protectkit) — 딥페이크·AI 사진 악용 방지 올인원 도구

누군가 내 사진을 ChatGPT 같은 AI에 올려 딥페이크를 요청하는 상황에 대비해,
SNS에 올리기 전에 여러 겹의 보호를 걸어 두는 **무료 오픈소스**입니다.

| 레이어 | 하는 일 |
|---|---|
| 🔍 Safety check | GPS·기종·촬영 시간 메타데이터 제거, 해상도 축소, 얼굴 노출 경고 |
| 🧠 AI cloaking | CLIP·SigLIP·Stable Diffusion·FLUX 인코더 동시 교란 |
| 🙂 Face shield | 얼굴 인식 모델이 다른 사람으로 인식하도록 방해 |
| 🔏 Provenance | 크롭·압축에도 버티는 보이지 않는 워터마크 + Ed25519 서명 증명서 |
| 🔄 Auto update | 5일마다 모든 테스트를 통과한 개선 버전 자동 배포 |

</td>
</tr>
</table>

## 🧭 Focus Areas

| 분야 | 하는 일 | 상태 |
|---|---|---|
| 🛡️ **Deepfake Defense** | 사진이 AI로 악용되지 않도록 사전 방해 + 원본 증명 | ✅ [ProtectKit](https://github.com/6gaek119-art/protectkit) 공개 |
| 🔐 **Data Protection** | 개인정보·민감정보 탐지와 비식별화(가명·마스킹), 최소 수집·로컬 우선 설계 | 🗺️ 준비 중 |
| 🧾 **AI 노무 자동화** | 근태·급여 계산, 근로계약서 등 노무 서류 초안 작성, 법령 변경 알림 | 🗺️ 준비 중 |
| 🏥 **AI 병원 차트 자동화** | 진료 메모·음성 기록을 구조화된 차트 초안으로 정리, 환자 정보 비식별화 | 🗺️ 준비 중 |

> 노무·의료 자동화는 **사람의 최종 검토를 전제로 한 업무 보조 도구**를 지향합니다.
> 의료·건강 정보와 근로자 정보는 「개인정보 보호법」상 민감정보·개인정보로 보호되므로,
> 모든 설계는 **동의 기반 처리, 비식별화, 접근 통제, 로컬·온프레미스 처리**를 기본 원칙으로 합니다.
> AI가 진단·법률 판단을 대신하지 않습니다.

## 🧰 Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LLM](https://img.shields.io/badge/LLM-automation-10a37f?style=flat-square&logo=openai&logoColor=white)
![Privacy](https://img.shields.io/badge/PII-de--identification-7c3aed?style=flat-square&logo=keepassxc&logoColor=white)
![Cryptography](https://img.shields.io/badge/Ed25519-signatures-111827?style=flat-square&logo=letsencrypt&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 🔐 Principles

- **Defense only** — 합성물을 만드는 기능은 만들지 않습니다.
- **Honest limits** — 비공개 AI에 대한 효과를 과장하지 않습니다. ([법적 고지](https://github.com/6gaek119-art/protectkit/blob/main/LEGAL.md))
- **Local first** — 사진·서명 키·민감 데이터는 가능한 한 사용자의 기기 밖으로 나가지 않습니다.
- **Human in the loop** — 노무·의료처럼 결과가 사람에게 영향을 주는 분야에서 AI는 초안만 만들고, 결정은 사람이 합니다.

## 🤝 Contact

- 버그 제보·기능 제안: [ProtectKit Issues](https://github.com/6gaek119-art/protectkit/issues)
- 보안 취약점: [비공개 제보](https://github.com/6gaek119-art/protectkit/security/advisories/new)
- 🆘 디지털 성범죄 피해를 입으셨다면 국번 없이 **1366**(디지털성범죄피해자지원센터)

<div align="center">
<sub>Use only on your own photos or with consent · MIT License</sub>
</div>
