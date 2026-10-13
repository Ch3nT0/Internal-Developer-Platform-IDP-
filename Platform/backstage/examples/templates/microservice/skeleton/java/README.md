# ${{ values.name }}

${{ values.description }}

This repository contains the application source and its build workflow. Kubernetes
desired state belongs in the separate `${{ values.gitopsRepo }}` repository.

Runtime: **Java 21**. Compile with `javac -d classes src/Main.java
test/HealthTest.java`, run `java -cp classes HealthTest`, then
`java -cp classes Main` locally. The HTTP server listens on `0.0.0.0:8080`;
`GET /health` returns `{"status":"ok"}`. Build and run the sample with
`docker build -t ${{ values.name }}:local .` and
`docker run --rm -p 8080:8080 ${{ values.name }}:local`.

The included workflow currently checks repository structure. Image build/push
and GitOps updates are added in K03/K04 after backend secret provisioning.

Image: `${{ values.imageRepository }}`
Runtime namespace: `${{ values.namespace }}`
Environment: `${{ values.environment }}`
