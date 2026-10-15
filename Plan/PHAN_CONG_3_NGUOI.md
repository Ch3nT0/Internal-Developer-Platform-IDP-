# Phân công chi tiết cho Thực, Thuận và Mạnh

Ngày rà soát: **2026-10-13**. Nguồn chuẩn là [TASKS.md](TASKS.md). `F01–F03` và
`A01` đã hoàn tất; kế hoạch dưới đây bao phủ toàn bộ task còn mở từ `A02` đến
`AI07`.

## 1. Phạm vi của từng người

| Người | Task sở hữu | Kết quả chính |
| --- | --- | --- |
| [Thực](Thuc/README.md) | A02–A04, S02, O02, AI01–AI07 | Keycloak/identity, GitHub trung tâm, bảo mật secret, production security và toàn bộ AI Ops |
| [Thuận](Thuan/README.md) | S01-MONO, S03-MONO, M01–M04, O01-MONO, O03-MONO, O04-MONO | Sở hữu trọn template Monolithic: skeleton → một repo → Docker Hub → SSH Docker → test/runbook |
| [Mạnh](Manh/README.md) | S01-MICRO, S03-MICRO, K01–K06, O01-MICRO, O03-MICRO, O04-MICRO | Sở hữu trọn template Microservice: hai repo → Docker Hub → GitOps → K3s/ArgoCD → test/runbook |

“Sở hữu” nghĩa là người đó chịu trách nhiệm implementation, test, tài liệu, bằng
chứng và cập nhật completion record. `S01`, `S03`, `O01`, `O03`, `O04` là task tổng
trong TASKS.md nên được tách thành hai phần `-MONO` và `-MICRO`; chỉ đánh dấu task
tổng Done khi cả hai phần đạt. Với AI Ops, Thực chịu trách nhiệm cuối cùng; Thuận
cung cấp integration monolithic và Mạnh cung cấp integration microservice/K3s.

## 2. Ma trận dependency và block chéo

| Task | Chủ trì | Phụ thuộc bắt buộc | Bị block bởi người khác? | Có thể chuẩn bị khi chờ |
| --- | --- | --- | --- | --- |
| A02 | Thực | A01 đã xong | Không | Làm ngay |
| A03 | Thực | A02 | Không, chuỗi nội bộ | Rà schema GitHub integration và quyền token |
| A04 | Thực | A03 | Không, chuỗi nội bộ | Viết test cases 401/403/wrong owner |
| S01-MONO | Thuận | F02, A03 | **Có: Thực/A03** | Thiết kế độc lập template monolithic |
| S01-MICRO | Mạnh | F02, A03 | **Có: Thực/A03** | Thiết kế độc lập template microservice và hai source roots |
| S02 | Thực | A04 | Không, chuỗi nội bộ | Rà action schema và GitHub public-key API |
| S03-MONO | Thuận | S01-MONO, S02 | **Có: Thực/S02** | Retry/failure cho đúng một repository |
| S03-MICRO | Mạnh | S01-MICRO, S02 | **Có: Thực/S02** | Retry/failure khi publish hai repository |
| M01 | Thuận | S01-MONO | Không sau S01-MONO | Chuẩn bị service/Dockerfile ngoài template wiring |
| M02 | Thuận | M01 | Không | Chuẩn bị workflow với secret placeholders |
| M03 | Thuận | M02 | Không | Soạn deploy/rollback script và health policy |
| M04 | Thuận | A04, S02, S03-MONO, M03 | **Có: Thực/A04,S02** | Chuẩn bị E2E checklist và catalog outputs |
| K01 | Mạnh | S01-MICRO | Không phụ thuộc Thuận | Thiết kế manifests và hai cây repository |
| K02 | Mạnh | A04, S03-MICRO, K01 | **Có: Thực/A04,S02** | Chuẩn bị two-publish flow và partial-failure tests |
| K03 | Mạnh | K01, S02 | **Có: Thực/S02** | Viết workflow dùng placeholder secret names |
| K04 | Mạnh | K02, K03 | Không sau K02/K03 | Thiết kế update/rebase/concurrency strategy |
| K05 | Mạnh | K02 | Không sau K02; cần đầu vào hạ tầng | Khảo sát CPU/RAM/cổng/storage và viết manifests |
| K06 | Mạnh | K04, K05 | Không, chuỗi nội bộ | Chuẩn bị evidence form và rollback test |
| O01-MONO | Thuận | M04 | Không phụ thuộc Mạnh | Portal links/status của monolithic |
| O01-MICRO | Mạnh | K06 | Không phụ thuộc Thuận | Portal links/status của microservice |
| O02 | Thực | A04 | Không | Chuẩn bị production config và DB migration plan |
| O03-MONO | Thuận | M04, O02 | **Có: Thực/O02** | Failure matrix monolithic |
| O03-MICRO | Mạnh | K06, O02 | **Có: Thực/O02** | Failure matrix microservice |
| O04-MONO | Thuận | O03-MONO | Không phụ thuộc Mạnh | Runbook/demo monolithic |
| O04-MICRO | Mạnh | O03-MICRO | Không phụ thuộc Thuận | Runbook/demo microservice |
| AI01 | Thực | O02 và M04 **hoặc** K06 | **Có: Thuận/M04 hoặc Mạnh/K06** | Chốt provider/data policy trên tài liệu |
| AI02 | Thực | AI01 | Không về ownership; cần Thuận/Mạnh hỗ trợ instrument app | Chuẩn hóa telemetry schema/labels |
| AI03 | Thực | AI02 | Không | Thiết kế adapter interface và authorization tests |
| AI04 | Thực | AI03 | Không | Thiết kế report JSON schema và prompt safety |
| AI05 | Thực | AI04 | Không | Dựng UI mock với fixture data |
| AI06 | Thực | AI05 | Không; cần Mạnh hỗ trợ seed incident | Chuẩn bị evaluation matrix |
| AI07 | Thực | AI06, M04, K06 | **Có: Thuận/M04; Mạnh/K06** | Viết draft demo/runbook |

## 3. Kết luận về điểm nghẽn

Có block chéo. Ba điểm nghẽn quan trọng nhất là:

1. **Thực phải hoàn thành A03/A04/S02 sớm.** Nếu chậm, Thuận không thể chốt S01,
   S03, M04 và Mạnh không thể chạy K02/K03.
2. **Thuận và Mạnh không còn block nhau ở phần template.** Mỗi người tự làm phần
   S01/S03/O01/O03/O04 của template mình. Họ chỉ dùng chung contract từ Thực.
3. **Điểm đồng bộ cuối vẫn còn:** Thực cần M04 và K06 cho AI07; task tổng readiness
   chỉ Done khi cả phần MONO và MICRO có bằng chứng.

Không nên chờ thụ động: cột “Có thể chuẩn bị khi chờ” là phần được phép làm trên
branch riêng, nhưng không được đánh dấu Done trước khi dependency và acceptance test
thật sự đạt.

## 4. Lịch triển khai theo wave

### Wave 1 — Làm ngay, song song

- Thực: `A02 → A03 → A04 → S02`.
- Thuận: thiết kế `S01-MONO`, code `M01`, chuẩn bị `S03-MONO`; chạy publish sau
  khi nhận contract từ Thực.
- Mạnh: thiết kế `S01-MICRO`, `S03-MICRO`, chuẩn bị `K01` và K5 design; chưa
  publish/cài production trước khi nhận contract từ Thực.

### Wave 2 — Hoàn thiện hai deployment blueprint

- Thuận: `S01-MONO → M01 → M02 → M03`; nhận S02 rồi chốt `S03-MONO → M04`.
- Mạnh: `S01-MICRO → K01`; nhận S02 rồi chốt `S03-MICRO → K02/K03 → K04/K05 → K06`.
- Thực: làm `O02`, hỗ trợ xử lý lỗi permission/secret cho hai luồng.

### Wave 3 — Readiness

- Thuận tự hoàn thành `O01-MONO → O03-MONO → O04-MONO` cho monolithic.
- Mạnh tự hoàn thành `O01-MICRO → O03-MICRO → O04-MICRO` cho microservice.
- Task tổng O01/O03/O04 chỉ được check khi cả hai người nộp đủ bằng chứng.

### Wave 4 — AI Ops do Thực chủ trì

- Khi O02 và ít nhất một deployment hoạt động: `AI01 → AI02 → AI03 → AI04 → AI05
  → AI06`.
- `AI07` chỉ hoàn tất khi cả M04 và K06 đã chạy thật.
- Thuận hỗ trợ instrument/test Docker deployment; Mạnh hỗ trợ Kubernetes telemetry,
  event data và seed incident. Hai người không sở hữu task AI.

## 5. Contract bàn giao bắt buộc

Mỗi lần bàn giao dependency phải có:

- Task ID và commit/branch.
- Contract đã chốt: action ID, input/output, config key, secret name hoặc entity ref.
- Lệnh test và kết quả thực tế.
- Bằng chứng đã redacted.
- Known limitations và cách rollback.
- Xác nhận người nhận đã tích hợp được, không chỉ đọc tài liệu.

## 6. Quy tắc tránh xung đột

1. Một task ID tương ứng một branch/PR; tên gợi ý `feature/A02-catalog-identity`.
2. Báo trước khi sửa `app-config*.yaml`, backend `index.ts`, catalog root,
   `.env.example`, template root hoặc `TASKS.md`.
3. Không commit token, password, private key, kubeconfig hoặc secret thật.
4. Chỉ đổi `[ ]` thành `[x]` sau khi acceptance criteria trong TASKS.md đạt và đã
   thêm evidence vào Completion record.
5. YAML/config tồn tại chưa đủ chứng minh deployment task hoàn tất.
