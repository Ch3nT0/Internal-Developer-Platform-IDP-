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
| O03-07 checkpoint live | Task 0b351477-5ae1-455e-8392-6dfcfd854624 thất bại tại Secrets/dispatch HTTP 422, retry cùng task completed; publish/reserve 1 lần, Secrets 2, register 1; repo ID và ownership giữ nguyên |
| O03 regression | Ba ca browser/direct API/task pass; wrong-owner/cross-project bị chặn trước mutation |
| Credential scan | 20 credential, 310 tracked files, 17 app-history blobs, 8 CI logs, 4 runtime logs, 554 task events: 0 match, không có nguồn đọc lỗi |
| Recovery cô lập | Installed-runner checkpoint, K3s volume, PVC, Argo Secret và rollout lỗi/recovery có evidence riêng |

## Chưa được đánh dấu hoàn tất

| Task | Việc còn lại | Điều kiện thực sự thiếu |
| --- | --- | --- |
| O03-04 | Full-task credential thực sự hết hạn | Chưa có PAT hết hạn dành riêng cho ca này; invalid-token 401 không thay thế expired-token evidence |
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

Attempt kế tiếp với tên mới `o03-recovery-1027b` đã dừng an toàn trước submit:
file template đúng byte gốc nhưng entity Catalog vẫn chứa `debug:wait`; creator
không có quyền refresh (HTTP 403) và provider chưa cập nhật trong 10 phút.
Repo/path đều 404 trước và sau, nên không có thêm partial resource. Cần operator
có quyền refresh entity gốc (không hạ ACL) rồi mới chạy lại checkpoint thật.

Token giới hạn hiện có vẫn hợp lệ (GET /user 200), public-key API trả 403 và
header báo hết hạn 2026-11-20; nó không phải fixture PAT đã hết hạn cho O03-04.

## Kết quả hiện tại sau khi gỡ blocker template

Nguyên nhân Catalog giữ definition cũ là EACCES: thao tác restore từ backup
0600 đã làm template source thành 0600. Đã khôi phục mode 0644; file byte đúng
gốc, Location errors `[]`, provider nhận template chuẩn không còn debug:wait.
Không sửa ACL hay database. Các đoạn attempt phía trên là lịch sử trước khi
nguyên nhân được tìm ra, không còn là blocker đang mở.

O03-07 đã đạt full live checkpoint recovery với fixture d: tạm đổi tên nhánh
repo thử làm dispatch-initial-image-build nhận GitHub HTTP 422; khôi phục main
về đúng commit rồi retry normal API thành công. Đây không phải full-task
HTTP403 ở secret PUT; proof permission-denial action-level vẫn tách riêng.
Các thử archive repo/disable Actions không tạo lỗi API mong muốn và không được
tính là negative pass. B/C hoàn tất scaffold bình thường; không dùng chúng làm
bằng chứng retry.

CI bootstrap fixture d thành công. Bốn repo thử a/b/c/d đã archive để giữ
audit; không bootstrap Argo/namespace/Deployment cho chúng. Một setup-run ở a
được GitHub ghi queued nhưng có 0 job và chưa được enqueue; cancel/force-cancel
409 và delete 403. Đây là artifact preflight, không phải job đang thực thi hoặc
nghiệm thu CI thành công; repo đã archive.

Template Microservice mới đặt requiredApprovingReviewCount=0 theo chế độ một
account đã được owner chấp thuận, vẫn protectDefaultBranch/protectEnforceAdmins
true. Descriptor và action schema cài thật đã validate; Catalog live đã nhận
input mới. Repo có sẵn không tự đổi rule.

Còn O03-04 (PAT thử hết hạn), O04.6 (người nhận khác chạy đầy đủ), và các
phụ thuộc O02/AI do Thực/operator sở hữu. Người nhận dùng
[checklist bàn giao](HANDOVER_CHECKLIST.md); chọn tên chưa phải nghiệm thu pass.
