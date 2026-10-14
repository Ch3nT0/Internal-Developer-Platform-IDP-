# Thực — Keycloak, GitHub trung tâm, security và AI Ops

## Phạm vi và ưu tiên

Thực sở hữu `A02–A04`, `S02`, `O02` và **toàn bộ `AI01–AI07`**. Ưu tiên đầu tiên
là mở khóa cho Thuận và Mạnh bằng cách hoàn thành A03/A04/S02; AI Ops bắt đầu thiết
kế sớm nhưng chỉ nghiệm thu sau khi có deployment và telemetry thật.

## A02 — Catalog identity và ownership

**Đầu vào:** A01 đã xong, Keycloak realm/client, catalog hiện tại.

1. Kiểm tra token claims (`sub`, username, email, groups) và resolver đang dùng.
2. Chuẩn hóa `User`/`Group` entities và entity refs; map developer vào owner team.
3. Chốt chính sách user không ánh xạ: từ chối thay vì tự cấp quyền mặc định.
4. Ghi actor/entity ref, task ID và thời gian vào audit record khi tạo app.
5. Test user hợp lệ, unmapped user, thiếu email/group và logout/session.

**Done/evidence:** identity hợp lệ resolve đúng owner; user lạ bị từ chối; audit có
actor nhưng không token. Bàn giao entity-ref contract cho Thuận và Mạnh.

## A03 — Central GitHub publishing credentials

**Bị block bởi:** A02. **Đang block:** S01 của Thuận.

1. Chốt một `GITHUB_OWNER` phía backend và credential có quyền tối thiểu.
2. Kiểm tra version/action schema cài thực tế của `publish:github`.
3. Cấu hình integration token qua environment/secret store, không qua form/UI.
4. Thử tạo repository dưới owner trung tâm, gồm workflow file nếu policy cho phép.
5. Test token thiếu/hết hạn/không đủ scope; rà task log và generated files.

**Bàn giao:** config keys, owner/repo URL contract, lỗi chuẩn và bằng chứng publish
đã redacted. Báo ngay cho Thuận khi contract được merge.

## A04 — Backend owner và authorization enforcement

**Bị block bởi:** A03. **Đang block:** S02, M04 và K02.

1. Enforce quyền tạo ứng dụng ở backend; UI hiding không được xem là bảo mật.
2. Reject owner khác fixed owner, kể cả direct scaffolder task/API submission.
3. Không tin `owner`, `repoUrl` hoặc actor do client tự khai báo; validate lại.
4. Test anonymous `401`, no-permission `403`, wrong owner, valid user và central
   credential thiếu/hết hạn.
5. Ghi permission decision/error contract để hai template dùng chung.

## S02 — Repository secret provisioning

**Bị block bởi:** A04. **Đang block:** S03/M04 của Thuận và K03 của Mạnh.

1. Rà action provider hiện có; chỉ viết custom action nếu action chuẩn không đủ.
2. Nếu custom: lấy repository public key, mã hóa secret, gọi GitHub API và xử lý lỗi.
3. Định nghĩa input secret-only; không đưa giá trị vào parameter thường/output.
4. Hỗ trợ Docker Hub, SSH, GitOps credential với scope/tên thống nhất.
5. Test success, repo missing, permission denied, timeout và log redaction.

**Bàn giao:** action ID, schema, secret-name contract, example dùng placeholder và
failure behavior.

## O02 — Production configuration

**Bị block bởi:** A04. **Đang block:** O03 và AI01.

1. Cấu hình persistent database; kiểm tra migration/restart giữ state.
2. Chốt external URLs, TLS/proxy headers, callback và production session secret.
3. Thay allow-all bằng role/group policy từ A02/A04.
4. Viết backup/restore, credential rotation và rollback configuration.
5. Test restart, auth, authorized/unauthorized và log không lộ secret.

## AI01 — Chốt MVP và data policy

**Bị block bởi:** O02 và ít nhất M04 hoặc K06. Có thể viết draft trước.

1. Chọn sample app/môi trường và incident: errors, latency, bad deployment.
2. Chọn provider/model, timeout, context/token/cost limits.
3. Chốt dữ liệu được gửi, redaction, retention, audit và saved-report ACL.
4. Ghi rõ MVP on-demand/read-only; cấm deploy, restart, shell/mutation tools.
5. Tạo architecture/data-flow và acceptance/evaluation matrix.

## AI02 — Instrument và thu telemetry

**Bị block bởi:** AI01. **Hỗ trợ:** Thuận cho Docker, Mạnh cho K3s.

1. Chuẩn hóa `service`, `environment`, `version`, UTC timestamp/correlation ID.
2. Thu JSON logs và metrics request count/error/latency; tránh cardinality cao.
3. Thu CPU, memory, restart, Kubernetes events và deploy metadata.
4. Map catalog entity sang labels; tạo dashboard/source links.
5. Test request/error đã biết xuất hiện đúng time window.

## AI03 — Authorized telemetry adapters

**Bị block bởi:** AI02.

1. Xây adapters: metric summary, recent errors, deployment history, events.
2. Resolve entity → labels ở backend; không nhận label tùy ý từ frontend.
3. Authorize theo entity/environment; chặn cross-service access.
4. Áp time-window, row/tool-count, timeout và response-size limits.
5. Redact trước model; trả source, timestamp, freshness và truncation flags.

## AI04 — Evidence-based analysis

**Bị block bởi:** AI03.

1. Kết quả gồm observations, hypotheses, evidence, uncertainty, missing data và
   recommended checks.
2. Tách measured fact khỏi inference; không tạo certainty score/nguồn giả.
3. Treat logs as untrusted data; chống prompt injection từ log text.
4. Chỉ cấp read tools; giới hạn tool calls và xử lý timeout/budget failure.
5. Test healthy, no-data, stale/conflicting data và malicious logs.

## AI05 — Backstage Operations panel

**Bị block bởi:** AI04.

1. Đăng ký module theo New Frontend System trên component page.
2. Cho chọn authorized service/environment/time window và Analyze.
3. Hiển thị freshness, observations, evidence links và missing data.
4. Xử lý loading, empty, partial, denied, backend/provider error và report ACL.
5. Test frontend không nhận telemetry/model credential và không vượt quyền backend.

## AI06 — Seeded-incident evaluation

**Bị block bởi:** AI05. **Hỗ trợ:** Mạnh seed K3s, Thuận seed Docker.

1. Chạy error spike, latency, bad deploy, restart/memory nếu có bằng chứng.
2. Chạy healthy, missing/stale data, malicious logs, cross-service denial.
3. Ghi expected/actual, evidence correctness, unsupported causes và false claims.
4. Đo response time, model/tool usage, chi phí và ghi model configuration.
5. Sửa lỗi rồi rerun cùng fixture để so sánh.

## AI07 — Hai topology và demo

**Bị block bởi:** AI06, M04 của Thuận và K06 của Mạnh.

1. Dùng cùng report contract cho Docker/SSH và K3s/ArgoCD.
2. Hoàn thiện adapters/source links đặc thù từng topology.
3. Demo incident → Analyze → cited recommendation → manual fix → recovery.
4. Ghi setup, quyền, limitations và fallback khi provider unavailable.
5. Chạy demo cả hai topology, lưu evidence đã redacted.

## Checklist bàn giao cuối

- [ ] A02–A04, S02, O02 có test/bằng chứng theo TASKS.md.
- [ ] AI01–AI07 có security tests và demo cả Docker lẫn K3s.
- [ ] Không token/secret/log nhạy cảm đi vào Git, frontend, prompt hoặc evidence.
- [ ] Task đang block người khác được bàn giao bằng commit, contract và test result.
