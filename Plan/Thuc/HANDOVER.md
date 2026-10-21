# Bàn giao phần việc Thực — cập nhật 2026-10-21

## Điểm kiểm tra

- [Evidence theo từng task](evidence/README.md) là nơi kiểm tra kết quả,
  bằng chứng và phần còn mở. [TASKS.md](../TASKS.md) giữ checklist nghiệm thu tổng.
- Baseline A02/O02 đã có trong lịch sử Git; kiểm tra thay đổi mới bằng
  `git status --short` và `git diff` từ `END` trước khi lấy làm mốc triển khai.
- Runtime Backstage đã cập nhật và kiểm chứng; Ollama/Loki phục vụ AI Ops chạy
  private. Service demo, scrape config và code nghiệm thu mới đã gỡ theo yêu cầu.
  Repo/task `thuc-live-1015` được ghi là dấu vết lịch sử; chưa triển khai K3s.

## Contract cho Thuận/Mạnh

Baseline production đã đối chiếu ngày 21/10 trong [O02](evidence/O02.md):
Backstage từ chối anonymous, tách đọc app của creator A và user B ở direct
Catalog/Kubernetes API; user B không thể khởi tạo mutation Scaffolder cho app
của A. Argo CD từ chối mặc định, creator A chỉ `get` app trong AppProject,
user B không `get` được, cả hai không `sync` được; admin xem app. Thuận/Mạnh có
thể dùng các contract đã kiểm chứng này để chạy O03 trong phạm vi portal và
Argo. Không coi Grafana/Vault hoặc raw monitoring là project-scoped.

| Contract | Triển khai hiện tại | Tích hợp tiếp |
| --- | --- | --- |
| Identity | Catalog User + owner group; Keycloak issuer/sub/email_verified; binding bất biến | Bổ sung User/Group bằng quy trình admin; không tự gán app lịch sử |
| Repo target | `portal:github:repo-target`; `repositoryName`, `catalogOwner`; fixed owner backend | Microservice đã chạy; monolithic cần tích hợp cùng guard |
| Publishing | `publish:github` được bọc kiểm tra actor/task/project và credential; không nhận token từ caller | Lỗi credential trả thông báo đã loại secret; không thay credential live để thử lỗi |
| Secrets | `portal:github:provision-actions-secrets`; backend cấp Docker Hub secrets rồi bật CI | Thuận cần chốt SSH secret names/host/known_hosts/key và quyền deploy; action hiện chưa cấp SSH |
| Catalog | `portal:catalog:register`, service credentials sau creator/task guard | Không gọi register trực tiếp bằng user token hoặc mở mutation toàn cục |
| Registry | UUID project, creator issuer/sub, task ID, repo ID, env/services, GitOps path và namespace | Provision external ACL theo checkpoint; chỉ đổi `access-pending` sau test đầy đủ |
| Telemetry | `app`, `service`, `environment`, metrics request/5xx/p95; JSON logs | Instrument app template, bổ sung version/deploy/events/CPU/memory và xác nhận time/labels |
| AI | Backend API và Operations module; local `qwen2.5:1.5b`; report có evidence IDs | Không đưa arbitrary text vào prompt; chưa có mutation tools |

Chi tiết action schema nằm trong source và ADR hiện hành. Các guard mới chỉ
được nghiệm thu live với template microservice, chưa thể xác nhận Thuận tích hợp
được khi M04 chưa tồn tại.

## Kết quả hoạt động đã kiểm chứng

- Identity/publish/owner guard: [A02](evidence/A02.md), [A03](evidence/A03.md),
  [A04](evidence/A04.md); secret provisioning: [S02](evidence/S02.md).
- TypeScript/lint/build, 114 backend tests, 4 browser tests, restart và restore
  đều đã pass trong lượt nghiệm thu gốc; phạm vi tại [O02](evidence/O02.md).
- Model local và vòng sửa: [AI06](evidence/AI06.md). Fixture đã gỡ; kết quả
  không thay deployment gates của [AI07](evidence/AI07.md).
- Các số test là kết quả lịch sử trước dọn; code kiểm thử mới không còn trong
  source. Phần chức năng, test có sẵn và helper vận hành được giữ.

## Vận hành

Từ `END/Platform`, `bash scripts/deploy-thuc.sh` backup, build/deploy Backstage
và chờ readiness. `python3 scripts/backup-databases.py` tạo backup riêng.
`python3 scripts/configure-portal-identity.py` cập nhật groups mapper/admin
membership trên realm hiện có. Cấu hình AI runtime: [README](../../Platform/aiops/README.md).

## Backup, rotation và rollback

- Dumps Backstage/Keycloak: `.backups/<UTC>/`, thư mục 700 và file 600,
  Git ignored. Bản sau triển khai: `20261015T170705Z`; restore thử có 104 bảng.
  Lượt restore đã dùng database thử; helper nghiệm thu tạm đã gỡ. Phục hồi
  database live là thao tác operator riêng.
- Trước khi đổi credential, tạo backup và ghi ID/version credential, không ghi
  giá trị. Tạo credential mới với scope tối thiểu, cập nhật private `.env` hoặc
  secret store, recreate đúng consumer, kiểm tra health/publish/OIDC rồi mới
  revoke credential cũ. Rotate session secret có thể làm mất phiên; lên lịch rõ.
- Thay DB password cần cập nhật role PostgreSQL và mọi consumer tương ứng;
  chỉ sửa `.env` không đổi password đã lưu trong PostgreSQL. SSH key/known_hosts
  của monolithic phải được Thuận xác minh trước khi cấp cho Actions.
- Image trước deploy ở `.secrets/thuc-previous-backstage-image`. Khi rollback
  phải dùng **cả image và config tương thích**: config Compose hiện tại dùng
  resolver `portalCatalogIdentity`, image baseline chưa có resolver này.
  Lấy config cũ từ baseline `c5d2572`, lưu file riêng và mount read-only bằng
  Compose override; chọn image đã ghi, `up -d --no-deps --no-build backstage`.
  Giữ nguyên volumes PostgreSQL và bảng registry/audit; không dùng `down -v`.
  Kiểm tra readiness/login/logout và ghi rõ policy của bản cũ khi khôi phục.
- Backup client trước thay mapper nằm trong `.secrets/backstage-client-before-thuc.json`.
  Không import lại toàn realm lên dữ liệu hiện có như một bước rollback tự động.

## Việc còn chờ và người phụ trách

| Việc | Đầu vào/người phụ trách | Trạng thái |
| --- | --- | --- |
| Native Argo policy | Thực/Mạnh/operator | Đã áp runtime và nghiệm thu A/B/admin cho app `k05-rbac-1019a`; app mới vẫn cần provision group/AppProject riêng và test lại |
| Native Vault/Grafana, monitoring tenant boundary | Thực và người phụ trách tool | Chưa triển khai đủ; raw shared metrics/alerts vẫn chỉ dành cho admin |
| Claims/revoke/expiry và user A/B runtime matrix | Thực/operator | A/B, unmapped, thiếu claims và disable/revoke đã nghiệm thu trong [A02](evidence/A02.md); natural session expiry còn mở |
| SSH secret contract và monolithic | Thuận + Thực | Chưa có M04 và credential/contract SSH được bàn giao |
| K3s end-to-end, creator/ACL cho app cũ | Mạnh + admin | App mới `k05-rbac-1019a` có forward trace và ACL; K06 còn chờ review descriptor/catalog link. Creator app cũ cần admin xác minh, không tự suy từ repo owner |
| Telemetry template, deploy/events/CPU/memory | Thực + Thuận/Mạnh | Fixture request/log/latency đã kiểm chứng và gỡ; chưa đủ nguồn thực cho các adapter còn lại |
| AI07 Docker và K3s demo | Thực, cần Thuận/Mạnh | K06 microservice còn chờ review descriptor/catalog link; M04 monolithic và dữ liệu telemetry cần cho demo vẫn chưa được nghiệm thu |

Không task tổng nào được đóng chỉ bằng code, fixture hoặc việc SSO đăng nhập được.
