<h1 align="center">CRYSTAL</h1>

<h4 align="center">가짜뉴스 진위(veracity)를 기준으로 뉴스를 추천하고, 왜 그렇게 판정했는지 근거 문장과 함께 설명해 주는 뉴스 추천 데모</h4>

<p align="center">
  <a href="https://hub.docker.com/r/yusuklee/crystal"><img src="https://img.shields.io/docker/pulls/yusuklee/crystal" alt="Docker Pulls"></a>
  <a href="https://hub.docker.com/r/yusuklee/crystal"><img src="https://img.shields.io/docker/image-size/yusuklee/crystal/latest" alt="Docker Image Size"></a>
  <img src="https://img.shields.io/badge/python-3.12-blue" alt="Python 3.12">
  <img src="https://img.shields.io/badge/FastAPI-RoBERTa%20%2B%20CROWN-teal" alt="FastAPI, RoBERTa, CROWN">
</p>

<p align="center">
  <a href="#빠른-실행">빠른 실행</a> •
  <a href="#화면">화면</a> •
  <a href="#동작-방식">동작 방식</a> •
  <a href="#모델과-결과">모델과 결과</a> •
  <a href="#설계에서-정한-것">설계에서 정한 것</a>
</p>

<p align="center">
  <img src="docs/demo.gif" width="860" alt="CRYSTAL 데모: 피드 → 기사 → 판정 이유 → 단서 설명 → 같은 사건 비교">
</p>

추천 피드에 진짜·가짜 기사가 얼마나 섞여 있는지 보여 주고, 기사를 열면 예측 진위와 그 근거가 된 문장·단어를 색칠한다.
같은 사건을 반대로 다룬 기사가 있으면 나란히 놓고 두 주장의 차이를 요약한다.

## 무엇을 볼 수 있나

- **진위 통계가 붙은 피드** — 내가 이번 주에 읽은 기사, 전체 기간에 읽은 기사, 지금 피드의 진짜·가짜 비율
- **예측 진위와 확률** — 기사마다 FAKE / TRUE 와 보정된 확률
- **판정 이유 (Why this verdict?)** — 이 기사가 왜 그렇게 판정됐는지 한 문단 설명
- **근거 색칠** — 판정에 크게 기여한 문장과 단서 단어를 본문에 색칠. 누르면 그 단서가 왜 근거인지 설명
- **같은 사건 비교** — 같은 사건을 다룬 반대 진위 기사를 나란히 놓고 주장 차이(Claim contrast)를 요약

## 빠른 실행

데이터와 설명 캐시가 들어 있는 이미지로 실행한다.

```bash
docker run -p 8765:8765 -e GEMINI_API_KEY=<키> yusuklee/crystal:latest
```

그다음 http://localhost:8765 을 연다. Gemini 키는 캐시에 없는 설명을 새로 만들 때만 쓴다.

소스에서 바로 띄울 수도 있다. 저장소에 들어 있는 샘플 데이터(기사 36건)로 뜨고, 키와 데이터 파일이 없어도 된다.

```bash
git clone https://github.com/yusuklee/Crystal
cd Crystal
pip install -r requirements.txt
python -X utf8 -m uvicorn crystal.web.app:app --port 8765
```

## 화면

### 피드

추천 기사 목록과 함께, 내가 읽은 기사와 지금 피드의 진짜·가짜 비율을 보여 준다.

<img src="docs/screens/feed.png" width="860" alt="피드 화면">

### 기사 · 같은 사건 비교

| 기사 | 같은 사건 비교 |
|:--:|:--:|
| ![기사 화면](docs/screens/article.png) | ![비교 화면](docs/screens/compare.png) |
| <sup>예측 진위와 확률, 판정 이유, 색칠된 근거 문장·단어. 단서를 누르면 아래에 설명이 뜬다</sup> | <sup>반대 진위 기사를 나란히 놓고 두 기사의 주장 차이를 요약한다</sup> |

## 동작 방식

```mermaid
flowchart LR
    A[("GossipCop 기사<br>17,527건")] --> V["진위 판정<br>RoBERTa 10-fold<br>+ temperature scaling"]
    V --> K["근거 색칠<br>ContextCite 문장 기여도<br>+ 단서 사전"]
    A --> E["같은 사건 묶기<br>SBERT + HDBSCAN"]
    A --> R["추천<br>CROWN"]
    K --> X["설명 문장<br>캐시 → 없으면 Gemini"]
    E --> X
    V --> W["FastAPI 웹<br>피드 · 기사 · 비교"]
    X --> W
    R --> W
```

- **진위 판정** — RoBERTa 10-fold 교차 예측(out-of-fold)에 temperature scaling 으로 확률을 보정한다
- **근거 색칠** — ContextCite 방식을 분류기에 맞게 직접 구현했다. 문장을 무작위로 지운 입력 256개의 판정 log-odds 를 LASSO 로 맞춰 문장별 기여도를 구하고, 사람이 정한 단서 사전(익명 출처 · 추측 · 과장 / 성명 · 공식 기록 · 날짜 등)으로 단어를 칠한다 → [`crystal/keyword/README.md`](crystal/keyword/README.md)
- **같은 사건 묶기** — SBERT(all-MiniLM-L6-v2) 임베딩을 HDBSCAN 으로 군집하고, 군집 내 코사인 0.7 이상인 기사에서 반대 진위 짝을 찾는다
- **추천** — CROWN (crown-www25)
- **설명 문장** — 미리 만들어 둔 캐시를 먼저 쓰고, 없을 때만 Gemini(gemini-3.5-flash-lite)가 문장으로 풀어 쓴다

## 모델과 결과

| 항목 | 조건 | 결과 |
|---|---|---|
| 진위 판정 (RoBERTa) | GossipCop 17,527건, 10-fold out-of-fold | acc **0.8725**, F1(fake) **0.7319** |
| 인물명 마스킹 모델 | 인물명을 `[NAME]` 으로 가린 텍스트로 fold0 재학습, 기여도 계산 전용 | test acc 0.8489 |
| 구글 Fact Check Tools API | PolitiFact 597건 조회 | 24.3% 만 매칭, 판정 이유 없음 → 데모에 쓰지 않음 |

## 설계에서 정한 것

- **외부 팩트체크 API 대신 직접 학습한 분류기** — Fact Check Tools API 는 매칭률이 24.3% 였고 판정 이유를 주지 않아서 쓰지 않았다
- **기여도 계산은 인물명을 가린 모델로** — 원래 모델이 특정 인물명을 가짜 신호로 크게 써서, 근거 문장을 뽑을 때만 인물명을 가린 모델을 쓴다. 판정은 원래 10-fold 모델 그대로다
- **색칠 단어는 사람이 정한 사전으로** — IG · LIME 결과는 어떤 단어가 판정을 끌고 가는지 보는 후보 확인용이고, 최종 단어는 사전으로 매칭한다
- **LLM 은 문장으로 풀어 쓰는 역할만** — 판정과 근거는 모델과 사전이 정하고, Gemini 는 그것을 설명 문장으로 바꾼다. 캐시를 먼저 쓴다

## 기술 스택

- **서버 · 화면** — FastAPI, Uvicorn, HTML · CSS · JavaScript
- **진위 판정 · 근거** — PyTorch, Transformers(RoBERTa), scikit-learn(LassoCV), LIME, spaCy
- **사건 묶기 · 추천** — sentence-transformers, HDBSCAN, PyTorch Geometric(CROWN)
- **설명 생성** — Gemini API (google-genai)
- **배포** — Docker

<details>
<summary><b>폴더 구조</b></summary>

| 폴더 | 내용 |
| --- | --- |
| `roberta_veracity/` | RoBERTa 학습 (`train.py` 단일, `train_kfold.py` 10-fold, `train_masked.py` 인물명 마스킹 모델) |
| `crystal/veracity/` | 모델 로드·전건 판정·온도 보정 |
| `crystal/keyword/` | 색칠 파이프라인 (문장·단어·설명) |
| `crystal/event/` | 같은 사건 군집·반대 진위 짝 |
| `crystal/recsys/` | CROWN 추천·피드·진위 분포 |
| `crystal/rationale/` | Gemini 설명 생성·캐시 |
| `crystal/web/` | FastAPI 웹 (피드 / 기사 / 비교 화면), `sample/` 샘플 데이터 |

</details>

<details>
<summary><b>전체 데이터로 실행 · 직접 빌드</b></summary>

전체 데이터 파일(`crystal/data/*.jsonl`)과 가중치는 저장소에 없다. 파이프라인 산출물을 받아 넣은 뒤:

```
set GEMINI_API_KEY=...        # 또는 .env (없으면 캐시에 있는 설명만 표시)
set CRYSTAL_KEYWORDS=cc       # ContextCite+사전 색칠 (기본값 ig = 초기 IG 색칠)
python -X utf8 -m uvicorn crystal.web.app:app --port 8765
```

이미지 직접 빌드: `docker build -t crystal .` (Dockerfile이 `CRYSTAL_KEYWORDS=cc`, flash-lite 기본값을 넣어 둠)

</details>

## 배경

PRISM(CIKM'26 demo)의 정치 성향 축을 가짜뉴스 진위로 바꾼 것이다.
