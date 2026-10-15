# ${{ values.serviceName }}

${{ values.description }}

Python service in the `${{ values.appName }}` application.

Runtime: **Python 3.12**. Run `python -m unittest discover -s tests -v` and
`python -m src.server` locally. The HTTP server listens on `0.0.0.0:8080`;
`GET /` displays `Đang chạy runtime Python`, and `GET /health` returns
`{"status":"ok"}`. Build and run the sample with
`docker build -t ${{ values.appName }}-${{ values.serviceName }}:local .`.

Runtime namespace: `${{ values.namespace }}`
Environment: `${{ values.environment }}`
