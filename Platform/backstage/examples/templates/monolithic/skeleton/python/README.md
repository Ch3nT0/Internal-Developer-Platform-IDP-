# ${{ values.appName }}

${{ values.description }}

Runtime: Python 3.12. This repository contains one application; CI builds
`docker.io/<account>/${{ values.appName }}:<source SHA>` and deploys it by
pinned SSH after a push to `main`.

```sh
python -m unittest discover -s tests -v
python -m src.server
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/version
```

`PORT` changes the local port; CI supplies `APP_VERSION` from the source SHA.
The app returns `{"status":"ok"}` at `/health` and the SHA at `/version`.
The Docker image runs as UID 10001. See `scripts/deploy-ssh.sh` for delivery.
