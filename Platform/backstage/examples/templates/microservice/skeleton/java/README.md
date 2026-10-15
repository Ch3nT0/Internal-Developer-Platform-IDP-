# ${{ values.serviceName }}

${{ values.description }}

Java service in the `${{ values.appName }}` application.

Runtime: **Java 21**. Compile with `javac -d classes src/Main.java
test/HealthTest.java`, run `java -cp classes HealthTest`, then
`java -cp classes Main` locally. The HTTP server listens on `0.0.0.0:8080`;
`GET /` displays `Đang chạy runtime Java`, and `GET /health` returns
`{"status":"ok"}`. Build and run the sample with
`docker build -t ${{ values.appName }}-${{ values.serviceName }}:local .`.

Runtime namespace: `${{ values.namespace }}`
Environment: `${{ values.environment }}`
