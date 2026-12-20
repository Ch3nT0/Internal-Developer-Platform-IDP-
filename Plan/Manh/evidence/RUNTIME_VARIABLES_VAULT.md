# Biến runtime qua Vault cho app Monolithic và Microservice

**Ngày:** 2026-12-04. **Trạng thái:** Đã merge vào `master` (PR #1, merge commit
`49d858e`). Đã chạy trên production. Còn mở: kiểm tra trên UI (xem mục 7).

Không ghi giá trị token, mật khẩu, unseal key hoặc nội dung `.env` vào tài liệu này.

## 1. Vấn đề ban đầu

- Vault đã có trong `docker-compose.yml` nhưng chưa được dùng cho việc gì.
- App mono và micro do Backstage tạo ra **không có nguồn biến runtime nào**.
  GitHub Secrets/Variables chỉ phục vụ CI (Docker Hub, SSH, GitOps), không phải
  biến của container đang chạy.

## 2. Thiết kế đã chọn

Vault là nguồn duy nhất cho biến runtime. Mỗi dự án có path riêng:

| Loại app | Path KV v2 | Cách app nhận biến |
|---|---|---|
| Monolithic | `kv/apps/mono/<app>` | Host helper đăng nhập AppRole `mono-runtime`, đọc path, truyền vào container bằng `--env-file` |
| Microservice | `kv/apps/micro/demo-<app>/<service>` | External Secrets Operator đồng bộ vào Secret `<app>-<service>-runtime`; Deployment nạp bằng `envFrom` |

Quy tắc chung cho tên và giá trị biến (helper, backend và UI dùng cùng một luật):

- Tên khớp `^[A-Z][A-Z0-9_]{0,63}$`.
- Cấm các tên `PORT`, `METRICS_PORT`, `APP_VERSION`, `APP_NAME`, `SERVICE_NAME`,
  `APP_ENVIRONMENT` và mọi tên bắt đầu bằng `PLATFORM_`.
- Giá trị chỉ một dòng, dài tối đa 2048 ký tự. Mỗi path có tối đa 64 biến.

## 3. Các giai đoạn đã làm

### Giai đoạn 1: Nền tảng Vault

- Policy:
  - `runtime-mono-read`: chỉ đọc `kv/data/apps/mono/*`.
  - `runtime-micro-read`: policy dạng template. Mỗi namespace chỉ đọc được path
    `apps/micro/<namespace của chính nó>/*`.
  - `runtime-backstage`: được tạo, đọc và sửa trong `kv/apps/*`, không có quyền xóa.
- Script `vault/scripts/configure-runtime-secrets.sh` có các lệnh `setup`,
  `setup-mono`, `setup-micro`, `setup-backstage`, `rotate-mono-secret-id` và `seed-micro`.
- AppRole `mono-runtime`:
  - Token sống 60 giây, chỉ dùng được từ `127.0.0.1` và gateway Docker.
  - Credential nằm ở `/opt/idp/vault`, chủ `root:mono-deploy`, quyền `0640`.
- Kubernetes auth role `micro-runtime`:
  - Chỉ nhận ServiceAccount `runtime-secrets-reader` trong các namespace `demo-*`.
  - Audience phải là `vault`.
- Vault có IP tĩnh `172.31.0.200` trong compose, vì pod K3s không phân giải được DNS của Docker.
- Thêm alert Prometheus `VaultSealed`.

### Giai đoạn 2: Microservice (ESO)

- `k3s/provision-vault-token-reviewer.sh` tạo ServiceAccount cho TokenReview.
- `k3s/bootstrap-external-secrets.sh` cài ESO 2.15.0, rồi tạo Service và
  EndpointSlice `vault.external-secrets.svc` trỏ tới Vault.
- `bootstrap-microservice-app.sh` tạo ServiceAccount `runtime-secrets-reader` và
  SecretStore `vault-runtime` trong từng namespace app. Script cũng thêm
  `ExternalSecret` vào whitelist của AppProject.
- Scaffolder sinh thêm `runtime-secret.yaml` (ExternalSecret, refresh 1 phút).
  Deployment có `envFrom` với `optional: true`, nên app vẫn chạy được khi chưa có biến.

### Giai đoạn 3: Monolithic (host helper)

- Chế độ này phải bật mới chạy: đặt `MONO_RUNTIME_SECRETS=vault` trong `deploy.conf`.
- Helper xử lý theo thứ tự:
  1. Đăng nhập AppRole và đọc path của app. Token được truyền qua file header,
     không truyền qua tham số dòng lệnh.
  2. Kiểm tra tên và giá trị biến, rồi thu hồi token.
- Vault trả 404 nghĩa là app chưa có biến. Mọi lỗi khác làm helper dừng và
  **giữ nguyên container đang chạy**.
- Container được gắn label `mono.runtime-env-sha`. Khi biến đổi, lần deploy sau
  sẽ tạo lại container, kể cả khi image không đổi.
- `allocate.sh` ghi `MONO_RUNTIME_SECRETS` vào `deploy.conf` cho mọi app mới.
  `install-host.sh` tự bật chế độ này khi đã có credential.

### Giai đoạn 4: Tab "Runtime config" trong Backstage

Chỉ chủ dự án hoặc admin dùng được tab này.

- **Xem danh sách:** chỉ hiện tên biến, giá trị luôn ẩn.
- **Reveal:** hiện một giá trị trong 30 giây. Mỗi lần reveal được ghi audit.
- **Thêm, sửa, xóa:** ghi bằng check-and-set. Nếu người khác vừa sửa, API trả 409
  và UI tự tải lại.
- **Apply:**
  - Mono: chạy lại workflow `ci.yaml@main`, UI hiện link tới lần chạy.
  - Micro: force-sync ExternalSecret, chờ đồng bộ xong, rồi restart Deployment
    bằng ServiceAccount riêng `backstage-runtime-restarter`. SA này chỉ có quyền
    trong các namespace `demo-*`, không đọc được Secret, không xóa được gì.
- Audit ghi các sự kiện `runtime.set`, `runtime.delete`, `runtime.reveal` và
  `runtime.apply`, chỉ kèm app, service và tên key, không bao giờ kèm giá trị.
- Backend:
  - Logic Vault và Apply ở `runtimeConfig.ts`, các route ở `runtimeConfigRouter.ts`.
  - Loại app lấy từ annotation catalog `portal.doan.dev/delivery`, không lấy từ request.
- Frontend: `RuntimeConfigPanel.tsx`.
- Bật tab bằng overlay `vault/compose-backstage-runtime.yml`. Overlay này đặt IP
  tĩnh `172.31.0.210` cho Backstage và mount credential vào `/run/secrets`.

### Sửa lỗi đi kèm

- Backstage báo `ECONNREFUSED 127.0.0.1:8081` lúc khởi động. Nguyên nhân là provider
  OIDC `development` trong `app-config.yaml`. Đã sửa bằng cách trỏ
  `auth.providers.oidc.development.metadataUrl` trong `app-config.compose.yaml`
  sang metadata thật. Sau khi khởi động lại, log không còn lỗi.

## 4. Đã áp dụng trên production

- Đã chạy `setup`, `setup-backstage`, cài ESO và tạo restarter. Backstage đã được
  build lại với overlay.
- Ba app mono hiện có đã bật `MONO_RUNTIME_SECRETS=vault`: `mono-live-1021a`,
  `mono-python-1022a`, `orders-mono`. `/opt/idp/allocator.conf` cũng đã bật nên
  app mới tự có.
- Đã cài lại `/opt/idp/bin/mono-deploy-helper` và `mono-allocate`. Bản cũ lưu ở
  `/opt/idp/backup/`.
- App micro `k05-rbac-1019a`:
  - Đã seed Vault và merge GitOps PR #5 (`aa23187e`).
  - Argo CD báo Synced/Healthy, ExternalSecret ở trạng thái Ready.
  - Pod nhận được `PLATFORM_RUNTIME_CONFIG`.

## 5. Kiểm tra tách biệt giữa các dự án

| Kiểm tra | Kết quả |
|---|---|
| Hai container mono A và B | Mỗi container chỉ nhận biến của mình |
| Hai namespace micro `demo-isoa` và `demo-isob` | Mỗi namespace chỉ nhận biến của mình. Đọc path của namespace kia bị 403 |
| Đọc `kv/platform` bằng credential runtime | 403 |
| Sai ServiceAccount, namespace hoặc audience | Bị từ chối |
| AppRole của Backstage đọc `platform`, xóa metadata, gọi `sys` | 403 |
| Dùng credential Backstage từ IP của host | Bị từ chối |
| Restarter đọc Secret, truy cập Argo CD, xóa tài nguyên | 403 |
| Gọi route runtime khi chưa đăng nhập | 401 |

## 6. Test

| Test | Kết quả |
|---|---|
| `yarn tsc` | Pass |
| Backend | 252 pass, 10 skip |
| App | 16 pass |
| Helper và allocator mono (Python) | 19 pass |

Đã quét secret trên toàn bộ diff và không thấy secret thật. Các chỗ khớp mẫu chỉ
là token giả trong test và chuỗi dùng để kiểm tra định dạng key.

## 7. Git

- Branch `feat/automate-onboarding-allocation` có 5 commit:
  - `1501ebf`: tự động cấp host mono, onboarding và bootstrap micro.
  - `fd2901b`: sửa policy để scaffolder được gọi `allocate-host`.
  - `2bba7c3`: admin gỡ app khỏi catalog và xóa app bằng một lệnh.
  - `9cea61b`: biến runtime qua Vault, giai đoạn 1 đến 4.
  - `83760eb`: cập nhật status và onboarding mono, kèm evidence bàn giao của Thuận.
- PR #1 vào `master`: 76 file, +5889/−208. Merge commit `49d858e`.
- Không commit `.env`, `.secrets/` hoặc `.kube/`.

## 8. Việc còn mở

- [ ] Kiểm tra trên UI: vào tab **Runtime config** của một app, thêm biến, bấm
  **Apply**, rồi kiểm tra biến trong pod hoặc container:
  ```bash
  kubectl -n demo-<app> exec deploy/<app>-<service> -- env | grep <TÊN_BIẾN>
  docker exec <container> env | grep <TÊN_BIẾN>
  ```
- [ ] Các app micro khác (ngoài `k05-rbac-1019a`): chạy lại
  `bootstrap-microservice-app.sh`, `configure-runtime-secrets.sh seed-micro` và
  regenerate manifest GitOps để có ExternalSecret.

## Tài liệu liên quan

- [Runbook biến runtime](../../../Platform/vault/runbooks/runtime-secrets.md)
- [Vault README](../../../Platform/vault/README.md)
- [Vận hành Microservice GitOps](../../../Platform/k3s/runbooks/microservice-gitops-operations.md)
- [Monolithic deploy README](../../../Platform/deploy/monolithic/README.md)
