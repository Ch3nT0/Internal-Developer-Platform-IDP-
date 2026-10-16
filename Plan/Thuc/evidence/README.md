# Evidence công việc Thực

Cập nhật **2026-10-16 (Asia/Ho_Chi_Minh)**. Mỗi task có một hồ sơ riêng theo
cấu trúc của evidence Mạnh: kết quả, kiểm chứng, ranh giới nghiệm thu.

| Task | Hồ sơ | Trạng thái |
| --- | --- | --- |
| A02 | [Catalog identity và ownership](A02.md) | Doing — đã kiểm chứng phần identity/audit; còn session/revoke matrix |
| A03 | [Central GitHub credentials](A03.md) | Doing — live publish pass; còn live credential failure matrix |
| A04 | [Owner và authorization](A04.md) | Doing — guard/API pass; còn user A/B runtime |
| S02 | [Repository secrets](S02.md) | Microservice Docker Hub đã đạt; SSH monolithic chưa nghiệm thu |
| O02 | [Production configuration](O02.md) | Doing — DB/auth/restart/restore pass; native tool ACL còn mở |
| AI01 | [MVP và data policy](AI01.md) | Draft có implementation; chờ O02 và deployment template |
| AI02 | [Instrumentation và telemetry](AI02.md) | Doing — fixture đã kiểm chứng; chưa đủ telemetry app thật |
| AI03 | [Authorized adapters](AI03.md) | Doing — metric/log adapters có quyền và limits; thiếu deploy/events/infra |
| AI04 | [Phân tích theo evidence](AI04.md) | Doing — local model chạy được; chưa đủ chẩn đoán nguyên nhân |
| AI05 | [Operations panel](AI05.md) | Doing — API/UI pass theo phạm vi hiện có |
| AI06 | [Incident evaluation](AI06.md) | Doing — lưu kết quả và vòng sửa; còn incident/deployment gates |
| AI07 | [Demo hai topology](AI07.md) | Chờ M04 và K06 theo xác nhận của người dùng |

## Cách đọc kết quả

- Số liệu 114 backend tests và 4 browser tests là kết quả trước đợt dọn code
  kiểm thử, chạy ngày 15/10 UTC (một số bước là rạng sáng 16/10 tại Việt Nam).
  Đây là kết quả lịch sử, không phải số lượng test còn lại trong source.
- Theo yêu cầu người dùng, đã bỏ các file test mới, scripts nghiệm thu, service
  demo và cấu hình scrape demo sau khi ghi kết quả. Các test có sẵn của dự án
  và phần code chức năng được giữ; không thêm môi trường test thay thế.
- Nhật ký tổng theo ngày và JSON kết quả tạm đã được chuyển thành các hồ sơ
  theo task này. Không giữ checksum cũ như thể đó là checksum source sau dọn.
- Repo/task nghiệm thu `thuc-live-1015` trên GitHub/Backstage là dấu vết lịch sử;
  đợt dọn code/config local không xóa repo ngoài hoặc audit dự án.
- Task tổng vẫn mở khi còn thiếu điều kiện nghiệm thu. Chưa commit/push.

## Dọn phần kiểm thử — 2026-10-16

- Gỡ `aiOps.test.ts`, `portalIdentity.test.ts`, browser `thuc.test.ts`.
- Gỡ evaluator Node/Bash, scripts kiểm tra restore/persistence/repo/secret và
  server mô phỏng `aiops-sample`; bỏ cấu hình Prometheus dành riêng cho demo.
- Giữ Ollama/Loki là runtime AI Ops; giữ backup/deploy/Keycloak setup helpers
  phục vụ vận hành thật.
- Kết quả kiểm tra sau dọn được ghi ở [O02](O02.md).
  TypeScript, lint, Compose và readiness đã pass; Prometheus không còn target
  demo, Loki HTTP 200, model local 1.5B có sẵn.
