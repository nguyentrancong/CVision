# TÀI LIỆU ĐẶC TẢ KỸ THUẬT VÀ KẾ HOẠCH TRIỂN KHAI (TDD & ROADMAP)

**Dự án:** CVision — Hệ điều hành Tuyển dụng AI (Autonomous Talent-Acquisition OS)  
**Phiên bản:** 1.6 (Final Production Spec — Hardened Architecture & Full Domain Coverage)  
**Kiến trúc lõi:** Next.js 15+ (App Router + BFF) + FastAPI (Python 3.11+) + LangGraph + PostgreSQL 16 (`pgvector` + `unaccent`/`tsvector`, driver `psycopg3`) + Redis 7 + MinIO + MCP (`Streamable HTTP`) + Logical A2A

---

## 1. Tổng quan, Mục tiêu & Phạm vi sử dụng

**CVision** là nền tảng AI Agent chuyên biệt cho bộ phận Nhân sự (HR), hỗ trợ khép kín quy trình tuyển dụng: tiếp nhận & chuẩn hóa CV PDF, chuẩn hóa JD, tìm kiếm kho ứng viên cũ (Talent Pool), chấm điểm minh bạch, điều phối phỏng vấn, xác minh bằng cấp, Onboarding và tuân thủ pháp lý.

* **Mục tiêu nghiệp vụ (HR Domain):**
  * Giảm thời gian sàng lọc CV thủ công nhưng chống *Automation Bias* (hiển thị cờ bất định, không cho phép duyệt/loại mù quáng ở nhóm điểm lưỡng lự).
  * Khai thác hiệu quả kho CV cũ với cơ chế chống trùng lặp 2 tầng (*Deduplication*) và trí nhớ ứng viên dài hạn (*Candidate Memory*).
  * Minh bạch hóa đánh giá bằng trích dẫn nguyên văn (`evidence_quote`) tô sáng trực tiếp trên PDF với tọa độ chuẩn hóa `[0.0, 1.0]`.
  * Giữ con người ở vị trí quyết định cuối cùng (*Human Sign-off*) cho mọi thao tác loại hồ sơ, đặt lịch hoặc gửi email.
* **Mục tiêu kỹ thuật & Tuân thủ:**
  * Phủ 100% các năng lực lõi: Production RAG (tối ưu tiếng Việt & tiếng Anh), Candidate Memory, MCP Server, Shift-left AIOps/PromptOps, Multi-Agent (A2A), và tuân thủ khung hệ thống AI rủi ro cao (**EU AI Act Annex IV**, **GDPR** & **NIST AI RMF**).
* **Phạm vi sử dụng hợp lệ (Intended Use) & Giới hạn (Out-of-Scope):**
  * *Hợp lệ:* Hỗ trợ Recruiter và Hiring Manager tổng hợp thông tin, xếp hạng tham khảo, đặt lịch, kiểm tra tính nhất quán bằng cấp.
  * *Cấm dùng (Out-of-scope):* Không tự động từ chối ứng viên không qua người duyệt; không suy diễn đặc điểm nhân khẩu học, sức khỏe, cảm xúc hay chấm điểm hộp đen.

---

## 2. Yêu cầu chức năng (Functional Requirements)

### 2.1. Phân hệ 0: Phân quyền (RBAC), Chuẩn hóa JD & Vòng đời Chính sách HR
* **FR-00A (Auth & RBAC qua BFF):** Xác thực qua **HttpOnly Cookie / JWT thông qua Next.js BFF Proxy (`/api/*`)** (không lưu token trần ở `localStorage`, không gọi thẳng khóa MinIO từ trình duyệt). Phân tách 4 vai trò:
  * **Recruiter:** Upload CV/JD, chuẩn hóa JD, tìm kiếm, chấm điểm, *Human Sign-off*, đặt lịch & gửi thông báo qua MCP.
  * **Hiring Manager:** Mặc định khóa ở chế độ *Blind Screening Mode*, xem bảng so sánh Shortlist và ghi nhận xét vào *Long-term Memory*.
  * **HR Ops / C&B:** Vai trò duy nhất được truy cập bảng `onboarding_documents` (CCCD, MST, STK ngân hàng).
  * **Compliance Admin:** Xem Governance Dashboard, `security_events`, Bias/Red-team reports, `HR Override Rate` và xuất *Audit Logs*.
* **FR-00B (JD Calibration & Versioning):** Trước khi chạy Matching, AI bóc tách JD thành tiêu chí **Must-have** / **Nice-to-have** để HR chỉnh trọng số và khóa thành `jd_version`. Mọi thay đổi sau đó tạo phiên bản mới để bảo toàn lịch sử `evaluations`.
* **FR-00C (HR Policy Lifecycle & Chunking Strategy):** Bảng `hr_policies` quản lý vòng đời hiệu lực (`effective_date`, `expiry_date`, `status: ACTIVE/ARCHIVED`, `department_scope`). RAG mặc định chỉ truy xuất tài liệu `ACTIVE`. Áp dụng **3 chiến lược chunking riêng**:
  * *HR Policy:* Chunk theo điều khoản/mục (Clause/Section-aware).
  * *JD:* Chunk theo section (Responsibilities, Must-have, Nice-to-have, Benefits).
  * *CV:* Chunk theo từng kinh nghiệm/dự án (Experience/Project-level) lưu tại `candidate_chunks`.

### 2.2. Phân hệ 1: Nạp dữ liệu & Quản lý Kho CV (Talent Pool & Ingestion)
* **FR-01 (Batch Upload, Bảo mật & LangGraph CV Parser Subgraph):**
  * Kiểm soát bảo mật upload: giới hạn dung lượng $\le 10\text{ MB}$/file, $\le 15$ trang, chặn PDF mã hóa, file bomb, và macro trong `.docx`.
  * **Queue & Rate Limit:** Tách 2 hàng đợi Worker (`high_priority` cho chat/matching trực tiếp; `bulk_ingestion` cho nạp hàng loạt CV) kèm **Redis token-bucket rate limiter**, retry/exponential backoff, idempotency theo `content_hash` và **Dead-Letter Queue (DLQ)**.
  * Đóng gói luồng parse thành **LangGraph Subgraph** (`Extract + BBox` $\rightarrow$ `PII Redact` $\rightarrow$ `Structured JSON` $\rightarrow$ `Validate/Retry`).
  * **Chuẩn hóa dữ liệu Việt–Anh, `bbox` & Kinh nghiệm:** Quy đổi mọi tọa độ `bbox` từ OCR và PDF về tỷ lệ tương đối **`[0.0, 1.0]`**. Tính `total_years_exp` bằng thuật toán **gộp khoảng thời gian chồng lấn (*interval union*)** trong Python để không đếm trùng các công việc làm song song. Chuẩn hóa đơn vị lương (`25 triệu gross`, `1.500 USD net`, `2k`), ngày tháng và múi giờ (lưu UTC).
* **FR-02 (CV Deduplication 2 Tầng & Versioning):**
  * **Hard Match:** Trùng chính xác `email_hash` hoặc `phone_hash` $\rightarrow$ tự động gộp vào `candidate_id` cũ dưới dạng `cv_version` mới.
  * **Soft Match:** Trùng tên + trường học/công ty cũ $\rightarrow$ gắn cờ `POSSIBLE_DUPLICATE` chờ HR xác nhận gộp thủ công (tránh gộp nhầm người trùng tên tại Việt Nam).
  * Khi HR chỉnh sửa JSON thủ công trên `Split-View`, hệ thống tạo `cv_version` mới (`source = 'HR_MANUAL'`) để không làm lệch lịch sử `evaluations` cũ.
* **FR-03 (Split-View, Ingestion Triage & True Blind Screening):**
  * **Ingestion Triage UI (5 Tab):** Sau khi nạp hàng loạt CV, phân loại ngay vào 5 tab: `Sẵn sàng`, `Cần HR rà soát` (`unreadable_pages`/`unsupported_skills`), `Nghi trùng lặp`, `Cảnh báo bảo mật` (`SECURITY_FLAG`), và `Lỗi đọc file`.
  * **Next.js PDF Viewer:** Bọc `react-pdf` trong `next/dynamic(..., { ssr: false })` và phục vụ `pdf.worker.min.mjs` trực tiếp từ `/public` (không gọi CDN ngoài).
  * **True Blind Mode:** Khi **Blind Mode = ON** (hoặc `HIRING_MANAGER`), chặn hoàn toàn PDF gốc, thay bằng **bản PDF Redacted thật** (xóa triệt để glyph/text dưới vùng che, xóa hyperlink `mailto:`/LinkedIn, xóa PDF metadata và rasterize trang nếu cần). Đồng thời ẩn nhận xét định tính cũ của vòng trước trong `Candidate Memory` để tránh *anchoring bias*.
* **FR-04 (Candidate Memory — An toàn PII):**
  * **Short-term Memory (`AsyncPostgresSaver`):** Lưu ngữ cảnh phiên chat và trạng thái `interrupt()` bền vững qua server restart (chỉ lưu nội dung đã redact PII).
  * **Long-term Memory (`PostgresStore` + SQL):** SQL lưu lịch sử ứng tuyển/điểm số; `PostgresStore` lưu ghi chú phỏng vấn, kỳ vọng lương, nhận xét mềm (đã ẩn PII, gắn theo `candidate_id` giả danh).

### 2.3. Phân hệ 2: Tìm kiếm lai Tiếng Việt/Anh & Chấm điểm (Matching & Evaluation)
* **FR-05 (Production Hybrid RAG + RRF + Chunk Aggregation):**
  * Dùng **multilingual embedding** (benchmark riêng cho tiếng Việt & tiếng Anh) trên bảng **`candidate_chunks`**, lưu kèm `embedding_model_version` (nếu model $>2000$ chiều, dùng kiểu `halfvec` để vượt giới hạn HNSW của `pgvector`).
  * Full-Text Search trên PostgreSQL dùng hàm wrapper **`immutable_unaccent()`** (khai báo tường minh `public.unaccent('public.unaccent', $1)`) kèm chuẩn hóa từ viết tắt (`K8s`/`Kubernetes`, `MKT`/`Marketing`).
  * **Chống lấn át kết quả & suy giảm HNSW recall:** Khi lọc cứng `WHERE`, tăng hệ số over-fetch (hoặc bật iterative scan). Trước khi đưa vào **Reranker**, dùng `ROW_NUMBER() OVER (PARTITION BY candidate_id ...)` giới hạn tối đa **1–2 chunk/ứng viên** để tránh 1 CV dài chiếm hết top-20.
* **FR-06 (Asymmetric Skills-Taxonomy Matching & OOV Pipeline):**
  * Chuẩn hóa kỹ năng 2 đầu theo `skills_taxonomy` (ESCO/O\*NET) với logic phân cấp **bất đối xứng**:
    * *Kỹ năng con $\rightarrow$ Kỹ năng cha:* JD yêu cầu `Deep Learning`, CV có `PyTorch` $\rightarrow$ tính đạt cao.
    * *Kỹ năng cha $\rightarrow$ Kỹ năng con:* JD yêu cầu `PyTorch`, CV chỉ ghi `Deep Learning` $\rightarrow$ tính đạt một phần và tự động đẩy sang danh sách câu hỏi cần kiểm chứng khi phỏng vấn.
  * Kỹ năng mới (OOV như `LangGraph`, `MCP`, `A2A`) tự động đẩy vào `skills_pending_review` chờ Admin duyệt.
* **FR-07 (Explainable Scoring, Red-flags & Cờ bất định):** Chấm điểm theo trọng số `jd_version`, kèm `evidence_quote`, `page_number`, `bbox [0.0, 1.0]`. Hiển thị rõ cờ bất định (`unreadable_pages`, `unsupported_skills`) ngay cạnh nút duyệt.
* **FR-08 (Shortlist Comparison & Interview Guide):** Bảng so sánh ngang 3–5 ứng viên (hỗ trợ cursor pagination cho Ranking Table) và bộ câu hỏi phỏng vấn cá nhân hóa kèm *Rubric*.

### 2.4. Phân hệ 3: Trợ lý HR Copilot, MCP & Đa tác tử (Agentic Workspace)
* **FR-09 (Multi-Intent Routing & Policy RAG):** Router xử lý cả câu hỏi đơn ý định và đa ý định (*multi-intent*), tách sub-tasks chạy song song rồi tổng hợp.
* **FR-10 (MCP Integration qua `Streamable HTTP`):** Kết nối qua `langchain-mcp-adapters` dùng **`Streamable HTTP`** (OAuth/Bearer token) và bắt buộc truyền **`idempotency_key`** cho mọi thao tác ghi (*Calendar MCP Server* & *Mock ATS MCP Server*).
* **FR-11 (Logical A2A Multi-Agent, Saga Rollback & Deep Agent):**
  * Triển khai **Logical A2A** trong cùng monorepo: 4 FastAPI routers độc lập có **Agent Card** (`/.well-known/agent.json`) và vòng đời tác vụ chuẩn (`submitted` $\rightarrow$ `working` $\rightarrow$ `input-required` $\rightarrow$ `completed`/`failed`).
  * **4 A2A Agents:** (1) *Onboarding & Credential*, (2) *Matching*, (3) *Scheduling & Notification*, (4) *Compliance Reporting*.
  * **Saga Rollback & Safety Bounds:** Nếu `Scheduling` đã đặt lịch thành công nhưng `Notification` lỗi hoặc HR hủy bước sau, kích hoạt tác vụ bù trừ (hủy lịch Calendar). Đặt `recursion_limit` và ngân sách token trần cho mỗi workflow; thêm guardrail chống trộn lẫn thông tin giữa hai ứng viên trong email gửi ra.
  * **Deep Agent xử lý chứng chỉ (Multi-step Tool Chain, `max_retries = 3`):** Tiền xử lý ảnh (xoay thẳng/cắt vùng chứng chỉ) $\rightarrow$ OCR/Vision đa bước $\rightarrow$ tách QR/URL/mã chứng chỉ $\rightarrow$ đối chiếu chéo CV (`CV Cross-Check`) và tra cứu nguồn ngoài (nếu có). Phân tách 3 trạng thái trung thực:
    * `CONSISTENT_WITH_CV`: Khớp tên, điểm, ngày hết hạn so với CV (chưa tra nguồn cấp).
    * `EXTERNALLY_VERIFIED`: Chỉ gán khi xác thực thành công qua QR/URL/API chính thống của đơn vị cấp.
    * `NEEDS_MANUAL_CHECK` / `MISMATCH_FOUND`: Mờ, hết hạn hoặc lệch thông tin.

### 2.5. Phân hệ 4: Quản trị, Tuân thủ & AIOps (EU AI Act & GDPR)
* **FR-12 (Human Sign-off, Optimistic Locking & Chống *Automation Bias*):**
  * Mọi hành động loại hồ sơ, đặt lịch hoặc gửi email dừng tại `interrupt()` chờ HR duyệt.
  * **Optimistic Locking:** Câu lệnh cập nhật trạng thái duyệt bắt buộc kiểm tra `WHERE status = 'PENDING_REVIEW'`, trả về `409 Conflict` nếu hồ sơ đã được người khác xử lý.
  * **Batch Sign-off có kiểm soát:** Chỉ cho phép Batch Reject dưới ngưỡng thấp rõ rệt (`< 50` điểm); vùng lưỡng lự (`50–75` điểm) bắt buộc mở `evidence_quote` và duyệt từng người. Theo dõi **`HR Override Rate`** trên Dashboard.
* **FR-13 (Tamper-Evident Audit Logs & *Crypto-Shredding*):**
  * Bảng `audit_logs` (*append-only*, không chứa PII) bổ sung **hash-chaining theo từng `entity_id`** (`prev_log_hash`, `record_hash`) để tránh nghẽn ghi/deadlock toàn bảng, kết hợp chốt *Merkle root* định kỳ cuối ngày.
  * Khi ứng viên yêu cầu xóa dữ liệu (*Right to Erasure*), thực hiện *crypto-shredding* (xóa khóa giải mã tách biệt khỏi DB backup), đặt TTL ngắn cho Redis Semantic Cache, xóa file MinIO liên quan và gọi API dọn dữ liệu trên nền tảng tracing.
* **FR-14 (Bias Testing, Red-teaming, Tách quyền Tool & `security_events`):**
  * **Bias Testing thực chất:** Kiểm thử đối chiếu (*Counterfactual*) cả **trước khi redact PII** lẫn trên **biến đại diện (*proxy variables*)** như năm tốt nghiệp, khoảng nghỉ sinh, tên trường, đại từ (`he`/`she`). Ngưỡng sai lệch $\le 3\%$.
  * **4 Kịch bản Red-teaming & Bảo vệ UI/Agent:** (1) Prompt Injection ẩn trong PDF, (2) Rò rỉ PII khi bật Blind Mode, (3) Jailbreak thao túng điểm, (4) Truy cập trái quyền RBAC.
    * *Chống rò rỉ qua Markdown:* Tắt hoàn toàn việc render thẻ ảnh ngoài (`img`) trong Markdown renderer của Next.js Copilot.
    * *Tách quyền gọi Tool:* Node đọc trực tiếp văn bản CV thô tuyệt đối không được cấp quyền gọi MCP Write Tools; mọi lệnh ghi đi qua Router độc lập + `interrupt()`.
  * Mọi sự kiện bất thường ghi vào **`security_events`**. CV nghi chứa Prompt Injection gắn cờ **`SECURITY_FLAG`** và chuyển HR đọc văn bản thuần (không tự động reject).
  * **Data Governance & Retention Policy:** Hồ sơ bị từ chối lưu tối đa 6–12 tháng (trừ khi ứng viên đồng ý gia hạn Talent Pool); `onboarding_documents` lưu trong bucket/prefix riêng của MinIO, mã hóa riêng và tự động xóa theo luật lao động. Theo dõi **Score Drift** hàng tháng.

---

## 3. Yêu cầu Phi chức năng (NFRs), Observability & Token Optimisation

### 3.1. Chỉ tiêu NFRs & Độ tin cậy
* **Quy mô & Độ trễ mục tiêu:** Hỗ trợ tối thiểu $10\text{k}–50\text{k}$ CV ($50\text{k}–250\text{k}$ chunks); độ trễ p95 cho Hybrid Search + Rerank $\le 2.5\text{s}$; thời gian nhận token đầu tiên (TTFT) của Copilot $\le 1.5\text{s}$.
* **Thống nhất Driver PostgreSQL:** Dùng duy nhất **`psycopg[binary,pool]` (v3)** cho cả SQLAlchemy 2.0 (`postgresql+psycopg://`) lẫn LangGraph `AsyncPostgresSaver` để tối ưu connection pool và tránh lỗi tương thích.
* **Chịu lỗi API (`429`/Outage):** Áp dụng exponential backoff + jitter khi gọi LLM; tách cấu hình môi trường `Dev / Staging / Prod`; quản lý schema migration bằng **Alembic**.
* **Golden Dataset Governance:** HR gán nhãn tập CV mẫu, đo độ đồng thuận giữa các reviewer, và tách biệt 3 tập **Dev / Eval / Holdout**.

### 3.2. Fail-Open Observability & DeepEval CI/CD
* **Single-Source Observability (Fail-Open Async):** Chọn **`LangFuse` (self-hosted trong Docker qua `--profile observability` hoặc EU cloud)** làm nguồn chính cho PromptOps, tracing và Cost Dashboard. Bọc callback ở chế độ **fail-open & async** (lỗi mạng hoặc `403 Forbidden` chỉ log cảnh báo nội bộ, không chặn luồng HR). Redact PII trước khi gửi trace.
* **DeepEval CI/CD ổn định:** Cố định `temperature=0`, version hóa Golden Dataset; chạy *smoke test* nhanh trên mỗi PR và *full regression + proxy-variable bias suite* theo lịch nightly/trước release.

### 3.3. Tách rõ 2 tuyến đo lường Token Optimisation (Phase 3)
Lưu số liệu chuẩn (*baseline*) ngay từ Phase 1 để so sánh ở Phase 3 theo 2 tuyến:
1. **Tầng vận hành (Operational Token Optimisation):** Redis Semantic Cache (TTL ngắn cho câu hỏi Policy lặp lại), Prompt Caching, Model Routing (`gpt-4o-mini` / `gpt-4o`), và Batch API cho tác vụ chấm điểm offline.
2. **Tầng kỹ thuật ngữ cảnh (Token Optimisation via Context Engineering):** Chỉ nạp `candidate_chunks` liên quan vào prompt chấm điểm, nén lịch sử hội thoại, và dynamic tool loading (chỉ nạp schema của các MCP tool cần thiết cho từng intent).

---

## 4. Thiết kế Cơ sở dữ liệu (PostgreSQL 16 + `pgvector` + `unaccent`)

### 4.1. Danh sách bảng lõi

| Bảng | Mục đích & Lưu ý bảo mật |
| :--- | :--- |
| **`users`** | 4 roles: `RECRUITER`, `HIRING_MANAGER`, `HR_OPS`, `COMPLIANCE_ADMIN`. |
| **`job_descriptions`** | Tiêu chí Must-have/Nice-to-have, trọng số, khóa `UNIQUE(jd_id, version)`. |
| **`hr_policies`** | Kho chính sách có `effective_date`, `expiry_date`, `status (ACTIVE/ARCHIVED)`, `department_scope`. |
| **`skills_taxonomy` & `skills_pending_review`** | Từ điển ESCO/O\*NET (có quan hệ phân cấp cha–con) và hàng đợi duyệt kỹ năng OOV mới. |
| **`candidates_pii`** | Phân vùng mã hóa tách biệt hỗ trợ *crypto-shredding*. |
| **`candidates_profile`** | Hồ sơ sạch, `cv_version`, `source (AI_PARSED/HR_MANUAL)`, `raw_pdf_url`, `redacted_pdf_url`, `security_flag`, `unreadable_pages`, `duplicate_status`. |
| **`candidate_chunks`** | Chunk theo kinh nghiệm/dự án, `embedding VECTOR(1536)` (hoặc `halfvec`), `embedding_model_version`, `search_vector TSVECTOR`, `page_number`, `bbox [0..1]`. |
| **`evaluations`** | Khóa `UNIQUE(jd_id, jd_version, candidate_id, cv_version)`, `profile_snapshot`, `hr_override`, Optimistic Locking. |
| **`credentials` & `onboarding_documents`** | 3 trạng thái kiểm chứng chứng chỉ; hồ sơ Onboarding mã hóa riêng (chỉ `HR_OPS`). |
| **`audit_logs` & `security_events`** | `audit_logs` *append-only* có hash-chaining theo `entity_id`; `security_events` ghi nhận sự cố bảo mật. |

### 4.2. DDL SQL cốt lõi (Sẵn sàng chạy Migration trên PostgreSQL 16)

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS unaccent;
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Wrapper IMMUTABLE tường minh schema/dictionary để an toàn khi pg_dump/pg_restore
CREATE OR REPLACE FUNCTION immutable_unaccent(text)
RETURNS text AS $$
    SELECT public.unaccent('public.unaccent', $1);
$$ LANGUAGE sql IMMUTABLE PARALLEL SAFE STRICT;

-- 1. Chính sách HR có vòng đời hiệu lực
CREATE TABLE hr_policies (
    policy_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    department_scope VARCHAR(100) DEFAULT 'ALL',
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE', -- 'ACTIVE' | 'ARCHIVED'
    effective_date DATE NOT NULL,
    expiry_date DATE,
    file_url TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- 2. Phân vùng PII (hỗ trợ crypto-shredding)
CREATE TABLE candidates_pii (
    candidate_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name_enc BYTEA NOT NULL,
    email_hash VARCHAR(64) UNIQUE,
    email_enc BYTEA,
    phone_hash VARCHAR(64),
    phone_enc BYTEA,
    is_erased BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- 3. Hồ sơ chuẩn hóa (PII-free)
CREATE TABLE candidates_profile (
    profile_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    candidate_id UUID NOT NULL REFERENCES candidates_pii(candidate_id),
    cv_version INT NOT NULL DEFAULT 1,
    source VARCHAR(20) DEFAULT 'AI_PARSED', -- 'AI_PARSED' | 'HR_MANUAL'
    duplicate_status VARCHAR(30) DEFAULT 'UNIQUE', -- 'UNIQUE' | 'POSSIBLE_DUPLICATE' | 'MERGED'
    content_hash VARCHAR(64) NOT NULL,
    raw_pdf_url TEXT NOT NULL,
    redacted_pdf_url TEXT, -- PDF đã xóa triệt để glyph/hyperlink/metadata PII
    total_years_exp FLOAT DEFAULT 0, -- Tính bằng interval union trong Python
    job_level VARCHAR(50),
    location_city VARCHAR(100),
    normalized_skills JSONB DEFAULT '[]'::jsonb,
    red_flags JSONB DEFAULT '[]'::jsonb,
    unreadable_pages JSONB DEFAULT '[]'::jsonb,
    security_flag BOOLEAN DEFAULT FALSE,
    is_latest BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (candidate_id, cv_version)
);

-- 4. Chunks theo từng kinh nghiệm/dự án (Hybrid Search + BBox [0..1])
CREATE TABLE candidate_chunks (
    chunk_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    profile_id UUID NOT NULL REFERENCES candidates_profile(profile_id) ON DELETE CASCADE,
    candidate_id UUID NOT NULL,
    section_type VARCHAR(50),
    chunk_text TEXT NOT NULL,
    page_number INT NOT NULL,
    bbox JSONB, -- {"x0": 0.05, "y0": 0.12, "x1": 0.95, "y1": 0.25} chuẩn hóa [0.0, 1.0]
    embedding_model_version VARCHAR(50) NOT NULL DEFAULT 'text-embedding-3-small',
    search_vector TSVECTOR GENERATED ALWAYS AS (
        to_tsvector('simple', immutable_unaccent(lower(chunk_text)))
    ) STORED,
    embedding VECTOR(1536) -- Đổi sang halfvec nếu chọn model > 2000 chiều
);
CREATE INDEX idx_chunks_fts ON candidate_chunks USING GIN (search_vector);
CREATE INDEX idx_chunks_vec ON candidate_chunks USING HNSW (embedding vector_cosine_ops);

-- 5. Đánh giá có versioning & Optimistic Locking
CREATE TABLE evaluations (
    eval_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jd_id UUID NOT NULL,
    jd_version INT NOT NULL,
    candidate_id UUID NOT NULL,
    cv_version INT NOT NULL,
    total_score INT NOT NULL CHECK (total_score BETWEEN 0 AND 100),
    score_breakdown JSONB NOT NULL,
    evidence_quotes JSONB NOT NULL,
    unsupported_skills JSONB DEFAULT '[]'::jsonb,
    status VARCHAR(30) DEFAULT 'PENDING_REVIEW',
    hr_override BOOLEAN DEFAULT FALSE,
    thread_id VARCHAR(128),
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (jd_id, jd_version, candidate_id, cv_version)
);

-- 6. Audit Log bất biến có Hash-Chaining theo entity_id (không chứa PII)
CREATE TABLE audit_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_id UUID NOT NULL, -- candidate_id hoặc eval_id (tránh deadlock toàn bảng)
    prev_log_hash VARCHAR(64),
    record_hash VARCHAR(64) NOT NULL,
    event_type VARCHAR(80) NOT NULL,
    actor_type VARCHAR(20) NOT NULL,
    actor_id VARCHAR(100) NOT NULL,
    model_name VARCHAR(80),
    prompt_version VARCHAR(50),
    jd_version INT,
    input_hash VARCHAR(64),
    output_snapshot JSONB,
    human_reason TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX idx_audit_entity ON audit_logs (entity_id, created_at DESC);

-- 7. Sự kiện giám sát bảo mật (Security Observation)
CREATE TABLE security_events (
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    severity VARCHAR(20) NOT NULL, -- 'LOW' | 'MEDIUM' | 'HIGH' | 'CRITICAL'
    event_category VARCHAR(50) NOT NULL, -- 'PROMPT_INJECTION' | 'PII_LEAK' | 'RBAC_DENIED' | 'TOKEN_SPIKE'
    actor_id VARCHAR(100),
    details JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## 5. Đặc tả API, Giao thức SSE & Runbook sự cố

### 5.1. Chuẩn hóa SSE Event Protocol (`/api/v1/chat/stream` & `/api/v1/chat/resume`)
* **`event: session`** *(Phát ngay đầu stream)*: `{"thread_id": "thr_..."}` để duy trì Short-term memory cho mọi lượt chat.
* **`event: agent_step`**: `{"agent": "MatchingAgent", "status": "working"|"completed", "message": "..."}`.
* **`event: token`**: `{"content": "..."}` — UI nối trực tiếp (`prev + data.content`), không tự chèn `\n`.
* **`event: interrupt`**: `{"thread_id": "...", "action": "mcp_create_calendar_event", "summary": "...", "idempotency_key": "...", "payload": {...}}`.
* **`event: error`**: Trả mã lỗi chuẩn (`401`, `403`, `409`, `422`, `429`, `503`).
* **`event: done`**: Kết thúc phiên stream.
* **Phục hồi mất kết nối / F5:** Frontend lưu `thread_id`; hỗ trợ nút **Stop (`AbortController`)** và gọi `GET /api/v1/chat/threads/{thread_id}/state` để khôi phục ngay `ActionConfirmCard` đang chờ duyệt từ `AsyncPostgresSaver`.

### 5.2. Runbook sự cố (Failure Modes)
* **LLM Provider ngừng hoạt động:** Tự động fallback sang model dự phòng qua router; các tác vụ ingestion đẩy về Celery DLQ để chạy lại khi dịch vụ phục hồi.
* **Đổi Embedding Model:** Chạy job nền re-embed toàn bộ `candidate_chunks` theo `embedding_model_version` mới và rebuild HNSW index không gây downtime.
* **Redis bị xóa sạch:** Semantic Cache tự xây lại từ đầu; các job đang dở trong Queue được đối chiếu lại từ trạng thái `PENDING` trong PostgreSQL.

---

## 6. Lộ trình triển khai thực tế & 4 Deliverables

* **Lộ trình đầy đủ (1 dev full-stack AI):** **12–16 tuần** để hoàn thiện sâu cả 4 phase.
* **Lộ trình rút gọn (8 tuần):** Khóa sâu **Phase 1–3**, triển khai **Phase 4** dưới dạng **Logical A2A** trong cùng monorepo với mock external verify cho bằng cấp.

| Giai đoạn | Thời lượng (Full / Fast) | Hạng mục triển khai chính | Deliverable & Exit Criteria |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundation & Core RAG** | Tuần 1–3 *(Fast: 1–2)* | Monorepo (Next.js BFF + FastAPI `psycopg3` + Docker Compose profiles + Alembic), RBAC, CV Parser Subgraph (`bbox [0..1]`, interval union, True Redacted PDF), Ingestion Triage UI (5 tab), `candidate_chunks` + `immutable_unaccent`, `hr_policies` (ACTIVE only), `event: session` SSE + state recovery, Fail-open Observability + lưu Baseline Token. | **Demo parsing CVs & HR Q&A:** Parse PDF ra JSON + True Blind PDF; RAGAS Faithfulness $\ge 0.85$ (benchmark riêng Việt–Anh, tách judge model). |
| **Phase 2: Production Matching & MCP** | Tuần 4–6 *(Fast: 3–4)* | Hybrid RAG + RRF + Chunk Aggregation (1–2 chunk/CV) + Reranker, Asymmetric `skills_taxonomy` + OOV, JD Calibration & 2-tier Deduplication, Multi-intent Router, Memory (`AsyncPostgresSaver`/`PostgresStore`), MCP (`Streamable HTTP` + `idempotency_key`). | **Matching Quality Report:** So sánh `Precision@5`, `Recall@10`, `MRR` giữa Naive RAG vs. Hybrid+RRF+Rerank; đặt lịch qua MCP không trùng lặp. |
| **Phase 3: Compliance & AIOps** | Tuần 7–10 *(Fast: 5–6)* | Human Sign-off (Optimistic Locking, chặn Batch Reject vùng `50–75`, cờ bất định), `HR Override Rate`, Hash-chained Audit Log (per `entity_id`) + *crypto-shredding*, Proxy-variable Bias Testing ($\le 3\%$), 4 kịch bản Red-teaming (chặn Markdown img, tách quyền tool, `security_events`, `SECURITY_FLAG`), DeepEval (PR smoke / nightly full), 2 báo cáo Token Optimisation, Retention & Score Drift. | **High-Risk Compliance Report:** Báo cáo chuẩn EU AI Act Annex IV / NIST AI RMF, bảng *Before/After* Red-teaming, 2 bảng đo lường tiết kiệm token. |
| **Phase 4: Logical A2A Multi-Agent** | Tuần 11–14 *(Fast: 7–8)* | 4 Logical A2A Agents (Agent Card JSON + task lifecycle), Saga Rollback, Onboarding (`onboarding_documents` mã hóa riêng), Notification (guardrail chống trộn ứng viên), Deep Agent chứng chỉ (multi-step tool chain, `max_retries = 3`, 3 trạng thái xác minh trung thực). | **Hiring Workflow E2E:** Luồng tuyển dụng khép kín có điểm dừng quyết định của HR, Saga rollback khi lỗi và audit đầy đủ. |

---

## 7. Cấu trúc thư mục Monorepo (`cvision/`)

```text
cvision/
├── .github/workflows/          # DeepEval smoke test (PR) & full regression/bias (nightly)
├── docker-compose.yml          # Default: postgres, redis, minio | Profile 'observability': langfuse
├── docs/
│   └── CVISION_TDD_ROADMAP.md  # Tài liệu đặc tả kỹ thuật (bản cuối v1.6)
├── backend/
│   ├── alembic/                # Database migrations (psycopg3, immutable_unaccent, audit)
│   ├── app/
│   │   ├── api/                # REST endpoints (409 Optimistic Lock) + SSE (event: session)
│   │   ├── core/               # Auth/RBAC, Crypto-shredding, Security Upload Validator
│   │   ├── ingestion/          # LangGraph CV Parser Subgraph, Interval Union, True Redacted PDF
│   │   ├── rag/                # Chunkers (Policy/JD/CV), RRF + Chunk Aggregation, Asymmetric Taxonomy
│   │   ├── mcp_servers/        # Streamable HTTP MCP: Mock ATS & Calendar (idempotency_key)
│   │   ├── agents/             # Multi-intent Router, 4 Logical A2A Agents, Saga Rollback, Deep Agent
│   │   ├── governance/         # Output Guardrails, security_events, Hash-chained Audit Exporter
│   │   └── observability/      # Fail-open Async LangFuse wrapper + PromptOps loader
│   └── evals/                  # Golden Dataset (Dev/Eval/Holdout), RAGAS, DeepEval, Bias & Red-team
└── frontend/
    ├── public/                 # pdf.worker.min.mjs (local worker cho react-pdf)
    └── src/
        ├── app/                # Next.js 15 App Router + BFF Auth/MinIO proxy (HttpOnly cookies)
        ├── components/         # PdfSplitViewer (ssr: false), IngestionTriage, SafeMarkdown, SignOffModal
        └── hooks/              # useAgentStream.ts (event: session, AbortController, state recovery)
```