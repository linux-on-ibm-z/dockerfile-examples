# © Copyright IBM Corporation 2019, 2026.
# LICENSE: Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0)
##################### Dockerfile for Apache Spark version 4.3.0 ###################################################
#
# This Dockerfile builds a basic installation of Apache Spark.
#
# To build this image, from the directory containing this Dockerfile and entrypoint.sh
# (assuming that the file is named Dockerfile):
# docker build -t <image_name> .
#
# To start Apache Spark through the Scala shell:
# docker run --name <container name> -it <image_name> /opt/spark/bin/spark-shell
#
##################################################################################################################
# Base Image
FROM s390x/ubuntu:22.04 AS builder

ARG SPARK_VER=v4.3.0

LABEL maintainer="LoZ Open Source Ecosystem (https://www.ibm.com/community/z/open-source)"

ARG PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/4.3.0/patch"
ARG JDK17_URL="https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz"
ARG JDK8_URL="https://github.com/ibmruntimes/semeru8-binaries/releases/download/jdk-8.0.512.0/ibm-semeru-open-jdk_s390x_linux_8.0.512.0.tar.gz"

ENV SOURCE_DIR=/root
WORKDIR $SOURCE_DIR

ENV SNAPPY_HOME=$SOURCE_DIR/snappy-1.1.4
ENV LEVELDB_HOME=$SOURCE_DIR/leveldb
ENV LEVELDBJNI_HOME=$SOURCE_DIR/leveldbjni
ENV LIBRARY_PATH=$SNAPPY_HOME
ENV C_INCLUDE_PATH=$LIBRARY_PATH
ENV CPLUS_INCLUDE_PATH=$LIBRARY_PATH
ENV LD_LIBRARY_PATH=$SOURCE_DIR/leveldbjni/META-INF/native/linux64/s390x

ENV TZ=America/Toronto
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# Install the dependencies
RUN apt-get update -y && DEBIAN_FRONTEND=noninteractive apt-get install -y wget tar git libtool autoconf build-essential curl apt-transport-https cmake python3 procps zip

# Install Java (JDK 8, used only to build leveldbjni)
RUN mkdir -p /opt/openjdk/8/ \
&& curl -fsSL -o jdk8.tar.gz "${JDK8_URL}" \
&& tar -zxf jdk8.tar.gz -C /opt/openjdk/8/ --strip-components 1

# Install Java (JDK 17)
RUN mkdir -p /opt/openjdk/17/ \
&& curl -fsSL -o jdk17.tar.gz "${JDK17_URL}" \
&& tar -zxf jdk17.tar.gz -C /opt/openjdk/17/ --strip-components 1

# Install Maven 3.8.x (required for leveldbjni hawtjni plugin and aircompressor)
# Spark's ./build/mvn wrapper auto-downloads Maven 3.9.15 for the main build
RUN curl -sSL -o apache-maven-3.8.9-bin.tar.gz "https://archive.apache.org/dist/maven/maven-3/3.8.9/binaries/apache-maven-3.8.9-bin.tar.gz" \
&& tar -zxf apache-maven-3.8.9-bin.tar.gz

# Build Snappy
RUN wget https://github.com/google/snappy/releases/download/1.1.4/snappy-1.1.4.tar.gz \
&& tar -zxf snappy-1.1.4.tar.gz \
&& cd snappy-1.1.4 \
&& ./configure --disable-shared --with-pic \
&& make \
&& make install

# Build LevelDB JNI
RUN git clone -b s390x https://github.com/linux-on-ibm-z/leveldb.git \
&& git clone -b leveldbjni-1.8-s390x https://github.com/linux-on-ibm-z/leveldbjni.git \
&& cd ${LEVELDB_HOME} \
&& git apply ${LEVELDBJNI_HOME}/leveldb.patch \
&& make libleveldb.a \
&& cd ${LEVELDBJNI_HOME} \
&& JAVA_HOME="/opt/openjdk/8" PATH="/opt/openjdk/8/bin:${SOURCE_DIR}/apache-maven-3.8.9/bin:${PATH}" mvn -B clean install -P download -Plinux64-s390x -DskipTests \
&& JAVA_HOME="/opt/openjdk/8" PATH="/opt/openjdk/8/bin:${SOURCE_DIR}/apache-maven-3.8.9/bin:${PATH}" jar -xvf ${LEVELDBJNI_HOME}/leveldbjni-linux64-s390x/target/leveldbjni-linux64-s390x-1.8.jar

# Build AirCompressor (Spark 4.3.0 bundles aircompressor 2.0.3 via ORC; the stock jar rejects big endian)
RUN git clone -b "2.0.3" --single-branch https://github.com/airlift/aircompressor.git \
&& cd aircompressor \
&& curl -fsSL "${PATCH_URL}/aircompressor.diff" | git apply - \
&& rm -f .mvn/maven.config \
&& JAVA_HOME="/opt/openjdk/17" PATH="/opt/openjdk/17/bin:${SOURCE_DIR}/apache-maven-3.8.9/bin:${PATH}" mvn install -B -V -DskipTests -Dair.check.skip-all

# Build Apache Spark as a binary distribution (same layout and profiles as the community spark-4.3.0-bin-hadoop3 tarball)
RUN git clone -b "${SPARK_VER}" --depth 1 https://github.com/apache/spark.git \
&& cd spark \
&& curl -fsSL "${PATCH_URL}/spark.diff" | git apply - \
&& JAVA_HOME="/opt/openjdk/17" PATH="/opt/openjdk/17/bin:${PATH}" ./dev/make-distribution.sh -Phive -Phive-thriftserver -Pkubernetes -Pyarn \
&& mkdir -p dist/lib_override \
&& cp ${LEVELDBJNI_HOME}/META-INF/native/linux64/s390x/libleveldbjni.so dist/lib_override/

# Runtime image: same base image and steps as the community scala2.13-java17-ubuntu Dockerfile
FROM eclipse-temurin:17-jammy

LABEL maintainer="LoZ Open Source Ecosystem (https://www.ibm.com/community/z/open-source)"

ARG spark_uid=185

RUN groupadd --system --gid=${spark_uid} spark && \
    useradd --system --uid=${spark_uid} --gid=spark spark

RUN set -ex; \
    apt-get update; \
    apt-get install -y gnupg2 wget bash tini libc6 libpam-modules krb5-user libnss3 procps net-tools gosu libnss-wrapper libjemalloc2; \
    mkdir -p /opt/spark; \
    mkdir /opt/spark/python; \
    mkdir -p /opt/spark/examples; \
    mkdir -p /opt/spark/work-dir; \
    mkdir -p /opt/spark/lib_override; \
    chmod g+w /opt/spark/work-dir; \
    touch /opt/spark/RELEASE; \
    chown -R spark:spark /opt/spark; \
    echo "auth required pam_wheel.so use_uid" >> /etc/pam.d/su; \
    rm -rf /var/lib/apt/lists/*

# Copy the distribution built in the builder stage (instead of downloading the release tarball)
RUN --mount=from=builder,source=/root/spark/dist,target=/tmp/spark-dist \
    set -ex; \
    cd /tmp/spark-dist; \
    cp -r jars /opt/spark/; \
    cp RELEASE /opt/spark/; \
    cp -r bin /opt/spark/; \
    cp -r sbin /opt/spark/; \
    cp kubernetes/dockerfiles/spark/decom.sh /opt/; \
    cp -r examples /opt/spark/; \
    ln -s "$(basename /opt/spark/examples/jars/spark-examples_*.jar)" /opt/spark/examples/jars/spark-examples.jar; \
    cp -r kubernetes/tests /opt/spark/; \
    cp -r data /opt/spark/; \
    cp -r python/pyspark /opt/spark/python/pyspark/; \
    cp -r python/lib /opt/spark/python/lib/; \
    cp lib_override/libleveldbjni.so /opt/spark/lib_override/; \
    chmod a+x /opt/decom.sh

COPY --chmod=755 entrypoint.sh /opt/

# Set Environment
ENV SPARK_HOME=/opt/spark
ENV LD_LIBRARY_PATH=/opt/spark/lib_override
ENV PATH=/opt/spark/bin:${PATH}

WORKDIR /opt/spark/work-dir

USER spark

ENTRYPOINT [ "/opt/entrypoint.sh" ]