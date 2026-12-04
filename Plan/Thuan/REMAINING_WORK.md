# Trạng thái phần Thuận — 2026-11-29

Đối chiếu PLAN, evidence và ADR hiện hành. Monolithic giữ đúng một app repo,
Docker Hub và SSH/Docker trên server; shared GitOps trong ADR 0004 thuộc
Microservice. Không dùng checkbox cũ thay cho evidence live mới nhất.

| Task | Tiến độ được chứng minh | Còn thiếu |
| --- | --- | --- |
| S01-MONO | Template/catalog; Node.js và Python có scaffold live; ba runtime render/container local | Java chưa có nghiệm thu scaffold live; không suy local thành live |
| M01 | Skeleton/container local đạt; Node.js, Python, Java có health/version và instrumentation | Duy trì contract khi phát hành mới |
| M02 | Python build/push thật; invalid registry token và build failure đã thử | Workflow fixes trong PR chưa vào main; kiểm chứng main mới và tái sử dụng digest |
| M03 | Python first deploy healthy; helper so SHA/digest; fixture pull/health/SSH recovery có evidence | Source update mới thật qua CI và đối chiếu host |
| M04 | Scaffold → repo → secret metadata → first deploy chạy thật | Second source release qua protected PR → main → digest → host/version/health |
| S03-MONO | Guard và local retry; real task retry tại render; fix known-host preflight ngày 01/11 | Later-phase live checkpoint recovery ở publish/secret/catalog chưa đủ |
| O01-MONO | Tab CI/CD và Docker status đã nghiệm thu cho baseline Python, có A/B/anonymous | Quan sát lại version/digest sau second release |
| O03-MONO | Nhiều ca failure/ACL/credential scan có evidence; local regression mới đạt | Full matrix live, credential thực sự hết hạn, later-phase checkpoint và M04 |
| O04-MONO | Runbook và checklist người nhận đã có | Demo second release và người nhận khác chạy lại đầy đủ |
| Hỗ trợ AI Ops | Ba skeleton có metric port 9090 và JSON logs | Release image đã instrument; route scrape/log collection nội bộ; schema/retention/isolation và incident demo với Thực |

## Rà soát luồng backend — 2026-11-29

- Đã sửa GitHub Actions client: chấp nhận create-variable HTTP 201 body rỗng,
  update/create có giới hạn khi concurrent retry, đọc đủ trang secret/variable
  metadata và trả lỗi an toàn khi JSON sai.
- Catalog dry-run xác minh Component/name/owner/default namespace trước khi
  lưu location; retry sau add-response failure yêu cầu đúng cả type và target.
  App tên `generated-*` được chọn đúng thay vì nhầm với generated Location.
- Renderer Monolithic kiểm tra entity refs đầy đủ và chặn newline/YAML input
  qua direct backend trước registry/render.
- Docker status chỉ trả field đã kiểm tra đúng kiểu; helper phân biệt lỗi
  daemon với container vắng mặt và dừng deploy trước mutation khi inventory lỗi.
- Toàn backend: **20 suites/172 tests pass, 7 suites/10 tests skip** do có gate
  môi trường; TypeScript, scoped ESLint/Prettier đạt. Host helper 3/3 test cô lập
  và shell syntax đạt. Không tính các test skip thành nghiệm thu live.
- GitHub read-only: Python và Node PR #1 vẫn open/unmerged/blocked tại đúng
  head cũ. Docker Python vẫn healthy ở first source SHA.
- Chi tiết rollout và smoke sau sửa được ghi tại
  [evidence rà soát](evidence/FLOW_REVIEW_2026-11-29.md).
- Backend/helper mới đã triển khai; readiness và public O01 smoke 1/1 pass.
  Python app giữ nguyên container/image/source SHA; không có second app release.

## Kiểm tra lịch sử — 2026-11-01

- GitHub: Python PR #1 và Node PR #1 còn mở, chưa có review; mỗi repo yêu cầu
  một approval và enforce admin. Latest PR CI test pass, build/deploy skipped.
- Docker: Python baseline vẫn healthy tại source SHA
  `b081bf1c516ff2cedd70762391bc52dd04c14948`; chưa có second release.
- Sửa preflight known-hosts để xử lý whitespace, alias và ECDSA, đồng thời
  từ chối host/port sai hoặc record thiếu key trước GitHub API.
- Guard/publish/provision/catalog/render: 5 suites, 78 tests pass; TypeScript
  và scoped ESLint pass. Đây là local verification, chưa deploy bản sửa mới.
- Delivery render 6/6 pass; shell syntax và thực thi stale-run guard đạt với
  main trùng, main đổi/sai định dạng và lookup lỗi.

## Thứ tự tiếp tục

1. Reviewer độc lập review [Python PR #1](https://github.com/Ch3nT0/mono-python-1022a/pull/1)
   rồi merge theo branch rule hiện có. Không dùng thay đổi approval của các repo
   Microservice làm quyền giảm approval cho repo Monolithic.
2. Theo dõi main CI; ghi source SHA mới, digest, container image/digest,
   timestamp, `/health` và `/version` theo [M04](evidence/M04.md).
3. Theo dõi rollout backend/helper và kết quả smoke tại evidence ngày 29/11;
   readiness/status không thay cho full-task provisioning acceptance.
4. Dùng môi trường/allocation được cô lập cho later-phase failure/retry;
   không đổi credential dùng chung để tạo lỗi. Ghi rõ giả lập và live.
5. Phối hợp Thực về O02 và telemetry; phần Thuận không tự đóng native ACL,
   AI06 hoặc AI07. Chạy [checklist người nhận](HANDOVER_CHECKLIST.md) để chốt O04.

Chi tiết: [PLAN](PLAN.md), [S03](evidence/S03-MONO.md),
[O03](evidence/O03-MONO.md), [AI handoff](evidence/AI_OPS_MONO.md).
