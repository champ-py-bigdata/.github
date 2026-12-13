# 파이썬을 활용한 빅데이터 분석 과정 팀 프로젝트

파이썬을 활용한 빅데이터 분석 과정에서 함께 만든 팀 프로젝트를 모아 두는 곳입니다.
팀 프로젝트가 끝난 뒤에도 이어서 고도화한 결과물까지 한곳에서 볼 수 있습니다.

## 👥 팀원

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/y5dmc-3x7tf">
        <img src="https://github.com/y5dmc-3x7tf.png" width="100" alt="김도환"><br>
        <b>김도환</b>
      </a><br>
      <sub>@y5dmc-3x7tf</sub>
    </td>
    <td align="center">
      <a href="https://github.com/ansehun11">
        <img src="https://github.com/ansehun11.png" width="100" alt="안세훈"><br>
        <b>안세훈</b>
      </a><br>
      <sub>@ansehun11</sub>
    </td>
    <td align="center">
      <a href="https://github.com/idbswnd1000">
        <img src="https://github.com/idbswnd1000.png" width="100" alt="이윤중"><br>
        <b>이윤중</b>
      </a><br>
      <sub>@idbswnd1000</sub>
    </td>
    <td align="center">
      <a href="https://github.com/syeonris72">
        <img src="https://github.com/syeonris72.png" width="100" alt="장수연"><br>
        <b>장수연</b>
      </a><br>
      <sub>@syeonris72</sub>
    </td>
  </tr>
</table>

## 📂 프로젝트 한눈에 보기

| 프로젝트 | 한 줄 소개 | 주요 기술 | 상태 |
|---|---|---|---|
| [🔮 팔자픽 (PaljaPick)](#-팔자픽-paljapick) | 내 사주를 바탕으로 고민을 상담해 주는 사주 상담 챗봇 | Django · OpenAI · LangGraph · RAG | 🚧 고도화 진행 중 |

<!--
새 프로젝트를 추가할 때:
1. 위 표에 한 줄을 추가합니다. (상태 예: ✅ 완료 / 🚧 진행 중 / 📦 보관)
2. 아래에 같은 형식으로 "### 아이콘 프로젝트 이름" 섹션을 추가합니다.
-->

---

### 🔮 팔자픽 (PaljaPick)

> 연애 · 금전 · 진로 · 건강 · 자아 · 마음 · 미래 · 결정 · 해석 중 상담 주제를 고르면, 내 사주를 바탕으로 상담해 주는 챗봇

📁 레포지토리: [champ-py-bigdata/paljapick](https://github.com/champ-py-bigdata/paljapick)

#### 1단계 · 팀 프로젝트 — [`v1.0`](https://github.com/champ-py-bigdata/paljapick/tree/v1.0)

과정 중 팀원 4명이 함께 만든 원본입니다. 팀 프로젝트 최종본은 `v1.0` 태그에 그대로 남아 있습니다.

- 사주 정보 등록과 카테고리별 상담 화면
- OpenAI API를 이용한 사주 상담 답변
- 기술: Python · Django · Django REST Framework · OpenAI API
- 참여: 김도환 · 안세훈 · 이윤중 · 장수연
- 원본 레포: [y5dmc-3x7tf/paljapick-team2](https://github.com/y5dmc-3x7tf/paljapick-team2)

#### 2단계 · 멀티 에이전트 + RAG 고도화 — `main` (`v1.0` 이후)

팀 프로젝트 결과물을 바탕으로 구조를 새로 설계해 이어서 개발하고 있습니다.

- **계산은 코드로, 해석은 LLM으로**: 절기·네 기둥·신강약·대운을 순수 파이썬 사주 엔진으로 계산하고, LLM은 계산 결과를 해석만 합니다.
- **멀티 에이전트**: Router → SajuAnalyst → Retriever → Counselor → Verifier로 이어지는 LangGraph 파이프라인
- **RAG**: 직접 작성한 명리 지식 문서를 하이브리드 검색(키워드 + 벡터)으로 찾아 답변 근거로 사용
- **근거 카드와 스트리밍**: 답변에 쓴 사주 근거와 지식 출처를 카드로 보여 주고, 진행 단계와 답변을 실시간으로 표시
- **화면 개편**: 디자인 토큰 기반의 새 홈·회원가입·명식표·상담 화면
- 기술: Django 5.2 · LangGraph · LangChain · OpenAI · PostgreSQL + pgvector · uv · pytest · Docker
- 참여: 장수연 ([@syeonris72](https://github.com/syeonris72))
