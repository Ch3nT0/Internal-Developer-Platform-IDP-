# Nghiệm thu độc lập Monolithic — phần Thuận

Checklist thực thi cho O04-MONO; tài liệu này không phải bằng chứng đã nghiệm thu.
Đọc [runbook](O04-MONO-RUNBOOK.md) và [M04](evidence/M04.md) trước khi chạy.
Giữ branch protection và credential hiện có; thay đổi cần qua quy trình của repo.

Người thực hiện: … · Thời gian UTC: … · App thử đã được operator cấp allocation: …

| Bước | Kết quả cần quan sát | Kết quả thực tế/evidence |
| --- | --- | --- |
| Đăng nhập | Keycloak map đúng User/Group; không dùng guest | … |
| Kiểm tra allocation | Operator xác nhận image repository, loopback port, network, helper và pinned host key cho app thử | … |
| Chạy wizard Monolithic | Chọn runtime, app name, owner/system hợp lệ; không nhập publishing token hoặc SSH key | … |
| Scaffold | Đúng một app repo, một component, task marker và creator được ghi nhận | … |
| Theo dõi CI đầu tiên | Test/build/deploy thành công sau khi đủ metadata secret và CI gate | … |
| Kiểm tra release | Source SHA trong run, image digest, container label và `/version` khớp; `/health` HTTP 200 | … |
| Kiểm tra portal | Owner/repo/Actions links đúng; refresh Docker status có timestamp, SHA và digest đúng | … |
| Source update thứ hai | PR qua branch rule; run mới deploy SHA mới; kiểm tra lại digest, version và health | … |
| Failure/recovery cô lập | Dùng allocation thử được duyệt; pull lỗi giữ bản cũ, version/health lỗi phục hồi known-good; kiểm tra healthy sau mỗi ca | … |
| Access control | Anonymous bị từ chối; user B không đọc được trạng thái app hoặc chiếm task/project của creator | … |
| Rà soát bí mật | Generated files và task/CI/deploy logs không chứa credential; chỉ ghi tên secret và kết quả scan | … |
| Bàn giao | Ghi bước vướng, sửa hướng dẫn và chạy lại; ghi rõ giữ/dọn artifact nào | … |

Lưu task ID, repo/component URL, PR/run URL, source SHA, registry digest,
container image ID/digest, deploy timestamp, health/version và recovery result.
Không lưu token, private key, password hoặc raw log chứa credential.

Không dùng rerun cùng source SHA thay cho source update thứ hai. Không dùng
test giả lập, agent đọc runbook hoặc kiểm tra read-only thay cho người nhận
thực hiện toàn bộ hành trình. Không inject lỗi vào app đang dùng để nghiệm thu
healthy; operator cần cấp allocation cô lập trước các ca thay đổi deployment.

Sau khi người nhận chạy đủ, append evidence vào hồ sơ O04-MONO, liên kết kết quả
từ [PLAN](PLAN.md) và chỉ đóng task khi các dependency M04/O03 đã đạt.
