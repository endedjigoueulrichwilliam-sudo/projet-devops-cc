FROM jenkins/jenkins:lts-jdk17

USER root

RUN jenkins-plugin-cli --plugins configuration-as-code git job-dsl workflow-aggregator docker-workflow

RUN apt-get update \
    && apt-get install -y curl ca-certificates gnupg \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg \
      | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" \
      > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y docker-ce-cli \
    && rm -rf /var/lib/apt/lists/*

RUN VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt) \
    && curl -fsSLo /usr/local/bin/kubectl \
      "https://dl.k8s.io/release/${VERSION}/bin/linux/amd64/kubectl" \
    && chmod 0755 /usr/local/bin/kubectl

USER jenkins
