# Repose - Ubuntu 22.04 from package repository
# This Dockerfile installs Repose from a pre-built package repository.
# Requires REPOSE_VERSION build arg and a working APT repository.
#
FROM ubuntu:22.04

LABEL maintainer="The Repose Team <reposecore@rackspace.com>"
LABEL description="Repose - The REstful PrOxy Service Engine (repo install)"
LABEL base.os="Ubuntu 22.04 (Jammy)"

# This build-arg is used to pass the Repose version number which will be set up in this image.
ARG REPOSE_VERSION
ARG REPOSE_PACKAGE_REPO
ARG REPOSE_PACKAGE_KEY

RUN apt-get update -qq && apt-get install -qq -y \
        apt-transport-https \
        ca-certificates \
        wget \
        gnupg \
    && rm -rf /var/lib/apt/lists/*

# REPOSE_PACKAGE_REPO is an APT base URL; REPOSE_PACKAGE_KEY is its signing key URL.
RUN test -n "$REPOSE_VERSION" && test -n "$REPOSE_PACKAGE_REPO" && test -n "$REPOSE_PACKAGE_KEY" && \
    wget -qO /tmp/repose-key "$REPOSE_PACKAGE_KEY" && \
    gpg --dearmor -o /usr/share/keyrings/openrepose.gpg /tmp/repose-key && \
    echo "deb [signed-by=/usr/share/keyrings/openrepose.gpg] $REPOSE_PACKAGE_REPO stable main" > /etc/apt/sources.list.d/openrepose.list && \
    apt-get update -qq && apt-get install -y \
        openjdk-11-jre-headless \
        repose=$REPOSE_VERSION \
        repose-filter-bundle=$REPOSE_VERSION \
        repose-extensions-filter-bundle=$REPOSE_VERSION \
        repose-experimental-filter-bundle=$REPOSE_VERSION && \
    rm -rf /var/lib/apt/lists/* /tmp/repose-key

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
RUN chgrp -R 0 ${APP_ROOT} ${APP_VARS} ${APP_LOGS} && \
    chmod -R g=u ${APP_ROOT} ${APP_VARS} ${APP_LOGS}

WORKDIR ${APP_ROOT}
VOLUME ${APP_ROOT}

USER repose

EXPOSE 8080

CMD java $JAVA_OPTS -jar /usr/share/repose/repose.jar -c /etc/repose
