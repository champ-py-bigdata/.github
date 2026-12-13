<div align="center">

# 파이썬을 활용한 빅데이터 분석

**팀 프로젝트 저장소**

과정에서 함께 만든 팀 프로젝트와, 프로젝트가 끝난 뒤 이어서 고도화한 결과물까지 한곳에 모아 둡니다.

</div>

---

## 과정 정보

| 훈련기관 | 훈련유형 | 훈련기간 | NCS 직무 |
|:---:|:---:|:---:|:---:|
| 광운대학교 | 국가인적자원개발컨소시엄 | 2025.06.25 ~ 2025.08.27<br><sub>40일 · 320시간</sub> | 빅데이터분석 |

---

## 팀원

<div align="center">

<table>
  <tr>
    <td align="center" width="120"><a href="https://github.com/y5dmc-3x7tf"><img src="https://github.com/y5dmc-3x7tf.png?size=160" width="80" height="80" alt="김도환"><br><b>김도환</b></a></td>
    <td align="center" width="120"><a href="https://github.com/ansehun11"><img src="https://github.com/ansehun11.png?size=160" width="80" height="80" alt="안세훈"><br><b>안세훈</b></a></td>
    <td align="center" width="120"><a href="https://github.com/idbswnd1000"><img src="https://github.com/idbswnd1000.png?size=160" width="80" height="80" alt="이윤중"><br><b>이윤중</b></a></td>
    <td align="center" width="120"><a href="https://github.com/syeonris72"><img src="https://github.com/syeonris72.png?size=160" width="80" height="80" alt="장수연"><br><b>장수연</b></a></td>
  </tr>
</table>

</div>

---

## 프로젝트 한눈에 보기

| 프로젝트 | 한 줄 소개 | 상태 |
|---|---|:---:|
| [팔자픽 (PaljaPick)](https://github.com/champ-py-bigdata/paljapick) | 사주 기반 고민 상담 챗봇 | 진행 중 |

<!--
새 프로젝트를 추가할 때:
1. 위 표에 한 줄을 추가합니다. (상태 예: 완료 / 진행 중 / 보관)
2. 아래 "프로젝트 소개"에 같은 형식으로 "### [서비스 이름](레포 링크)" 섹션을 추가합니다.
-->

---

## 프로젝트 소개

### [팔자픽 (PaljaPick)](https://github.com/champ-py-bigdata/paljapick)

> 상담 주제를 고르면 내 사주를 바탕으로 고민을 상담해 주는 챗봇

**구성** 사주 엔진 · 멀티 에이전트 · 웹 상담 화면<br>
**기술** Django · LangGraph · OpenAI · PostgreSQL + pgvector

**개발 단계**

| 단계 | 버전 | 참여 | 내용 |
|---|:---:|---|---|
| 1단계 · 팀 프로젝트 | [`v1.0`](https://github.com/champ-py-bigdata/paljapick/tree/v1.0)<br><sub>[원본 레포](https://github.com/y5dmc-3x7tf/paljapick-team2)</sub> | 김도환 · 안세훈 · 이윤중 · 장수연 | 사주 정보 등록, 카테고리별 상담, OpenAI 상담 답변 |
| 2단계 · 고도화 | `main` | 장수연 | 사주 엔진 · 멀티 에이전트 · RAG 구조로 재설계 |

**핵심 기능** (2단계 기준)

- **사주 엔진**: 절기 · 네 기둥 · 신강약 · 대운은 코드로 계산하고, LLM은 해석만 담당
- **멀티 에이전트**: Router → SajuAnalyst → Retriever → Counselor → Verifier (LangGraph)
- **RAG**: 명리 지식 문서를 하이브리드 검색(키워드 + 벡터)해 답변 근거로 사용
- **근거 카드 · 스트리밍**: 사주 근거와 지식 출처를 카드로 보여 주고, 답변을 실시간 표시

---

## 기술 스택

<div align="center">

<sub>BACKEND</sub><br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)

<sub>LLM · RAG</sub><br>
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)

<sub>DEVOPS · INFRA</sub><br>
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>
