# Kế hoạch Microservice nhiều service với một GitOps repo chung

**Ngày cập nhật:** 2026-10-14. **Trạng thái:** K01B đã render/validate local,
K02 đã nghiệm thu repo/path thật; K03 đã có workflow/gate validate local nhưng
chưa push image thật; K04–K06 chưa triển khai. Tài liệu này thay thế
thiết kế “mỗi app hai repo” cho K01B–K06.
S01/K01 đã commit ở `7a28dc5` vẫn là bằng chứng của phiên bản cũ, không chứng
minh luồng repo chung hoặc app nhiều service đã chạy.

## Mô hình đích

- **Một GitOps repo chung** dưới central GitHub owner, ví dụ
  `<central-owner>/platform-gitops`, quản lý mọi app. Tên repo chính thức được
  cấu hình một lần ở backend, không nhập trong wizard.
- **Mỗi app một app repo riêng** dưới central GitHub owner. Một app có một hoặc
  nhiều service, mỗi service chọn runtime Node.js/Python/Java độc lập.
- **Mỗi app một namespace**, ví dụ `demo-orders`. Mọi service của `orders` ở
  namespace đó; app khác dùng namespace khác.
- **Mỗi service một Docker Hub image** dưới cùng Docker Hub account, ví dụ
  `<dockerhub-account>/orders-api:<source SHA>` và
  `<dockerhub-account>/orders-worker:<source SHA>`. Account cố định ở backend;
  tên app/service được validate, không nhập image repo tùy ý.
- **Một Argo CD Application cho mỗi app**, trỏ vào path của app trong GitOps
  repo chung. Argo CD hiện đã cài; K05 chỉ cấu hình repo access, Application và
  auto-sync, không cài lại.

```text
GitHub central owner
├── orders                 # app repo: services/api, services/worker, CI
├── billing                # app repo: services/api, CI
└── platform-gitops        # duy nhất một repo GitOps
    └── apps
        ├── orders         # namespace demo-orders, manifests api + worker
        └── billing        # namespace demo-billing, manifests api

Argo CD hiện có
├── Application orders  -> platform-gitops/apps/orders  -> demo-orders
└── Application billing -> platform-gitops/apps/billing -> demo-billing
```

Theo [Argo CD Application spec](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/),
Application có thể chọn `repoURL`, `path`, destination và automated sync; vì vậy
nhiều Application có thể đọc các path khác nhau của cùng repo.

## Contract của wizard và generated files

Wizard nhận `appName`, catalog owner/system, môi trường và danh sách `services`
không rỗng. Mỗi service có `name` duy nhất trong app, `runtime` thuộc
`nodejs|python|java` và mô tả. Backend chặn tên trùng, path traversal, namespace
khác `demo-<appName>` và giá trị cố sửa central GitHub/Docker Hub owner. Giai
đoạn đầu hỗ trợ chọn nhiều service khi tạo app; thêm service vào app đã có cần
một luồng update/PR riêng, không chạy lại scaffold để ghi đè repo.

App repo:

```text
services/api/{Dockerfile,src,tests,...}
services/worker/{Dockerfile,src,tests,...}
.github/workflows/ci.yaml
catalog-info.yaml
README.md
```

GitOps repo chung:

```text
apps/orders/kustomization.yaml
apps/orders/services/api/{deployment.yaml,service.yaml}
apps/orders/services/worker/{deployment.yaml,service.yaml}
apps/billing/...
```

Mỗi Deployment/Service có tên và selector theo `<app>-<service>`, port 8080,
`/health`, resource limits và namespace `demo-<app>`. CI chỉ được đề nghị đổi
image field của service tương ứng. Không có app source, workflow hoặc secret
trong GitOps repo.

## Luồng tạo app và CI/CD

1. Backend preflight central GitHub owner, Docker Hub account, credential
   provisioning và quyền cập nhật GitOps chung. Xác minh app repo/path
   `apps/<app>` chưa tồn tại; không xóa hay ghi đè tài nguyên cũ.
2. Scaffold **một** app repo với mọi service đã chọn. Provision Docker Hub
   Actions secret trước khi bật workflow push đầu tiên. Reserve path
   `apps/<app>` trong GitOps repo theo commit/PR có kiểm tra collision.
3. Push `main` của app repo chạy test/build cho service thay đổi; lần đầu build
   mọi service. Push image tag bằng source SHA, ghi digest thực. Nếu một service
   fail, không đề nghị thay image service đó.
4. CI gửi yêu cầu cập nhật image cho **central GitOps updater**. Updater giữ
   credential ghi repo chung ở backend; app workflows không nhận token có quyền
   sửa toàn bộ repo. Xác thực GitHub Actions OIDC (issuer, signature, audience,
   repository ID, `main` ref, run/source SHA), đối chiếu app/service mapping và
   chỉ sửa `apps/<app>/services/<service>/deployment.yaml` image field. [GitHub
   OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)
   mô tả claims và điều kiện xác thực cần kiểm tra.
5. Updater tạo commit hoặc PR theo branch protection, retry bounded trên
   revision mới nhất, giữ mọi file ngoài path/field được phép. Với build chạy
   đảo thứ tự, không cho SHA cũ ghi đè image mới. GitOps repo không kích hoạt
   workflow build app, tránh loop.
6. Sau khi tất cả image ban đầu tồn tại, tạo manifests có image hợp lệ và
   một Argo CD Application trỏ `apps/<app>`/`main`/`demo-<app>`. Bật automated
   sync và self-heal; prune chỉ sau khi xác nhận resource ownership. Các commit
   GitOps tiếp theo được Argo CD tự sync, CI không gọi Argo để deploy.
7. Nghiệm thu code push → test → Docker Hub tag/digest → GitOps commit/PR →
   Argo sync/health cho **từng service**; rollback một service bằng GitOps mà
   không làm thay đổi image của service khác.

## Quyền và failure boundary

Shared GitOps repo làm tăng phạm vi ảnh hưởng của credential ghi. Vì vậy không
cấp `GITOPS_PUSH_TOKEN` chung cho mọi app repo. Central updater phải enforce
repo ID ↔ app path ↔ service mapping ở backend, ghi audit task/run ID, và có
quyền tối thiểu trên repo chung. Argo CD dùng **một credential chỉ đọc** repo
chung; Docker Hub push token và image pull credential tách riêng. Giá trị secret
không đi vào wizard, source repo, GitOps repo, task output hoặc logs.

- App repo tạo xong nhưng reserve GitOps path lỗi: trả URL repo và bước lỗi;
  retry idempotent, không tạo app repo thứ hai.
- App path đã thuộc app khác, service name trùng, hoặc request sửa path ngoài
  `apps/<app>`: từ chối trước khi ghi repo chung.
- Một service build fail: các service khác giữ image cũ; báo rõ service/run.
- Updater thiếu quyền/conflict/branch protection: không force-push, giữ
  revision mới nhất, báo cách operator xử lý.
- Repo read/image pull/Argo sync fail: không báo deploy thành công giả; portal
  hiển thị trạng thái theo app và từng service.
- Test hai app cập nhật cùng lúc, hai service cùng app cập nhật gần nhau,
  thay đổi cấu hình ngoài image field, retry và rollback.

## Thứ tự việc mới và trạng thái

| Phần | Việc cần làm | Trạng thái |
| --- | --- | --- |
| K01B | Ghép các runtime skeleton K01 thành app repo có danh sách service; GitOps manifests nhiều service theo `apps/<app>`; render/build/validate 1 và 2+ service | Done — [evidence](evidence/K01B.md) |
| S01/K02 | Đổi template từ hai `publish:github` sang một app repo + ghi path trong shared GitOps repo; backend cố định shared repo | Done — [evidence](evidence/K02.md) |
| S02/S03 | Provision secret, path reservation, collision/partial failure/retry contract mới | S02 Done — live scaffold xác nhận hai secrets, `IMAGE_CI_ENABLED` và bootstrap; S03 còn Doing |
| K03 | CI build/push image riêng cho từng service, Docker Hub account chung, SHA tag/digest | Done — bootstrap hai service, selective `main` push, build/credential failures, redaction và healthy recovery đã chạy live; xem [K03](evidence/K03.md) |
| K04 | Central updater có OIDC/path guard, ghi image đúng service vào shared GitOps repo | Done — [evidence](evidence/K04.md) |
| K05 | Dùng K3s/Argo CD hiện có; một Application/namespace cho mỗi app, repo read credential chung | Todo |
| K06 | E2E hai app, app nhiều service, auto-sync và rollback từng service | Todo |

S01/K01 cũ có evidence chạy thật nhưng **chưa đạt acceptance mới**. K01B đã
có [evidence local](evidence/K01B.md); K02 có [evidence live](evidence/K02.md).
K03 và K04 đã Done với evidence live; K05–K06 chưa tick.
Repo `s01micro-mv637kae-gitops` được
tạo khi thử phiên bản cũ là test artifact; không tự xóa hoặc đưa vào shared repo.

## Đầu vào còn cần trước khi chạy thật

- Repo GitOps chung đã chốt/tạo: `Ch3nT0/platform-gitops`; Docker Hub account
  chung: `ledoanmanh`. K02 chưa push image, nên các manifest vẫn dùng
  `:bootstrap` và Argo CD chưa sync app này.
- Public/private Docker Hub images; nếu private, imagePullSecret trong namespace.
- Branch protection/PR merge policy cho repo GitOps chung; phạm vi quyền
  central updater và cơ chế cấp token/identity.
- Cách thêm service vào app đã có, gồm ownership và migration contract.
