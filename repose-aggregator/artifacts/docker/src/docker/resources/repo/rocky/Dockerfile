# Repose - Rocky Linux 9 from package repository
# Replaces the legacy CentOS 7 Dockerfile (CentOS 7 EOL: June 2024)
# This Dockerfile installs Repose from a pre-built package repository.
# Requires REPOSE_VERSION build arg and a working Yum/DNF repository.
#
FROM rockylinux:9-minimal

LABEL maintainer="The Repose Team <reposecore@rackspace.com>"
LABEL description="Repose - The REstful PrOxy Service Engine (repo install)"
LABEL base.os="Rocky Linux 9"

# This build-arg is used to pass the Repose version number which will be set up in this image.
ARG REPOSE_VERSION
ARG REPOSE_PACKAGE_REPO
ARG REPOSE_PACKAGE_KEY

# Use maintained Temurin packages; Rocky 9 no longer updates OpenJDK 11.
RUN printf '[Adoptium]\nname=Adoptium\nbaseurl=https://packages.adoptium.net/artifactory/rpm/rhel/9/$basearch\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.adoptium.net/artifactory/api/gpg/key/public\n' > /etc/yum.repos.d/adoptium.repo

RUN microdnf install -y --nodocs \
        temurin-11-jre-headless \
        shadow-utils \
        chkconfig \
        wget \
        ca-certificates \
    && microdnf clean all

# REPOSE_PACKAGE_REPO is a Yum base URL; verify packages with its signing key.
RUN test -n "$REPOSE_VERSION" && test -n "$REPOSE_PACKAGE_REPO" && test -n "$REPOSE_PACKAGE_KEY" && \
    printf '[openrepose]\nname=Repose\nbaseurl=%s\nenabled=1\ngpgcheck=1\ngpgkey=%s\n' "$REPOSE_PACKAGE_REPO" "$REPOSE_PACKAGE_KEY" > /etc/yum.repos.d/openrepose.repo && \
    microdnf install -y \
        repose-$REPOSE_VERSION \
        repose-filter-bundle-$REPOSE_VERSION \
        repose-extensions-filter-bundle-$REPOSE_VERSION \
        repose-experimental-filter-bundle-$REPOSE_VERSION && \
    microdnf clean all

ENV APP_ROOT=/etc/repose \
    APP_VARS=/var/repose \
    APP_LOGS=/var/log/repose \
    JAVA_OPTS=

# Turn off local logging
RUN if [ -f ${APP_ROOT}/log4j2.xml ]; then \
        sed -i 's,<\(Appender.*RollingFile.*/\)>,<!--\1-->,' ${APP_ROOT}/log4j2.xml && \
        sed -i 's,<\(Appender.*PhoneHomeMessages.*/\)>,<!--\1-->,' ${APP_ROOT}/log4j2.xml; \
    fi

# Arbitrary User ID support
RUN chown -R repose:repose ${APP_ROOT} ${APP_VARS} ${APP_LOGS} /usr/share/repose && \
    chgrp -R 0 ${APP_ROOT} ${APP_VARS} ${APP_LOGS} /usr/share/repose && \
    chmod -R g=u ${APP_ROOT} ${APP_VARS} ${APP_LOGS} /usr/share/repose

WORKDIR ${APP_ROOT}
VOLUME ${APP_ROOT}

USER repose

EXPOSE 8080

CMD java $JAVA_OPTS -jar /usr/share/repose/repose.jar -c /etc/repose
