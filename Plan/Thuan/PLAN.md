# Kế hoạch công việc chi tiết — Thuận

**Đối chiếu mới nhất 2026-11-29:** xem [trạng thái và việc còn lại](REMAINING_WORK.md).
Hai PR delivery vẫn open/blocked; Python first release healthy, chưa có second
source release. Đã sửa thêm các luồng catalog/render, GitHub variable retry và
Docker status/daemon error; backend 172 tests đạt. Trạng thái rollout xem
[evidence](evidence/FLOW_REVIEW_2026-11-29.md). Các mốc ngày cũ dưới đây là lịch sử.

Kế hoạch này triển khai từ [README.md](README.md), đối chiếu
[TASKS.md](../TASKS.md) và [phân công](../PHAN_CONG_3_NGUOI.md). Thuận sở hữu
`S01-MONO`, `S03-MONO`, `M01–M04`, `O01-MONO`, `O03-MONO`, `O04-MONO`.
Không sửa template Microservice của Mạnh. Checkbox là việc cần làm, chỉ đánh dấu
Done sau khi có kiểm thử và bằng chứng.

## 1. Thứ tự và đầu vào

| Giai đoạn | Task | Điều kiện hoàn thành |
| --- | --- | --- |
| Template | S01-MONO → M01 → M02 → M03 | A03 của Thực mở khóa S01; phần source có thể chuẩn bị sớm |
| Publish | S03-MONO → M04 | S03 cần S01/S02; M04 cần A04/S02/S03-MONO/M03 |
| Vận hành | O01-MONO, O03-MONO → O04-MONO | O01 cần M04; O03 cần M04/O02; O04 cần O03 |
| Xuyên suốt | Hỗ trợ AI Ops | Theo schema và data policy của Thực |

- [ ] Nhận từ Thực: A03 fixed GitHub owner/config, integration/action schema;
  A04 authorization/error contract; S02 action ID, secret names/scopes và
  cách provision; O02 auth policy và môi trường production dùng để test.
- [ ] Chốt primary branch, tên repo, Docker Hub namespace/image, SSH host/port,
  server Docker network/volume và URL service theo [LOCAL_SETUP.md](../LOCAL_SETUP.md).
- [ ] Với mỗi task ghi trạng thái, dependency, file/commit, lệnh kiểm thử,
  kết quả, evidence đã che secret và hạn chế còn lại.
- [ ] Chuẩn bị code/fixture độc lập khi chờ Thực; không nghiệm thu publish/deploy
  trước khi dependency và test thực tế đạt.

## 2. S01-MONO — Cấu trúc template và catalog

**Dependency:** A03 của Thực. **Mở khóa:** M01 và S03-MONO.

- [x] Tạo riêng monolithic template root; thống nhất source root và danh sách
  file được sinh vào đúng một repository.
- [x] Khai báo metadata, parameters, owner entity ref và output links; validate
  tên repo, app port, image name cùng các input có thể do developer chỉnh.
- [x] Dùng fixed central GitHub owner từ backend contract A03; kiểm tra wizard
  và task request không cho chọn owner publish tùy ý.
- [x] Register template vào catalog, validate descriptor/schema theo version
  Backstage thực tế và kiểm tra discoverability.
- [x] Render bằng bộ input mẫu; xác nhận generated `catalog-info.yaml` có
  owner đúng, URLs hợp lệ và không chứa secret hay file Microservice.

**Done/evidence:** template tìm được trong portal, wizard chạy, descriptors
validate và generated component owner đúng. Lưu kết quả render, discovery và
file list.

**Trạng thái 2026-10-22:** Done cho Node.js. Template hiển thị trong live catalog; wizard
và task Keycloak thực tế tạo đúng một repo `Ch3nT0/mono-live-1021a` và
component owner `backstage-users`. Lỗi policy `fetch:template` đã được sửa;
task `3eee42c8-07cf-4a4d-9bfd-65c0cd4b9989` retry thành công từ checkpoint.
Image/port do backend và host allocation chốt, không do developer chọn.
Wizard nay có lựa chọn Node.js 22, Python 3.12 và Java 21; render và Docker
health/version đã kiểm tra local cho cả ba. Chưa nghiệm thu scaffold live cho
Python/Java. Xem [evidence runtime](evidence/MONO-RUNTIMES.md).
Xem [evidence S01-MONO](evidence/S01-MONO.md).

## 3. M01 — Monolithic application skeleton

**Dependency:** S01-MONO.

- [x] Tạo Node.js 22 HTTP service dùng port 8080, `/health`, JSON logs và
  graceful shutdown theo tín hiệu dừng container.
- [x] Viết unit test có ý nghĩa cho service/health behavior và local README
  gồm install, run, test, cấu hình port và response mẫu.
- [x] Viết Dockerfile chạy non-root, `.dockerignore` và `catalog-info.yaml`
  theo owner/link contract của S01-MONO.
- [x] Chạy install, unit test, HTTP health local, Docker build/run/health;
  kiểm tra stop sạch và không ghi secret vào logs.
- [x] Ghi image size, runtime user, startup behavior và limitations.

**Done/evidence:** container build được và `/health` đáp ứng local. Lưu lệnh,
exit status, health response, image size/runtime user.

**Trạng thái 2026-10-21:** Done cho skeleton/container local. `npm ci` và 2/2
unit test đạt; image Node.js 22 non-root build được, container `healthy`,
`/health` và `/version` HTTP 200, SIGTERM exit 0. S01 live registration và
M02–M04 delivery vẫn riêng; xem [evidence M01](evidence/M01.md).

## 4. M02 — Build/push Docker Hub

**Dependency:** M01; secret provisioning lấy từ S02 của Thực khi tích hợp.

- [x] Tạo workflow chỉ build/push trên primary branch theo policy; chốt
  concurrency để các build gần nhau không triển khai ngược version.
- [x] Chạy test trước build/push; cấu hình workflow permissions tối thiểu.
- [ ] Dùng scoped Docker Hub credential từ S02, tag immutable bằng source SHA,
  lấy và ghi digest sau push; không lấy `latest` làm nguồn duy nhất.
- [x] Ghi naming, retention và cách tìm image từ source commit.
- [x] Test success, invalid registry credential, build failure; xác nhận
  failure không push image mới và logs không lộ secret.

**Done/evidence:** image/tag tồn tại ở Docker Hub. Lưu workflow URL, commit SHA,
tag/digest và kết quả các test lỗi.

**Trạng thái 2026-10-22:** Doing. Node.js sample `mono-live-1021a` vẫn chờ
review PR #1. App Python mới `mono-python-1022a` chạy thật: run
`39711983247` attempt 2 build/push tag SHA và digest rồi deploy healthy; repo
Docker Hub public. Run `39740232391` thử token Docker Hub sai: build fail,
deploy skipped; recovery run `39740936454` xanh. Rerun cùng SHA làm tag đổi
digest; helper và workflow template đã sửa, host hiện khớp digest mới. Hai PR
workflow đã pass test và chờ review. Review thêm guard kiểm tra HEAD của
`main` trước SSH deploy để chặn rerun cũ; hai PR cập nhật pass PR test.
Build failure riêng đã test trên nhánh fixture tạm: không tạo image/tag mới
và không thay container đang chạy. Xem
[evidence M02](evidence/M02.md).

## 5. M03 — SSH deploy và recovery

**Dependency:** M02.

- [x] Chốt SSH user/port, host key từ kênh tin cậy, container name, Docker
  network/volume, host bind port và quyền deploy trên server.
- [x] Cấu hình host key pinning; dùng secret từ S02, không tắt host checking.
- [ ] Pull đúng image immutable của M02; ghi lại known-good image/digest trước
  khi thay container và giữ dữ liệu/volume theo contract.
- [ ] Thay container, kiểm tra `/health` với timeout/retry hữu hạn; chỉ báo
  deploy success sau khi service healthy và version đúng.
- [ ] Khi pull/start/health fail, khôi phục known-good image; ghi diagnostics
  nhưng không log SSH key, Docker Hub token hoặc môi trường nhạy cảm.
- [ ] Test code update, host unreachable, host key mismatch, failed health
  và rollback; xác nhận bản cũ tiếp tục healthy sau lỗi.

**Done/evidence:** version mới chạy trên host; lỗi deploy phục hồi được.
Lưu deploy job, image trước/sau, health result và rollback result.

**Trạng thái 2026-10-22:** Doing. App Python đã pull digest thật và chạy healthy
trên VPS tại loopback port 18081, source SHA và digest khớp Actions. Deploy đầu
fail do parser `/version` không chấp nhận khoảng trắng JSON; đã sửa host helper,
rerun failed job thành công. Helper cũng đã được sửa để so cả digest khi
deploy lại cùng SHA. Fixture host riêng đã chứng minh pull failure giữ
bản cũ, failed-health rollback và SSH host-key/unreachable fail-closed; còn
cập nhật version bằng source mới thật sau PR review. Xem
[evidence M03](evidence/M03.md).

## 6. S03-MONO — Retry và partial failure

**Dependencies:** S01-MONO, S02 của Thực. **Mở khóa:** M04.

- [x] Liệt kê trạng thái repo name exists, publish lỗi, repo đã tạo nhưng
  secret provisioning lỗi, catalog registration lỗi.
- [x] Với từng trạng thái, trả task ID, repo URL nếu đã tạo, bước thất bại,
  phần chưa hoàn thành và hướng recovery cụ thể.
- [x] Chốt retry/idempotency: xác minh repo thuộc đúng owner/task trước khi
  tiếp tục; không tạo duplicate, ghi đè hoặc tự xóa repo có sẵn.
- [x] Khi secret provision lỗi, ghi tên secret thiếu và cách chạy lại an toàn;
  không in giá trị secret vào output/log.
- [x] Khi catalog registration lỗi, ghi entity ref và cách đăng ký lại;
  kiểm tra không sinh entity trùng.
- [ ] Test từng trạng thái với controlled failure và retry; đối chiếu resource
  trước/sau, cập nhật recovery instructions từ kết quả thực tế.

**Done/evidence:** failure/retry contract có test, output nêu resource đã tạo
và retry không duplicate hoặc mất resource.

**Trạng thái 2026-10-23:** Doing. Đã lập failure matrix; action Monolithic
riêng đã wire sau publish, cấp Docker Hub và SSH credentials từ backend rồi
mới bật CI. Test local 70/70 cho guard publish, secret provisioning, catalog retry
và render đạt. Task thật fail tại render rồi retry cùng task ID từ checkpoint
đến khi tạo repo/component. Runtime renderer mới đã test lỗi có kiểm soát:
không để lại app dở và retry cùng workspace thành công. Controlled partial
secret write nay fail sau hai secret, giữ CI tắt, rồi retry cùng task/repo hội
tụ đúng bốn tên secret duy nhất và dispatch một lần.
Mọi phase provision nay ghi rõ phần việc chưa hoàn thành; provision suite
10/10 và live read-only failure/retry 1/1. Publish failure phân biệt URL target
với repo đã xác nhận tồn tại; catalog failure ghi repo đã publish và phần
location/entity còn thiếu. Chưa thử đủ các failure state live. Xem
[evidence S03-MONO](evidence/S03-MONO.md).

## 7. M04 — Monolithic end-to-end

**Dependencies:** A04/S02 của Thực, S03-MONO, M03. **Mở khóa:** O01-MONO,
O03-MONO và một đầu vào cho AI01/AI07 của Thực.

- [x] Wire fetch → đúng một `publish:github` → provision secrets → register
  component → output; chỉ định source path và fixed central owner.
- [x] Scaffold bằng authorized user; kiểm tra repo thuộc central account,
  contents đúng, secret names tồn tại và generated component owner đúng.
- [x] Xác nhận Actions build/push image rồi SSH deploy; kiểm tra service health
  và đối chiếu source SHA, image digest, container image trên host.
- [ ] Push code change thứ hai có version quan sát được; kiểm tra workflow và
  server thật sự chạy version mới, không chỉ thấy job xanh.
- [ ] Lưu task ID, repo/workflow/component URLs, commit SHA, digest, deploy
  timestamp, health/version evidence và limitations.

**Done/evidence:** scaffold → một repo → deploy → code update → healthy chạy thật.

**Trạng thái 2026-10-22:** Python `mono-python-1022a` hoàn tất scaffold và
first deploy, task `53598f67-72aa-4552-a951-a63559504f05`; PR #1 của repo
Python chứa thay đổi thứ hai, PR test pass nhưng branch rule đang chờ review.
Xem [evidence M04](evidence/M04.md).

## 8. O01-MONO — Portal visibility

**Dependency:** M04; không chờ K06 của Mạnh.

- [x] Cấu hình declarative plugin/module phù hợp version cài thực tế để hiện
  owner, repository, CI và Docker deployment links/status.
- [x] Đối chiếu từng link với resource thực của M04; kiểm tra thông tin version
  hoặc build status không bị stale mà vẫn hiển thị như mới.
- [x] Test normal, empty, error và unauthorized states trên component Monolithic.
- [x] Scan links/messages để không đưa token hoặc credential vào URL/UI.

**Done/evidence:** developer tìm được owner, repo, build và deployment status
trên component page. Lưu kết quả kiểm tra UI và URLs đã che dữ liệu nhạy cảm.

**Trạng thái 2026-10-22:** Done với app Python đầu tiên.
Tab CI/CD hiển thị owner, repo, Actions runs/jobs, Docker Hub image, Docker
container/health, source SHA, image digest, thời điểm quan sát và cảnh báo nếu SHA trên host
khác run `main` mới nhất. API chỉ đọc trạng thái qua SSH forced command và
kiểm tra project ownership trước khi gọi host. Trình duyệt live đã xác nhận
normal/empty/error; user B nhận 403 và anonymous nhận 401. Đã quét source
thay đổi, không có credential match. M04 vẫn Doing vì PR cập nhật thứ hai
chưa được review; xem [evidence O01-MONO](evidence/O01-MONO.md).

## 9. O03-MONO — E2E và failure paths

**Dependencies:** M04 và O02 của Thực. **Mở khóa:** O04-MONO.

- [x] Chuẩn bị baseline healthy, tài khoản authorized/unauthorized, repo test,
  fixtures và cách restore cho từng case; chỉ inject một lỗi mỗi lần.
- [ ] Chạy failure matrix dưới đây, ghi expected/actual, pass/fail,
  task/workflow ID, evidence, remediation, owner sửa và timestamps.
- [ ] Scan scaffolder/CI/deploy logs và generated repo, gồm commit liên quan,
  tìm token, private key, secret values; report vị trí mà không ghi giá trị.
- [ ] Sau khi owner sửa lỗi, rerun cùng case/fixture và ghi revision/kết quả mới.

| Case | Kết quả mong đợi |
| --- | --- |
| Authorized / unauthorized | Người được phép deploy thành công; người khác bị backend từ chối |
| Wrong owner / direct task request | Không publish ngoài central account |
| Expired/missing central credential | Lỗi rõ, không lộ token hoặc báo success sai |
| Existing repo / publish failure | Báo resource đã tạo, retry theo S03-MONO không duplicate |
| Secret API failure | Báo secret nào thiếu và recovery an toàn |
| Build failure / invalid Docker Hub token | Không deploy image lỗi; bản khỏe giữ nguyên |
| SSH unreachable / host key mismatch | Deploy fail có diagnostics, không bỏ qua host verification |
| Failed health / rollback | Trở về known-good image và health xác minh được |
| Credential leakage | Không có secret trong logs, generated repo hoặc report |

**Done/evidence:** happy path và failure paths Monolithic có expected/actual,
remediation và rerun; không thấy credential trong logs/generated repo.

**Trạng thái 2026-10-23:** Doing. Đã có baseline Python khỏe và fixture host
riêng; live test wrong owner, bad digest, failed-health rollback, SSH unreachable
và host-key mismatch đều giữ bản cũ khỏe. Token Docker Hub sai trong Actions
làm build fail, deploy skipped; recovery xanh. Scaffolder/Actions/Docker logs và
hai PR heads đã quét không thấy credential. Direct task của user B nhằm chiếm
app Python bị chặn tại `app-target`; host giữ nguyên image/digest/health. Secret
API failure/retry đã chạy qua action Monolithic với API read thật và chặn cứng
mọi mutation: limited token fail ở public-key, central token retry xác nhận đủ
tên secret/variable, host không đổi. Chưa claim live Scaffolder checkpoint retry
vì limited token không có scope repo Monolithic. Full matrix còn second release
của M04 và failure production-checkpoint này nếu có isolated deployment. Xem
[evidence O03-MONO](evidence/O03-MONO.md).

## 10. O04-MONO — Runbook và demo

**Dependency:** O03-MONO; không chờ Mạnh.

- [x] Viết fresh setup, architecture/data flow, inputs và credential boundaries
  cho một repo, Docker Hub và SSH server.
- [x] Viết từng bước sử dụng template, kiểm tra repo/component/CI/deployment,
  xử lý name exists, partial failure và retry theo S03-MONO.
- [x] Viết troubleshooting Docker Hub, SSH/host key, container health, Docker
  rollback, backup/restore và known limitations.
- [ ] Demo scaffold rồi push code change tiếp theo; lưu source SHA → digest →
  host container/version → health và recovery khi inject lỗi.
- [ ] Nhờ người khác làm lại từ guide; ghi bước chưa rõ và sửa trước bàn giao.

**Done/evidence:** người khác tái hiện được luồng Monolithic và subsequent code
change đi tới deployment healthy từ runbook.

**Trạng thái 2026-10-22:** Runbook đã viết tại
[O04-MONO-RUNBOOK.md](O04-MONO-RUNBOOK.md); demo code update và người khác
tái hiện vẫn chờ M04 deploy thành công.

## 11. Hỗ trợ AI Ops cho Thực và bàn giao

**Tiến độ 2026-10-23:** Skeleton Node.js/Python/Java đã có cổng metrics riêng
9090, counter request và histogram latency với nhãn
`app/service/environment/version/status`; JSON request logs mang cùng định
danh và request ID. Test ba runtime, render và `promtool check metrics` đã
đạt. Đây là phần instrument cho app mới; Python app hiện chạy chưa dùng image
mới, Prometheus chưa scrape Monolithic và Thực chưa chốt schema/retention/
exposure policy nên các checkbox collection và incident vẫn mở. Xem
[evidence AI Ops Monolithic](evidence/AI_OPS_MONO.md).

- [ ] Nhận telemetry schema/data policy từ Thực, thêm JSON logs và metrics
  hooks vào service Monolithic với labels/version thống nhất.
- [ ] Cung cấp Docker deploy/version timestamps và source links để correlate
  telemetry với image đang chạy.
- [ ] Tạo error, latency, bad-deploy fixtures có baseline, tín hiệu dự kiến,
  giới hạn tác động và bước phục hồi; xác nhận healthy sau mỗi case.
- [ ] Bàn giao evidence/limitations; thay đổi AI API/report schema phải được
  Thực review vì Thực sở hữu AI Ops.
- [ ] Hoàn tất S01/S03-MONO, M01–M04 và O01/03/04-MONO với evidence.
- [ ] Kiểm tra không có dependency hoặc thay đổi trong template Microservice.
- [ ] Xác nhận M04 chạy code update thứ hai đến healthy và người khác đã
  thực hiện lại O04-MONO từ runbook.
