<div align="center">

# 파이썬을 활용한 빅데이터 분석

**팀 프로젝트 저장소**

과정에서 함께 만든 팀 프로젝트와, 프로젝트가 끝난 뒤 이어서 고도화한 결과물까지 한곳에 모아 둡니다.

</div>

---

## 과정 정보

| 항목 | 내용 |
|---|---|
| **과정명** | 파이썬을 활용한 빅데이터 분석 |
| **훈련기관** | 광운대학교 |
| **훈련유형** | 국가인적자원개발컨소시엄 |
| **훈련기간** | 2025.06.25 ~ 2025.08.27 |
| **훈련시간** | 40일 · 총 320시간 |
| **NCS 직무** | 빅데이터분석 (20010105) |

---

## 팀원

<div align="center">

<table>
  <tr>
    <td align="center" width="140"><a href="https://github.com/y5dmc-3x7tf"><img src="https://github.com/y5dmc-3x7tf.png?size=160" width="80" height="80" alt="김도환"></a></td>
    <td align="center" width="140"><a href="https://github.com/ansehun11"><img src="https://github.com/ansehun11.png?size=160" width="80" height="80" alt="안세훈"></a></td>
    <td align="center" width="140"><a href="https://github.com/idbswnd1000"><img src="https://github.com/idbswnd1000.png?size=160" width="80" height="80" alt="이윤중"></a></td>
    <td align="center" width="140"><a href="https://github.com/syeonris72"><img src="https://github.com/syeonris72.png?size=160" width="80" height="80" alt="장수연"></a></td>
  </tr>
  <tr>
    <td align="center" width="140"><b>김도환</b><br><sub><a href="https://github.com/y5dmc-3x7tf">@y5dmc-3x7tf</a></sub></td>
    <td align="center" width="140"><b>안세훈</b><br><sub><a href="https://github.com/ansehun11">@ansehun11</a></sub></td>
    <td align="center" width="140"><b>이윤중</b><br><sub><a href="https://github.com/idbswnd1000">@idbswnd1000</a></sub></td>
    <td align="center" width="140"><b>장수연</b><br><sub><a href="https://github.com/syeonris72">@syeonris72</a></sub></td>
  </tr>
</table>

</div>

---

## 프로젝트 한눈에 보기

| 프로젝트 | 한 줄 소개 | 주요 기술 | 상태 |
|---|---|---|---|
| [팔자픽 (PaljaPick)](https://github.com/champ-py-bigdata/paljapick) | 내 사주를 바탕으로 고민을 상담해 주는 사주 상담 챗봇 | Django · OpenAI · LangGraph · RAG | 고도화 진행 중 |

<!--
새 프로젝트를 추가할 때:
1. 위 표에 한 줄을 추가합니다. (상태 예: 완료 / 진행 중 / 보관)
2. 아래 "프로젝트 소개"에 같은 형식으로 "### [서비스 이름](레포 링크) — 한 줄 제목" 섹션을 추가합니다.
-->

---

## 프로젝트 소개

### [팔자픽 (PaljaPick)](https://github.com/champ-py-bigdata/paljapick) — 사주 기반 고민 상담 챗봇

> 연애 · 금전 · 진로 · 건강 · 자아 · 마음 · 미래 · 결정 · 해석 중 상담 주제를 고르면, 내 사주를 바탕으로 상담해 주는 챗봇

| 단계 | 버전 | 참여 | 기술 |
|---|---|---|---|
| **1단계** 팀 프로젝트 | [`v1.0`](https://github.com/champ-py-bigdata/paljapick/tree/v1.0) | 김도환 · 안세훈 · 이윤중 · 장수연 | Django · DRF · OpenAI API |
| **2단계** 멀티 에이전트 + RAG 고도화 | `main` | 장수연 | Django 5.2 · LangGraph · LangChain · OpenAI · PostgreSQL + pgvector · Docker |

**1단계 · 팀 프로젝트**

과정 중 팀원 4명이 함께 만든 원본입니다. 최종본은 `v1.0` 태그에 그대로 남아 있습니다. (원본 레포: [y5dmc-3x7tf/paljapick-team2](https://github.com/y5dmc-3x7tf/paljapick-team2))

- 사주 정보 등록과 카테고리별 상담 화면
- OpenAI API를 이용한 사주 상담 답변

**2단계 · 멀티 에이전트 + RAG 고도화**

팀 프로젝트 결과물을 바탕으로 구조를 새로 설계해 이어서 개발하고 있습니다.

- **계산은 코드로, 해석은 LLM으로**: 절기 · 네 기둥 · 신강약 · 대운은 순수 파이썬 사주 엔진이 계산하고, LLM은 그 결과를 해석만 합니다.
- **멀티 에이전트**: Router → SajuAnalyst → Retriever → Counselor → Verifier로 이어지는 LangGraph 파이프라인
- **RAG**: 직접 작성한 명리 지식 문서를 하이브리드 검색(키워드 + 벡터)으로 찾아 답변 근거로 사용
- **근거 카드 · 스트리밍**: 답변에 쓴 사주 근거와 지식 출처를 카드로 보여 주고, 진행 단계와 답변을 실시간으로 표시
- **화면 개편**: 디자인 토큰 기반의 새 홈 · 회원가입 · 명식표 · 상담 화면

---

## 기술 스택

| 분야 | 기술 |
|---|---|
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Backend** | ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white) |
| **LLM / RAG** | ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) |
| **Tooling** | ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
