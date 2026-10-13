# Kế hoạch công việc chi tiết — Mạnh

Tài liệu triển khai từ [README.md](README.md) hiện tại và
[đầu vào môi trường](../LOCAL_SETUP.md). Mạnh sở hữu **trọn template
Microservice**: `S01-MICRO`, `S03-MICRO`, `K01–K06`, `O01-MICRO`,
`O03-MICRO`, `O04-MICRO`. Không sửa template Monolithic của Thuận và không
tạo dependency vào các task Monolithic. Phần AI Ops là hỗ trợ Thực. Các checkbox
là việc cần làm, chưa phải xác nhận triển khai thành công. Các task chung trong
[TASKS.md](../TASKS.md) còn mô tả phạm vi hai blueprint; khi làm phần của Mạnh,
áp dụng phạm vi Microservice theo README của Mạnh.

Thiết kế mở rộng cho lựa chọn Node.js/Python/Java và pipeline tự động từ
GitHub Actions qua Docker Hub/GitOps tới Argo CD nằm trong
[kế hoạch runtime CI/CD](MICROSERVICE_RUNTIME_CICD_PLAN.md). Đây là kế hoạch
K01–K06; template S01 hiện tại chưa có các khả năng đó.

## 1. Thứ tự thực hiện và cách theo dõi

| Thứ tự | Công việc | Điều kiện bắt đầu triển khai đầy đủ | Kết quả cần bàn giao |
| --- | --- | --- | --- |
| 1 | S01-MICRO, đầu vào và chuẩn bị hạ tầng | A03 của Thực cho S01; thông tin server cho khảo sát | Template đăng ký được, inventory và phương án phục hồi |
| 2 | K01: hai skeleton | S01-MICRO | App/GitOps tách biệt, manifests hợp lệ |
| 3 | S03-MICRO | S01-MICRO và S02 của Thực | Retry/recovery contract được kiểm thử |
| 4 | K02 và K03 | K02 cần A04/S02/S03-MICRO/K01; K03 cần K01/S02 | Hai repository và image trên Docker Hub |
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
- [ ] Chốt primary branch, visibility của hai repo/image, quy tắc đặt tên,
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

## 4. S03-MICRO — Retry và partial failure

**Dependencies:** S01-MICRO và S02 của Thực. **Mở khóa:** K02.

- [ ] S03.1: Liệt kê trạng thái từng bước: chưa có repo, app repo đã có,
  GitOps repo đã có, cả hai đã có, publish từng repo lỗi.
- [ ] S03.2: Quy định tên trùng do task trước tạo khác với repo thuộc người
  khác; trong cả hai trường hợp không tự ghi đè hoặc xóa repo.
- [ ] S03.3: Khi app repo tạo xong nhưng GitOps repo lỗi, output/error phải
  nêu URL app repo, bước lỗi, task ID và hướng xử lý tiếp.
- [ ] S03.4: Xác định retry hợp lệ cho từng trạng thái; chỉ tiếp tục từ
  resource đã xác minh thuộc đúng task/owner, không tạo duplicate.
- [ ] S03.5: Xử lý secret provisioning lỗi sau publish: báo repo nào đã tạo,
  secret nào chưa provision và cách operator chạy lại an toàn; không in giá trị.
- [ ] S03.6: Xử lý catalog registration lỗi sau publish: báo hai repo và
  registration state để operator có thể đăng ký lại, tránh entity trùng.
- [ ] S03.7: Viết recovery instructions cho từng lỗi; test failure matrix
  bằng fixtures hoặc controlled failures, lưu trạng thái trước/sau retry.

**Done khi:** các trạng thái publish/secret/catalog failure được test,
resource đã tạo hiện rõ trong kết quả, retry không duplicate hoặc mất resource.

## 5. K02 — Publish đúng hai repository

**Dependencies:** A04/S02 của Thực, S03-MICRO và K01; không chờ Thuận.

### Việc cần làm

- [ ] K02.1: Chốt tên app/GitOps repo deterministically từ parameter được
  validate; xử lý tên không hợp lệ và trường hợp hai tên trùng nhau.
- [ ] K02.2: Áp dụng central owner ở backend theo A04; không lấy owner từ
  username hoặc input do developer tự thay đổi.
- [ ] K02.3: Thêm đúng hai bước `publish:github`, mỗi bước chỉ định source path
  tương ứng và dùng central integration credential.
- [ ] K02.4: Chốt branch/visibility theo contract; kiểm tra collision trước và
  xử lý trường hợp repo xuất hiện giữa lúc kiểm tra và publish.
- [ ] K02.5: Khi thành công, trả URL của cả hai repo và thông tin cần cho catalog.
- [ ] K02.6: Khi repo thứ hai thất bại, báo repo thứ nhất đã tạo, bước lỗi và
  hướng recovery theo S03-MICRO; bảo đảm operator tìm được resource đã tồn tại.
- [ ] K02.7: Áp dụng retry contract của S03-MICRO để không tạo duplicate, ghi đè repo
  không thuộc task hoặc tự xóa resource; ghi rõ trường hợp cần xử lý thủ công.
- [ ] K02.8: Kiểm thử success, tên đã tồn tại, repo thứ hai thất bại và retry
  sau partial failure; đối chiếu resource trước/sau.

**Done khi:** tạo đúng hai repo thuộc central owner, source contents đúng và
partial failure báo đủ resource đã tạo. Lưu task IDs, repo URLs, file lists,
kết quả failure/retry và bằng chứng không duplicate.

## 6. K03 — Docker Hub image CI

**Dependencies:** K01, S02 của Thực.

### Việc cần làm

- [ ] K03.1: Cấu hình workflow chạy build/test/push khi primary branch thay đổi;
  kiểm tra điều kiện trigger để tránh push image từ nhánh không được phép.
  Với scaffold mới, cấp Actions secrets trước khi bật/dispatch workflow đầu tiên.
- [ ] K03.2: Build/test trước khi push; bảo đảm build lỗi thì không chạy bước
  cập nhật deployment.
- [ ] K03.3: Dùng secret names và cơ chế provision từ S02; giảm workflow
  permissions và Docker Hub token scope tới quyền cần thiết.
- [ ] K03.4: Push image vào đúng namespace/repository, tag bằng source SHA;
  lấy digest thực tế sau push và xuất cho K04. Image theo
  `<DOCKERHUB_CENTRAL_NAMESPACE>/<app-name>:<source SHA>`; backend cố định
  namespace chung, mỗi app có repository riêng.
- [ ] K03.5: Tránh in credential, shell tracing hoặc debug output chứa secret.
- [ ] K03.6: Test credential hợp lệ, credential sai và build failure;
  kiểm tra image/tag/digest tồn tại và log đã redaction.

**Done khi:** thay đổi primary branch tạo đúng image/tag trên Docker Hub.
Bằng chứng gồm workflow URL, source SHA, tag/digest và kết quả các failure cases.

## 7. K04 — Cross-repository GitOps update

**Dependencies:** K02, K03.

### Việc cần làm

- [ ] K04.1: Provision credential riêng chỉ cho GitOps repo theo contract với
  Thực; không dùng central publish token hoặc developer token.
- [ ] K04.2: Đối chiếu branch protection để chốt cách đưa thay đổi lên branch
  được ArgoCD theo dõi; nếu bắt buộc PR, kiểm thử cả đường merge theo policy.
- [ ] K04.3: Sau build/push thành công, checkout GitOps revision mới nhất và
  sửa duy nhất image field đã chốt ở K01 bằng output của K03.
- [ ] K04.4: Kiểm tra diff trước commit; chặn nếu đổi file/field ngoài phạm vi.
  Commit message ghi source SHA để truy ngược app build.
- [ ] K04.5: Xử lý push conflict bằng số lần retry/rebase hữu hạn; khi retry,
  đọc trạng thái mới nhất và áp dụng lại thay đổi có kiểm tra, không force-push.
- [ ] K04.6: Chốt cách xử lý build hoàn thành đảo thứ tự để image của commit cũ
  không vô tình ghi đè deployment mới; ghi hành vi trong runbook.
- [ ] K04.7: Giới hạn triggers để GitOps commit không gây workflow loop;
  skip/no-op khi desired image đã đúng.
- [ ] K04.8: Test hai update gần nhau cùng một thay đổi cấu hình ngoài image;
  bảo đảm thay đổi cấu hình được giữ và image cuối đúng policy đã chốt.
- [ ] K04.9: Test credential hết quyền và retry vượt giới hạn; lỗi phải chỉ rõ
  bước thất bại, revision/image liên quan và cách operator xử lý.

**Done khi:** build thành công cập nhật đúng GitOps state, không mất thay đổi
khác và không có workflow loop. Lưu diff, commit/revision, logs retry và kết quả test.

## 8. K05 — K3s và ArgoCD

**Dependencies:** K02 và đầu vào hạ tầng tại mục 2.

### Việc cần làm

- [ ] K05.1: Chốt phiên bản/cấu hình cài, ports, ingress và storage theo inventory;
  ghi lệnh cài cùng cách hoàn tác trước khi thao tác server.
- [ ] K05.2: Cài single-node K3s; kiểm tra node Ready, system pods, DNS,
  network và storage theo nhu cầu workload.
- [ ] K05.3: Tạo destination namespace, quota/resource policy; kiểm tra capacity
  còn lại khi monolithic Docker và K3s chạy cùng lúc.
- [ ] K05.4: Cài ArgoCD; cấu hình đường quản trị, access và endpoint theo
  phương án host proxy/ports đã chốt.
- [ ] K05.5: Cấp read-only repo credential cho ArgoCD khi repo private;
  cấu hình image pull secret riêng khi image private, đúng namespace workload.
- [ ] K05.6: Tạo Application trỏ đúng repo/path/revision/destination;
  chốt automated sync, prune và self-heal theo policy phục hồi. Khi có GitOps
  commit mới, Argo CD tự sync, không cần CI gọi Argo để deploy.
- [ ] K05.7: Kiểm tra secret references; không commit plaintext secret hoặc
  kubeconfig vào GitOps repo, app repo hay tài liệu.
- [ ] K05.8: Khi có image từ K03, sync lần đầu; kiểm tra rollout, probes,
  Service/ingress và truy cập health endpoint.
- [ ] K05.9: Đo lại tình trạng Docker workload, ports và tài nguyên;
  xác nhận monolithic vẫn healthy, không bị xung đột hoặc thiếu tài nguyên.
- [ ] K05.10: Hoàn thiện runbook kiểm tra node/pods/events, repo access,
  image pull, sync errors, backup/restore và uninstall có phạm vi rõ ràng.

**Done khi:** K3s healthy, ArgoCD đọc được repo, workload pull/run được image
và không xung đột monolithic. Lưu cấu hình không chứa secret, trạng thái
node/pods/Application, health response và kết quả đối chiếu Docker.

## 9. K06 — GitOps end-to-end và rollback

**Dependencies:** K04, K05. **Mở khóa:** O01-MICRO, O03-MICRO, AI07.

### Việc cần làm

- [ ] K06.1: Scaffold ứng dụng qua portal với tài khoản được phép; kiểm tra
  hai repo, secrets provision và component owner đúng contract.
- [ ] K06.2: Register component với links tới app repo, GitOps repo, workflow
  và deployment; kiểm tra entity không bị đăng ký trùng từ chính template.
- [ ] K06.3: Push một thay đổi app có thể quan sát qua response hoặc version;
  theo dõi build → image → GitOps commit → ArgoCD sync → rollout.
- [ ] K06.4: Đối chiếu source SHA, image tag/digest, GitOps revision và
  image thực chạy trong pod; kiểm tra Application Synced/Healthy và app health.
- [ ] K06.5: Lưu thời điểm các chặng bằng timestamp có timezone thống nhất,
  kèm task/workflow/Application identifiers để truy vết.
- [ ] K06.6: Revert GitOps image change về image khỏe đã lưu; kiểm tra sync,
  rollout, version response và digest/tag sau rollback.
- [ ] K06.7: Ghi cách tránh CI update mới ghi đè rollback đang kiểm thử;
  khôi phục luồng bình thường khi kết thúc.
- [ ] K06.8: Dùng evidence để hoàn thành O01-MICRO/O03-MICRO và bàn giao
  phần deployment cho Thực làm AI07.

**Done khi:** một code change tới deployment healthy và rollback qua GitOps
đã chạy thật, quay về đúng phiên bản khỏe. Không thay bằng sửa image trực tiếp
trong cluster vì thao tác đó không chứng minh luồng rollback GitOps.

## 10. O01-MICRO — Hiển thị Microservice trên portal

**Dependency:** K06.

- [ ] O01.1: Kiểm tra component có đúng owner và links đến app repo,
  GitOps repo, CI run/workflow và ArgoCD/Kubernetes deployment.
- [ ] O01.2: Cấu hình phần hiển thị links/status theo plugin/module hiện có;
  đối chiếu URLs với resource thực từ K06, không dùng URL giả trong bản bàn giao.
- [ ] O01.3: Kiểm thử component bình thường, trạng thái chưa có dữ liệu,
  API lỗi và user không được phép xem status nhạy cảm.
- [ ] O01.4: Kiểm tra URL, tooltip, error message không chứa credential;
  ghi cách tìm build/deployment lỗi từ trang component.

**Done khi:** developer tìm được owner, hai repo, CI và trạng thái deployment
của Microservice từ component page; empty/error/unauthorized states rõ ràng.

## 11. O03-MICRO — E2E và failure paths Microservice

**Dependencies:** K06 và O02 của Thực; không chờ M04 của Thuận.
**Mở khóa:** O04-MICRO.

### Chuẩn bị và chạy test

- [ ] O03.1: Nhận production auth/config từ Thực và baseline Microservice;
  xác nhận luồng Microservice healthy trước khi inject lỗi.
- [ ] O03.2: Chuẩn bị tài khoản được phép/không được phép, repo names dành
  cho test, fixtures lỗi, checkpoint và cách phục hồi từng case.
- [ ] O03.3: Chạy từng case trong bảng dưới trên môi trường test phù hợp;
  chỉ inject một lỗi mỗi lần để xác định nguyên nhân và khôi phục baseline.
- [ ] O03.4: Ghi expected/actual, pass/fail, evidence, remediation và owner sửa.
- [ ] O03.5: Gửi lỗi đúng owner; sau khi sửa, rerun case và ghi revision mới.
- [ ] O03.6: Scan task logs, CI logs và cả generated repositories để tìm
  token, private key, secret values; gồm file cấu hình và lịch sử commit liên quan.
  Kết quả scan chỉ ghi vị trí/loại phát hiện, không đưa giá trị secret vào report.
- [ ] O03.7: Tổng hợp lỗi còn mở và ảnh hưởng; chỉ đóng O03-MICRO khi đạt acceptance
  criteria, không dùng một lần chạy happy path thay cho failure matrix.

### Failure matrix tối thiểu

| Case | Kết quả mong đợi | Owner phối hợp |
| --- | --- | --- |
| Authorized user | Scaffold hai repo, build, deploy và health thành công | Mạnh |
| Unauthorized user | Backend từ chối, không tạo repo/deployment | Thực |
| Wrong owner / request bỏ qua UI | Owner khác bị từ chối; không publish ngoài central account | Thực |
| Expired central credential | Lỗi rõ ràng, không lộ secret; báo resource nếu có partial success | Thực |
| App repo/GitOps repo đã tồn tại | Theo S03-MICRO; không ghi đè/xóa repo hiện hữu | Mạnh |
| Repo thứ hai thất bại và retry | Báo repo đã tạo; retry không duplicate hoặc mất resource | Mạnh |
| Secret API failure | Báo bước provision lỗi và recovery; không báo hoàn tất sai | Thực |
| Catalog registration failure | Báo hai repo đã tạo và cách đăng ký lại entity | Mạnh |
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

## 12. O04-MICRO — Runbook và demo

**Dependency:** O03-MICRO.

- [ ] O04.1: Viết setup Microservice: đầu vào, credentials theo tên/scope,
  template registration, cách dùng wizard và kiểm tra hai repo được tạo.
- [ ] O04.2: Viết recovery cho tên repo trùng, two-repo partial failure,
  retry, secret provisioning và catalog registration failure.
- [ ] O04.3: Viết diagnostics CI/Docker Hub/GitOps/K3s/ArgoCD, cách đối chiếu
  SHA → image digest → GitOps revision → pod image đang chạy.
- [ ] O04.4: Viết backup/restore, rollback/uninstall K3s/ArgoCD và giới hạn
  còn biết; không ghi secret values hay kubeconfig vào runbook.
- [ ] O04.5: Demo một code change mới đi từ CI đến ArgoCD sync/healthy;
  thực hiện GitOps revert và kiểm tra rollback healthy.
- [ ] O04.6: Nhờ người khác chạy lại hướng dẫn Microservice trên môi trường
  phù hợp, ghi chỗ vướng và sửa runbook trước bàn giao.

**Done khi:** người khác có thể theo runbook để dùng template, xem deployment,
xử lý lỗi phổ biến và lặp lại demo Microservice.

## 13. Hỗ trợ AI Ops cho Thực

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
| O01-MICRO evidence | Component owner, hai repo, CI/deployment links/status và UI states |
| O03-MICRO matrix | Expected/actual, remediation, owner, rerun và leakage scan |
| O04-MICRO runbook | Setup, demo, retry, diagnostics, rollback, backup/restore, uninstall |
| AI Ops handoff | Schema mapping, telemetry, seeded incidents và recovery results |

- [ ] S01/S03-MICRO, K01–K06 và O01/03/04-MICRO đạt tiêu chí trong README.
- [ ] Không sửa hoặc tạo dependency vào template Monolithic của Thuận.
- [ ] Two-repo partial failure/retry được kiểm thử, không duplicate/mất resource.
- [ ] Cross-repo credential tách biệt; logs/repos không lộ secret.
- [ ] GitOps rollback chạy thật, workload về đúng image khỏe.
- [ ] O03-MICRO có kết quả rerun sau sửa và trạng thái cuối cho từng case.
- [ ] Thực nhận đủ telemetry/evidence hỗ trợ AI07.
- [ ] Người nhận có thể theo runbook để kiểm tra trạng thái và thực hiện recovery.

## Tiến độ thực hiện — 2026-10-13 (Asia/Bangkok)

| Phạm vi | Trạng thái | Evidence / còn thiếu |
| --- | --- | --- |
| Khảo sát/chuẩn bị server | Doing | [Inventory](evidence/PREPARATION.md), [recovery boundaries](../../Platform/k3s/runbooks/microservice-preparation-recovery.md); central owner/repo visibility đã xác minh, Docker Hub namespace/image visibility và quota còn mở |
| S01-MICRO | Done | S01.1–S01.6 và [render, wizard, live publish + catalog](evidence/S01-MICRO.md) đã đạt; task `d101004b-1a4b-443e-961b-0deb0752e7e8` completed |
| K01 | Done | Ba runtime build/test/health thành công, GitOps manifests dry-run hợp lệ, wizard chọn Python qua public portal: [evidence](evidence/K01.md). Image/bootstrap chưa deploy; K03–K05 còn mở. |
| Dependency Thực A03/A04 | Doing | Live central publication thành công; còn credential-failure matrix và direct API authorization nghiệm thu theo plan của Thực |

Chỉ checkbox có bằng chứng đã chạy được đánh dấu. Các cấu hình sample trong
inventory là mặc định đề xuất, chưa phải xác nhận quyền registry hoặc resource
đã được triển khai. Xem [ADR 0002](../../Platform/adr/0002-microservice-template-and-central-publishing-boundary.md).
