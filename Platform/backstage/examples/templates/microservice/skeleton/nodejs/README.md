# ${{ values.serviceName }}

${{ values.description }}

Node.js service in the `${{ values.appName }}` application.

Runtime: **Node.js 22**. Run `npm test` and `npm start` locally. The HTTP server
listens on `0.0.0.0:8080`; `GET /` displays `Đang chạy runtime Node.js`, and
`GET /health` returns `{"status":"ok"}`. Build and
run the sample with `docker build -t ${{ values.appName }}-${{ values.serviceName }}:local .`.

Runtime namespace: `${{ values.namespace }}`
Environment: `${{ values.environment }}`
