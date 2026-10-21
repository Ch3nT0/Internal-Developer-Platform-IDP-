# Kế hoạch công việc chi tiết — Thực

**Theo dõi triển khai hiện tại — cập nhật 2026-10-16:**
[evidence theo từng task và phần còn mở](evidence/README.md).
A02–A04 đã có identity/project registry và kiểm soát quyền chạy trên runtime;
O02/AI01–AI06 có implementation và evidence kiểm chứng theo phạm vi hiện có.
Lượt nghiệm thu trước dọn có 114 backend tests, 4 browser tests và restart/restore
pass; code/config test mới đã gỡ theo yêu cầu. Xem thêm
[bàn giao](HANDOVER.md). AI07 còn dependency M04/K06.
Checkbox nghiệm thu tổng chỉ cập nhật khi đạt đầy đủ gate trong TASKS.md.

Kế hoạch này triển khai từ [README.md](README.md), đối chiếu
[TASKS.md](../TASKS.md) và [đầu vào môi trường](../LOCAL_SETUP.md).
Thực sở hữu `A02–A04`, `S02`, `O02`
và `AI01–AI07`. Ưu tiên mở khóa hai template bằng A03/A04/S02. Checkbox chỉ
được đánh dấu Done sau khi có kiểm thử và bằng chứng đã che secret.

## 1. Thứ tự, điểm bàn giao và cách ghi kết quả

| Giai đoạn | Task | Đầu ra chính |
| --- | --- | --- |
| Identity và publish | A02 → A03 → A04 → S02 | Entity-ref, fixed owner, authorization, secret action contract cho Thuận/Mạnh |
| Production | O02 sau A04 | DB bền vững, URLs/TLS, auth và permission policy |
| AI Ops nền tảng | AI01 → AI02 → AI03 | Data policy, telemetry thật, adapters có phân quyền |
| Phân tích và UI | AI04 → AI05 → AI06 | Report có evidence, panel, evaluation |
| Hai topology | AI07 | Demo trên Docker/SSH và K3s/ArgoCD |

- [ ] Với mỗi task ghi commit/changed files, lệnh test, kết quả, evidence,
  limitations và người nhận contract; không đưa secret thật vào evidence.
- [ ] Bàn giao sớm A03 cho cả Thuận và Mạnh; A04/S02 cho hai template.
  Xác nhận người nhận tích hợp được, không chỉ gửi tài liệu.
- [ ] Có thể thiết kế AI01/schema trước; chỉ nghiệm thu AI01 khi O02 và
  ít nhất M04 hoặc K06 có deployment thật. AI07 cần cả M04 và K06.

## 2. A02 — Catalog identity và ownership

**Đầu vào:** A01 hoàn tất, Keycloak realm/client và catalog hiện tại.

- [x] Kiểm tra token claims `sub`, username, email, groups và resolver đang
  dùng; ghi cách xử lý claim thiếu/khác định dạng.
- [x] Chuẩn hóa `User`/`Group` entities và entity refs; ánh xạ developer vào
  owner team hợp lệ, test nhóm nhiều thành viên/không có nhóm.
- [x] Chốt và enforce chính sách user không ánh xạ: từ chối, không tự cấp owner
  hoặc quyền mặc định.
- [x] Tạo audit record khi tạo app gồm actor entity ref, owner, task ID và
  timestamp; loại token/secret khỏi record.
- [ ] Test user hợp lệ, unmapped, thiếu email/group, logout/session hết hạn
  và audit fields.

**Runtime 2026-10-20:** pass user hợp lệ, unmapped, thiếu email, thiếu owner
group, logout, disable/revoke, hai user thường và audit actor/task/time; test mới
được giữ tại `packages/app/e2e-tests/identity-session.test.ts`. Còn thiếu ca
expiry tự nhiên của access token/session nên A02 vẫn Doing. TTL runtime là access
token `300s`, SSO idle `1800s`, SSO max `36000s`; client không override. Unit test
expired `exp` pass nhưng không thay thế live expiry. Xem
[`evidence/A02.md`](evidence/A02.md).

**Done/evidence:** user hợp lệ resolve đúng owner; user lạ bị từ chối;
audit có actor/task ID, không token. Bàn giao entity-ref contract cho hai template.

## 3. A03 — Central GitHub publishing credentials

**Dependency:** A02. **Mở khóa:** S01-MONO và S01-MICRO.

- [x] Chốt một fixed central GitHub owner ở backend và credential strategy có
  scope tối thiểu để tạo repo, publish workflow files, provision Actions secrets.
- [x] Kiểm tra package version, `publish:github` action schema và GitHub
  integration config thực tế trước khi cấu hình.
- [x] Đặt token ở environment/secret store; không đưa vào wizard, frontend,
  generated content hoặc app/GitOps template.
- [x] Publish repository test dưới central owner, gồm workflow file nếu policy
  cho phép; xác minh URL/owner và quyền cần thiết.
- [ ] Test token thiếu/hết hạn/không đủ scope; lỗi phải có bước và cách xử lý,
  không chứa token. Rà task log và generated files.
- [x] Bàn giao config key, fixed owner, repo URL format, error contract,
  schema/action version và bằng chứng đã redacted cho Thuận/Mạnh.

**Done/evidence:** publish không cần credential developer; repo nằm trong
central account và failure cases có lỗi rõ, không lộ credential.

## 4. A04 — Backend owner và authorization enforcement

**Dependency:** A03. **Mở khóa:** S02, M04, K02 và O02.

- [x] Enforce quyền tạo ứng dụng tại backend task execution/API, gồm direct
  scaffolder submission, không phụ thuộc UI hiding.
- [x] Lấy actor từ authenticated context; validate owner/repoUrl bằng fixed
  owner backend, bỏ qua hoặc từ chối input client không hợp lệ theo contract.
- [ ] Kiểm tra thiếu/hết hạn central credential trước hoặc trong task;
  không để lỗi thành publish sai account hoặc success giả.
- [ ] Test anonymous `401`, no-permission `403`, wrong owner, direct API,
  valid user và token thiếu/hết hạn.
- [x] Rà frontend/task logs/generated contents không lộ publish credential;
  ghi permission decision/error contract cho hai template.

**Done/evidence:** backend từ chối owner khác và caller trái quyền, kể cả
request bỏ qua UI; các lỗi credential rõ và không rò bí mật.

## 5. S02 — Repository secret provisioning

**Dependency:** A04. **Mở khóa:** S03-MONO, S03-MICRO, M04, K02/K03.
**Trạng thái tổng:** Doing. Nhánh Docker Hub/Microservice đã nghiệm thu; nhánh
SSH/Monolithic còn chờ contract và kiểm thử của Thuận.
Microservice contract và trình tự cấp secrets trước khi kích hoạt CI được mô tả
trong [kế hoạch của Mạnh](../Manh/MICROSERVICE_RUNTIME_CICD_PLAN.md).

- [x] Rà actions/provider schemas đã cài; dùng action sẵn có nếu đáp ứng,
  chỉ tạo custom backend action nếu thiếu khả năng cần thiết.
- [x] Nếu custom: lấy GitHub repository public key, mã hóa secret đúng API,
  gửi request đặt secret và xử lý permission/timeout/repo missing.
- [x] Định nghĩa input chỉ nhận secret theo cơ chế backend; secret value không
  là parameter thường, output, log hoặc generated file.
- [ ] Thống nhất secret names/scopes cho Docker Hub push, SSH deploy,
  GitOps write credential; phân biệt credential ArgoCD repo read và image pull.
- [ ] Test provision thành công và kiểm tra secret tồn tại không đọc lại value;
  test repo missing, denied, timeout, invalid credential và log redaction.
- [ ] Bàn giao action ID, input/output schema, tên secret, mẫu placeholder,
  failure behavior và test result cho Thuận/Mạnh.

**Tiến độ microservice 2026-10-14:** Done — action backend
`portal:github:provision-actions-secrets` đã mã hóa bằng repository public key,
cấp và kiểm tra metadata cho `DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN`; 16 test S02 và
TypeScript pass. Live API trên `Ch3nT0/k02micro-1013a` trả 204 và xác nhận hai
tên secret, không đọc/ghi giá trị vào evidence. Contract kích hoạt là chỉ đặt
`IMAGE_CI_ENABLED=true` sau khi xác nhận cả hai secret rồi dispatch `ci.yaml`
trên `main`, có retry hữu hạn. Task live
[`db1b3295-615b-4528-a9e9-3e186484db35`](https://161.97.177.77/create/tasks/db1b3295-615b-4528-a9e9-3e186484db35)
đã tạo app mới `k03live-1014b`; cả hai secret, biến Actions và bootstrap
[run `38586282447`](https://github.com/Ch3nT0/k03live-1014b/actions/runs/38586282447)
đều được xác nhận. Xem [evidence S02](evidence/S02.md).

**Rà soát phạm vi 2026-10-15:** bằng chứng trên xác nhận hai Docker Hub
secrets cho microservice. Cấp SSH secrets cho monolithic cần contract/credential
triển khai của Thuận và chưa được nghiệm thu bằng evidence này.

**Done/evidence:** Actions secrets có sau scaffold; permission failure xử lý
được và không có secret value trong task log hoặc output.

## 6. O02 — Production configuration

**Dependency:** A04. **Mở khóa:** O03-MONO, O03-MICRO và AI01.
Phần Keycloak SSO và quyền xem theo project cho Backstage, Vault, Grafana,
Argo CD, Prometheus và Alertmanager có [kế hoạch riêng](KEYCLOAK_TOOL_RBAC_PLAN.md).

- [x] Cấu hình persistent database; kiểm tra migration, backup point và
  restart giữ catalog/task/session state cần thiết.
- [x] Chốt external URLs, TLS/proxy headers, callback URL và production
  session secret; test login/logout qua URL ngoài thực tế.
- [x] Thay allow-all ở Backstage bằng role/group permission policy từ A02/A04;
  kiểm tra anonymous, user không quyền, authorized và direct backend requests.
  Phạm vi native tool nằm ở checkbox kế tiếp, chưa nghiệm thu toàn hệ thống.
- [ ] Đồng bộ `createdBySub`/project registry từ backend sang các tool: admin
  xem mọi project, user read-only chỉ xem project do mình tạo; test deep link,
  API và thu hồi quyền theo ma trận trong kế hoạch Keycloak tool RBAC.
- [ ] Chỉ mở Prometheus/Alertmanager cho user khi có cách ly tenant đã kiểm
  thử; Basic Auth dùng chung hiện tại chỉ là đường admin tạm thời.
- [x] Viết backup/restore, credential rotation và config rollback; kiểm thử
  ít nhất restore/restart trên môi trường phù hợp.
- [x] Rà logs/config/repository để không lộ DB password, session secret,
  GitHub token hoặc Keycloak credentials.
- [x] Bàn giao production auth/config baseline và ranh giới quyền đã nghiệm thu
  cho Thuận và Mạnh chạy O03; phần native-tool ACL còn mở được ghi rõ trong
  [O02 evidence](evidence/O02.md) và [HANDOVER](HANDOVER.md).

**Done/evidence:** restart giữ state, URLs/auth hoạt động và quyền đúng policy.

## 7. AI01 — MVP và data policy

**Dependencies:** O02 và ít nhất một deployment M04 hoặc K06. Có thể draft sớm.

- [ ] Chọn sample app/môi trường, ba incident MVP: error spike, latency,
  bad deployment; ghi những nguyên nhân không hỗ trợ.
- [x] Chọn provider/model và timeout, context/token, tool-call và cost limits.
- [x] Chốt trường telemetry được gửi, redaction trước model, retention,
  audit, saved-report ACL và quy trình xóa dữ liệu.
- [x] Chốt on-demand/read-only: AI chỉ đọc qua adapters; remediation do
  operator thực hiện, không cấp deploy/restart/shell/mutation tools.
- [x] Vẽ architecture/data flow và lập acceptance/evaluation matrix với
  expected evidence, latency và failure handling.

**Done/evidence:** phạm vi, data policy và giới hạn quyền được tài liệu hóa;
có deployment thật để kiểm chứng nguồn dữ liệu dự kiến.

## 8. AI02 — Instrument và thu telemetry

**Dependency:** AI01. **Hỗ trợ:** Thuận cho Docker, Mạnh cho K3s.

- [ ] Chốt schema JSON logs và metrics: `service`, `environment`, `version`,
  UTC timestamp, correlation ID; kiểm tra labels không gây cardinality cao.
- [ ] Thu request count, error count/rate, latency; thu CPU/memory/restarts,
  Kubernetes events và deployment SHA/revision/timestamps khi áp dụng.
- [ ] Map catalog entity sang service/environment labels; tạo source/dashboard
  links có thể dùng trong report.
- [ ] Test request và error đã biết xuất hiện trong đúng time window, version
  và entity; kiểm tra missing/stale data có thể phân biệt với healthy.
- [ ] Phối hợp Thuận/Mạnh xác nhận telemetry từ Docker và K3s cùng schema.

**Done/evidence:** truy vấn được request/error thật kèm timestamp/labels đúng.

## 9. AI03 — Authorized telemetry adapters

**Dependency:** AI02.

- [ ] Xây backend adapters cho metric summaries, recent errors, deployment
  history và events; trả source URL/query, timestamp và freshness.
- [x] Resolve entity → labels ở backend; không nhận label/service tùy ý từ UI.
- [ ] Authorize theo user, entity và environment; test cross-service/cross-env
  denial cả qua direct API.
- [x] Áp time window, row count, tool count, timeout và response-size limits;
  trả truncation flags thay vì cắt dữ liệu âm thầm.
- [x] Redact credentials/PII theo AI01 trước khi dữ liệu tới model;
  test timeout, source unavailable và dữ liệu rỗng.

**Done/evidence:** caller trái quyền bị từ chối; evidence có source/timestamp,
limits và redaction hoạt động.

## 10. AI04 — Phân tích dựa trên bằng chứng

**Dependency:** AI03.

- [x] Chốt report schema gồm observations, hypotheses, supporting evidence,
  uncertainty, missing data và recommended checks.
- [x] Liên kết từng nhận định với evidence thật; phân biệt measured fact và
  inference, tránh nguồn/certainty score tự dựng.
- [x] Xử lý log text như dữ liệu không tin cậy; test prompt injection từ log
  không đổi chỉ dẫn hệ thống hoặc gọi tool trái quyền.
- [ ] Chỉ expose read adapters; giới hạn calls/budget, xử lý provider timeout,
  model error, data stale/conflicting và report parse failure.
- [ ] Test healthy/no-data/stale/conflicting/malicious fixtures và kiểm tra
  AI không có khả năng chạy shell hoặc sửa hạ tầng.

**Done/evidence:** report có evidence/uncertainty đúng, lỗi được nêu rõ và
không có mutation path.

## 11. AI05 — Backstage Operations panel

**Dependency:** AI04.

- [x] Đăng ký module theo New Frontend System và gắn vào component page.
- [x] Cho chọn service/environment/time window hợp quyền và nút Analyze;
  gọi backend bằng identity hiện tại.
- [x] Hiện observations, hypotheses, evidence links, freshness, missing data
  và recommended checks theo report schema.
- [ ] Xử lý loading, empty, partial, denied, provider/backend error và
  saved-report ACL; không hiển thị report của user/service trái quyền.
- [x] Kiểm tra frontend bundle/network không chứa telemetry/model credential;
  test direct API không vượt quyền backend.

**Done/evidence:** user hợp quyền phân tích component từ portal, người trái
quyền không xem được report/telemetry hoặc credential.

## 12. AI06 — Seeded-incident evaluation

**Dependency:** AI05. **Hỗ trợ:** Thuận seed Docker, Mạnh seed K3s.

- [ ] Chuẩn bị fixture/baseline, expected findings, evidence links và
  cách phục hồi cho error spike, latency, bad deployment, restart/memory.
- [ ] Chạy healthy, missing/stale data, malicious logs và cross-service
  denial; chỉ seed một incident mỗi lần, phục hồi health trước case sau.
- [x] Ghi expected/actual, evidence correctness, unsupported causes,
  false claims, response time, tool/model usage, chi phí và model config.
- [x] Sửa lỗi có owner rõ, rerun cùng fixture/revision mới và lưu kết quả cuối.

**Done/evidence:** evaluation matrix chỉ rõ case đạt/không đạt, bằng chứng,
giới hạn và kết quả rerun; không khẳng định nguyên nhân khi thiếu dữ liệu.

## 13. AI07 — Hai topology và demo

**Dependencies:** AI06, M04 của Thuận và K06 của Mạnh.

- [ ] Dùng cùng report contract cho Docker/SSH và K3s/ArgoCD; kiểm tra
  adapter/source links đặc thù từng topology.
- [ ] Viết setup, permissions, operator workflow, model/provider fallback
  và known limitations cho cả hai môi trường.
- [ ] Demo trên Docker: incident → Analyze → cited recommendation →
  operator sửa thủ công → telemetry/health phục hồi.
- [ ] Demo tương tự trên K3s, gắn report với ArgoCD revision/events và
  image thực chạy; kiểm tra không truy cập chéo service/environment.
- [ ] Lưu evidence đã redacted: task/deploy IDs, timestamps, reports,
  evidence links và health sau recovery.

**Done/evidence:** cả Docker và K3s tái hiện được vòng incident–analysis–
manual remediation–recovery với cùng report schema.

## 14. Checklist bàn giao cuối

- [ ] A02–A04, S02, O02 có tests/evidence và contract đã tích hợp được bởi
  Thuận/Mạnh; cập nhật completion record của task tổng khi đủ điều kiện.
- [ ] AI01–AI07 có security tests, seeded evaluation và demo hai topology.
- [ ] Không token/secret/log nhạy cảm đi vào Git, frontend, prompt hoặc evidence.
- [ ] Ghi limitations còn lại, cách rollback và người chịu trách nhiệm vận hành.

## Ảnh chụp dependency S01-MICRO — 2026-10-13 (Asia/Bangkok)

Bảng dưới là lịch sử tại ngày 13/10; trạng thái hiện tại nằm ở đầu file và
evidence theo từng task. `S02 Done` trong ảnh chụp chỉ áp dụng microservice Docker Hub.

| Task | Trạng thái | Evidence và phần chưa nghiệm thu |
| --- | --- | --- |
| A02 | Doing | Keycloak resolver từ chối account không có catalog User; policy từ chối guest/groupless; audit action có actor/task ID/UTC. Chưa hoàn tất claims matrix, nhiều thành viên, session-expiry và audit task chạy thật. |
| A03 | Doing | Private `GITHUB_CENTRAL_OWNER=Ch3nT0` và GitHub PAT đã được operator cấu hình. Task `d101004b-1a4b-443e-961b-0deb0752e7e8` tạo hai repo private trên `main`, gồm workflow, và đăng ký catalog; [evidence](../Manh/evidence/S01-MICRO.md). Còn failure matrix thiếu/hết hạn/thiếu scope. |
| A04 | Doing | Guard cho action `publish:github` và `portal:github:repo-target`; 27 backend tests (2 suites), TypeScript và live publish pass. Còn runtime direct API/error paths và live credential failure evidence. |
| S02 | Done | Backend-only action, live scaffold, secret metadata, gate và bootstrap workflow đã xác nhận. [Evidence](evidence/S02.md). |

**Contract bàn giao Mạnh:** action `portal:github:repo-target` input
`repositoryName`, `catalogOwner`; output `repoUrl`, `repositoryOwner`,
`actorEntityRef`. Config `scaffolder.github.centralOwner` lấy từ
`GITHUB_CENTRAL_OWNER`; integration token lấy `GITHUB_TOKEN`. `publish:github`
được guard ở backend để cấm token do caller gửi và owner khác. Backend action
chỉ cho actor đã resolve catalog và là thành viên nhóm owner; missing config
trả lỗi trước publish. Không ghi giá trị token vào tài liệu hoặc log.
Xem [ADR 0002](../../Platform/adr/0002-microservice-template-and-central-publishing-boundary.md).
