# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소에서 작업할 때 참고하는 가이드입니다.

## 프로젝트 개요

영수증 지출 관리 앱 (Receipt Expense Tracker) — 영수증(JPG/PNG/PDF)을 업로드하면 Upstage Vision LLM이 자동 파싱하여 구조화된 지출 데이터로 저장하는 경량 웹 애플리케이션. 1일 스프린트 MVP.

## 실행 명령어

### 백엔드 (Python FastAPI)

```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
uvicorn main:app --reload    # http://localhost:8000 에서 실행
# Swagger UI: http://localhost:8000/docs
```

### 프론트엔드 (React + Vite)

```bash
cd frontend
npm install
npm run dev      # http://localhost:5173 에서 실행
npm run build    # 프로덕션 빌드 → dist/
```

## 아키텍처

```
frontend/ (React 18 + Vite + TailwindCSS + Axios)
    └── src/
        ├── pages/        Dashboard, UploadPage, ExpenseDetail
        ├── components/   DropZone, ParsePreview, ExpenseCard, SummaryCard,
        │                 FilterBar, Badge, Modal, Toast, ProgressBar, Header
        └── api/axios.js  Axios 인스턴스 (baseURL은 VITE_API_BASE_URL에서 주입)

backend/ (Python FastAPI)
    ├── main.py           앱 진입점: CORS 설정, 라우터 등록
    ├── routers/
    │   ├── upload.py     POST /api/upload — 파일 검증 + OCR 호출
    │   ├── expenses.py   GET/DELETE/PUT /api/expenses[/{id}]
    │   └── summary.py    GET /api/summary
    ├── services/
    │   ├── ocr_service.py      LangChain + ChatUpstage Vision LLM 연동
    │   └── storage_service.py  expenses.json 읽기/쓰기
    └── data/expenses.json      JSON 배열, append 방식 저장
```

### 데이터 흐름

업로드 → `ocr_service.py`에서 파일을 Base64로 변환 → LangChain `ChatUpstage`에 구조화 JSON 프롬프트 전달 → `JsonOutputParser`로 파싱 → UUID 부여 → `expenses.json`에 append 저장

## 주요 구현 사항

**OCR 서비스**: `langchain-upstage`의 `ChatUpstage` 모델 `document-digitization-vision` 사용. 시스템 프롬프트는 지출 스키마에 맞는 JSON만 출력하도록 지시. PDF 파일은 `pdf2image` + Poppler로 이미지 변환 후 Base64 인코딩.

**저장소**: `expenses.json`은 단순 JSON 배열. Vercel에서는 `VERCEL=1` 환경변수 감지 시 자동으로 `/tmp/expenses.json` 경로 사용(서버리스 파일시스템 비지속 문제 대응). 프론트엔드 `localStorage`에 병행 저장하여 영속성 유지.

**지출 JSON 스키마**:
```json
{
  "id": "uuid-v4",
  "created_at": "ISO8601",
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM|null",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{"name":"","quantity":0,"unit_price":0,"total_price":0}],
  "subtotal": 0, "discount": 0, "tax": 0, "total_amount": 0,
  "payment_method": "string|null",
  "raw_image_path": "string"
}
```

## 환경변수

| 변수명 | 설정 위치 | 용도 |
|--------|----------|------|
| `UPSTAGE_API_KEY` | `.env` / Vercel | Upstage API 인증 키 |
| `VITE_API_BASE_URL` | `.env` / Vercel | 프론트 → 백엔드 기본 URL (Vercel에서는 빈 문자열로 동일 도메인 상대 경로 사용) |
| `DATA_FILE_PATH` | `.env` / Vercel | expenses.json 저장 경로 override (Vercel에서 자동으로 `/tmp/expenses.json` 사용) |

## UI 디자인 시스템

- **폰트**: Pretendard (CDN), fallback Noto Sans KR
- **주요 색상**: `indigo-600` (#4F46E5)
- **레이아웃**: `max-w-4xl mx-auto`, sticky 헤더 `h-16`
- **반응형 그리드**: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4`
- **커스텀 애니메이션** (`tailwind.config.js`): `slide-up`, `scale-in`, `fade-in`

## 배포 (Vercel)

`vercel.json`에서 `/api/*` 요청은 `backend/main.py`(Python 서버리스)로, 그 외 `/*`는 `frontend/dist/`로 라우팅. `UPSTAGE_API_KEY`만 Vercel 대시보드에서 수동 등록. `VITE_API_BASE_URL`은 `.env.production`에서 `""`(빈 문자열)로 설정하여 같은 도메인 상대 경로 사용.

## 주의사항 및 제약

- Vercel 서버리스는 요청마다 컨테이너가 재생성되어 파일시스템이 유지되지 않음 → `/tmp/` 경로와 `localStorage` 병행 저장 필수.
- `pdf2image`는 Poppler 설치가 필요하며 Vercel 서버리스에서 동작하지 않을 수 있음 → 오류 발생 시 이미지 파일 업로드를 안내.
- CORS: FastAPI의 `allow_origins`에 Vercel 프론트엔드 도메인을 반드시 포함.
- 파일 업로드 크기 제한(10MB)은 클라이언트뿐 아니라 서버에서도 재검증 필수.
