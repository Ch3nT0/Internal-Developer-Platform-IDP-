# Nghiệm thu độc lập phần Mạnh

Người nhận thực hiện theo [runbook](../../Platform/k3s/runbooks/microservice-gitops-operations.md).
Checklist này chưa phải bằng chứng O04.6 đã pass. Chọn người thực hiện và ghi kết quả
thật; không đánh dấu hoàn tất chỉ vì đã đọc tài liệu hoặc chọn tên người nhận.

Người thực hiện: … · Thời gian UTC: … · Tên app thử riêng: …

| Bước | Kết quả cần quan sát | Kết quả thực tế/evidence |
| --- | --- | --- |
| Đăng nhập | User được map đúng catalog; không dùng guest | … |
| Chạy wizard Microservice | Chọn app mới, owner/system hợp lệ, Node.js api và Python worker, development | … |
| Kiểm tra scaffold | Một app repo, một path trong GitOps chung, task và creator được audit | … |
| Theo dõi CI | Image của từng service có SHA/digest; secrets chỉ xác nhận tên | … |
| Bootstrap theo runbook | Operator dùng credentials được quản lý phía server; Argo Synced Healthy, các Deployment Available | … |
| Portal/metrics | Owner/repo/CI/GitOps/Argo đúng; target up và app/service/environment/version đúng | … |
| Thay đổi code một service | Tạo PR, kiểm tra rồi merge; source SHA → CI → digest → GitOps → Pod/health khớp | … |
| Rollback service đó | Theo runbook; service/app khác giữ nguyên; phục hồi baseline sau demo | … |
| Recovery | Thực hiện drill cô lập được ghi trong runbook; ghi rõ bài nào đã chạy, không dùng volume production | … |
| Ghi chỗ vướng | Ghi bước thiếu/quyền thiếu/lệnh sai, sửa hướng dẫn rồi chạy lại bước bị lỗi | … |

Lưu task ID, repo ID/URL, CI run, source SHA, image digest, GitOps revision,
health và kết quả rollback; không lưu token/password/private key hoặc raw log
chứa credential. App/test artifact được giữ hay dọn phải ghi rõ, không xóa tài
nguyên có sẵn để làm demo.

Sau khi người nhận thực hiện đầy đủ và các điểm vướng đã được sửa/rerun,
append evidence vào [O04-MICRO](evidence/O04-MICRO.md), rồi mới đóng O04.6.
