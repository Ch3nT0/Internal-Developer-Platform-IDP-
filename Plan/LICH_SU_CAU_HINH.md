# Các bước đã cấu hình của dự án IDP

Tổng hợp đến ngày **2026-10-16 (giờ Việt Nam)** từ mã nguồn, lịch sử Git và các biên bản kiểm chứng
trong repository. Đây là **lịch sử những việc đã thực hiện**, không phải hướng dẫn
cài mới đầy đủ. Các kết quả vận hành bên dưới là kết quả được ghi nhận ngày
2026-10-12 đến 2026-10-15 theo ngày của từng hồ sơ; tài liệu này không xác nhận trạng thái dịch vụ tại
thời điểm người đọc mở file. Không chép giá trị mật khẩu, token hoặc khóa vào tài liệu.

## 1. Khởi tạo phạm vi và kế hoạch — 2026-10-11

1. Xác định kiến trúc IDP trên một máy chủ: Backstage làm cổng phát triển,
   Keycloak quản lý đăng nhập, GitHub chứa mã nguồn, Docker Hub chứa image;
   ứng dụng monolithic dự kiến chạy bằng Docker và microservice dự kiến chạy
   trên K3s qua Argo CD.
2. Viết roadmap, checklist và các điều kiện nghiệm thu. Quy định repository
   được tạo bằng tài khoản GitHub trung tâm; danh tính người dùng đăng nhập
   Backstage là một ranh giới riêng.

**Tài liệu:** [README kế hoạch](README.md), [roadmap](ROADMAP.md),
[checklist](TASKS.md). Commit khởi đầu: `21d57a7`, tiếp theo `e784ce3`.

## 2. Chuẩn hóa môi trường Backstage — F01–F03, 2026-10-12

1. Sao lưu cấu hình package manager cũ vào thư mục backup cục bộ ngoài Git.
   Bỏ cấu hình Yarn Berry đang hoạt động và chuyển project sang **Node.js 22,
   Yarn Classic 1.22.22** với lockfile tương thích. Giải quyết dependency `got`
   bị tham chiếu tới patch không có sẵn.
2. Cài lại dependency từ đầu, sau đó kiểm tra `yarn install --frozen-lockfile`,
   TypeScript, build frontend/backend, lint, unit test và Chromium E2E. Các
   kiểm tra này đã pass trong biên bản F01/F02.
3. Giữ Backstage New Frontend System, kiểm tra catalog, entity page và
   Scaffolder wizard. Đây là kiểm tra nền tảng; lần kiểm tra F02 dừng trước
   thao tác xuất bản repository.
4. Viết hướng dẫn phát triển local và danh sách đầu vào cho GitHub, Docker Hub,
   SSH, Docker, K3s và Argo CD. Chọn service Node.js 22 với `GET /health` làm
   mẫu ban đầu; việc ghi trong F03 chưa tạo ứng dụng monolithic.

**Lệnh kiểm chứng đã ghi nhận:** `yarn --version`, `yarn install`, `yarn tsc`,
`yarn build:all`, `yarn lint:all` và `yarn test:e2e`.
Xem [biên bản foundation](FOUNDATION_BASELINE.md) và
[hướng dẫn local](LOCAL_SETUP.md).

## 3. Dựng platform bằng Docker Compose — 2026-10-12

1. Tạo [Compose stack](../Platform/docker-compose.yml) gồm Caddy (profile
   `public`), PostgreSQL, Backstage, Keycloak, OIDC metadata adapter, Vault,
   Prometheus, Alertmanager, Grafana, node-exporter, cAdvisor, K3s và job
   `argocd-bootstrap`.
2. Tạo file `Platform/.env` riêng bằng helper; file này và thư mục
   `Platform/.secrets/` được Git bỏ qua. PostgreSQL khởi tạo database/role
   riêng cho Backstage và Keycloak. Named volumes giữ dữ liệu PostgreSQL,
   Vault, monitoring, Grafana và K3s qua lần khởi động lại.
3. Build image Backstage từ source rồi chạy stack. Backstage dùng PostgreSQL
   trong Compose; các cổng quản trị ban đầu bind vào `127.0.0.1`.

```sh
cd END/Platform
python3 scripts/prepare-local-env.py
docker compose pull --ignore-buildable
docker compose build backstage
docker compose up -d
docker compose ps
```

4. Khởi tạo và unseal Vault lần đầu, bật file audit log và KV v2. Vault dùng
   durable file storage, không dùng development mode hay auto-unseal; sau mỗi
   lần Vault khởi động lại, operator phải unseal theo runbook.
5. Chạy K3s một node trong container, tắt Traefik và ServiceLB để không chiếm
   cổng 80/443. Job bootstrap cài Argo CD và áp dụng AppProject giới hạn.
   Biên bản ghi nhận node `Ready` và 7 pod Argo CD `Ready`; lúc đó **chưa có
   Argo CD Application cho ứng dụng được tạo bằng template**.
6. Cấu hình Prometheus scrape 5 target platform; cấu hình Grafana datasource
   Prometheus và Alertmanager với receiver mẫu. Chưa có kênh thông báo sự cố
   thật được chứng minh.

**Bằng chứng:** [runtime validation](../Platform/VALIDATION.md),
[Vault runbook](../Platform/vault/runbooks/initialize-and-unseal.md),
[K3s baseline](../Platform/k3s/README.md) và
[alerting baseline](../Platform/monitoring/alerting/README.md).

## 4. Cấu hình Keycloak OIDC cho Backstage — A01, 2026-10-12

1. Import realm `backstage`, tạo confidential client `backstage` và tài khoản
   thử nghiệm. Đăng ký OIDC backend provider cùng trang đăng nhập theo New
   Frontend System; bỏ guest sign-in.
2. Dùng `emailMatchingUserEntityProfileEmail` để ánh xạ tài khoản Keycloak
   sang catalog User. Tài khoản mẫu ánh xạ đến `user:default/backstage-admin`
   thuộc `group:default/backstage-users`; user không có catalog entity bị từ chối.
3. Giữ client/session secret ở backend. Dùng backchannel nội bộ và OIDC
   metadata adapter để container Backstage gọi Keycloak đúng địa chỉ nội bộ.
4. Thêm permission policy tập trung: từ chối người ẩn danh và guest cũ tạo
   Scaffolder task. Các quyết định quyền khác vẫn cần hoàn thiện ở O02.
5. Kiểm thử trình duyệt đăng nhập, catalog/template, đăng xuất và user không
   được ánh xạ; kiểm tra task ẩn danh trả 401 và guest cũ trả 403.

**Bằng chứng:** [ADR 0001](../Platform/adr/0001-keycloak-backstage-authentication.md),
[hướng dẫn đăng nhập](../Platform/KEYCLOAK_LOGIN.md) và
[biên bản runtime](../Platform/VALIDATION.md). Đăng xuất Backstage chưa kết thúc
toàn bộ phiên SSO trên trình duyệt.

## 5. Công bố HTTPS qua Caddy — 2026-10-12

1. Bật Compose profile `public`, cho Caddy nhận cổng 80/443 và giữ các cổng
   dịch vụ trực tiếp ở loopback. Cấu hình chuyển HTTP sang HTTPS và chứng chỉ
   Let's Encrypt cho IP công khai của portal.
2. Chỉnh URL/callback/web origin của Keycloak client hiện có theo URL portal
   công khai. Route `/realms/*` và `/resources/*` đến Keycloak; các route
   portal còn lại đến Backstage.
3. Bổ sung hostname HTTPS riêng cho Keycloak Admin, Vault, Grafana, Argo CD,
   Prometheus và Alertmanager. Prometheus/Alertmanager dùng Basic auth tại
   Caddy; tài khoản quản trị từng công cụ vẫn là tài khoản riêng, chưa phải
   SSO Keycloak cho tất cả công cụ.
4. Kiểm tra chứng chỉ, redirect, đăng nhập portal và truy cập các giao diện
   công cụ. Biên bản ngày 2026-10-12 ghi nhận các kiểm tra này thành công.

**Cấu hình/bằng chứng:** [Caddyfile](../Platform/proxy/Caddyfile),
[hướng dẫn proxy](../Platform/proxy/README.md),
[biên bản runtime](../Platform/VALIDATION.md). Commit proxy ban đầu: `40270c0`.

## 6. Cấu hình xuất bản GitHub trung tâm và template microservice đầu tiên — S01-MICRO, 2026-10-13

1. Cấu hình GitHub integration token và owner trung tâm trong backend/private
   environment. Wizard không nhận owner hoặc publishing token từ developer.
   Backend action `portal:github:repo-target` lấy target cố định, kiểm tra actor
   và catalog group; đường `publish:github` cũng có guard ở backend.
2. Tạo và đăng ký template Microservice. Phiên bản đầu tiên tách app root và
   GitOps root, mỗi root xuất bản thành một repository riêng. Workflow lúc này
   chỉ kiểm tra cấu trúc, chưa build/push image.
3. Validate descriptor, input sai, render root độc lập và wizard trên portal.
   Một task thực tế từ user Keycloak đã tạo hai repository private trong tài
   khoản trung tâm và đăng ký catalog component thành công.

**Bằng chứng:** [S01-MICRO](Manh/evidence/S01-MICRO.md),
[ADR 0002](../Platform/adr/0002-microservice-template-and-central-publishing-boundary.md).
Kết quả live này chứng minh khả năng xuất bản; A03/A04 trong
[TASKS.md](TASKS.md) vẫn mở vì chưa đạt toàn bộ ma trận credential, quyền và lỗi.

## 7. Thêm ba runtime và Kubernetes skeleton — K01, 2026-10-13

1. Wizard hỗ trợ Node.js, Python và Java. Mỗi mẫu có Dockerfile, test và
   endpoint `GET /health` trên cổng 8080; image chạy không dùng root.
2. Thêm Deployment, ClusterIP Service, Kustomize, probe và resource
   requests/limits. Manifest ban đầu dùng image `:bootstrap` làm placeholder.
3. Render bằng action Backstage thật; build/test cả ba image và kiểm tra HTTP
   200 từ container; `kubectl kustomize` và `kubectl apply --dry-run=client`
   chấp nhận manifest. Dry-run **không tạo workload thật**.

**Bằng chứng:** [K01](Manh/evidence/K01.md),
[ADR 0003](../Platform/adr/0003-microservice-runtime-skeleton-and-gitops-image-field.md).
Commit tương ứng: `7a28dc5`.

## 8. Chuyển sang shared GitOps cho ứng dụng nhiều service — K01B/K02, 2026-10-13

1. Chốt lại kiến trúc: **một repository code cho mỗi ứng dụng**; mỗi ứng dụng
   có thể chứa nhiều `services/<service>`; **một repository GitOps dùng chung**
   chứa `apps/<app>`. Mỗi ứng dụng dự kiến có namespace `demo-<app>` và một
   Argo CD Application riêng. Quyết định này thay thế thiết kế hai repository
   riêng cho mỗi ứng dụng ở các tài liệu cũ.
2. Viết các backend action render app đa service và GitOps path. Kiểm tra hai
   ứng dụng mẫu, trong đó một ứng dụng có Node.js và Python; cả ba image mẫu
   build/test/health thành công và manifest qua Kubernetes dry-run. Đây là
   **K01B local**, chưa phải triển khai K3s.
3. Tạo repository GitOps chung private. Template mới chỉ gọi một
   `publish:github` để tạo app repository; action
   `portal:microservice:reserve-gitops-path` ghi đúng `apps/<app>` vào repo
   chung, kiểm tra collision/ownership và cho phép retry không tạo commit thừa.
4. Chạy task Backstage thực tế: tạo app repository hai service, reserve path
   trong shared repo và đăng ký catalog component. GitHub, PostgreSQL và
   catalog đều được kiểm tra; retry cùng đầu vào trả `already-reserved`.

**Bằng chứng:** [ADR 0004](../Platform/adr/0004-shared-gitops-multiservice-apps.md),
[K01B](Manh/evidence/K01B.md), [K02](Manh/evidence/K02.md). Commit K01B:
`0e54000`. K02 đã có bằng chứng live nhưng các bước Docker Hub, cập nhật image
và Argo CD sync chưa được nghiệm thu.

## Ảnh chụp tiến độ đến 2026-10-13

- Checklist hoàn tất: **F01–F03, A01, K01, K01B, K02**. Phần S01-MICRO đã có
  nghiệm thu riêng, nhưng task S01 tổng vẫn mở vì monolithic chưa xong.
- Hạ tầng Backstage/Keycloak/Vault/monitoring/K3s/Argo CD đã có biên bản chạy.
  Một ứng dụng microservice đã được tạo repository và GitOps path; chưa có
  bằng chứng ứng dụng đó chạy trên K3s.
- Chưa hoàn tất: A02–A04 toàn diện, S02/S03, monolithic M01–M04,
  microservice K03–K06, readiness O01–O04 và AI Ops AI01–AI07. Xem
  [TASKS.md](TASKS.md) để lấy điều kiện nghiệm thu hiện hành.
- Một số file cũ như [ROADMAP.md](ROADMAP.md), [LOCAL_SETUP.md](LOCAL_SETUP.md)
  và [Architecture.md](../Platform/Architecture.md) còn mô tả GitOps repo
  riêng cho từng app. Dùng ADR 0004 và TASKS.md khi tiếp tục triển khai.

## 9. Hoàn thiện CI, GitOps updater và triển khai thử — 2026-10-14 đến 2026-10-15

- S02 đã cấp hai Docker Hub Actions secrets trong backend và chỉ bật image CI
  sau khi xác nhận đủ metadata; có bằng chứng scaffold/bootstrap thật.
- K03 đã chạy build/push từng service, chỉ rebuild service thay đổi và ghi
  SHA tag/digest. Build lỗi và token registry lỗi đã được thử và khôi phục.
- K04 đã cập nhật image field trong repo GitOps chung bằng GitHub Actions OIDC;
  token ghi GitOps ở backend. Cập nhật chọn lọc và rollback state GitOps đã thử.
- S03-MICRO đã có evidence retry/collision/catalog recovery và Argo recovery.
- K05 đã có hai service trong app `k03live-1014b` chạy `Synced Healthy` trên K3s;
  repo deploy key chỉ đọc và Argo OIDC/default-deny đã được kiểm chứng một phần.
  Task vẫn Doing vì còn registry creator bất biến và ma trận quyền admin/A/B.

Bằng chứng: [S02](Thuc/evidence/S02.md), [K03](Manh/evidence/K03.md),
[K04](Manh/evidence/K04.md), [K05](Manh/evidence/K05.md),
[S03-MICRO](Manh/evidence/S03-MICRO.md). Các kết quả này thay thế trạng thái
K03–K05 chưa triển khai trong ảnh chụp cũ, nhưng không hoàn tất K06/AI07.

## 10. Bổ sung và triển khai phần việc Thực — 2026-10-15

- Bổ sung OIDC resolver kiểm tra issuer/sub/email_verified, binding identity
  bất biến, project registry và audit lưu database. Project mới được ghi nhận
  creator từ backend; creator của app lịch sử không được tự suy từ email.
- Bổ sung creator/task guard và permission policy default-deny; kiểm tra
  credential GitHub có timeout và lỗi đã lược thông tin nhạy cảm.
- Chuẩn bị AI Ops backend/UI, adapters có scope, local Ollama và incident
  fixture; user đã chọn model cục bộ. Chưa nghiệm thu AI trên hai blueprint.
- Tạo backup Backstage/Keycloak mode 600; restore thử Backstage vào database
  tạm có 104 bảng sau khi thêm registry thành công. Script Keycloak groups mapper chạy idempotent,
  giữ backup client riêng và xác minh bootstrap administrator membership.
- Đã deploy Backstage mới, readiness pass; restart giữ registry hashes và số
  bản ghi catalog/task/session. Backend 114 tests, tsc/lint/build và 4 browser
  tests trên URL thật đều pass. Quét configured credential không có match.
- Task thật tạo private repo `Ch3nT0/thuc-live-1015`, reserve shared GitOps path,
  provision Docker Hub secrets và register catalog. Creator/task/repo ID được
  lưu trong PostgreSQL. Chưa tạo Argo Application; trạng thái `access-pending`.
- Model 3B timeout CPU; chuyển local 1.5B. Lần đầu bị log injection ảnh hưởng;
  đã loại text tự do khỏi prompt, khóa evidence IDs và rerun fixture thành công
  ở mức phát hiện triệu chứng; chưa đủ nguyên nhân gốc/bad deployment/infra.
- Lệnh áp Argo RBAC runtime bị từ chối, giữ source patch và ghi chưa áp.
  M04/K06 chưa có theo người dùng; AI07 tiếp tục chờ. Native tool SSO/ACL,
  monitoring isolation, migration creator cũ và ma trận revoke/A/B còn mở.

Chi tiết, lệnh kiểm tra và tiến độ runtime:
[evidence theo từng task của Thực](Thuc/evidence/README.md).
Contract và cách kiểm tra lại: [bàn giao Thực](Thuc/HANDOVER.md).
Các task còn thiếu gate vẫn giữ trạng thái mở.

## 11. Dọn phần kiểm thử và tách evidence — 2026-10-16

- Theo yêu cầu người dùng, bỏ các file test mới, script evaluation/verification,
  service `aiops-sample` và cấu hình Prometheus chỉ dành cho demo.
- Giữ code chức năng identity/registry/authorization/AI Ops, Ollama/Loki thật
  và các helper backup/deploy/Keycloak phục vụ vận hành.
- Chuyển nhật ký tổng/JSON tạm thành các file evidence riêng A02, A03, A04,
  S02, O02, AI01–AI07; giữ kết quả và giới hạn theo từng task như evidence Mạnh.
- Kết quả 114 backend tests/4 browser tests là lịch sử trước khi dọn, không
  phải số test hiện còn trong source. Không đóng thêm task vì việc dọn này.

## 12. Biến runtime qua Vault và tự động hóa onboarding — 2026-12-04

- Đưa Vault vào dùng làm nguồn duy nhất cho biến runtime của app được tạo ra:
  - Monolithic đọc `kv/apps/mono/<app>` qua host helper (AppRole `mono-runtime`).
  - Microservice đọc `kv/apps/micro/demo-<app>/<service>` qua External Secrets Operator.
- Mỗi dự án chỉ đọc được path của mình. Đã kiểm chứng trên production: đọc chéo
  và đọc `kv/platform` đều bị 403.
- Thêm tab **Runtime config** trong Backstage, cho chủ dự án hoặc admin xem, Reveal
  (có audit), thêm, sửa, xóa biến và bấm Apply.
- Bật chế độ Vault cho 3 app mono hiện có và cho app micro `k05-rbac-1019a`
  (GitOps PR #5).
- Sửa lỗi `ECONNREFUSED 127.0.0.1:8081` khi Backstage khởi động.
- Gộp thêm việc của các phiên khác: tự động cấp host mono, onboarding user, gỡ app,
  cập nhật status mono và evidence bàn giao của Thuận.
- PR #1 đã merge vào `master` (`49d858e`). Test: backend 252 pass, app 16 pass,
  mono 19 pass, `tsc` pass.
- Còn mở: kiểm tra tab Runtime config trên UI, và bật cho các app micro khác.

Chi tiết: [evidence biến runtime qua Vault](Manh/evidence/RUNTIME_VARIABLES_VAULT.md).
