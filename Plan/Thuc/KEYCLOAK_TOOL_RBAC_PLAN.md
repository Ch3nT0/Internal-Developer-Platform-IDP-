# Kế hoạch Keycloak SSO và phân quyền các tool theo project

**Trạng thái:** Doing — Backstage đã qua ma trận A/B direct API; Argo CD
đã qua ma trận A/B/admin cho app `k05-rbac-1019a`; Grafana/Vault và tenant
boundary monitoring chưa nghiệm thu. **Chủ trì:** Thực (identity/O02),
Mạnh (Argo CD/K3s), người phụ trách monitoring và Vault cùng tích hợp.

## 1. Quy tắc truy cập đích

- `platform-admin`: xem mọi project trên Backstage, Argo CD, Grafana, Vault,
  metrics và alerts. Quyền sửa/xóa vận hành phải được cấp bằng role riêng;
  quyền *xem tất cả* không tự động cấp quyền sửa mọi thứ.
- `project-user`: chỉ xem project do chính tài khoản đó tạo, kể cả khi biết
  URL/API của project khác. Mặc định chỉ đọc; hành động deploy, sync, sửa
  secret, mute alert hoặc đổi phân quyền cần role bổ sung được duyệt riêng.
- `anonymous`, tài khoản chưa map vào catalog, tài khoản bị vô hiệu hóa: không
  xem được project nào. Các tài khoản local/root hiện có chỉ dùng break-glass,
  không dùng cho truy cập hằng ngày; audit mọi lần sử dụng.
- “Do chính tài khoản tạo” được xác định bằng Keycloak `sub` bất biến ghi lúc
  scaffold (`createdBySub`), không dựa vào tên hiển thị, email hay GitHub
  owner. Admin chuyển giao project bằng thao tác có audit; không tự đổi creator
  khi user đổi email hoặc nhóm. Nếu tương lai cần team cùng xem, thêm chính
  sách chia sẻ riêng, không ngầm nới quy tắc này.

## 2. Hiện trạng và ranh giới bảo mật

Realm `backstage` đã có client Backstage và Argo CD. Grafana và Vault
chưa được nghiệm thu SSO; Prometheus/Alertmanager public dùng chung một Basic
Auth tại Caddy. Một mật khẩu Basic Auth hoặc việc ẩn link trên portal không thể
giới hạn dữ liệu theo project. Shared Prometheus hiện thu metrics hạ tầng chung;
AppProject `demo` hiện cho phép namespace `demo-*`, chưa phải ranh giới riêng
cho từng app.

Keycloak sẽ xác thực và phát claim. **Mỗi tool hoặc lớp API đứng trước nó phải
tự kiểm tra quyền theo project**; không coi đăng nhập SSO là đã phân quyền.
Giữ endpoint user bị chặn cho đến khi tool tương ứng vượt kiểm thử truy cập
chéo. Admin vẫn dùng được endpoint vận hành trong giai đoạn chuyển tiếp.

## 3. Contract identity và project

1. Tạo client OIDC riêng cho `grafana`, `vault`, `argocd` và proxy/portal nếu
   cần; mỗi client có redirect URI, audience, secret và logout callback riêng.
   Chuẩn hóa claim `sub`, `groups` và token lifetime; không phát credential
   của tool này sang tool khác. Keycloak group `/platform-admins` cấp quyền
   xem tất cả; nhóm/role project được provision theo project ID bất biến.
2. Backend lưu registry `projectId → createdBySub, appRepoId, catalog entity,
   GitOps path, namespace, Argo AppProject/Application, Grafana org,
   Vault path, metrics/alerts tenant`. `projectId` được tạo và validate ở
   backend, không nhận từ header/URL do client tự khai. Chỉ admin được sửa
   mapping; thay đổi có actor, thời gian, lý do và trước/sau.
3. Sau khi scaffold thành công, provision quyền ở các tool theo workflow
   idempotent. Nếu một bước thất bại, project ở trạng thái `access-pending`;
   user không được vào tool chưa được khóa đúng. Retry tiếp từ checkpoint,
   thu hồi quyền/tokens khi project bị xóa hoặc chuyển giao.

## 4. Ma trận thực hiện theo tool

| Tool | Đăng nhập và ranh giới project | Việc cần làm |
| --- | --- | --- |
| Backstage | Keycloak OIDC hiện có; backend permission policy kiểm tra `createdBySub` ở list, detail, task, AI report và API. Admin xem tất cả. | Bỏ mọi đường đọc chéo qua entity ref, task ID và direct API; kiểm tra catalog query/filter không rò metadata. |
| Keycloak Admin | Chỉ operator quản trị realm; `project-user` dùng luồng login, không vào admin console. | Tách tài khoản admin vận hành khỏi user thường; role quản trị tối thiểu và audit. |
| Argo CD | Keycloak OIDC; mỗi app một AppProject và Application với namespace `demo-<app>`. Project role `get` chỉ gắn group của creator; admin có role đọc toàn bộ. | Đặt default RBAC không cấp `applications get` toàn cục; chặn logs/exec/sync/update ngoài role; giới hạn repo và namespace ở AppProject, kiểm tra GitOps `apps/<app>` bằng backend vì AppProject không thay thế kiểm tra path. |
| Grafana OSS | Generic OAuth từ Keycloak; mỗi project một Grafana organization, chỉ creator được đưa vào org đó với Viewer; server admin xem/chuyển giữa mọi org. | Provision org/member/dashboards/datasource theo project; tắt quyền mặc định vào org chung; datasource của org phải trỏ dữ liệu đã cách ly, không trỏ thẳng shared Prometheus toàn quyền. |
| Vault OSS | OIDC từ Keycloak; ACL theo `kv/projects/<projectId>/...`, creator chỉ `read/list` đúng path, admin policy xem toàn bộ. | Tách token người và token workload; policy KV v2 phải phủ `data` và `metadata` đúng phạm vi, không cấp list ở parent có thể lộ tên project khác; test direct API và UI. Vault OSS dùng path ACL, không giả định có Enterprise namespaces. |
| Prometheus | Shared instance chỉ admin/operator truy cập trực tiếp. User xem metrics của project qua endpoint/datasource đã cách ly. | Quyết định và kiểm thử phương án cách ly trước khi mở UI/API cho user: instance riêng mỗi project hoặc query service xác thực Keycloak và cưỡng chế tenant ở mọi endpoint (PromQL, series, labels, metadata, exemplars). Không dùng dashboard filter làm ranh giới. |
| Alertmanager | Shared instance chỉ admin/operator truy cập trực tiếp cho đến khi có tenant boundary. | User xem alert của project qua Grafana/portal hoặc Alertmanager riêng theo project; chặn API tạo alert/silence cho user read-only. Không tái dùng Basic Auth chung như quyền project. |

Grafana organizations cách ly dashboard, alert và datasource; folder permission
một mình không bảo vệ truy vấn tới datasource chung. Prometheus cho người có
quyền HTTP truy cập toàn bộ time series; Alertmanager HTTP còn cho tạo/xóa
silences. Vì vậy **không mở raw Prometheus/Alertmanager cho project-user** khi
chưa có tầng tenant đúng nghĩa. Các giới hạn này dựa trên tài liệu chính thức:
[Grafana organizations](https://grafana.com/docs/grafana/latest/administration/organization-management/),
[Grafana authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/),
[Argo CD project roles](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/),
[Vault OIDC](https://developer.hashicorp.com/vault/docs/auth/jwt),
[Vault ACL](https://developer.hashicorp.com/vault/docs/concepts/policies/),
[Prometheus/Alertmanager security model](https://prometheus.io/docs/operating/security/).

## 5. Thứ tự triển khai và nghiệm thu

1. **Identity:** chốt `createdBySub` và registry, tạo Keycloak clients/groups,
   xác minh token/claim, login/logout, session expiry và user bị disable.
2. **Portal, Argo CD, Vault:** áp policy backend, OIDC, AppProject per app và
   Vault ACL; chạy migration cho các app cũ (creator phải được xác minh bởi
   admin, không suy từ GitHub username). Giữ admin fallback có audit.
3. **Monitoring:** tách Grafana org/datasource. Đo tài nguyên để chọn
   Prometheus/Alertmanager riêng mỗi project hoặc tenant gateway có kiểm thử
   query bypass; chỉ khi đạt mới cấp user route tương ứng. Gỡ Basic Auth
   dùng chung khỏi luồng user, nhưng không làm mất đường admin vận hành.
4. **Ma trận test:** dùng admin, user A (tạo project A), user B (tạo project B),
   anonymous và user đã bị thu hồi. Với từng tool thử UI, deep link, REST/API,
   list/search, metrics query, logs, Vault `read/list` và Argo `get/logs/sync`.
   Admin xem A+B; A chỉ thấy A; B chỉ thấy B; user thường bị từ chối mọi
   mutation. Kiểm tra chuyển giao, xóa project, token hết hạn, rollback và
   không có secret/token trong log/evidence.

**Done khi:** toàn bộ ma trận có bằng chứng HTTP/status và ảnh chụp đã che
nhạy cảm; không có endpoint raw nào để user A đọc project B. O02 chưa được
đánh dấu Done chỉ vì SSO đã đăng nhập được.
