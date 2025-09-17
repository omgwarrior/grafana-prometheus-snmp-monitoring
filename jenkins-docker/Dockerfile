# 1. Use the official Jenkins LTS image with Java 11 as the base
FROM docker.io/jenkins/jenkins:lts-jdk11

# 2. Switch to the root user to install plugins
USER root

# 3. Install plugins using the jenkins-plugin-cli tool
# The tool reads the plugins from the provided text file.
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli -f /usr/share/jenkins/ref/plugins.txt

# 4. Switch back to the non-root jenkins user
USER jenkins
