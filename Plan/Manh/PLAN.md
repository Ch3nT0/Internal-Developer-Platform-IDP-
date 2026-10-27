# Kế hoạch công việc chi tiết — Mạnh

**Trạng thái hiện tại 2026-10-27:** [Bàn giao và việc còn lại](REMAINING_WORK.md).
Các mốc ngày cũ bên dưới là evidence lịch sử.

Tài liệu triển khai từ [README.md](README.md) hiện tại và
[đầu vào môi trường](../LOCAL_SETUP.md). Mạnh sở hữu **trọn template
Microservice**: `S01-MICRO`, `S03-MICRO`, `K01–K06`, `O01-MICRO`,
`O03-MICRO`, `O04-MICRO`. Không sửa template Monolithic của Thuận và không
tạo dependency vào các task Monolithic. Phần AI Ops là hỗ trợ Thực. Các checkbox
là việc cần làm, chưa phải xác nhận triển khai thành công. Các task chung trong
[TASKS.md](../TASKS.md) còn mô tả phạm vi hai blueprint; khi làm phần của Mạnh,
áp dụng phạm vi Microservice theo README của Mạnh.

Thiết kế đích mới là **một app repo cho mỗi app, một GitOps repo chung cho mọi
app, nhiều service trong một app/namespace**; xem
[kế hoạch shared GitOps](MICROSERVICE_RUNTIME_CICD_PLAN.md) và [ADR 0004](../../Platform/adr/0004-shared-gitops-multiservice-apps.md).
S01/K01 đã nghiệm thu dưới mô hình hai repo/một service là baseline lịch sử.
K01B đã render/validate local, K02 đã ghi shared repo thật, K03/K04 đã nghiệm
thu image CI và GitOps update. K05 đã nghiệm thu trên K3s/Argo CD; K06 còn mở.

## 1. Thứ tự thực hiện và cách theo dõi

| Thứ tự | Công việc | Điều kiện bắt đầu triển khai đầy đủ | Kết quả cần bàn giao |
| --- | --- | --- | --- |
| 1 | S01-MICRO, đầu vào và chuẩn bị hạ tầng | A03 của Thực cho S01; thông tin server cho khảo sát | Template đăng ký được, inventory và phương án phục hồi |
| 2 | K01B: ghép nhiều service vào một app, dùng GitOps repo chung | K01 baseline | App repo đa service, manifests dưới `apps/<app>` |
| 3 | S03-MICRO | S01-MICRO và S02 của Thực | Retry/recovery contract được kiểm thử |
| 4 | K02 và K03 | K02 repo/path đã đạt; K03 cần K01B/S02 | Một app repo, shared GitOps path và image cho từng service |
| 5 | K04 và K05 | K04 cần K02/K03; K05 cần K02 và đầu vào hạ tầng | CI cập nhật GitOps, cluster/ArgoCD sẵn sàng |
| 6 | K06 | K04 và K05 đạt | E2E code → deployment và rollback chạy thật |
| 7 | O01-MICRO | K06 | Owner, repo, CI, deployment hiện trong portal |
| 8 | O03-MICRO | K06 và O02 của Thực | Failure matrix Microservice, kết quả rerun |
| 9 | O04-MICRO | O03-MICRO | Runbook và demo Microservice được người khác chạy lại |
| Xuyên suốt | Hỗ trợ AI Ops | Theo schema/data policy Thực bàn giao | Telemetry, fixtures và evidence để Thực làm report |

- Khi dependency chưa sẵn sàng, có thể soạn skeleton, workflow dùng placeholder,
  test matrix và runbook; chưa đánh dấu task Done.
- Với mỗi task, ghi trạng thái `Todo / Doing / Blocked / Done`, người phụ trách,
  dependency còn thiếu, đường dẫn thay đổi và đường dẫn evidence.
- Khi bị block, ghi rõ đầu vào cần Thực bàn giao và việc nào còn làm độc lập được.
- Không đặt ngày hoàn thành cố định trước khi chốt đầu vào và khả năng server.
- Chỉ đánh dấu Done khi acceptance criteria đạt và có bằng chứng chạy thật.

## 2. Chuẩn bị và S01-MICRO

### 2.1. Nhận đầu vào từ Thực

- [x] Nhận A03 từ Thực: fixed central owner, GitHub integration credential,
  quyền publish workflow files và action schemas thực tế.
- [ ] Nhận A04 từ Thực: central owner, authorization backend và cơ chế từ chối
  request sửa owner hoặc bỏ qua UI.
- [ ] Nhận S02 từ Thực: action ID/schema, tên Actions secrets, cách provision,
  permission requirements và mẫu dùng placeholder.
- [ ] Chốt primary branch, visibility của app repo/shared GitOps repo/image, quy tắc đặt tên,
  Docker Hub namespace và image repository.
- [ ] Chốt cách cấp credential ghi GitOps riêng cho CI và credential đọc repo
  riêng cho ArgoCD; ghi tên secret và scope, không ghi giá trị.
- [x] Kiểm tra version/action schema cài thực tế trước khi viết cấu hình chạy.

### 2.2. S01-MICRO — Cấu trúc template Microservice

**Dependency:** A03 của Thực. **Mở khóa:** K01 và S03-MICRO.

- [x] S01.1: Tạo template root Microservice riêng và hai source roots `app`,
  `gitops`; ghi rõ file nào sinh vào repo nào.
- [x] S01.2: Khai báo parameters cho tên ứng dụng, owner entity, image,
  namespace và các giá trị môi trường cần thiết; ràng buộc format và giá trị hợp lệ.
- [x] S01.3: Lấy central GitHub owner từ backend config của Thực; không cho
  người dùng nhập hoặc sửa owner xuất bản trong wizard/task request.
- [x] S01.4: Khai báo ownership/catalog metadata và output links cho đúng
  hai repository, CI và deployment theo dữ liệu có sẵn.
- [x] S01.5: Register template vào catalog; validate descriptor và mở wizard
  bằng bộ dữ liệu mẫu, kể cả trường hợp input không hợp lệ.
- [x] S01.6: Render thử hai roots, đối chiếu file lists để không lẫn source,
  manifests, workflow hoặc secret giữa hai repo.

**Done khi:** template Microservice discoverable, descriptor/wizard hợp lệ,
owner đúng và hai roots render riêng. Lưu validation output, ảnh hoặc kết quả
wizard và file lists đã sinh.

### 2.3. Khảo sát server và thiết kế hạ tầng

- [x] Ghi CPU, RAM, dung lượng/khả dụng disk và hệ điều hành server.
- [x] Liệt kê workload Docker hiện tại, ports, networks, volumes và proxy routes.
- [x] Kiểm tra đường ra GitHub/Docker Hub và đường truy cập quản trị dự kiến.
- [ ] Chọn namespace, ingress/service exposure, hostname, storage class và
  resource requests/limits phù hợp dung lượng còn lại.
- [x] Đối chiếu port/CIDR/ingress với monolithic Docker; theo LOCAL_SETUP,
  dành public 80/443 cho host proxy, không mặc định để K3s chiếm các cổng đó.
- [ ] Chốt quota, dữ liệu cần persist, nơi lưu kubeconfig và secret provisioning.
- [x] Viết trước cách backup, rollback cấu hình và uninstall; chỉ rõ resource
  nào thuộc K3s/ArgoCD, resource nào đang dùng bởi Docker và phải giữ lại.

**Đầu ra:** inventory server, bảng cấu hình đã chốt và runbook cài/phục hồi.
Đây là bước chuẩn bị, không thay thế acceptance criteria của K05.

## 3. K01 — App và GitOps skeletons

**Dependency:** S01-MICRO của Mạnh. **Mở khóa:** K02, K03.

### Việc cần làm

- [x] K01.1: Chốt cấu trúc hai workspace roots theo S01-MICRO; lập danh sách file
  được phép đi vào từng repository; app root chỉ chứa runtime được chọn trong
  enum Node.js/Python/Java.
- [x] K01.2: Tạo service mẫu có health endpoint và cách chạy/test local;
  chốt app port và endpoint dùng cho probes.
- [x] K01.3: Viết Dockerfile, `.dockerignore`, CI skeleton và catalog metadata
  cần thiết cho app repo; tránh đưa manifest GitOps vào app root.
- [x] K01.4: Tạo Deployment, Service và cấu hình môi trường trong GitOps root;
  không đưa source ứng dụng, workflow build hoặc credentials vào root này.
- [x] K01.5: Đồng bộ namespace, selectors/labels, container port và Service
  targetPort; thêm readiness/liveness probes và resource requests/limits.
- [x] K01.6: Chọn một cơ chế cập nhật image phù hợp manifest thực tế, ví dụ
  một field image trong Deployment hoặc một khai báo image của Kustomize.
  Ghi chính xác file/field được cập nhật; không trộn nhiều cơ chế.
- [x] K01.7: Chốt tag theo source SHA, không tái sử dụng tag; K03 ghi digest
  thực sau push. Chốt trình tự bootstrap: thay image placeholder bằng image
  hợp lệ trước khi K05 bật Argo CD Application.
- [x] K01.8: Render skeleton bằng bộ parameter mẫu, build/run container,
  kiểm tra health và validate manifests bằng công cụ phù hợp cấu trúc đã chọn.
- [x] K01.9: So sánh file list của hai roots; kiểm tra placeholder còn sót,
  sai owner và file/secret lọt sang repo không đúng.

**Done khi:** hai roots tách biệt đúng mục đích, manifests validate và container
mẫu chạy được. Lưu file lists, kết quả render/build/health/validation đã che secret.

### K01B — Mở rộng baseline sang app nhiều service và shared GitOps

**Đây là task mới do kiến trúc đổi sau K01; không được suy ra Done từ evidence K01.**

- [x] Wizard nhận danh sách service không rỗng, mỗi service có tên duy nhất và
  runtime Node.js/Python/Java; backend chặn input/path không hợp lệ.
- [x] Render một app repo với `services/<service>/` cho từng lựa chọn, không
  lẫn source giữa services hoặc tạo thêm app repo.
- [x] Render các Deployment/Service của app vào `apps/<app>/services/<service>/`
  của **một shared GitOps repo**, cùng namespace `demo-<app>`.
- [x] Build/test/health cho ít nhất hai service khác runtime trong một app;
  validate kustomize/manifests và file lists cho hai app khác nhau.
- [x] Ghi bootstrap contract để Argo Application chỉ bật sau khi mọi image ban
  đầu có thật. Lưu [evidence K01B](evidence/K01B.md) và đường dẫn shared repo/path.

## 4. S03-MICRO — Retry và partial failure với shared GitOps

**Dependencies:** K01B và S02 của Thực. **Mở khóa:** K02.

- [x] Liệt kê trạng thái: chưa có app repo/path, app repo đã tạo nhưng path
  chưa reserve, path đã reserve nhưng secrets/CI/Application chưa xong.
- [x] Phân biệt app repo hoặc `apps/<app>` đã thuộc task này với collision của
  app khác; không ghi đè hoặc xóa tài nguyên tự động.
- [x] Retry idempotent từng bước, báo app repo URL, shared GitOps repo/path,
  task ID, bước lỗi và hành động operator cần làm.
- [x] Xử lý secret provisioning, catalog registration, initial image build và
  Argo Application lỗi; test failure matrix và ghi trạng thái trước/sau retry.

**Done khi:** partial failure rõ tài nguyên đã tạo, retry không duplicate hoặc
mất dữ liệu của app khác; evidence có controlled failures và recovery.

## 5. K02 — Một app repo và path trong GitOps repo chung

**Dependencies đã dùng:** K01B và phần backend owner enforcement của A04.
S02 và phần S03 liên quan secret/CI/Argo còn mở trước K03–K06; không nằm trong
nghiệm thu repo/path của K02.

- [x] Backend cố định central GitHub owner và shared GitOps repo; wizard/task
  không chọn repo/path tùy ý. Chốt tên `<app>` và `apps/<app>` deterministically.
- [x] Tạo đúng **một** app repo private dưới central owner; không gọi
  `publish:github` cho một GitOps repo mới mỗi app.
- [x] Reserve/ghi chỉ `apps/<app>` trong GitOps repo chung bằng central updater;
  kiểm tra path collision và quyền thay đổi ngoài app path.
- [x] Trả app repo URL, shared GitOps repo URL/path, catalog owner và trạng thái
  từng bước. Test app repo tồn tại, path trùng, ghi path lỗi và retry.

**Done:** app mới có một repo code, một path riêng trong repo GitOps chung,
không ảnh hưởng app khác. Xem [evidence K02](evidence/K02.md) gồm task ID, repo
URL, GitOps commit/path và failure/retry state.

## 6. K03 — Docker Hub image CI cho từng service

**Dependencies:** K01B và S02 của Thực.

- [x] Cấp Actions secrets sau khi app repo tồn tại và trước khi bật CI đầu tiên;
  workflow tự chạy khi push `main`, `workflow_dispatch` cho bootstrap.
- [x] Test/build từng service thay đổi; lần đầu build mọi service. Build/test
  lỗi không push image hoặc đề nghị update GitOps cho service lỗi.
- [x] Push từng image dưới Docker Hub account chung theo
  `<account>/<app>-<service>:<source SHA>`, ghi digest thực; không dùng `latest`.
- [x] Giới hạn workflow permissions, token Docker Hub scope, concurrency; test
  credential sai, service build lỗi và kiểm tra log không lộ secret.

**Done khi:** push `main` sinh image/tag/digest đúng cho từng service; evidence
có workflow run, source SHA và Docker Hub results.

## 7. K04 — Cập nhật repo GitOps chung theo đúng app/service

**Dependencies:** K02 và K03.

- [x] Central updater giữ GitOps write credential ở backend; app workflow
  không nhận token có thể sửa toàn bộ shared repo.
- [x] Xác thực GitHub Actions OIDC: issuer/signature/audience, repository ID,
  `main` ref và run/source SHA; map repo ID → app → service được phép.
- [x] Chỉ đổi image field trong
  `apps/<app>/services/<service>/deployment.yaml`; chặn path traversal,
  diff ngoài phạm vi và image không thuộc Docker Hub account chung.
- [x] Đối chiếu branch protection; tạo commit/PR theo policy, retry bounded
  trên HEAD mới nhất, không force-push hoặc làm mất cấu hình của app khác.
- [x] Chặn run cũ ghi đè image mới; test hai service/app update gần nhau,
  credential hết quyền, conflict và rollback một service.

**Done khi:** image của đúng service đổi trong shared repo; file khác giữ nguyên,
CI không có token ghi repo chung và không có workflow loop.

## 8. K05 — Dùng K3s và Argo CD hiện có

**Dependencies:** K02, K03/K04 bootstrap image và đầu vào hạ tầng.

- [x] Xác minh K3s node, Argo CD pods, network/ports/storage/resources hiện có;
  không cài lại cluster/Argo CD.
- [x] Tạo namespace `demo-<app>`, quota/resource policy; cấp imagePullSecret
  riêng nếu Docker Hub image private.
- [x] Cấp **một repo-read credential** cho Argo CD đọc shared GitOps repo;
  giới hạn AppProject theo repo, namespace và resource kinds; backend kiểm tra
  riêng GitOps path `apps/<app>`.
- [x] Tạo AppProject và role đọc riêng cho mỗi app, map Keycloak creator/admin;
  không để default Argo CD RBAC cho user thấy app khác. Đối chiếu
  [kế hoạch phân quyền tool](../Thuc/KEYCLOAK_TOOL_RBAC_PLAN.md).
- [x] Tạo **một Application cho mỗi app**, trỏ shared repo `main` và
  `apps/<app>`, destination `demo-<app>`; chỉ tạo sau khi mọi image ban đầu có
  thật. Bật automated sync/self-heal; prune theo ownership policy.
- [x] Kiểm tra sync/health và từng Deployment/Service trong namespace app;
  đo lại Docker workloads và không làm xung đột public 80/443.

**Done khi:** Argo CD hiện có đọc repo chung, Application app tự sync và mọi
service healthy. Evidence gồm Application spec/status, revisions, pods/health.

## 9. K06 — GitOps end-to-end và rollback nhiều service

**Dependencies:** K04 và K05. **Mở khóa:** O01, O03 và AI07.

- [x] Tạo ít nhất hai app, trong đó một app có hai service khác runtime; xác
  nhận một app repo mỗi app, một shared GitOps repo và namespace riêng mỗi app.
- [x] Push code `main` của một service: trace run → source SHA → Docker Hub
  digest → GitOps commit/PR → Argo sync → pod image và `/health`.
- [x] Rollback riêng image service đó trong GitOps; service còn lại và app
  khác giữ nguyên workload image, pod-template revision/generation và health. Với
  mọi Application cùng theo dõi shared-repo `main`, Argo source revision toàn
  cục được phép tiến lên dù path của app khác không đổi.
- [x] Register catalog component/owner và links app repo, shared GitOps path,
  CI run và Argo Application; lưu timestamps/diff đã che secret.

**Done khi:** code push tới deployment khỏe tự động; rollback đúng service và
không ảnh hưởng service/app khác.

## 10. O01-MICRO — Hiển thị Microservice trên portal

**Dependency:** K06.

- [x] O01.1: Kiểm tra component có đúng owner và links đến app repo,
  path trong shared GitOps repo, CI run/workflow và ArgoCD/Kubernetes deployment.
- [x] O01.2: Cấu hình phần hiển thị links/status theo plugin/module hiện có;
  đối chiếu URLs với resource thực từ K06, không dùng URL giả trong bản bàn giao.
- [x] O01.3: Kiểm thử component bình thường, trạng thái chưa có dữ liệu,
  API lỗi và user không được phép xem status nhạy cảm.
- [x] O01.4: Kiểm tra URL, tooltip, error message không chứa credential;
  ghi cách tìm build/deployment lỗi từ trang component.

**Done khi:** developer tìm được owner, app repo, shared GitOps path, CI và trạng thái deployment
của Microservice từ component page; empty/error/unauthorized states rõ ràng.

**Trạng thái 2026-10-19:** Doing. Frontend và backend đã kết nối K3s qua
ServiceAccount chỉ đọc giới hạn vào namespace app; request thử trong container
đọc Pod app được, đọc Secret và namespace Argo CD bị 403. Renderer sinh bốn
link cùng namespace/selector cho app mới. Component `k05-rbac-1019a` đã đăng ký
live với owner/repo/GitOps/CI/Kubernetes metadata, CI cụ thể thành công và Argo
`Synced Healthy`; audit phát hiện link Argo fallback. Compose đã truyền URL
public đúng, còn descriptor PR 1 cần review độc lập trước merge/refresh catalog.
UI OIDC thật xác nhận creator A và admin đọc Component/Kubernetes, user B nhận
404 không lộ project, trạng thái không có resource hiển thị rõ, và lỗi backend
HTTP 503 hiển thị hướng dẫn retry đã làm sạch nội dung upstream. Audit cũng
phát hiện một lần recreate thiếu Kubernetes Compose override; runbook đã ghi
cách phục hồi và request hiện trở lại 200. O01.3/O01.4 đã đạt; O01.1/O01.2 và
O01-MICRO còn mở vì link Argo đúng đang chờ review độc lập. Component cũ
`k02micro-1013a` thiếu namespace/selector nay hiển thị trạng thái chưa cấu
hình thay vì phát sinh 403 do truy vấn toàn cụm; kiểm thử Keycloak live đã đạt.
Xem
[evidence O01-MICRO](evidence/O01-MICRO.md).

**Đối chiếu 2026-10-20:** Ba PR descriptor vẫn mở, mergeable nhưng bị chặn vì
chưa có review; mỗi nhánh `main` vẫn yêu cầu một approval, áp dụng protection
cho admin và cấm force-push. Diff chỉ chạm `catalog-info.yaml`. Database catalog
live xác nhận đúng component, owner, repo, GitOps và CI links; hai component K06
cũ vẫn thiếu namespace/selector/Argo link, còn `k05-rbac-1019a` vẫn giữ Argo
fallback dù runtime đã nhận public URL đúng. Không có merge để refresh. Vì vậy
K06 catalog, O01.1 và O01.2 tiếp tục mở cho đến khi có review độc lập, merge và
đối chiếu catalog sau refresh; O01.3/O01.4 vẫn đạt.

**Đối chiếu 2026-10-21:** GitHub API xác nhận cả ba PR descriptor vẫn `open`,
unmerged, `blocked`, 0 review/approval và head SHA không đổi. Vì vậy K06/O01
vẫn chờ reviewer độc lập; không hạ branch protection để làm demo O04.5.

## 11. O03-MICRO — E2E và failure paths Microservice

**Dependencies:** K06 và O02 của Thực; không chờ M04 của Thuận.
**Mở khóa:** O04-MICRO.

### Chuẩn bị và chạy test

- [x] O03.1: Nhận production auth/config từ Thực và baseline Microservice;
  xác nhận luồng Microservice healthy trước khi inject lỗi. Bàn giao áp dụng
  cho Backstage/Argo; O02 native-tool ACL vẫn mở.
- [x] O03.2: Chuẩn bị tài khoản được phép/không được phép, repo names dành
  cho test, fixtures lỗi, checkpoint và cách phục hồi từng case.
- [ ] O03.3: Chạy từng case trong bảng dưới trên môi trường test phù hợp;
  chỉ inject một lỗi mỗi lần để xác định nguyên nhân và khôi phục baseline.
- [x] O03.4: Ghi expected/actual, pass/fail, evidence, remediation và owner sửa.
- [ ] O03.5: Gửi lỗi đúng owner; sau khi sửa, rerun case và ghi revision mới.
- [x] O03.6: Scan task logs, CI logs và cả generated repositories để tìm
  token, private key, secret values; gồm file cấu hình và lịch sử commit liên quan.
  Kết quả scan chỉ ghi vị trí/loại phát hiện, không đưa giá trị secret vào report.
- [x] O03.7: Tổng hợp lỗi còn mở và ảnh hưởng; chỉ đóng O03-MICRO khi đạt acceptance
  criteria, không dùng một lần chạy happy path thay cho failure matrix.

### Failure matrix tối thiểu

| Case | Kết quả mong đợi | Owner phối hợp |
| --- | --- | --- |
| Authorized user | Scaffold một app repo, reserve shared GitOps path, build nhiều service và deploy healthy | Mạnh |
| Unauthorized user | Backend từ chối, không tạo repo/deployment | Thực |
| Wrong owner / request bỏ qua UI | Owner khác bị từ chối; không publish ngoài central account | Thực |
| Expired central credential | Lỗi rõ ràng, không lộ secret; báo resource nếu có partial success | Thực |
| App repo hoặc `apps/<app>` đã tồn tại | Theo S03-MICRO; không ghi đè/xóa resource hiện hữu | Mạnh |
| Reserve shared GitOps path thất bại và retry | Báo app repo đã tạo; retry không duplicate hoặc mất resource | Mạnh |
| Secret API failure | Báo bước provision lỗi và recovery; không báo hoàn tất sai | Thực |
| Catalog registration failure | Báo app repo/shared path đã tạo và cách đăng ký lại entity | Mạnh |
| Build failure | Không triển khai image lỗi; phiên bản khỏe vẫn phục vụ | Mạnh |
| GitOps conflict / update gần nhau | Retry hữu hạn, giữ thay đổi ngoài image, không force-push | Mạnh |
| Private-image pull failure | Có events/diagnostics; sửa pull access rồi rollout healthy | Mạnh / Thực |
| ArgoCD sync failure | Lỗi gắn revision/resource, recovery hoặc rollback xác minh được | Mạnh |
| Credential leakage scan | Không có credential trong logs/generated repos | Owner nguồn phát sinh |

**Mẫu ghi mỗi case:** `case ID; fixture; baseline revision;
expected; actual; pass/fail; evidence path/URL; remediation; người sửa;
revision sửa; rerun result; timestamps`.

**Done khi:** Microservice có evidence happy path và failure paths,
case lỗi đã được rerun sau sửa, logs/generated files không chứa credentials.
Bàn giao matrix và diagnostics cho O04-MICRO.

**Trạng thái 2026-10-21:** Doing. Hai Application mẫu đã được gỡ khỏi K3s ngày
2026-10-17; failure/recovery của chúng là bằng chứng lịch sử. Baseline hiện tại
`k05-rbac-1019a` được xác nhận read-only là `Synced Healthy`, API 1/1. Tám suite
failure contract đạt 89/89 test; scan value-free đạt 0 high-confidence hit trên
76 blob lịch sử repo, 14 file CI log, 304 task event/tám task và runtime logs.
O03.2 đạt vì fixture/tài khoản/checkpoint đã có. Ngày 2026-10-20, O03.6 đạt:
so khớp exact-value 13 credential với toàn bộ 23 commit/76 blob, log của 13
CI run, 304 task event/tám task, log 15 container và 229 file workspace;
không có match hoặc nguồn đọc lỗi. O03-11 cũng đạt live: image private bị
`ErrImagePull` khi thiếu quyền, sau đó Pod Ready với pull secret chỉ trong
namespace thử nghiệm; fixture đã được xóa và app hiện hữu vẫn khỏe. O02
production auth và K06 descriptor PR 1 vẫn mở. Hai API GitHub read-only đã
trả 401 với credential giả; regression test xác nhận lỗi được ẩn và dừng trước
khi reserve project, ghi secret hoặc bật CI (2 suite, 44/44 test). Ca task với
credential hết hạn/scope giới hạn và secret API recovery vẫn mở. Test direct
API với hai user thường đạt: A đọc Catalog/Kubernetes 200/200, B bị chặn
404/400. Direct scaffolder task `330fed2f-1164-4695-ab4f-1e3ac8807c11`
với owner ngoài membership bị từ chối ngay tại `app-target`; mọi bước ghi tiếp
theo bị skip, GitHub lookup trước/sau đều 404 và registry không có project row.
User B sau đó thử sửa trực tiếp app của A qua task
`a566822f-dd0e-4b7e-85d3-46497ca4f878`; backend từ chối tại `app-target`, mọi
bước mutation sau bị skip, app repo HEAD, file/type/SHA của GitOps path và hai
registry view giữ nguyên. Ca này đạt 1/1 trong 19.3 giây, retry tắt và timeout
ngoài 120 giây; app vẫn health 200, Deployment 1/1. Không có repo/path/secret,
catalog entity hoặc registry row mới để cleanup. Token GitHub giới hạn độc lập
đã qua ca action-level Secrets HTTP 403 bằng cùng một token (không ghi secret
hoặc bật CI); full Scaffolder task/recovery O03-07 và token thật sự hết hạn
O03-04 vẫn mở. Thực đã bàn giao baseline auth/config cho phạm vi Backstage và
Argo; lần kiểm tra 21/10 xác nhận app mẫu `Synced Healthy`, Deployment 1/1,
portal/API HTTP 200, nên O03.1 đã đạt. O02 native-tool ACL còn chờ, vì vậy
O03.3/O03.5 và tiêu chí Done chưa được đánh dấu.
Rerun 21/10 sửa đường dẫn fixture của test O03-07 để bài test opt-in thật sự
chạy từ workspace: live 1/1 và unit 18/18 pass. Scan bổ sung token giới hạn
trong 235 file source, Scaffolder event/safe fields và log 15 container đều
0 match. Chủ repo xác nhận chưa có PAT hết hạn; kho task hiện không có checkpoint
Secrets để thử full-task retry. Hai ca O03-04/O03-07 vẫn chưa đủ nghiệm thu.
Xem [evidence O03-MICRO](evidence/O03-MICRO.md).

Ngày 26/10, O03-07 có thêm integration dùng đúng installed
`DatabaseTaskStore` + `TaskManager` + `NunjucksWorkflowRunner` với SQLite và
workspace tạm. Task fail tại Secrets sau `publish-app`/`reserve-gitops-path`;
retry thật từ DB skip hai step completed, giữ outputs, rerun Secrets và chạy
Catalog, không duplicate synthetic repo/path. Test 1/1 pass. Đây khép local
runner checkpoint proof nhưng external actions vẫn là fixture; full live
Scaffolder task trên disposable resources/credential vẫn mở và O03-07 chưa
được coi là pass live.

**Review E2E 2026-10-23:** Bộ browser O03 3/3, backend Microservice 38/38 và
UI Kubernetes 5/5 pass sau khi khôi phục Compose observer override. App live
`k05-rbac-1019a` vẫn Synced/Healthy, Deployment/Pod 1/1 và API public health
200. Catalog còn link Argo placeholder vì descriptor PR #1 chờ review; không
đánh dấu K06/O01/O03 Done. Xem
[báo cáo E2E](evidence/MICRO_E2E_REVIEW_2026-10-23.md).

## 12. O04-MICRO — Runbook và demo

**Dependency:** O03-MICRO.

**Trạng thái 2026-10-19:** Doing. Runbook operator đã được kiểm tra lại
tại [microservice-gitops-operations.md](../../Platform/k3s/runbooks/microservice-gitops-operations.md)
và [evidence O04-MICRO](evidence/O04-MICRO.md). O04.1–O04.4 đã đủ nội dung và
được kiểm tra bằng validator/test/read-only live commands; lệnh thay đổi hoặc
phá hủy được ghi rõ chưa chạy. Một operator khác đã chạy lại các bước
read-only, ghi nhận vướng mắc về quyền đọc GitHub và sửa phần trace digest.
O04.6 vẫn mở cho tới khi operator lặp lại cả luồng wizard/demo và recovery
trên môi trường phù hợp. O04 còn chờ O03-MICRO, demo code-change/rollback mới
và production restore acceptance.

- [x] O04.1: Viết setup Microservice: đầu vào, credentials theo tên/scope,
  template registration, cách dùng wizard và kiểm tra app repo/shared GitOps path.
- [x] O04.2: Viết recovery cho tên repo/path trùng, partial failure,
  retry, secret provisioning và catalog registration failure.
- [x] O04.3: Viết diagnostics CI/Docker Hub/GitOps/K3s/ArgoCD, cách đối chiếu
  SHA → image digest → GitOps revision → pod image đang chạy.
- [x] O04.4: Viết backup/restore, rollback/uninstall K3s/ArgoCD và giới hạn
  còn biết; không ghi secret values hay kubeconfig vào runbook.
- [x] O04.5: Demo một code change mới đi từ CI đến ArgoCD sync/healthy;
  thực hiện GitOps revert và kiểm tra rollback healthy.
- [ ] O04.6: Nhờ người khác chạy lại hướng dẫn Microservice trên môi trường
  phù hợp, ghi chỗ vướng và sửa runbook trước bàn giao.

**Done khi:** người khác có thể theo runbook để dùng template, xem deployment,
xử lý lỗi phổ biến và lặp lại demo Microservice.

**Restore drill cô lập 2026-10-26:** Script mới dùng K3s `v1.37.1-k3s1`
disposable, dừng server trước khi archive toàn bộ server volume, restore sang
volume mới và xác nhận node Ready cùng namespace/ConfigMap UID/data giữ nguyên.
Fixture container/volume/archive đã cleanup. Drill thứ hai xác nhận local-path
PV thực nằm dưới `/var/lib/rancher/k3s/storage` trong server Docker volume,
restore metadata và PVC artifact riêng sang volumes mới, rồi kiểm tra
Deployment Ready và sentinel checksum qua hai Pod UID mới. Đây vẫn chỉ là
fixture cô lập: chưa có downtime live, encrypted retention, restore host khác,
Argo credential/bootstrap hay Secret recovery. Một drill thứ ba dùng Argo CD
`v3.5.4` thật và repo fixture authenticated: Application sync `Synced Healthy`,
repository Secret synthetic được backup mode `0600`, xóa, restore với data
checksum giữ nguyên và hard refresh vẫn healthy trong AppProject giới hạn đúng
repo/namespace/resource. Fixture này build hai OCI image có version bake-in,
import vào containerd cô lập, commit đổi target từ digest v1 sang digest v2,
kiểm tra runtime imageID + HTTP, rồi Git revert về digest/imageID v1. Sibling/
app khác giữ nguyên Deployment UID/generation/image/availability, Ready Pod UID
và HTTP health/version. Đây không chứng minh registry push/pull, GitHub Actions,
DockerHub hay protected review/deploy key production. Vì vậy O04 tổng, live
O04.5/O04.6 và production disaster-recovery gate vẫn mở.

## 13. Hỗ trợ AI Ops cho Thực

**Trạng thái 2026-10-20:** Trang Operations đã có live Deployment/Pod status,
restart count và log tail lấy trực tiếp từ Kubernetes API theo namespace/project;
creator/admin được phép, user ngoài project bị 403. Đây là quan sát hiện tại,
chưa phải pipeline telemetry lịch sử đầy đủ: Prometheus đã scrape kube-state
cho namespace `demo-*` và Grafana có dashboard workload; app template chưa phát
`/metrics`, kubelet usage chưa được scrape; Loki đã thu log mới từ app Pod qua
Alloy nhưng log cũ không được backfill. Xem
[evidence monitoring](evidence/APP_MONITORING.md). Các checkbox
collection/incident dưới đây giữ mở.

**Tiến độ 2026-10-21:** Skeleton Node.js/Python/Java đã có metrics HTTP riêng
cổng 9090, nhãn app/service/environment/version/status và Service annotations;
source SHA được đưa vào image lúc CI build. Test ba runtime, renderer, validator,
TypeScript và `promtool check metrics` đạt; xem
[evidence monitoring](evidence/APP_MONITORING.md).
Backend mới chưa deploy, Prometheus chưa discovery app động, app đang chạy chưa
dùng image mới và
monitoring isolation của O02 chưa chốt, nên chưa tick collection/incident.

**Tiến độ 2026-10-23:** Workload API đã bổ sung image/imageID, Deployment
generation/observedGeneration và thời điểm tạo/cập nhật/start để liên kết
restart/health với version và rollout. Test reader đạt 4/4. Thay đổi backend
chưa deploy vì image build hiện sẽ gom cả thay đổi Monolithic/AI chưa tách;
Argo revision vẫn thiếu do observer cố ý không có quyền đọc namespace `argocd`.
Vì vậy checkbox expose/correlation bên dưới vẫn mở.
Operations UI hiện cũng hiển thị image tag, runtime image ID, generation và
condition-update/start time; focused UI test đạt 1/1. UI/backend vẫn chờ một image build
cô lập trước khi nghiệm thu live.

**Tiến độ source 2026-10-25:** Đã bổ sung Prometheus app scrape qua K3s API
proxy từ target file được provision có kiểm soát. Chỉ namespace `demo-<app>` có
label khớp và Service có annotations/port/app label đúng template được nhận;
ServiceAccount chỉ `get services/proxy` trên chính tên Service đó, không có
discovery/Secret/`argocd`. Cấu hình giữ labels `namespace/app/service` khớp
AI03. Đây là kiểm chứng local, chưa apply/recreate hay xác nhận series live.
Fixture provisioner đã xác nhận filter/target URL/named port/labels và thu hồi
RBAC managed cũ. `promtool` 3.5 bắt được rồi đã sửa regex backreference không
hợp lệ; syntax-only và full config/rules check hiện đều đạt với fixture rỗng,
không dùng credential thật hay kết nối cluster.
CPU/memory còn mở: kube-state-metrics không có usage, cAdvisor hiện tại thuộc
Docker, còn scrape kubelet trực tiếp cần quyền `nodes/proxy` toàn node vượt
ranh giới project; cần chốt collector lọc namespace và policy trước runtime.

**Lifecycle source 2026-10-27:** Operator bootstrap có opt-in
`PROVISION_MICROSERVICE_METRICS=true` sau Argo Healthy/Deployment Available;
Backstage không nhận kubeconfig hay quyền discovery. Provisioner vẫn validate
contract và rebuild exact grants nên mỗi run thu hồi RBAC managed stale; lỗi
monitoring chỉ cảnh báo, không biến app healthy thành bootstrap failure. Đồng
thời file_sd đổi từ bind một file sang bind directory không-secret: probe Docker
đã chứng minh atomic `mv` trên file bind giữ inode cũ, còn directory bind thấy
file mới. Token/CA rotation vẫn cần recreate Prometheus. Service set thay đổi
sau bootstrap cần trusted operator rerun vì chưa có privileged controller an
toàn; không giao quyền global này cho app-scoped backend.

**Blocker matrix cập nhật 2026-10-26 (không recheck remote PR):**

| Phạm vi | Evidence hiện có | Điều chưa được phép giả định / blocker thật |
| --- | --- | --- |
| App metrics | Template, provisioner, Prometheus config và fixture PromQL đạt | App live vẫn là image/manifest cũ; cần reviewed rollout trước runtime acceptance |
| AI06 model | Một rerun local model riêng healthy/error/latency/missing đạt; schema output đã bounded | Failure latency cũ không giữ `done_reason`; chưa có reliability policy hay authenticated topology run |
| CPU/memory | Mapping contract và Kubernetes workload snapshot có source | Chưa có collector namespace-scoped; không cấp `nodes/proxy` rộng để lách policy |
| O04 delivery/recovery | Isolated SQLite, PVC, Argo Secret và image-digest rollback drills đạt | GitHub/DockerHub, protected review, credential store và production downtime cần credential/reviewer/change window |
| Remote review state | Chỉ giữ trạng thái evidence đã ghi trước đó | Không suy ra PR đã review/merge khi lượt này không gọi remote API |

**Bad rollout evidence 2026-10-27:** K3s cô lập dùng bad/good image digest thật
đã chứng minh production workload reader thu Deployment generation/image,
restartCount và Events đúng service/time window ở CrashLoop, rồi thấy recovery
Available với Pod mới/zero restart; sibling và namespace khác không đổi. Lỗi
reader bỏ mất terminated reason khi `status.reason` là chuỗi rỗng đã được sửa
và có regression. Đây không phải model diagnosis, deploy history bền vững,
Argo revision hay live K06; không tick AI06/AI07 hoặc live incident gate.

**Kiểm tra runtime độc lập 2026-10-25:** Inventory read-only xác nhận app demo
live vẫn dùng manifest/image cũ: namespace thiếu label `part-of`, Service không
có annotations/9090 và Deployment/endpoint chỉ có 8080. Vì vậy không provision
reader hoặc thay Prometheus live. Effective Compose base + AI Ops + metrics
override giữ nguyên image/command/TSDB/rules/network/port và chỉ đổi config,
thêm ba mount read-only. Fixture cô lập dùng đúng Node skeleton và Prometheus
3.5 đã chứng minh scrape cùng PromQL request > 0, error 5xx = 0, p95 có giá trị,
selector service thiếu trả empty vector; container/network/image fixture được
dọn sạch. Đây không phải nghiệm thu app K3s live hay ACL Grafana.

**Seeded fixture 2026-10-25:** Không thêm error/slow route vào template. Một
harness test-only dùng đúng labels/counter/histogram và Prometheus 3.5 thật đã
chạy tuần tự baseline → một 500 → một response 1s → recovery với cửa sổ tăng
tốc 6 giây. PromQL lần lượt xác nhận error `0 → >0 → 0`, p95
`0.00475s → 2.425s → 0.00475s`, và missing service là empty vector chứ không
phải healthy zero. Phép so freshness `>120s` chỉ được kiểm tra bằng evaluation
timestamp tương lai, không phải stale source thật. Fixture đã cleanup; không
gọi AI endpoint/model và không tick incident/collection tổng vì chưa chạy trên
app K3s/template thật với cửa sổ sản phẩm.

**Adapter source states 2026-10-25:** Fixture skeleton + Prometheus thật nay gọi
trực tiếp `TelemetryAdapters.collect`; focused test 1/1 xác nhận HTTP metrics
healthy/zero-error/p95 là `available`, còn restart/CPU/memory không có series là
`missing`. Suite controlled transport 4/4 dùng cùng adapter xác nhận zero khác
empty, sample timestamp cũ 121 giây thành `stale`, response lỗi thành
`unavailable`, và source treo bị abort sau 8 giây. Không sửa production adapter;
fixture transport không phải live HTTP/K3s, không gọi AI endpoint/model và không
đóng checklist tổng hay runtime source-failure gate.

**Pipeline report/model 2026-10-26:** Đã nối Prometheus evidence thật qua
`TelemetryAdapters` vào production `LocalOperationsModel`. Model-stub contract
pass healthy/missing/error/latency/recovery; prompt guard loại app/query/free
log text, chỉ nhận summary, và evidence ID không available bị từ chối. Với
Ollama `qwen2.5:1.5b` thật qua proxy loopback tạm: healthy pass `70057ms`,
missing không inference pass, error pass `16965ms`, nhưng latency **fail** do
incomplete report sau `82230ms` và validator từ chối. Không retry thành pass,
không đóng AI06/AI07; chưa chạy authenticated API/persistence/ACL/K3s. Fixture
và proxy đã cleanup, không lưu prompt/report/log body.

- [ ] Nhận schema/labels, retention và data exposure policy từ Thực trước
  khi cấu hình collection; ghi field nào đã có, field nào còn thiếu.
- [ ] Expose K3s workload state/events, restart count, ArgoCD revision và
  deployment timestamps có đủ định danh app/namespace/version để đối chiếu.
- [ ] Cấu hình collection metrics/logs app và hạ tầng; kiểm tra timestamps,
  labels và khả năng liên kết telemetry với deployment.
- [ ] Với từng seeded incident (error, latency, bad deployment, restart/memory),
  ghi baseline, cách gây lỗi có giới hạn, tín hiệu dự kiến, thời điểm và recovery.
- [ ] Chạy incident trên workload test phù hợp dung lượng server; phục hồi và
  xác nhận health trước khi chuyển sang case tiếp theo.
- [ ] Hỗ trợ missing/stale telemetry và cross-service tests theo fixtures của
  Thực; ghi rõ không có dữ liệu khác với dữ liệu cho thấy app khỏe.
- [ ] Bàn giao telemetry/evidence và limitations; Thực sở hữu AI API, schema
  report, phân tích và đánh giá kết quả AI Ops.

## 14. Hồ sơ bàn giao và checklist cuối

Các tên artifact dưới đây là đề xuất để lưu trong thư mục evidence/runbook đã
thống nhất của dự án; không phải các file đã tồn tại.

| Artifact | Nội dung bắt buộc |
| --- | --- |
| Infrastructure inventory | Tài nguyên, ports, Docker workloads, phương án K3s/ArgoCD |
| Integration contracts | Source roots, naming, owner, action schemas, secret names/scopes |
| K01–K05 evidence | Render/validation, repo URLs, CI results, image/diff, cluster checks |
| K06 evidence | Source SHA → image digest → GitOps revision → sync/health và rollback |
| O01-MICRO evidence | Component owner, app repo, shared GitOps path, CI/deployment links/status và UI states |
| O03-MICRO matrix | Expected/actual, remediation, owner, rerun và leakage scan |
| O04-MICRO runbook | Setup, demo, retry, diagnostics, rollback, backup/restore, uninstall |
| AI Ops handoff | Schema mapping, telemetry, seeded incidents và recovery results |

- [ ] S01/S03-MICRO, K01–K06 và O01/03/04-MICRO đạt tiêu chí trong README.
- [ ] Không sửa hoặc tạo dependency vào template Monolithic của Thuận.
- [ ] App repo/shared-path partial failure/retry được kiểm thử, không duplicate/mất resource.
- [ ] Shared GitOps write credential chỉ ở central updater; logs/repos không lộ secret.
- [ ] GitOps rollback chạy thật, workload về đúng image khỏe.
- [ ] O03-MICRO có kết quả rerun sau sửa và trạng thái cuối cho từng case.
- [ ] Thực nhận đủ telemetry/evidence hỗ trợ AI07.
- [ ] Người nhận có thể theo runbook để kiểm tra trạng thái và thực hiện recovery.

## Tiến độ thực hiện — 2026-10-13 (Asia/Bangkok)

| Phạm vi | Trạng thái | Evidence / còn thiếu |
| --- | --- | --- |
| Khảo sát/chuẩn bị server | Doing | [Inventory](evidence/PREPARATION.md), [recovery boundaries](../../Platform/k3s/runbooks/microservice-preparation-recovery.md); central owner/repo visibility đã xác minh, Docker Hub namespace/image visibility và quota còn mở |
| S01-MICRO | Done | S01.1–S01.6 và [render, wizard, live publish + catalog](evidence/S01-MICRO.md) đã đạt; task `d101004b-1a4b-443e-961b-0deb0752e7e8` completed |
| K01 | Done cho baseline cũ | Ba runtime build/test/health thành công, GitOps manifests dry-run hợp lệ: [evidence](evidence/K01.md). Chưa hỗ trợ app nhiều service/shared repo. |
| K01B và kiến trúc shared GitOps | Done (local) | [Evidence](evidence/K01B.md): hai app render, ba image build/health và manifests dry-run. |
| K02 app repo/shared path | Done (live) | [Evidence](evidence/K02.md): task hoàn tất, app repo private, shared path/commit và retry idempotent. |
| K03 Docker Hub image CI | Done | [Evidence](evidence/K03.md): bootstrap hai service và push chọn riêng `api` đã tạo SHA tag/digest thật; build lỗi và credential sai đều dừng trước push, log scan không lộ secret, app đã phục hồi bằng run khỏe. |
| Dependency Thực A03/A04 | Doing | Live central publication thành công; còn credential-failure matrix và direct API authorization nghiệm thu theo plan của Thực |

Chỉ checkbox có bằng chứng đã chạy được đánh dấu. Các cấu hình sample trong
inventory là mặc định đề xuất, chưa phải xác nhận quyền registry hoặc resource
đã được triển khai. Xem [ADR 0002](../../Platform/adr/0002-microservice-template-and-central-publishing-boundary.md).

## Live metrics update — 2026-10-27

Per explicit owner instruction for a single GitHub account, app required approval
count is now zero while PR and remaining branch protections stay in place. App
PR 2 and shared GitOps PR 1 merged; Actions 40462494335 succeeded, Argo synced
the resulting image and the live metrics target is up. Request/error/duration
series have the correct application, service and source-version labels.
[Live evidence](evidence/APP_MONITORING.md). Earlier review/legacy-image blockers
for this metrics change are resolved; other acceptance tasks remain open.

## Current live catalog visibility — 2026-10-27

Live app catalog PR 1 merged; normal catalog refresh removed the fallback Argo
link. Creator browser check verified the actual Argo anchor, and the read-only
user A/B Catalog/Kubernetes test passed 1/1. Image CI 40464058197 succeeded;
Argo is Synced Healthy, app health 200, metrics target up. The current app's
O01.1/O01.2 link blocker is resolved; historical two-app descriptor acceptance
and O03/O04 remain separate. See [O01 evidence](evidence/O01-MICRO.md).

## Healthy K3s telemetry handover — 2026-10-27

Normal authenticated Analyze/report APIs now pass on the live K3s app with
request/error/p95, restart, Deployment and Events evidence. Fixed migrated
APP_ENVIRONMENT to match registry development via shared GitOps PR 2. Creator
report GET 200, other user 403, wrong-service Analyze 403; healthy local-model
report completed in 19.4s without hypotheses. This closes healthy K3s handover
only; incident/CPU-memory/two-topology and AI06/AI07 gates remain.
[Evidence](evidence/APP_MONITORING.md).

## Nghiệm thu live bổ sung — 2026-10-27

O01.1/O01.2 hoàn tất với app live hiện tại. O04.5 đã có chuỗi CI/DockerHub/
GitOps/Argo thật và rollback live qua PR 3, restore baseline qua PR 4; health
200, metrics up, 11 Deployment khác và một container Monolithic giữ nguyên.
Ba browser/direct-task cases pass sau rollback. Credential scan mới 0 match/
0 lỗi nguồn. Lần chạy O03-07 kế tiếp với template nguồn nguyên bản đã dừng
trước submit vì entity Catalog còn cache `debug:wait`; creator refresh bị ACL
từ chối 403 và provider chưa cập nhật trong 10 phút. Repo/path fixture mới vẫn
404, không có partial resource. O03-04/O03-07 và O04.6 vẫn mở theo
[REMAINING_WORK](REMAINING_WORK.md); không gọi toàn bộ phần Mạnh Done.

## K06 catalog follow-through — 2026-10-27

Hai PR descriptor lịch sử đã merge: k03live-1014b #8 và thuc-live-1015 #1.
Catalog refresh có namespace/selector và đủ bốn link; CI của hai commit đều
success. Chỉ đổi metadata, không bootstrap lại các Application đã gỡ. Kết hợp
evidence two-app/multi-service delivery+rollback trước đó, tiêu chí cuối K06
đã đạt; K06 Done theo các mốc evidence, không phải tuyên bố hai app cũ đang
chạy hiện tại. [Evidence](evidence/K06.md).

## O03-07 live và template vận hành một account — 2026-10-27

Đã hoàn tất full task checkpoint: task 0b351477-5ae1-455e-8392-6dfcfd854624
fail ở Secrets/dispatch HTTP 422, khôi phục branch fixture và retry cùng task
completed; publish/reserve chạy 1 lần, Secrets 2 lần, register 1 lần. CI
bootstrap success, source/ownership không duplicate, event scan không lộ
credential. Các repo nghiệm thu đã archive, không tạo workload K3s mới.
[O03 evidence](evidence/O03-MICRO.md).

Đã sửa mode template 0600 gây EACCES về 0644. Catalog hết lỗi và nhận template
gốc. Sau nghiệm thu, template publish input được đặt approval count 0 theo
chế độ một account, giữ branch/admin protection; installed descriptor/action
schema pass, cấu hình mới có hiệu lực trong Catalog.

Còn O03-04 và O04.6 (cần người nhận thực hiện theo
[checklist](HANDOVER_CHECKLIST.md)); O03/O04 tổng chưa Done.

## Runbook deployment consistency — 2026-10-27

Sửa helper deploy dùng cùng COMPOSE_FILE/.env ở config/build/recreate, thay vì
recreate bằng hai file làm mất Kubernetes observer. Bash syntax, quiet Compose
validation và so sánh command/ba mounts với container đang chạy đều pass.
Cập nhật runbook/env example; chưa tính đây là người nhận đã chạy O04.6.
