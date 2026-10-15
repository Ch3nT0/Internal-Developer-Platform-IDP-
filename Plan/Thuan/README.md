# Thuận — Scaffolder, monolithic blueprint và handover

## Phạm vi

Thuận sở hữu **trọn template Monolithic**: `S01-MONO`, `S03-MONO`, `M01–M04`,
`O01-MONO`, `O03-MONO`, `O04-MONO`. Không sửa template Microservice của Mạnh.
Thuận hỗ trợ Thực instrument và seed incident trên Docker service.

## S01-MONO — Monolithic template structure và registration

**Bị block bởi:** A03 của Thực. **Đang block:** M01, không block Mạnh.

1. Tạo riêng monolithic template root; không tạo/sửa microservice root.
2. Khai báo metadata, parameters, owner entity ref và output links.
3. Dùng fixed GitHub owner contract; không cho developer nhập owner tùy ý.
4. Register template/catalog và validate descriptors.
5. Test discovery, wizard parameters và generated component owner.

## S03-MONO — Retry và partial failure của Monolithic

**Bị block bởi:** S01-MONO và S02 của Thực. **Đang block:** M04, không block Mạnh.

1. Liệt kê failure: name exists, publish một repo, secrets và registration.
2. Output chính xác resource đã tạo và bước thất bại.
3. Thiết kế retry/idempotency; không tự xóa/ghi đè repository có sẵn.
4. Test one-repo partial failure và retry không tạo duplicate.
5. Viết recovery instructions cho từng trạng thái.

## M01 — Monolithic application skeleton

**Bị block bởi:** S01-MONO.

1. Node.js 22, port 8080, `/health`, JSON logs, graceful shutdown.
2. Unit test, `.dockerignore`, non-root Dockerfile và local README.
3. `catalog-info.yaml` với owner/link/metadata theo contract.
4. Test install, unit, local HTTP và container build/run/health.
5. Ghi image size, runtime user và limitations.

## M02 — Docker Hub build/publish

**Bị block bởi:** M01.

1. Workflow primary branch, quyền tối thiểu và concurrency phù hợp.
2. Login bằng scoped secret từ S02; push immutable SHA tag và ghi digest.
3. Không dựa duy nhất vào `latest`; document naming/retention.
4. Test success, invalid registry credential và build failure.
5. Rà workflow logs để bảo đảm secret không lộ.

## M03 — SSH deploy và recovery

**Bị block bởi:** M02.

1. Pin host key; xác định user/port/container/network/volume.
2. Pull immutable image và giữ known-good tag.
3. Thay container, health check có timeout/retry; success khi healthy.
4. Nếu fail, rollback known-good image và ghi trạng thái chẩn đoán.
5. Test update, unreachable host, failed health và rollback.

## M04 — Monolithic end-to-end

**Bị block bởi:** A04/S02 của Thực, S03 và M03. **Đang block:** O01/O03/AI01/AI07.

1. Wire fetch/publish/secrets/register/output đúng một repository.
2. Scaffold bằng authorized user; xác minh fixed central owner.
3. Xác minh Actions build/push/deploy và service health.
4. Push code change thứ hai, kiểm tra version mới thực sự chạy.
5. Lưu task ID, URLs, commit/image digest, deploy time và health evidence.

## O01-MONO — Portal visibility

**Bị block bởi:** M04. Không chờ K06 của Mạnh.

1. Cấu hình declarative plugins/modules theo version thực tế.
2. Hiển thị owner, một repository, CI và Docker deployment links/status.
3. Test monolithic component và empty/error states.
4. Bảo đảm link đúng resource, không chứa credential.

## O03-MONO — E2E và failure paths

**Bị block bởi:** M04 và O02 của Thực.

1. Test authorized/unauthorized, wrong owner và expired central credential.
2. Test existing repo, secret API/build failure, SSH unreachable và failed health.
3. Ghi expected/actual, evidence, remediation; scan log/repo tìm secret.
4. Sau khi sửa lỗi, rerun và ghi kết quả cuối.

## O04-MONO — Runbook và demo

**Bị block bởi:** O03-MONO. Không chờ Mạnh.

1. Viết fresh setup, architecture/data flow và credential boundaries.
2. Viết monolithic template usage, retry và troubleshooting.
3. Viết Docker rollback, backup/restore và limitations.
4. Tạo demo gồm scaffold và subsequent code change.
5. Nhờ người khác chạy lại từ guide rồi sửa điểm chưa rõ.

## Hỗ trợ AI Ops cho Thực

- Thêm logs/metrics hooks vào monolithic theo schema của Thực.
- Cung cấp deploy/version metadata và source links của Docker flow.
- Tạo error/latency/bad-deploy fixtures trên monolithic.
- Không tự đổi AI API/report schema; thay đổi contract phải do Thực review.

## Checklist bàn giao cuối

- [ ] S01-MONO, S03-MONO, M01–M04, O01/03/04-MONO đạt acceptance criteria.
- [ ] Không sửa hoặc tạo dependency vào template Microservice của Mạnh.
- [ ] M04 chạy scaffold → deploy → code update → healthy.
- [ ] Runbook được người khác thực hiện lại thành công.
