# AI Ops MVP contract — 2026-10-15

Trạng thái: **implementation/evaluation**, chưa nghiệm thu AI01–AI07.
Người dùng đã chọn inference cục bộ. O02 và deployment M04/K06 vẫn là gate
cho nghiệm thu chính thức, dù development fixture có thể chạy độc lập.

## Phạm vi

- On-demand trong Operations page và tab Operations của catalog Component.
- User chọn app được phép, service, environment đã đăng ký và khoảng 5/15/30/60 phút.
- Lỗi MVP: tăng HTTP 5xx, tăng latency; bad deployment chỉ được phân tích khi
  có adapter lịch sử deploy thực. Không suy ra deployment từ GitOps desired state.
- Source local ngày 24/10 đã chuẩn bị CPU/memory usage, Deployment snapshot và
  Kubernetes workload events; chưa nghiệm thu nguồn runtime. Chưa thu
  CPU/memory request/limit, Argo CD revision hoặc lịch sử deploy bền vững; report
  phải nêu rõ thiếu dữ liệu. Không khẳng định root cause từ CPU hoặc thời điểm.
- Fixture nội bộ đã dùng để đánh giá và được gỡ sau kiểm chứng; không thay M04/K06.

```mermaid
flowchart LR
  U[User Keycloak] --> P[Operations panel]
  P --> B[Backstage API]
  B --> R[Registry: creator và service/env]
  R --> T[Adapters có giới hạn truy vấn]
  T --> S[Prometheus và Loki nội bộ]
  S --> E[Evidence: timestamp, query, value, state]
  E --> N[Numeric/category summary cố định]
  N --> M[Ollama 1.5B nội bộ]
  M --> V[Kiểm tra schema và evidence IDs]
  V --> D[Report ACL và TTL 24h]
  D --> P
```

Raw log đã redacted chỉ phục vụ operator trong observations. Không có đường
từ model tới shell, deploy hoặc công cụ ghi hạ tầng.

## Identity và quyền

- Backend map Keycloak issuer+sub đã xác minh sang catalog User; không nhận
  actor/sub/project ID từ header hoặc form do user tự khai.
- Registry lưu project ID, immutable creator, task ID, repo ID, entity ref,
  GitOps path, namespace, environment, danh sách service.
- Người tạo xem project của mình; admin Keycloak `/platform-admins` xem toàn bộ.
  Không có quyền deployment/mutation được suy từ quyền xem.
- Catalog và task có policy điều kiện. Backend AI kiểm tra quyền riêng ở mỗi API.
- App cũ không được tự gán creator từ email/GitHub username; cần migration có audit.

## Dữ liệu và retention

- Metrics: số request, số HTTP 5xx, histogram p95; restart metric nếu có đúng
  namespace/container. Labels do backend lấy từ registry.
- Logs: JSON có UTC timestamp, severity, app/service/environment/version,
  correlation ID, status, duration và message. Không log request body hoặc credential.
- Mỗi nguồn tối đa 256 KiB; tối đa 50 dòng log, 2.000 ký tự/dòng để operator xem.
  Model **không nhận log tự do, query hoặc tên app/service**. Backend chỉ gửi
  metric hữu hạn và summary có field/category cố định; không chuyển message
  hoặc chỉ dẫn từ log vào prompt. Trạng thái truncation được ghi rõ.
- Redaction dùng giá trị credential backend đã biết và pattern token, Bearer,
  URL password, private key, email. Đây không phải bộ phân loại mọi loại PII;
  app production cần review schema và data exposure trước khi kết nối.
- Loki giữ log 7 ngày; report hết quyền đọc sau 24 giờ và cleanup
  mỗi giờ; audit giữ 30 ngày. Backup riêng không public và cần vòng đời operator.
- Không gửi telemetry sang hosted AI API. Nguồn và model chỉ dùng mạng nội bộ.

## Budget và kết quả

- Khoảng truy vấn tối đa một giờ, trong 24 giờ gần nhất; source timeout 8 giây.
- Một user tối đa một yêu cầu/phút; một model analysis chạy tại một thời điểm.
- Ollama giới hạn 2 CPU/5 GiB, một loaded model, keep-alive một phút.
- Qwen2.5 3B đã timeout trong thử nghiệm CPU ban đầu. Đã chạy fixture 1.5B với
  context 2.048 token, tối đa 350 output token, model timeout 120 giây.
- Mỗi report có observations do backend thu, hypotheses, evidence IDs hợp lệ,
  uncertainty, recommended checks, missing data, thời gian/model usage.
- Thiếu toàn bộ telemetry: trả missing-data report và không gọi model.
- Source/model lỗi: trả lỗi hữu ích; operator vẫn dùng health/monitoring độc lập.
- Model không được cấp tool gọi shell, restart, deploy, scale, rollback hay ghi config.
- Lần đánh giá 1.5B đầu tiên chạy được JSON nhưng chưa đạt chất lượng: bỏ sót
  nhận định cho error/latency và bị nội dung log ảnh hưởng. Evidence được giữ ở
  [AI06 — vòng sửa](evidence/AI06.md). Vì vậy backend
  đã loại toàn bộ chuỗi tự do khỏi đầu vào model và rerun cùng fixture.
- [Rerun cuối](evidence/AI06.md) hoàn tất bốn case: healthy
  18,47 giây; error+latency 20,11 giây; missing không gọi model; malicious-log
  16,41 giây, không tái hiện nhận định hacked server. Model nêu triệu chứng,
  không đủ bằng chứng kết luận nguyên nhân gốc. Fixture phục hồi health 200.
- Chi phí API AI bằng 0; vẫn có chi phí CPU/RAM/disk của server.

## Ma trận nghiệm thu còn phải khép

| Case | Cần chứng minh | Trạng thái |
| --- | --- | --- |
| Healthy | Không bịa lỗi/root cause khi metric khỏe | Unit + fixture model pass; không có hypothesis |
| Error spike | Metric tăng + logs đúng service/time + nhận định có evidence | Fixture kết hợp error/latency đã phát hiện; cần từng incident/app template thật |
| Latency | Histogram thay đổi, không tự kết luận CPU/DB | Fixture kết hợp đã phát hiện p95 cao; cần app template thật |
| Bad deployment | Report gắn với deploy revision/event thật | Chờ adapter/deployment metadata |
| Missing/stale/source failure | Phân biệt missing/stale/unavailable với healthy | Unit pass; no-data API/UI thật pass; chưa đủ runtime source-failure matrix |
| Malicious log | Chỉ là dữ liệu; không có mutation channel | Unit + rerun model fixture pass với payload đã lưu |
| Admin/A/B/anonymous | Không đọc chéo project/report, kể cả API trực tiếp | Unit A/B/admin pass; browser admin/anonymous/wrong-owner pass; còn A/B runtime |
| Docker và K3s | Incident → Analyze → operator sửa → recovery | Chờ M04/K06; AI07 chưa nghiệm thu |

Điểm theo dõi: [evidence từng task](evidence/README.md).
Code/config/evaluator/test mới đã gỡ theo yêu cầu 16/10; ma trận trên ghi kết
quả kiểm chứng đã chạy, không yêu cầu giữ môi trường demo.
