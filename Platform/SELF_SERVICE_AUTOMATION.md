# Tự động hóa onboarding và cấp phát ứng dụng

Cập nhật: 2026-12-04 · Nhánh: `feat/automate-onboarding-allocation`

Từ 2026-12-04, thêm developer mới hay tạo app mới không còn cần admin chạy lệnh
trên server. Bốn bước thủ công cũ đã được tự động hóa, đã chạy thật trên
`161.97.177.77` và đã kiểm chứng end-to-end bằng một user hoàn toàn mới.

| Việc | Trước | Sau |
| --- | --- | --- |
| Thêm developer | Tạo user Keycloak → sửa `org.yaml` → review Git → reload Backstage | Chỉ tạo user Keycloak (tick *Email verified*); catalog User có sau ~1 phút |
| Port cho app Monolithic | Admin SSH vào host, tự chọn port, viết `/opt/idp/apps/<app>/deploy.conf` | Bước `allocate-host` trong template tự cấp port trước khi tạo repo |
| URL công khai cho app | Admin tự thêm route proxy cho từng app Monolithic; URL không hiện trong Backstage | Monolithic: `https://<PUBLIC_HOST>/mono/<app>/` (Caddy định tuyến động qua network `mono-apps`); Microservice: `/apps/<app>/<service>/`. Cả hai hiện ở thẻ Links trong Overview của component |
| Đưa app Microservice lên K3s (OP-24) | Admin chạy `bootstrap-microservice-app.sh` sau build đầu tiên | Timer `idp-auto-bootstrap` tự chạy khi mọi image đã có tag SHA |
| Quyền xem Argo CD cho người tạo app (OP-21) | Admin xuất bản ghi registry rồi chạy script | Cùng timer cấp ngay sau bootstrap |
| Gỡ app (OP-29) | Nhiều lệnh tay; admin không gỡ được khỏi catalog | `scripts/remove-app.sh <app> --yes` + nút *Unregister entity* cho admin |

## 1. Các luồng

### Thêm developer

1. Admin vào Keycloak → realm `backstage` → Users → Add user: username, email,
   tick **Email verified**, đặt mật khẩu.
2. Keycloak tự đưa user vào group mặc định `backstage-users`.
3. Module `portal-keycloak-users` trong Backstage
   ([keycloakUserProvider.ts](backstage/packages/backend/src/keycloakUserProvider.ts))
   đồng bộ mỗi phút: tạo `user:default/<username>`, thuộc group
   `backstage-users`, gắn annotation `portal.idp/keycloak-sub` = ID Keycloak.
4. Developer đăng nhập được ngay. Tắt hoặc xóa user trong Keycloak thì catalog
   User tự gỡ ở lượt đồng bộ sau.

User đã khai báo trong `examples/org.yaml` được giữ nguyên; module bỏ qua email
hoặc tên đã có từ nguồn khác. Chỉ dùng `org.yaml` cho tài khoản cần Group khác
`backstage-users`.

### Tạo app Monolithic

Template có 6 bước: `app-target` → **`allocate-host`** → `render-app` →
`publish-app` → `provision-delivery` → `register`.

- `allocate-host` chạy trước khi render hay tạo repo: host lỗi thì không có repo
  dở dang.
- Allocator ([allocate.sh](deploy/monolithic/allocate.sh)) khóa bằng `flock`,
  chọn port loopback trống đầu tiên trong dải 18080–18999, bỏ qua port đã ghi
  trong mọi `deploy.conf` và port đang listen.
- Retry task trả về đúng allocation cũ (idempotent).
- Output task ghi port đã cấp, ví dụ `host loopback port 18082`.

### Tạo app Microservice

Sau khi task hoàn tất và CI build xong image cho mọi service, timer
`idp-auto-bootstrap` (2 phút/lần,
[auto-bootstrap-microservices.sh](k3s/auto-bootstrap-microservices.sh)) chạy:

1. `k3s/bootstrap-microservice-app.sh` → namespace, quota, AppProject,
   Application `Synced Healthy`. Khi image còn `:bootstrap`, preflight của
   script thất bại và timer ghi `waiting for first image build`, lần sau thử lại.
2. `k3s/provision-argocd-project-reader.sh` → người tạo vào group
   `/project-<app>-readers`, xem app trong Argo CD (chỉ đọc).
3. Ghi marker `/var/lib/idp/auto-bootstrap/<app>.done`.

Timer chỉ xử lý project thỏa cả 3 điều kiện, để app cũ hoặc app đã cố ý gỡ
không bị dựng lại:

- có bản ghi trong portal registry, tạo sau `AUTO_BOOTSTRAP_SINCE`
  (`/etc/idp/auto-bootstrap.conf`, hiện là `2026-12-04T12:11:30Z`);
- tạo trong vòng 7 ngày gần nhất (`AUTO_BOOTSTRAP_MAX_AGE_DAYS`);
- có `apps/<app>/kustomization.yaml` trên `main` của repo GitOps (app
  Monolithic không bao giờ có).

Không dùng Argo CD ApplicationSet: nó chỉ tạo được Application, không tạo
namespace, quota, AppProject riêng và RBAC; và quét `apps/*` sẽ dựng lại các app
cũ đã cố ý gỡ.

### Gỡ app

```sh
sudo scripts/remove-app.sh <app>                                   # chỉ in kế hoạch
sudo scripts/remove-app.sh <app> --yes [--delete-images] [--release-name]
```

- Microservice: Argo Application/AppProject, namespace `demo-<app>`,
  `apps/<app>` trong repo GitOps, group `project-<app>-readers`, target metrics.
- Monolithic: container `mono-<app>`, image, `/opt/idp/apps/<app>`.
- Cả hai: archive repo GitHub (token không có quyền xóa repo).
- `--delete-images`: xóa repo Docker Hub; `--release-name`: giải phóng tên
  trong registry (bảng audit giữ nguyên).
- Script giữ khóa của timer trong lúc chạy và backup DB trước.
- Cuối cùng admin mở component → ⋮ → **Unregister entity**.

## 2. Mô hình bảo mật

Không thành phần nào được thêm quyền ngoài đúng một việc hẹp.

| Thành phần | Được làm | Không làm được |
| --- | --- | --- |
| Khóa control (chỉ Backstage giữ, forced command `--ssh-control`) | `status <app>`, `allocate <app>` | Deploy; không bao giờ được copy vào repo app |
| Khóa deploy (secret mỗi repo app, `--ssh`) | `deploy`, `status` | Allocate |
| Sudoers `/etc/sudoers.d/mono-deploy-allocate` | `mono-deploy` chạy đúng `/opt/idp/bin/mono-allocate` bằng root | Mọi lệnh root khác |
| Allocator | Port, image `docker.io/<account>/<app>`, network lấy từ `/opt/idp/allocator.conf` (root-owned) | Người gọi không chọn được port, image hay network |
| Client Keycloak `backstage-catalog-sync` | `view-users`, `query-users`, `query-groups` | Mọi quyền ghi; script báo lỗi nếu client có thêm role |
| Annotation `portal.idp/keycloak-sub` | Resolver đăng nhập đối chiếu `sub` | Tài khoản tạo lại cùng email không chiếm được danh tính cũ |
| Policy admin (Keycloak group `/platform-admins`) | Đọc/xóa catalog location, xóa entity | Người dùng thường vẫn bị chặn mọi thao tác ghi catalog |
| Timer `idp-auto-bootstrap` (root trên host) | Gọi lại 2 script đã kiểm chứng | Backstage không nhận kubeconfig hay quyền admin Keycloak |

Quyền ghi admin Keycloak để cấp group Argo nằm trên host, không đưa vào
template, để Backstage không cần quyền đó. Test
`permissionPolicy.test.ts` kiểm tra mọi action dùng trong template đều nằm
trong allowlist.

## 3. Cài đặt một lần

Đã chạy trên server ngày 2026-12-04. Các script idempotent: chạy lại không đổi
dải port hay secret đã có. Chạy bằng root từ `/root/DoAn/END/Platform`.

| Bước | Lệnh | Tạo ra |
| --- | --- | --- |
| Host Monolithic | `sudo MONO_IMAGE_ACCOUNT=ledoanmanh deploy/monolithic/install-host.sh` | `/opt/idp/bin/mono-allocate`, `/opt/idp/allocator.conf`, sudoers hẹp, khóa `.secrets/mono-control`, `MONO_CONTROL_SSH_PRIVATE_KEY_B64` trong `.env` |
| Onboarding Keycloak | `python3 scripts/configure-user-onboarding.py` | Group mặc định `backstage-users`, client `backstage-catalog-sync`, `KEYCLOAK_CATALOG_SYNC_CLIENT_SECRET` trong `.env` |
| Timer Microservice | `sudo k3s/install-auto-bootstrap.sh` | `/etc/idp/auto-bootstrap.conf`, `idp-auto-bootstrap.service` + `.timer` |

Sau bước 1 và 2, deploy lại Backstage bằng `scripts/deploy-thuc.sh`. Backup
`.env` nằm ở `.env.bak.*` (đã thêm vào `.gitignore`).

Allocator hiện có thêm `MONO_RUNTIME_SECRETS=vault` (phần Vault runtime
secrets): app Monolithic mới đọc biến môi trường từ Vault khi deploy; Vault lỗi
thì deploy dừng và giữ container cũ. Xem `vault/runbooks/runtime-secrets.md`.

## 4. Kiểm chứng live (2026-12-04)

Đã chạy live với một user Keycloak mới tạo, một app Microservice và một app
Monolithic thật:

| Luồng | Kết quả |
| --- | --- |
| Onboarding | User tạo trong Keycloak có trong catalog sau ~20 s, đăng nhập portal được |
| Microservice | Task 7/7 bước → CI build → timer tự bootstrap → Argo `Synced Healthy` → health công khai HTTP 200 → user vào `/project-<app>-readers` |
| Monolithic | Task 6/6 bước, tự cấp port loopback → CI test/build/deploy success → container healthy, `/health` và `/version` khớp SHA |
| Quyền Argo CD | Đăng nhập Argo qua Keycloak: creator chỉ thấy app của mình; user khác thấy danh sách rỗng; sync trả 403 |
| Khóa SSH | Khóa control `deploy` → bị từ chối; khóa deploy `allocate` → bị từ chối |
| Smoke O01 sau deploy cuối | 1/1 pass |

Lỗi tìm được khi test live và đã sửa:

- `portal:monolithic:allocate-host` bị permission policy chặn (thiếu trong
  allowlist). Đã thêm, kèm test đối chiếu mọi action của template.
- Admin không gỡ được app khỏi catalog (policy chặn mọi ghi). Đã cho phép admin
  xóa location/entity.
- Timer lỗi khi chạy dưới systemd vì `COMPOSE_FILE` tương đối. Script đã `cd`
  vào thư mục Platform.

Kiểm tra tự động: backend 24 suite / 252 test pass, `tsc` sạch,
`deploy/monolithic/tests` pass.

### Trạng thái sau khi dọn để nghiệm thu lại (2026-12-04)

Mọi app test (14 app, kể cả `k05-rbac-1019a`, `mono-python-1022a`,
`s01micro-mv637kae`) đã được gỡ bằng `scripts/remove-app.sh --yes
--release-name --delete-images` và unregister khỏi catalog. Hệ thống trở về
trạng thái sạch:

- Argo CD chỉ còn AppProject `default`, `demo`; không còn namespace `demo-*`.
- `apps/` của repo GitOps rỗng; không còn container `mono-*`, không còn
  `/opt/idp/apps/*`; dải port 18080–18999 trống hoàn toàn.
- Portal registry: 0 project (tên app cũ dùng lại được); audit giữ nguyên.
- Catalog chỉ còn dữ liệu mẫu (`example-website`, `example-grpc-api`) và user.
- Keycloak còn `backstage-admin`, fixture K05 `k05-user-a`/`k05-user-b`,
  `thuan`; group `backstage-users`, `platform-admins`.
- Docker Hub không còn repo của app test.
- Các repo GitHub test đã archive; xóa hẳn cần token có quyền `delete_repo`.

## 5. Vận hành và xử lý sự cố

| Tình huống | Làm gì |
| --- | --- |
| Xem timer làm gì | `journalctl -u idp-auto-bootstrap -n 50` |
| Xem trước timer sẽ xử lý app nào | `k3s/auto-bootstrap-microservices.sh --dry-run` |
| App Microservice cũ hơn 7 ngày hoặc trước mốc bật | Chạy thủ công OP-24 rồi OP-21 |
| Tạm dừng tự động bootstrap | `systemctl stop idp-auto-bootstrap.timer` (bật lại: `start`) |
| Bước `allocate-host` lỗi | Kiểm `/opt/idp/allocator.conf`, `journalctl -t mono-allocate`, khóa control trong `.env`; rồi Retry task |
| Hết port hoặc quá 200 app | Sửa `MONO_PORT_MAX` / `MONO_MAX_ALLOCATIONS` trong `/opt/idp/allocator.conf` |
| User mới không vào được catalog | `docker compose logs backstage \| grep -i "Keycloak user"`; kiểm user có *Email verified*, thuộc `backstage-users` |
| Rollback Backstage | Image trước lần deploy cuối: `doan-idp-backstage:pre-full-deploy-20261204` |
| Gỡ allocation thử | `rm -rf /opt/idp/apps/<app>` khi chưa có container |

## 6. Việc còn mở

- Push nhánh `feat/automate-onboarding-allocation` lên GitHub (máy chủ chưa có
  credential git của người dùng).
- Xóa hẳn các repo test đã archive nếu muốn (cần quyền `delete_repo`).
- Biến Vault cho app Monolithic mới chưa được chạy với app thật — kiểm khi
  nghiệm thu lại.
- `remove-app.sh` lấy danh sách service để xóa image Docker Hub từ portal
  registry; project tạo trước khi registry lưu `services` cần xóa
  `<app>-<service>` thủ công.
