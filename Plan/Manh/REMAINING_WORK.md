# Trạng thái bàn giao Mạnh — 2026-10-27

Đọc file này cùng evidence; các bản ghi ngày cũ trong PLAN là lịch sử,
không phải tình trạng hiện tại. Không cộng các bài fixture thành nghiệm thu live.

## Đã kiểm chứng

| Phần | Kết quả |
| --- | --- |
| K06 | Hai-app/đa-service có evidence live lịch sử; hai descriptor đã merge/refresh, CI pass; không khởi động lại app đã gỡ |
| Template/shared GitOps/K01–K05 | Có implementation và evidence riêng; không thay lại kiến trúc |
| App live | `k05-rbac-1019a`, CI → Docker Hub → scoped updater → Argo/K3s đã chạy thật |
| O01 app live | Catalog đúng owner/repo/GitOps/CI/Argo/namespace/selector; kiểm tra browser và A/B pass |
| Metrics live | Request/error/latency có nhãn đúng app/service/environment/version; target up |
| Analyze/report | Creator Analyze 200; báo cáo healthy có evidence thật; user khác và service ngoài quyền 403 |
| O04.5 demo live | Rollback image bằng GitOps, kiểm tra health/version/digest, rồi restore image ban đầu; 11 Deployment khác và một container Monolithic giữ nguyên |
| Reader runtime | Bản sửa terminated reason đã deploy; Backstage healthy; A/B smoke sau deploy pass 1/1 |
| O03 regression | Ba ca browser/direct API/task pass; wrong-owner/cross-project bị chặn trước mutation |
| Credential scan | 20 credential, 310 tracked files, 17 app-history blobs, 8 CI logs, 4 runtime logs, 554 task events: 0 match, không có nguồn đọc lỗi |
| Recovery cô lập | Installed-runner checkpoint, K3s volume, PVC, Argo Secret và rollout lỗi/recovery có evidence riêng |

## Chưa được đánh dấu hoàn tất

| Task | Việc còn lại | Điều kiện thực sự thiếu |
| --- | --- | --- |
| O03-04 | Full-task credential thực sự hết hạn | Chưa có PAT hết hạn dành riêng cho ca này; invalid-token 401 không thay thế expired-token evidence |
| O03-07 | Task Scaffolder thật lỗi tại Secrets rồi retry checkpoint | Installed runner thật đã pass local, action 403/retry đã pass; còn thiếu task checkpoint trên tài nguyên GitHub/credential thử riêng, không đổi credential dùng chung |
| O04.6 | Người nhận khác thực hiện lại wizard, demo và recovery theo runbook | Các rerun agent/read-only không được ghi thành một developer khác đã hoàn tất toàn bộ bàn giao |
| Phụ thuộc O02 | Native tool/project ACL và baseline nghiệm thu đầy đủ | Thuộc Thực/operator; A/B Backstage pass không chứng minh Grafana/Vault/Argo native ACL đầy đủ |
| Hỗ trợ AI còn lại | CPU/memory, incident evaluation và hai topology | Chưa có collector namespace-scoped và nguồn/contract đầy đủ; Mạnh không tự mở `nodes/proxy` hoặc đóng AI06/AI07 của Thực |

Rollback demo giữ registry environment `development` và kết thúc ở image baseline;
không để app ở phiên bản rollback. Production disaster restore/downtime,
encryption/retention và host thay thế vẫn là giới hạn vận hành chưa được diễn tập,
không phải bằng chứng rằng các bài restore cô lập đã nghiệm thu production.

## Quy tắc một account

Owner đã cho phép app live dùng approval count 0; vẫn giữ PR, CI hiện có,
cấm force-push/xóa nhánh. Không suy ra mọi repo khác đã đổi rule hoặc đã merge.
Không thu hồi credential đang dùng, hạ ACL, hay giả reviewer để đóng checklist.

## Evidence

- [Live metrics và Analyze](evidence/APP_MONITORING.md)
- [Portal visibility](evidence/O01-MICRO.md)
- [Failure matrix](evidence/O03-MICRO.md)
- [Demo và recovery](evidence/O04-MICRO.md)
- [Runbook](../../Platform/k3s/runbooks/microservice-gitops-operations.md)

## Ca checkpoint thử ngày 2026-10-27

Task `b98ff232-679d-424b-af06-0bf6d827593b` tạo đúng repo/path thử
`o03-recovery-1027a`, nhưng policy chặn action debug:wait trước bước Secrets.
Không tính ca này là Secrets failure/retry pass; không mở allowlist để lách.
Template gốc đã khôi phục, repo thử đã unarchive, token dùng chung không đổi.
Repo/path chưa deploy được giữ để chẩn đoán partial task. O03-07 vẫn mở.

Token giới hạn hiện có vẫn hợp lệ (GET /user 200), public-key API trả 403 và
header báo hết hạn 2026-11-20; nó không phải fixture PAT đã hết hạn cho O03-04.
