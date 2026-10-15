# Mạnh — Microservice, GitOps, K3s/ArgoCD và E2E

**Thiết kế đích cập nhật 2026-10-13:** một app repo cho mỗi app, nhiều service
trong cùng namespace app và một GitOps repo chung cho tất cả app. Xem
[kế hoạch shared GitOps](MICROSERVICE_RUNTIME_CICD_PLAN.md) và
[PLAN chi tiết](PLAN.md). Các mô tả hai repo bên dưới là baseline S01/K01 đã
nghiệm thu, không phải acceptance cho K01B–K06 mới. K01B đã được validate
local tại [evidence](evidence/K01B.md); K02 đã nghiệm thu
[live](evidence/K02.md). K03–K06 còn mở.

## Phạm vi

Mạnh sở hữu **trọn template Microservice**: `S01-MICRO`, `S03-MICRO`, `K01–K06`,
`O01-MICRO`, `O03-MICRO`, `O04-MICRO`. Không sửa template Monolithic của Thuận.
Mạnh hỗ trợ Thực về Kubernetes telemetry, events và seeded incidents.

## S01-MICRO — Microservice template structure

**Bị block bởi:** A03 của Thực. **Đang block:** K01.

1. Tạo microservice template root riêng với hai source roots: app và GitOps.
2. Khai báo parameters, ownership và output links đến đúng hai repository.
3. Dùng fixed central owner từ Thực, không lấy owner tùy ý từ form.
4. Register/validate template và test wizard với dữ liệu mẫu.
5. Test hai source roots không lẫn file.

## S03-MICRO — Retry và partial failure

**Phần repo/path đã kiểm thử trong K02.** Secret/CI/Argo partial-failure
cases vẫn cần S02 của Thực trước K03–K06.

1. Xử lý app repo tồn tại, GitOps repo tồn tại và từng publish step thất bại.
2. Khi repo 1 thành công/repo 2 lỗi, output phải ghi rõ resource đã tạo.
3. Retry không tạo duplicate, không ghi đè/xóa repository tự động.
4. Xử lý secret provisioning và catalog registration failure.
5. Viết recovery instructions và test từng trạng thái.

## Chuẩn bị hạ tầng (không phải task Done)

1. Ghi CPU/RAM/disk, cổng, Docker network/volume và workload đang chạy.
2. Đề xuất namespace, ingress/host ports, storage class và resource limits.
3. Chốt public/private repo/image, Git credential và image pull secret.
4. Viết rollback/uninstall plan trước khi cài K3s/ArgoCD.

## K01 — App và GitOps skeletons

**Baseline K01 đã đạt.** K01B/K02 đã đạt theo evidence riêng; K03 cần S02.

1. App root chỉ gồm service, Dockerfile, CI và catalog metadata cần thiết.
2. GitOps root chỉ gồm Deployment/Service/config môi trường.
3. Chọn một image field/tag update strategy, dùng immutable tag.
4. Thêm probes, resources, labels và namespace phù hợp.
5. Validate manifests và test không rò file giữa hai repository.

## K02 — Publish app repo và reserve shared GitOps path

**Đã nghiệm thu repo/path:** [evidence K02](evidence/K02.md). S02 và các phần
S03-MICRO liên quan secret/CI/Argo tiếp tục trước K03–K06; không chờ Thuận.

1. Một `publish:github` cho app repo với fixed central owner.
2. Ghi path `apps/<app>` trong shared GitOps repo; validate collision.
3. Output app repo URL, GitOps repo/path và resource đã tạo nếu bước sau lỗi.
4. Test existing app/path, shared-path write failure và retry không duplicate.
5. Không tự xóa resource; recovery theo S03 contract.

## K03 — Docker Hub image CI

**Đã nghiệm thu live:** [evidence K03](evidence/K03.md). K01B và S02 đã đáp ứng.

1. Build/test/push từng service trên primary branch với SHA tag và digest.
2. Dùng scoped Docker Hub secrets theo S02, quyền workflow tối thiểu.
3. Test valid/invalid credential, build failure và log redaction.
4. Xuất image tag/digest cho GitOps update.

## K04 — Cross-repository GitOps update

**Bị block bởi:** K02 và K03.

1. Central updater giữ shared GitOps write credential; app CI không nhận token đó.
2. Xác thực app CI identity, chỉ sửa image field trong `apps/<app>/services/<service>`.
3. Commit có source SHA; bounded retry/rebase khi concurrent update.
4. Tránh workflow loop và không force-push.
5. Test hai update gần nhau không mất thay đổi ngoài image tag.

## K05 — K3s và ArgoCD

**Bị block bởi:** K02 và các đầu vào hạ tầng.

1. Verify single-node K3s đang chạy, node readiness, storage/ingress và quotas.
2. Dùng Argo CD hiện có; tạo namespace và một Application cho mỗi app.
3. Cấu hình một shared repo-read credential, image pull secret, automated sync;
   không commit plaintext secret.
4. Xác minh resource/cổng không xung đột monolithic Docker.
5. Ghi install, health checks, backup/uninstall/rollback và diagnostics.

## K06 — GitOps end-to-end

**Bị block bởi:** K04 và K05. **Đang block:** O01, O03 và AI07.

1. Push app change → image mới → GitOps commit → ArgoCD sync.
2. Xác minh workload healthy và chạy đúng image digest/tag.
3. Register component với owner và links app repo/shared GitOps path/deployment.
4. Revert GitOps image change, xác minh rollback về phiên bản khỏe.
5. Lưu source SHA, image digest, GitOps revision, sync/health và timestamps.

## O03-MICRO — E2E và failure paths

**Bị block bởi:** K06 và O02 của Thực; không chờ M04 của Thuận.

1. Test authorized/unauthorized, wrong owner, expired central credential.
2. Test existing app repo/path, shared-path failure, secret API failure và build failure.
3. Test GitOps conflict, private-image pull fail và ArgoCD sync failure.
4. Mỗi case ghi expected/actual, evidence, remediation và người sửa.
5. Scan logs/generated repositories tìm token, private key và secret values.
6. Sau khi owner sửa lỗi, rerun case và ghi kết quả cuối.

## O01-MICRO — Portal visibility

**Bị block bởi:** K06.

1. Hiển thị owner, app repo, shared GitOps path, CI và ArgoCD/Kubernetes links/status.
2. Test microservice component cùng empty/error/unauthorized states.
3. Bảo đảm links đúng resource và không chứa credential.

## O04-MICRO — Runbook và demo

**Bị block bởi:** O03-MICRO.

1. Viết setup và cách dùng microservice template.
2. Viết app repo/shared-path retry, GitOps troubleshooting và credential boundaries.
3. Viết K3s/ArgoCD rollback, backup/restore và known limitations.
4. Demo code change → image → GitOps commit → ArgoCD sync và rollback.
5. Nhờ người khác chạy lại hướng dẫn và sửa điểm chưa rõ.

## Hỗ trợ AI Ops cho Thực

- Expose K3s state/events, ArgoCD revision và deployment timestamps theo schema.
- Cấu hình collection cho metrics/logs microservice và hạ tầng.
- Seed error, latency, bad deployment, restart/memory incidents khi an toàn.
- Hỗ trợ missing/stale telemetry và cross-service tests; Thực sở hữu report.

## Checklist bàn giao cuối

- [ ] S01/S03-MICRO, K01–K06 và O01/03/04-MICRO đạt acceptance criteria.
- [ ] Không sửa hoặc tạo dependency vào template Monolithic của Thuận.
- [ ] Two-repo partial failure/retry không duplicate hoặc mất resource.
- [ ] GitOps rollback đã thực hiện và workload healthy.
- [ ] O03 failure matrix đã rerun sau khi lỗi được sửa.
