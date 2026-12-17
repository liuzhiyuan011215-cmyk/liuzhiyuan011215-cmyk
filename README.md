# 안녕하세요, LIU ZHIYUAN(유지원)입니다 👋

한국교통대학교 소프트웨어전공 학생이며, **소프트웨어 개발자**를 목표로 공부하고 있습니다.
직접 겪은 불편(단어 암기, 앱 오디오 끊김, 보고서 정리)에서 문제를 찾고, **알고리즘 설계·자동화 테스트·오픈소스 협업**으로 끝까지 해결하는 개발을 지향합니다.

> 🇨🇳 중국 유학생 · 한국어 / 中文 / English · 희망 직무: 소프트웨어 개발자

---

## 🎯 희망 직무: 소프트웨어 개발자 (Software Engineer)

| 개발 역량 | 이를 증명하는 프로젝트 |
|---|---|
| **다국어 알고리즘 & 데이터 처리** | [CardMaker](https://github.com/liuzhiyuan011215-cmyk/CardMaker) (중·한 혼용 열 투영 분할 OCR `rapid_fusion.py`, 언어별 레이아웃 복원 `layout.py`), [knut-campus-guide](https://github.com/liuzhiyuan011215-cmyk/knut-campus-guide) (250건 → 178곳 정제) |
| **독립 검증 & 테스트로 품질 보증** | [CardMaker](https://github.com/liuzhiyuan011215-cmyk/CardMaker) (**pytest 238개** · 4개 사전 독립 대조 · 오프라인 사전 우선으로 API 비용 절감), [report2excel](https://github.com/liuzhiyuan011215-cmyk/report2excel) (합계 재계산 · 단가 ±35% 이상 탐지) |
| **오픈소스 PR & 팀 협업** | **DouDuo (⭐ 544 Stars · 57 Forks)** [PR #3](https://github.com/81199000/DouDuo/pull/3)·[PR #5](https://github.com/81199000/DouDuo/pull/5) 원작자 메인 병합, [campuse_place PR #2](https://github.com/skyhy0228/campuse_place/pull/2) 팀 프로젝트 기여 |
| **자동화 & 실전 배포** | [ai-briefing](https://github.com/liuzhiyuan011215-cmyk/ai-briefing) (GitHub Actions 정기 자동화 · 상태 파일 중복 방지), 웹 과제 5건 GitHub Pages 배포 |
| **실시간 스트리밍 & 데스크톱 앱** | [valorant-translator](https://github.com/liuzhiyuan011215-cmyk/valorant-translator) (실시간 음성 자막 · 무중단 재연결), PySide6 크로스플랫폼(Windows/macOS) |

## 🛠 기술 스택

- **언어**: Python · JavaScript · HTML/CSS · Swift (오픈소스 기여)
- **데스크톱 / 데이터 / OCR**: PySide6 · SQLite · PyMuPDF · RapidOCR · openpyxl · AnkiConnect
- **AI / API 연동**: Google Gemini (Live API 포함) · DashScope(Qwen) · 멀티모달 OCR
- **품질 / 협업 / 배포**: pytest · Git / GitHub Pull Request · GitHub Actions · GitHub Pages
- **개발 원칙**: AI 코딩 도구를 생산성 수단으로 활용하되, **요구 정의·핵심 알고리즘·실사용 경험 검증·테스트**는 직접 수행합니다. 대표작 CardMaker는 심사 이후 AI가 도운 커밋을 `(AI)`로 표기해 구분했습니다.

---

## ⭐ 대표 프로젝트 — CardMaker (졸업작품 · 캡스톤디자인)

**PDF·스캔본 단어장 → 다국어 OCR·4개 사전 독립 검증을 거친 Anki 카드 자동 생성 데스크톱 앱**

- **문제**: 중·한 혼용 단어장은 중국어에 띄어쓰기가 없어 일반 OCR 분할 시 좌우 구조 한자가 쪼개지고, LLM이 생성한 뜻에는 그럴듯한 오답(환각)이 섞임
- **해결**:
  - `rapid_fusion.py`: 순수 중문 분기 → 열 투영 분할 → 연속 한자 재병합 인식으로 다국어 혼용 OCR 정확도 확보
  - `layout.py`: 「글자는 유지, 공백만 정리」 원칙으로 중·일문/한·영문 규칙에 맞춰 문단 복원
  - `meaning_check.py`: **국립국어원 krdict · ECDICT · 위키낱말사전 · PanLex** 4개 외부 사전 독립 대조 → 미통과 카드 자동 해제
- **규모·품질**: 커밋 30여 개 · **pytest 238개 (API Key 없이 실행)** · Windows/macOS · 한/중/영 UI · 오프라인 사전 3종으로 API 호출 비용 절감
- **본인 역할**: 개인 프로젝트(기획·설계·구현·테스트·문서 전 과정). 심사 면담 이후 Windows 호환·한중 글자 2배 가중치·오탐 방지·오프라인 사전 추가를 직접 진행

👉 [저장소 보기](https://github.com/liuzhiyuan011215-cmyk/CardMaker)

---

## 📂 프로젝트 포트폴리오 (총 12개 · 엔지니어링 분야별 정리)

### 1. 핵심 데스크톱 앱 & 알고리즘 검증 (2)
| 프로젝트 | 핵심 내용 | 기술 스택 | 구분 |
|---|---|---|---|
| [CardMaker](https://github.com/liuzhiyuan011215-cmyk/CardMaker) | PDF 단어장 → 다국어 OCR·레이아웃·4개 사전 독립 검증 Anki 앱 (pytest 238개) | Python, PySide6, RapidOCR, SQLite, pytest | 캡스톤디자인(졸업작품) |
| [report2excel](https://github.com/liuzhiyuan011215-cmyk/report2excel) | 영업 보고서(사진/PDF) → 수식·합계 재계산·단가 ±35% 경고 Excel 변환 | Python, 멀티모달 LLM, SQLite, openpyxl, PySide6 | 개인 프로젝트 |

### 2. 오픈소스 기여 & 팀 협업 (2 · 원본 출처 및 본인 기여 명확 구분)
> 원본 코드와 프로젝트는 원작자·팀원의 것이며, 아래에는 **본인이 직접 기여한 부분만** 기재했습니다.

| 프로젝트 | 원본 (규모) | 본인 역할 및 기여 | 구분 |
|---|---|---|---|
| [DouDuo](https://github.com/liuzhiyuan011215-cmyk/DouDuo) | [81199000/DouDuo](https://github.com/81199000/DouDuo)<br>(**⭐ 544 Stars · 57 Forks**, iOS 앱) | **원작자 메인 PR 2건 공식 병합** (릴리스 노트 기여자 기재)<br>[#3](https://github.com/81199000/DouDuo/pull/3) v1.3.10: 배속 고정 · 백그라운드 재생 제어<br>[#5](https://github.com/81199000/DouDuo/pull/5) v1.3.13: 배속 무중단 **독립 오디오 엔진**(약 850줄, 리뷰 보류 후 수정·병합) | 오픈소스 기여 |
| [campuse_place](https://github.com/liuzhiyuan011215-cmyk/campuse_place) | [skyhy0228/campuse_place](https://github.com/skyhy0228/campuse_place)<br>(4인 협업 통합 사이트) | **중국어(유학생) 모드 구축**: 장소 173곳 번역 · 꿀팁 5건 ([knut-campus-guide](https://github.com/liuzhiyuan011215-cmyk/knut-campus-guide) 통합)<br>**확장 PR** [#2](https://github.com/skyhy0228/campuse_place/pull/2): 번역 100% 보완 · 혼밥 필터 · 랜덤 추천 + 테스트<br>※ React/TS 통합 메인 코드는 팀원(`skyhy0228`) 작성 | 팀 프로젝트 |

### 3. 자동화 파이프라인 & 실시간 스트리밍 도구 (2)
| 프로젝트 | 핵심 내용 | 기술 스택 | 구분 |
|---|---|---|---|
| [ai-briefing](https://github.com/liuzhiyuan011215-cmyk/ai-briefing) | 아침 뉴스 3건 요약 → 카카오톡 자동 전송 (상태 파일 중복 방지 · 자동 재시도) | Python, Gemini, GitHub Actions, Kakao API | 개인 프로젝트 |
| [valorant-translator](https://github.com/liuzhiyuan011215-cmyk/valorant-translator) | 게임 팀원 음성 → 실시간 이중 자막 오버레이 (10분 세션 사전 교체 무중단 재연결) | Python, Gemini Live API, VB-Cable, 오버레이 UI | 개인 프로젝트 |

### 4. 웹 서비스 & 데이터 정제 · 온라인 배포 (6 · GitHub Pages 5건 배포)
| 프로젝트 | 핵심 내용 | 배포 / 구분 |
|---|---|---|
| [knut-campus-guide](https://github.com/liuzhiyuan011215-cmyk/knut-campus-guide) | 캠퍼스 데이터 250건 정규화 → 178곳 정리, 한/중 전환 웹 가이드 | [라이브 사이트](https://liuzhiyuan011215-cmyk.github.io/knut-campus-guide/) · 실무 과제 |
| [ai-portfolio](https://github.com/liuzhiyuan011215-cmyk/ai-portfolio) | JSON 기반 확장형 단일 페이지 웹 포트폴리오 | [라이브 사이트](https://liuzhiyuan011215-cmyk.github.io/ai-portfolio/) · 실무 과제 |
| [library-loan](https://github.com/liuzhiyuan011215-cmyk/library-loan) | 도서관 대출·반납·연체·정지 규칙 시스템 (Python + 웹) | [라이브 사이트](https://liuzhiyuan011215-cmyk.github.io/library-loan/) · 실기 과제 |
| [room-booking](https://github.com/liuzhiyuan011215-cmyk/room-booking) | 강의실 예약·취소·시간표 충돌 검사 시스템 (Python + 웹) | [라이브 사이트](https://liuzhiyuan011215-cmyk.github.io/room-booking/) · 실기 과제 |
| [hacktoberfest-pomodoro](https://github.com/liuzhiyuan011215-cmyk/hacktoberfest-pomodoro) | 오프라인 단일 페이지 뽀모도로 타이머 + 할 일 관리 (MLH Hack Week 참가작) | 개인 프로젝트 |
| [dino-game](https://github.com/liuzhiyuan011215-cmyk/dino-game) | HTML5 Canvas 기반 달리기 웹 게임 (정적 웹 호스팅 실습) | [라이브 사이트](https://liuzhiyuan011215-cmyk.github.io/dino-game/) · 배포 실습 |

---

## 📫 연락처
- Email: [liuzhiyuan011215@gmail.com](mailto:liuzhiyuan011215@gmail.com)
- GitHub: [@liuzhiyuan011215-cmyk](https://github.com/liuzhiyuan011215-cmyk)
