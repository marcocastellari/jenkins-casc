# Dockerfile for Jenkins Agent with STM32 build tools
# Base image: Jenkins inbound agent with Ubuntu 22.04
FROM ubuntu:22.04

# Metadata
LABEL maintainer="Marco Castellari <marco.castellari01@gmail.com>"
LABEL description="Jenkins Swarm agent for STM32 embedded project builds"
LABEL version="1.0"

USER root

ENV DEBIAN_FRONTEND=noninteractive \
    ARM_TOOLCHAIN_VERSION=13.3.rel1 \
    TOOLCHAIN_PATH=/opt/gcc-arm-none-eabi \
    SWARM_CLIENT_VERSION=3.43 \
    JAVA_VERSION=21

# Install Java + build dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        # Jenkins requirements
        openjdk-${JAVA_VERSION}-jre-headless \
        curl \
        ca-certificates \
        # Build tools
        build-essential \
        gdb \
        clang \
        make \
        ninja-build \
        cmake \
        autoconf \
        automake \
        libtool \
        valgrind \
        git \
        wget \
        ccache \
        python3 \
        python3-pip \
        python3-venv \
        libncurses5 \
        libncursesw5-dev \
        libusb-1.0-0 \
        udev \
        binutils \
        openocd \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Create jenkins user (matching Jenkins UID/GID conventions)
RUN groupadd -g 1000 jenkins && \
    useradd -m -u 1000 -g 1000 -s /bin/bash jenkins

# Download and install ARM GNU Toolchain
RUN cd /opt && \
    wget -qO gcc-arm-toolchain.tar.xz \
    "https://developer.arm.com/-/media/Files/downloads/gnu/${ARM_TOOLCHAIN_VERSION}/binrel/arm-gnu-toolchain-${ARM_TOOLCHAIN_VERSION}-x86_64-arm-none-eabi.tar.xz" && \
    tar -xf gcc-arm-toolchain.tar.xz && \
    rm gcc-arm-toolchain.tar.xz && \
    mv arm-gnu-toolchain-${ARM_TOOLCHAIN_VERSION}-x86_64-arm-none-eabi gcc-arm-none-eabi && \
    chown -R jenkins:jenkins ${TOOLCHAIN_PATH}

ENV PATH="${TOOLCHAIN_PATH}/bin:${PATH}"

# Install STM32-specific Python tools
RUN pip3 install --no-cache-dir \
    pyserial \
    intelhex \
    pytest \
    pytest-embedded

# Verify installations
RUN arm-none-eabi-gcc --version && \
    cmake --version && \
    java -version

# Create agent workspace
RUN mkdir -p /home/jenkins/agent && \
    chown -R jenkins:jenkins /home/jenkins

USER jenkins
WORKDIR /home/jenkins

# Download Jenkins Swarm client (pinned version)
RUN curl -L -o /home/jenkins/swarm-client.jar \
    "https://repo.jenkins-ci.org/releases/org/jenkins-ci/plugins/swarm-client/${SWARM_CLIENT_VERSION}/swarm-client-${SWARM_CLIENT_VERSION}.jar"

ENV JENKINS_AGENT_WORKDIR=/home/jenkins/agent

ENTRYPOINT ["java", "-jar", "/home/jenkins/swarm-client.jar"]
