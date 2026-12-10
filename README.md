<div align="center">

# 김은우 | Unoo Kim

**아이디어를 AI와 코드로 구체화하는 개발자입니다.**

LLM · RAG · AI Agent · Backend

<a href="mailto:cookie69819@gmail.com">
  <img src="https://img.shields.io/badge/Email-cookie69819%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" />
</a>
<a href="https://github.com/whitehole17">
  <img src="https://img.shields.io/badge/GitHub-whitehole17-181717?style=flat-square&logo=github&logoColor=white" />
</a>

</div>

---

## 👋 About Me

서강대학교에서 물리학과 컴퓨터공학을 공부하고 있습니다.  
LLM과 RAG, AI Agent를 활용해 사용자의 문제를 해결하는 서비스를 만드는 데 관심이 있습니다.  
팀 프로젝트에서 AI 기능 개발부터 백엔드 연동, 배포와 사용자 테스트까지 경험했습니다.

---

## 🚀 Projects

### 🗳️ Policity — 청년 대상 정책·뉴스 서비스
**2026.05–2026.06 · Team Leader**

20~30대 청년층의 정책·뉴스 탐색과 이해를 돕기 위해 정보 카드, RAG 챗봇, AI 토론 기능을 연결한 서비스입니다.

- 팀원들과 MySQL 8.0 기반 **15개 Entity의 ERD와 물리 스키마**를 설계하고 사용자·채팅·카드·토론·원천 데이터 간 관계 정의
- 1:N·1:1 관계와 PK·FK·UNIQUE 제약조건을 설계해 Django ORM 모델·마이그레이션에 반영하고, 사용자별 동일 카드 중복 북마크를 막는 DB 고유 제약 적용
- LangGraph 기반 AI 토론 Agent의 Graph·State·Node 흐름을 수정해 사용자 입장 입력, 라운드·턴 제어, 이어하기 등 토론 기능 구현
- Qdrant의 메타데이터 매핑과 검색 임계값·질의를 조정해 토론 주제에 맞는 근거 문서를 연결하고 검색 오류 개선
- 한국어 유해 표현 탐지의 과검출 사례를 분석해 임베딩 모델과 탐지 임계값을 조정하고 필터 로직 개선
- Django 백엔드와 FastAPI AI Agent를 SSE로 연동해 토론 응답을 실시간 전달하고, AWS 배포 환경의 서버 연결 문제 해결
- AWS EC2 환경에서 Nginx HTTPS 및 CSRF Origin 검증 설정을 수정해 서비스 연결·보안 이슈 대응
- UX/UI 알파·베타 테스트를 진행하고 토론 화면의 로딩·버튼 노출·주제 안내 오류 수정
- 사용자 입장 제출 후 다음 단계 진행과 발언 출력 속도 등 토론 사용 흐름 개선

[Policity 프로젝트 레포지토리 →](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN24-FINAL-2Team)

---

### 🏥 DaCare — AI·RAG 기반 해외 의료보험 상담 서비스
**2026.04–2026.05 · Team Leader**

영어 심리상담 회사에서 근무하며, 고객이 보험 보장 범위를 확인하기 위해 매번 보험사에 직접 문의해야 하는 불편을 발견했습니다. 주요 해외 보험사 4곳의 공식 문서를 바탕으로 RAG 상담 서비스를 구축하고 배포했습니다.

- 영문 Cigna 보험 문서 13종(295쪽), NHIS 안내서(94쪽), 공공 웹페이지 9종을 페이지 단위로 청킹하고 표·출처·연도·문서 유형을 구조화해 JSON으로 전처리
- LangGraph 기반 보험 상담 파이프라인의 공통 Retriever를 구현해 일반 질의·보험 비교·청구 안내에 연결
- BGE-M3 Dense 검색과 BM25 키워드 검색을 결합하고 RRF로 병합해 의미 검색과 보험·플랜명 검색 지원
- GPT-4o-mini 기반 HyDE를 적용해 사용자 질문을 보험 문서에 가까운 검색 문장으로 확장
- 플랜 메타데이터 필터와 검색 결과가 부족할 때 재검색하는 로직을 구현해 문서 검색 흐름 보완
- 컬렉션별 BM25 인덱스 캐싱과 ChromaDB 호환성을 수정해 검색 모듈의 재사용성과 안정성 개선
- NHIS·Cigna 문서 전처리와 Cigna 청구 양식 연동 PR을 포함해 작성한 PR 6건 중 5건 병합
- 통합 테스트 36건 중 35건 통과, AWS EC2에 서비스 배포

[DaCare 프로젝트 레포지토리 →](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN24-4th-4Team)  
[DaCare LLM 레포지토리 →](https://github.com/Dacare-4th/Darecare_LLM)

---

## 🛠️ Tech Stack

**Backend**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**AI / LLM**  
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Database / Search**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-5B3CC4?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Cloud / DevOps**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

---

## 📊 GitHub

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=whitehole17&show_icons=true&theme=tokyonight&hide_border=true" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=whitehole17&layout=compact&theme=tokyonight&hide_border=true" />

</div>
