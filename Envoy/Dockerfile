# © Copyright IBM Corporation 2024, 2026.
# LICENSE: Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0)

########## Dockerfile for Envoy version 1.40.2 #########
#
# This Dockerfile builds a basic installation of Envoy.
#
#
# To build this image, from the directory containing this Dockerfile
# (assuming that the file is named Dockerfile):
# docker build -t envoy:v1.40.2 .
#
# To start container from image & start an application in production mode
# docker run -d --name envoy -p 9901:9901 -p 10000:10000 envoy:v1.40.2
# Reference:
# https://github.com/envoyproxy/envoy
# https://www.envoyproxy.io/docs/envoy/v1.40.2/start/docker
#
##################################################################################
FROM s390x/ubuntu:22.04 AS builder

# The author
LABEL maintainer="LoZ Open Source Ecosystem (https://www.ibm.com/community/z/open-source)"
ENV SOURCE_ROOT=/tmp/source
ENV PREFIX=/usr/local

RUN  apt-get update && DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC apt-get install -y wget sudo \
     && sudo useradd -s /bin/bash -d /home/nonroot/ -m -G sudo nonroot \
     && echo "nonroot ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers \
     && mkdir -p $SOURCE_ROOT \
     && chown -R nonroot:nonroot $SOURCE_ROOT \
     && sudo chmod -R 755 $SOURCE_ROOT

USER nonroot

RUN cd $SOURCE_ROOT \
    && wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Envoy/1.40.2/build_envoy.sh \
    && bash build_envoy.sh -y \
    && cd $SOURCE_ROOT/envoy/ \
# Build su-exec
    && bazel build @su-exec//:su-exec -c opt \
# Prepare runtime files and strip binaries to optimize image size
    && mkdir -p /tmp/bin \
    && cp -f $SOURCE_ROOT/envoy/bazel-bin/source/exe/envoy-static /tmp/bin/envoy \
    && cp -f $SOURCE_ROOT/envoy/bazel-bin/external/su-exec+/su-exec /tmp/bin/su-exec \
    && cp -f $SOURCE_ROOT/envoy/configs/envoyproxy_io_proxy.yaml /tmp/bin/envoyproxy_io_proxy.yaml \
    && cp -f $SOURCE_ROOT/envoy/distribution/docker/docker-entrypoint.sh /tmp/bin/docker-entrypoint.sh \
    && chmod +w /tmp/bin/envoy /tmp/bin/su-exec \
    && strip --strip-all /tmp/bin/envoy \
    && strip --strip-all /tmp/bin/su-exec
# STAGE: envoy-base
FROM s390x/ubuntu:22.04 AS envoy-base
# The author
LABEL maintainer="LoZ Open Source Ecosystem (https://www.ibm.com/community/z/open-source)"
ENV SOURCE_ROOT=/tmp/source
ENV DEBIAN_FRONTEND=noninteractive
#Expose the port for envoy
EXPOSE 10000
CMD ["envoy", "-c", "/etc/envoy/envoy.yaml"]
RUN mkdir -p /etc/envoy \
    && adduser --group --system envoy
ENTRYPOINT ["/docker-entrypoint.sh"]
RUN --mount=type=tmpfs,target=/var/cache/apt \
    --mount=type=tmpfs,target=/var/lib/apt/lists \
    apt-get -qq update \
    && apt-get -qq upgrade -y \
    && apt-get -qq install --no-install-recommends -y ca-certificates tzdata libatomic1 \
    && apt-get -qq autoremove -y
# STAGE: envoy
FROM envoy-base AS envoy
COPY --from=builder --chown=0:0 --chmod=644 /tmp/bin/envoyproxy_io_proxy.yaml /etc/envoy/envoy.yaml
COPY --from=builder --chown=0:0 --chmod=755 /tmp/bin/su-exec /usr/local/bin/su-exec
COPY --from=builder --chown=0:0 --chmod=755 /tmp/bin/docker-entrypoint.sh /
COPY --from=builder --chown=0:0 --chmod=755 /tmp/bin/envoy /usr/local/bin/envoy
# Set final image to envoy
FROM envoy
