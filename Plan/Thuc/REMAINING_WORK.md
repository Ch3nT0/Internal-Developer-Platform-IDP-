# Công việc còn lại của Thực

**Cập nhật:** 2026-10-16. Đây là danh sách thực thi duy nhất cho phần còn lại;
không dùng checkbox đã đánh dấu trong các hồ sơ evidence như bằng chứng rằng task
tổng đã Done.

## Cách đọc trạng thái

- **Đã xác minh trên source hiện tại:** backend có 8 test suite / 87 test pass;
  `yarn tsc` pass. Source hiện có policy default-deny, project/identity registry,
  fixed GitHub owner guard, action cấp hai Docker Hub secrets, AI Ops API/UI và
  adapters Prometheus/Loki.
- **Chỉ là bằng chứng lịch sử:** 114 backend tests, 4 browser tests, live publish,
  live secret provisioning, restart/restore và incident fixture được ghi ngày
  15/10. Các test/script/fixture tương ứng đã bị gỡ nên chưa được tái lập từ
  checkout hiện tại.
- **Chưa commit:** toàn bộ implementation/evidence đang nằm trong working tree có
  thay đổi và file mới. Không coi đường dẫn source hoặc evidence là commit bàn giao.
- **Chưa xác minh:** mọi mục `[ ]` dưới đây. Chỉ đóng task tổng sau khi lưu lệnh,
  kết quả, thời gian, môi trường và evidence đã che bí mật.

## P0 — Gỡ các blocker cho hai blueprint

- [ ] **A02 — hoàn tất ma trận identity/session.** **Owner:** Thực; cần admin
  Keycloak và hai tài khoản user thường. **Dependency:** runtime production.
  Chạy user hợp lệ, user chưa map, thiếu email/group, session hết hạn, logout,
  disable/revoke và hai user khác nhau. Xác minh actor/task/time trong audit và
  không suy creator của app cũ từ email hoặc GitHub owner. **Đạt khi:** mọi ca có
  HTTP/UI behavior mong đợi, registry không bị chiếm lại bởi subject khác, log và
  evidence không có token.

- [ ] **A03 — chạy failure matrix với central GitHub credential thật.**
  **Owner:** Thực; cần admin credential. **Dependency:** A02 runtime pass.
  Luân phiên credential thiếu, bị revoke/hết hạn và thiếu scope; thử publish qua
  wizard và direct task/API. Quét task events, generated files và runtime log.
  **Đạt khi:** repo chỉ có thể nằm dưới fixed owner, từng lỗi có thông báo xử lý
  được, không có credential trong output/evidence.

- [ ] **A04 — nghiệm thu authorization trên runtime với user A/B/admin.**
  **Owner:** Thực. **Dependency:** A02, A03. Test anonymous `401`, user không quyền
  `403`, wrong owner/repo, direct API, task đọc chéo, catalog/entity đọc chéo,
  user hợp lệ và admin. **Đạt khi:** frontend và direct backend cho cùng quyết
  định; không có đường vòng bằng entity ref, task ID hoặc input client tự khai.

- [ ] **S02 — bổ sung nhánh SSH/monolithic hoặc thu hẹp task contract chính thức.**
  **Owner:** Thực + Thuận. **Dependency:** Thuận bàn giao tên secret, host,
  `known_hosts`, private key, user và quyền deploy của M04. Source hiện tại chỉ
  cấp `DOCKERHUB_USERNAME` và `DOCKERHUB_TOKEN`; GitOps write và Argo repository
  credentials cũng nằm ngoài action này. Không coi các checkbox S02 đã đánh dấu
  trong `PLAN.md` là hoàn tất toàn phạm vi. **Đạt khi:** SSH secrets được cấp qua
  backend-only input, không xuất hiện trong form/output/log, có success và
  repo-missing/denied/timeout/redaction tests, rồi chạy live monolithic; hoặc
  `TASKS.md` được chủ dự án chấp thuận tách S02 thành task Docker Hub riêng.

- [ ] **Bàn giao contract đã tích hợp, không chỉ gửi tài liệu.** **Owner:** Thực;
  người nhận: Thuận và Mạnh. **Dependency:** A03/A04/S02 tương ứng. Ghi commit hoặc
  immutable diff, config keys, action schemas, error behavior và test result;
  người nhận xác nhận template của họ chạy được. **Đạt khi:** S03/M04 và K03 không
  còn bị block bởi contract thuộc Thực.

## P1 — Đóng O02 và phân quyền native tools

- [ ] **Áp và kiểm tra production permission baseline.** **Owner:** Thực.
  **Dependency:** A04 pass. Kiểm tra lại login/logout, callback/external URL,
  proxy/TLS headers, session expiry, restart giữ state, backup/restore và rotation
  bằng source hiện tại. **Đạt khi:** kết quả có thể tái lập; không dựa riêng vào
  lượt 114/4 tests lịch sử.

- [ ] **Hoàn tất project ACL cho Argo CD, Grafana và Vault.** **Owner:** Thực;
  phối hợp Mạnh/operator. **Dependency:** project registry và K3s/AppProject thật.
  Áp source Argo RBAC đang chưa được áp runtime; provision quyền idempotent từ
  `createdBySub`; chỉ chuyển `access-pending` sau khi checkpoint thành công. Test
  list, deep link và direct API với user A/B/admin, revoke và app cũ. **Đạt khi:**
  user chỉ đọc project mình tạo; admin đọc mọi project; sync/update/exec vẫn theo
  role đã định; rollback đã thử.

- [ ] **Chốt monitoring isolation.** **Owner:** Thực + monitoring operator.
  **Dependency:** tenant/project mapping. Không mở Prometheus/Alertmanager trực
  tiếp cho user bằng Basic Auth dùng chung. Chọn proxy/API có authorization hoặc
  cơ chế tenant đã kiểm thử; kiểm tra query chéo project. **Đạt khi:** user A
  không suy ra metric/label của user B qua UI, deep link hoặc API.

- [ ] **Bàn giao O02 baseline cho Thuận và Mạnh.** **Owner:** Thực.
  **Dependency:** các mục O02 trên. **Đạt khi:** hai O03 dùng cùng auth/config
  baseline và có bằng chứng authorized/unauthorized sau restart.

## P2 — Hoàn tất AI01–AI06 trên telemetry của ứng dụng thật

- [ ] **AI01/AI02 — chốt sample và instrument template thật.** **Owner:** Thực;
  Thuận hỗ trợ Docker, Mạnh hỗ trợ K3s. **Dependency:** O02 và ít nhất M04 hoặc
  K06. Chọn app/môi trường; tách ba incident error, latency, bad deployment.
  Chuẩn hóa JSON log/metric labels, UTC/correlation ID/version và kiểm soát
  cardinality. Thu request/error/latency, CPU/memory/restart và deployment
  revision/time. **Đạt khi:** request/error đã biết truy vấn đúng entity, version
  và time window; phân biệt được healthy với missing/stale.

- [ ] **AI03 — bổ sung adapters và runtime ACL còn thiếu.** **Owner:** Thực.
  **Dependency:** AI02. Bổ sung deployment history, workload/container events,
  CPU/memory/restart; trả source, timestamp, freshness và truncation. Chạy user
  A/B/admin cho cross-service/cross-environment qua direct API. **Đạt khi:** mọi
  evidence trong report truy được về nguồn và caller trái quyền bị từ chối.

- [ ] **AI04 — đánh giá chất lượng chẩn đoán.** **Owner:** Thực.
  **Dependency:** AI03. Chạy riêng từng incident và bad deployment; giữ measured
  fact tách khỏi inference; thử conflicting data, stale data và malicious log.
  **Đạt khi:** report không khẳng định root cause vượt evidence, không dựng source,
  không có mutation/shell channel và nêu rõ dữ liệu còn thiếu.

- [ ] **AI05 — hoàn tất UI failure-state matrix.** **Owner:** Thực.
  **Dependency:** AI04. Test loading, empty, partial, stale, denied, source lỗi,
  model timeout/unavailable, saved-report ACL và hai user thường. **Đạt khi:** UI
  không nhận credential/raw query nhạy cảm và không vượt quyết định backend.

- [ ] **AI06 — chạy evaluation tái lập.** **Owner:** Thực.
  **Dependency:** AI05 và fixture/incident mechanism được giữ hoặc có runbook tái
  tạo. Chạy healthy, error, latency, bad deploy, restart/memory nếu có evidence,
  missing/stale, malicious log và cross-service denial. Ghi expected/actual,
  evidence correctness, latency, model config/tool usage và chi phí cục bộ.
  **Đạt khi:** rerun cùng fixture cho kết quả so sánh được; timeout không được tính
  là pass; unsupported cause được ghi rõ.

## P3 — AI07 và đóng bàn giao

- [ ] **AI07 — demo đủ hai topology.** **Owner:** Thực; cần Thuận hoàn tất M04 và
  Mạnh hoàn tất K06. **Dependency:** AI06, M04, K06. Trên từng Docker/SSH và
  K3s/Argo CD, chạy incident → Analyze → kiểm tra evidence/revision → operator
  sửa thủ công → recovery. **Đạt khi:** cùng report contract hoạt động trên cả hai,
  source links đúng topology và có limitations/fallback khi model/source lỗi.

- [ ] **Rà soát và đóng trạng thái.** **Owner:** Thực + người nghiệm thu.
  **Dependency:** tất cả mục trên. Đồng bộ `TASKS.md`, `PLAN.md`, evidence và
  handover theo kết quả mới; phân biệt pass hiện tại với lịch sử; ghi commit và
  người nhận. Chạy backend tests, TypeScript, lint/build phù hợp, browser/runtime
  acceptance và `git diff --check`. **Đạt khi:** không còn checkbox Done trái với
  scope, không có secret trong Git/log/evidence và working tree bàn giao được.

## Lỗi và mâu thuẫn đã xác nhận khi rà soát

1. `PLAN.md` đánh dấu toàn bộ checklist S02 là `[x]`, gồm SSH/GitOps credential,
   trong khi source action chỉ hỗ trợ hai Docker Hub secrets và chính evidence/
   handover nói SSH monolithic chưa nghiệm thu. Vì vậy S02 chỉ đạt phần
   microservice Docker Hub, chưa đạt task tổng.
2. Các con số 114 backend tests và 4 browser tests là lịch sử trước khi dọn;
   kiểm tra checkout hiện tại chỉ có 8 suite / 87 backend tests. Tài liệu evidence
   đã ghi ranh giới này; mọi báo cáo tiến độ mới phải dùng đúng nhãn lịch sử.
3. Native ACL chưa hoàn tất: project mới vẫn bắt đầu ở `access-pending`, Argo RBAC
   mới có source patch chưa áp runtime, còn Grafana/Vault/monitoring chưa có ma
   trận cách ly đầy đủ. Backstage policy pass không chứng minh quyền native tools.
4. Chưa tái hiện lỗi chức năng trong code còn lại: 87/87 backend tests và
   TypeScript đều pass. Các khoảng trống trên là lỗi phạm vi/nghiệm thu hoặc thiếu
   integration; không có cơ sở để sửa functional code chỉ từ đợt rà soát này.

## Tiến độ source AI03 ngày 24/10

- Đã bổ sung query CPU usage/memory working set có label cố định, freshness,
  timeout và body bound; restart query cũ được giữ nguyên.
- Đã ghép Deployment snapshot và namespaced workload Events từ Kubernetes
  observer vào Analyze sau registry authorization. Event lọc đúng service/time,
  có redaction, giới hạn 200 item nguồn/50 sample report và cờ truncation.
- Đã bổ sung quyền observer `list events` trong RoleBinding namespace app và
  checkpoint `can-i`; chưa áp runtime.
- Local pass 17 backend suites/129 tests (2 skip), focused 8/8 và TypeScript.

Không đánh dấu `[x]` AI03: còn thiếu deploy source bền vững/Argo revision,
Prometheus scrape thật cho CPU/memory, apply RBAC và direct API A/B/admin trên
runtime. Chi tiết và giới hạn tại [evidence AI03](evidence/AI03.md).

## Lệnh kiểm tra hiện tại

```text
cd Platform/backstage/packages/backend
yarn test --watch=false --runInBand
# 8 suites passed; 87 tests passed; 0 failed; 12.166 s (Jest)

cd Platform/backstage
yarn tsc
# pass; 13.96 s

cd ../..
git diff --check
# pass, không có output
```
