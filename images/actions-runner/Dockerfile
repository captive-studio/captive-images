FROM ghcr.io/falcondev-oss/actions-runner:2.338.2@sha256:45492c3e7f1490f1607282283dfee5c41d61728ca1d13b46f06b80ada585fd7a

COPY images/actions-runner/Aptfile /tmp/Aptfile

USER root

RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y \
      $(grep -v '^#' /tmp/Aptfile | grep -v '^$' | tr '\n' ' ') && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/* /tmp/Aptfile

USER runner
