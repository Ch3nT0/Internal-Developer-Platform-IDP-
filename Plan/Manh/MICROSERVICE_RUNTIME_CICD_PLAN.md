# Kế hoạch Microservice đa runtime và CI/CD GitOps

**Ngày lập:** 2026-10-13. **Trạng thái:** kế hoạch, chưa triển khai.
**Phạm vi:** mở rộng template S01-MICRO đã chạy thật; thực hiện theo K01–K06 và
S02/S03-MICRO. Không sửa template Monolithic.

## Luồng đích

```text
Developer chọn Node.js / Python / Java trong Backstage
  → backend tạo app repo và GitOps repo private dưới central GitHub owner
  → backend cấp GitHub Actions secrets, tạo Argo CD Application/repo access
  → push lên main của app repo kích hoạt GitHub Actions
  → test → build image → push Docker Hub <account>/<app>:<source SHA>
  → CI sửa duy nhất image field ở GitOps repo, commit/push main
  → Argo CD tự sync → Kubernetes rollout và health check
```

Mỗi app có **một Docker Hub repository riêng** dưới **một account/namespace chung**:
`<DOCKERHUB_CENTRAL_NAMESPACE>/<app-name>`. Backend lấy namespace từ cấu hình
server; developer chỉ chọn tên app và runtime, không nhập/sửa account hoặc
image repository tùy ý. Tên account thực tế chưa được cung cấp, nên đây là
config key cần điền trước khi chạy thật, không giả định trùng GitHub owner.

## Quyết định thiết kế

| Mục | Quyết định cho triển khai |
| --- | --- |
| Runtime wizard | Enum `nodejs`, `python`, `java`; hiển thị Node.js, Python, Java. Backend chỉ render một app skeleton đã chọn; GitOps skeleton dùng chung. |
| Service contract | Mọi runtime nghe `0.0.0.0:8080`, có `GET /health` trả 200, log ra stdout, test tối thiểu và Dockerfile chạy non-root nếu image hỗ trợ. Chốt/pin phiên bản runtime tại lúc triển khai. |
| Repo | `<app-name>` và `<app-name>-gitops`, GitHub central owner hiện có, nhánh `main`, private. App repo chứa code/Dockerfile/CI; GitOps repo chứa manifests, không chứa source/credential. |
| Image | `docker.io/<account>/<app-name>:<full source SHA>`; lấy digest thực sau push. Không dùng `latest` hoặc ghi đè tag. GitOps pin digest cùng tag nếu pipeline hỗ trợ. |
| Manifest | Một Deployment và Service; `image` ở `deployment.yaml` là field duy nhất CI được sửa. Namespace `demo-<app-name>`, probes `/health` trên 8080, resources theo inventory. |
| CI | Workflow chạy `push` vào `main` và `workflow_dispatch`. Test/build phải đạt trước khi login/push. `permissions: contents: read`; Docker Hub token từ Actions secret. Giới hạn concurrency theo app/main để commit cũ không ghi đè image mới. |
| GitOps write | Actions dùng credential riêng chỉ có quyền ghi repo GitOps tương ứng; không dùng central publishing token hoặc developer token. CI đọc revision mới nhất, sửa duy nhất `image`, commit có source SHA, retry hữu hạn khi push conflict, không force-push. |
| Argo CD | Một Application cho mỗi app, trỏ private GitOps repo `main`/đúng path và namespace. Bật automated sync, self-heal; chỉ bật prune sau khi xác nhận ownership/resource boundary. Repo read credential riêng. |
| Docker Hub visibility | Chốt public/private trước lần deploy. Nếu private, provision imagePullSecret riêng cho namespace; không ghi token vào GitOps. |

## Trình tự triển khai

1. **Contract backend và secrets (Thực S02, Mạnh phối hợp).** Định nghĩa
   `DOCKERHUB_CENTRAL_NAMESPACE`, backend action trả image name cố định, chặn
   caller gửi namespace/image khác. Chọn names `DOCKERHUB_USERNAME`,
   `DOCKERHUB_TOKEN`, `GITOPS_PUSH_TOKEN` trong GitHub Actions; cấp từ backend
   sau khi repo tồn tại bằng GitHub API encryption. Tách Argo repo-read token,
   Docker registry pull token và Argo administration credential. Preflight
   kiểm tra thiếu config/credential trước khi tạo repo để tránh partial state.
2. **K01: ba skeleton.** Tạo Node.js, Python, Java service cùng `/health`, test,
   Dockerfile; một GitOps skeleton chung. Render cả ba lựa chọn; kiểm tra source
   của runtime khác không lọt vào app repo, CI không lọt GitOps repo; build/run
   container từng runtime và validate manifests.
3. **K02/S03: tạo hai repo và xử lý partial failure.** Giữ central GitHub
   owner và guard backend hiện có. Kiểm tra collision, báo URL của repo đã tạo
   khi bước sau lỗi; retry chỉ tiếp tục sau khi xác minh resource thuộc task.
4. **S02/K03: bật CI sau khi secrets sẵn sàng.** GitHub không cho cấp secret
   trước khi repo được tạo. Vì vậy publish app repo chưa kích hoạt workflow
   push, tạo hai repo, cấp Actions secrets, rồi thêm/bật workflow và dispatch
   lần đầu. Các push `main` tiếp theo tự chạy; tránh initial CI thất bại vì
   secrets chưa tồn tại. Build/test failure dừng trước push image/GitOps.
5. **K04: cập nhật GitOps.** Sau Docker Hub push, ghi nhận SHA + digest,
   checkout GitOps `main`, cập nhật đúng một image field, kiểm tra diff và
   commit/push. Với conflict, fetch lại và áp dụng lại tối đa số lần đã định;
   giữ mọi thay đổi ngoài image. Không có workflow ngược từ GitOps repo sang
   app repo để tránh loop.
6. **K05: nối Argo CD.** Cấu hình AppProject cho đúng central GitHub owner,
   namespace và resource kinds. Cấp repo-read credential, tạo Application
   sau khi GitOps repo đã có image hợp lệ; bật auto-sync/self-heal. Xác minh
   node/pod, repo access, image pull và `/health`. Giữ K3s API private và
   Caddy sở hữu public 80/443 như inventory hiện tại.
7. **K06: nghiệm thu và rollback.** Push một thay đổi code lên `main`; đối chiếu
   run ID → source SHA → image digest → GitOps commit → Argo sync revision →
   pod image/health. Revert image field trong GitOps, xác minh Argo đưa workload
   về image khỏe cũ. Lưu evidence đã che secret.

## Failure cases bắt buộc trước khi đánh dấu Done

- Runtime không hợp lệ, tên app/namespace không hợp lệ, caller sửa Docker Hub
  namespace/image hoặc GitHub owner: backend từ chối trước publish.
- Thiếu/sai Docker Hub token, không có quyền tạo image repository, test/build
  lỗi: không có GitOps commit; task/CI báo bước lỗi và cách khắc phục.
- Repo thứ hai hoặc cấp Actions secret thất bại: hiển thị repo đã tạo, không
  xóa/ghi đè tự động; có đường retry kiểm soát theo S03-MICRO.
- GitOps token thiếu quyền, branch protection và hai build gần nhau: không
  force-push, không mất thay đổi ngoài image, image cuối theo commit mới nhất.
- Argo không đọc được private repo, image private không pull được, sync/health
  lỗi: hiển thị trạng thái rõ; không báo deploy thành công giả.
- Rà frontend, workflow/task logs, generated repos và GitOps manifests để xác
  nhận không có Docker Hub/GitHub/Argo credential thật.

## Đầu vào cần chốt trước khi chạy thật

| Đầu vào | Ai cung cấp | Trạng thái |
| --- | --- | --- |
| Tên Docker Hub account chung (`<account>` trong `<account>/<app>`) | Operator | Chưa có giá trị thực tế |
| Docker Hub username + scoped access token, nơi lưu server-side | Operator/Thực | Chưa cấu hình |
| GitOps repo write credential tách central publishing token | Operator/Thực | Chưa cấu hình |
| Argo CD repo-read credential và cách tạo Application tự động | Operator/Mạnh | Chưa cấu hình |
| Public/private image và imagePullSecret nếu private | Operator | Chưa chốt |
| Quy tắc branch protection GitOps và lựa chọn prune | Operator/Mạnh | Chưa chốt |

Checkbox K01–K06 trong [PLAN.md](PLAN.md) chỉ được tick theo evidence triển khai
và chạy thật; tài liệu này không xác nhận pipeline hoặc Argo sync đã hoạt động.
