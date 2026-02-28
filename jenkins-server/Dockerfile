FROM jenkins/jenkins:lts-jdk21

# Metadata
LABEL maintainer="Marco Castellari <marco.castellari01@gmail.com>"
LABEL description="Jenkins with Configuration as Code"

# Switch to root user to install additional packages
USER root

# Install Docker CLI to enable Docker-in-Docker for agents
RUN apt-get update && apt-get install -y \
    docker.io \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Switch back to jenkins user
USER jenkins

# Install Jenkins plugins
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

# Disable the setup wizard as we will set up Jenkins as code
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false"

# Copy the Configuration as Code (CasC) YAML file into the image
# COPY jenkins-casc.yaml /var/jenkins_home/casc_configs/jenkins.yaml

# Tell the Jenkins Configuration as Code plugin where to find the YAML file
ENV CASC_JENKINS_CONFIG="/var/jenkins_home/casc_configs/jenkins-casc.yaml"

# Expose Jenkins port
EXPOSE 8080
EXPOSE 50000