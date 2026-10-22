# ${{ values.appName }}

${{ values.description }}

Runtime: Java 21. This repository contains one application; CI builds
`docker.io/<account>/${{ values.appName }}:<source SHA>` and deploys it by
pinned SSH after a push to `main`.

```sh
mkdir -p classes
javac -d classes src/*.java test/*.java
java -cp classes ServerTest
java -cp classes Main
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/version
```

`PORT` changes the local port; CI supplies `APP_VERSION` from the source SHA.
The app returns `{"status":"ok"}` at `/health` and the SHA at `/version`.
The Docker image runs as UID 10001. See `scripts/deploy-ssh.sh` for delivery.
