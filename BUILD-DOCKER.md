# Building Docker images

The root `Dockerfile` builds Repose from source with Temurin 11 and runs it on
`eclipse-temurin:11-jre-jammy`. It includes the valve JAR, all three filter bundles,
and default configuration. Test sources are excluded from the context, but Gradle
project definitions are retained. Run tests separately before publishing images.

```bash
docker build -t repose:9.1.0.5-java11 .
docker compose up -d
```

## Images from local packages

The existing Gradle pipeline stages DEB/RPM packages with the Dockerfiles under
`repose-aggregator/artifacts/docker/src/docker/resources/file/`.
Those Dockerfiles consume the staged packages, rather than the source checkout.

```bash
./gradlew :repose-aggregator:artifacts:docker:buildUbuntuImage
./gradlew :repose-aggregator:artifacts:docker:buildRockyImage
```

Ubuntu uses `ubuntu:22.04` and `openjdk-11-jre-headless`. Rocky uses
`rockylinux:9-minimal` and signed `temurin-11-jre-headless` packages from the
[Adoptium RPM repository](https://adoptium.net/installation/linux/). Rocky 9's own
OpenJDK 11 package is no longer maintained. RPMs require the vendor-neutral
`jre-11-headless` capability; DEBs require `java11-runtime-headless`.
The old `centos/` directories and Gradle task names have been renamed to `rocky/`.

To build manually, first stage the packages and Dockerfiles:

```bash
./gradlew :repose-aggregator:artifacts:docker:copyPackages :repose-aggregator:artifacts:docker:copyDockerfiles
docker build -t repose:java11-rocky repose-aggregator/artifacts/docker/build/docker/rocky
```

## Images from a package repository

Passing `-Prepose-version` selects the `repo/` Dockerfiles. Supply a working package
repository and signing key. The build fails if these are missing; it must not produce
an image without Repose. Ubuntu expects an APT repository with `stable main`; Rocky
expects a Yum repository. Both verify package signatures.

```bash
./gradlew :repose-aggregator:artifacts:docker:buildUbuntuImage \
  -Prepose-version=9.1.0.5 \
  -Prepose-package-repo-ubuntu=https://packages.example.com/repository/debian \
  -Prepose-package-key=https://packages.example.com/signing-key.asc

./gradlew :repose-aggregator:artifacts:docker:buildRockyImage \
  -Prepose-version=9.1.0.5 \
  -Prepose-package-repo-rocky=https://packages.example.com/repository/el \
  -Prepose-package-key=https://packages.example.com/signing-key.asc
```

The corresponding Docker build arguments are `REPOSE_VERSION`, `REPOSE_PACKAGE_REPO`,
and `REPOSE_PACKAGE_KEY`. Repository installs require published Java 11 packages.
Release publishing retains its existing tasks and requires valid hosting and credentials.

## Running

```bash
docker run --rm -p 8080:8080 \
  -v /path/to/config:/etc/repose \
  -e JAVA_OPTS="-Xmx1024m" \
  repose:9.1.0.5-java11
```

Images run as the `repose` user. `/etc/repose` is the configuration volume;
`JAVA_OPTS` controls JVM flags. Port 8080 is the default and can be changed in
`system-model.cfg.xml`.
