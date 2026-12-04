# Rà soát và xử lý luồng Monolithic — 2026-11-29

Phạm vi: đối chiếu tài liệu Thuận/ADR với backend TypeScript, delivery helper
và cấu hình tích hợp. Không thay kiến trúc một repo → Docker Hub → SSH/Docker.

## Các luồng đã sửa

| Luồng | Lỗi trước sửa | Kết quả sau sửa |
| --- | --- | --- |
| Tạo GitHub Actions variable | HTTP 201 body rỗng bị parse JSON và báo lỗi dù đã tạo biến | Chấp nhận 201/204, không cần body |
| Update/create biến khi retry | Chỉ đọc trang đầu; có thể POST trùng khi biến đã tồn tại hoặc retry khác vừa tạo | PATCH trước; 404 mới POST; conflict 409/422 thử PATCH một lần; denial không retry tạo |
| Xác nhận secret/variable names | Chỉ đọc tối đa 100 names | Phân trang có giới hạn 10 trang; metadata sai hoặc quá giới hạn trả lỗi |
| JSON upstream sai | Parse error có thể chứa raw response | Thông báo lỗi cố định, không đưa response body vào lỗi |
| Catalog register | Persistent addLocation chạy trước xác minh entity; sai owner/name vẫn để lại location | Dry-run kiểm tra Component/name/owner/default namespace trước persistent write |
| Catalog retry | Add-response failure chỉ so target; heuristic bỏ mọi tên generated-* | Kiểm tra cả url type/target; chọn Component đúng tên app |
| Direct Monolithic render | Schema chỉ kiểm tra prefix group:/system:, system đi thẳng vào YAML | Kiểm tra entity ref đầy đủ; từ chối CR/LF và input sai trước registry/render |
| Docker status API | Ép enum qua String(); trả cả field lạ từ host | Kiểm tra kiểu thực, chỉ trả field đã xác minh; từ chối exited + healthy |
| Docker daemon lỗi | Inspect thất bại bị báo container absent, có thể đi vào first deploy | Chỉ báo absent sau inventory thành công; lỗi daemon dừng trước pull/rm/run |

Bản sửa known-hosts preflight và dispatch retry từ lượt 01/11 được giữ lại
trong workspace và được kiểm tra cùng các thay đổi lần này.
Contract variable GET/PATCH/POST và HTTP 201/204 đã đối chiếu
[GitHub REST API](https://docs.github.com/en/rest/actions/variables?apiVersion=2022-11-28).

## Kiểm chứng source

- Toàn backend: **20 suites pass, 172 tests pass; 7 suites/10 tests skip** theo
  environment gate. Không có test fail; skip không được tính là live acceptance.
- `yarn tsc --noEmit`: pass.
- Scoped ESLint và Prettier cho tám file TS thay đổi lần này: pass.
- `python3 Platform/deploy/monolithic/tests/test_host_helper.py`: 3/3 pass,
  chạy helper thật với fake Docker trong allocation tạm; không phải live rollout.
- Shell syntax và `git diff --check`: pass.
- Quét 24 file thay đổi với 15 credential cấu hình (kể cả decoded private key):
  không có exact-value match. Không coi phép quét này là phát hiện mọi secret.

## Đối chiếu tài nguyên thật

- GitHub GET hai PR #1: Python head
  `7271f822e2623a20fd3d71a4797199d532b914ac`, Node head
  `9280752ea6b04cc6e40f98863e74fdb10feed8a5`; cả hai open, unmerged,
  mergeable nhưng mergeable_state=blocked. Không merge hoặc đổi branch rule.
- Docker Python vẫn running/healthy, source SHA
  `b081bf1c516ff2cedd70762391bc52dd04c14948`, image
  `sha256:c2dba7446715a6b3c2b3c07e8c2e0d9fd255c8fdac4b6e4e58d27d0438e35c22`.

## Rollout

- `Platform/scripts/deploy-thuc.sh` hoàn tất: backup riêng Backstage/Keycloak
  tại `.backups/20261129T060118Z`, build image mới và recreate riêng Backstage.
  Lượt này không thực hiện restore database.
- Runtime image:
  `sha256:64e371c2576d6366043344f2ca20acbe34da83471f1b3f107bda542a0c4f2111`;
  container running/healthy, readiness HTTP 200 với `status=ok`.
- Host helper đã backup riêng và cài mode 0755, root-owned. SHA-256 source và
  `/opt/idp/bin/mono-deploy-helper` cùng là
  `b0c7149df654bc69b1d6c22913879502e4c8ae81144d2ab5eeff9ee7919a0674`.
  Forced-command status trả Python running/healthy và Node absent đúng thực tế.
- Python container ID/image/source SHA/start timestamp/health giữ nguyên so với
  baseline đã lưu trước rollout. Đây là rollout platform, không phải second app release.
- Smoke public qua Keycloak và tab CI/CD:
  `o01-mono-visibility.test.ts --grep 'O01 Monolithic'` **1/1 pass, 30.8s**;
  xác minh release/digest, Node absent, UI khi observer lỗi và user B HTTP 403.
  Screenshot/trace/video tắt; không chạy ca tạo task của file test này.
- Anonymous status API HTTP 401. Quét 107270 bytes stdout log Backstage mới
  với configured credential values: 0 match; không lưu raw log vào evidence.

Readiness và smoke không thay cho full-task provisioning hay incident acceptance.

## Gate vẫn mở

- M04: second source release qua protected PR và trace đến host/health/version.
- S03/O03: đủ later-phase checkpoint recovery thật và expired-credential case;
  local fake API hoặc read-only check không thay thế các ca này.
- Telemetry Monolithic: release đã instrument, đường scrape metrics 9090 nội bộ,
  collector log Docker và nghiệm thu isolation/incident với Thực.
- O04: người nhận khác thực hiện lại runbook/checklist đầy đủ.

Các task này tiếp tục Doing; lượt sửa lỗi không đóng nghiệm thu tổng.
