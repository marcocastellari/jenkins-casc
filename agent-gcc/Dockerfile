# Dockerfile for Jenkins Agent with GCC build tools
# Base image:  Jenkins inbound agent with Ubuntu 22.04
FROM ubuntu:22.04

# Metadata
LABEL maintainer="Marco Castellari <marco.castellari01@gmail.com>"
LABEL description="Jenkins Swarm agent for GCC builds"
LABEL version="1.0"

USER root

ENV DEBIAN_FRONTEND=noninteractive \
    SWARM_CLIENT_VERSION=3.43 \
    JAVA_VERSION=21

# Install GCC and build tools
RUN apt-get update && apt-get install -y \
    # Jenkins requirements
    openjdk-${JAVA_VERSION}-jre-headless \
    curl \
    ca-certificates \
    #
    build-essential \
    gcc \
    g++ \
    git \
    curl \
    make \
    cmake \
    ninja-build \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Create jenkins user (matching Jenkins UID/GID conventions)
RUN groupadd -g 1000 jenkins && \
    useradd -m -u 1000 -g 1000 -s /bin/bash jenkins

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
