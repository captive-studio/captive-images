FROM ghcr.io/falcondev-oss/actions-runner:2.339.0@sha256:5c1f597587c308bd4a2f2106e9e5eb54c2747baf58dfd3b40241fb94c8034de4

COPY images/actions-runner/Aptfile /tmp/Aptfile

USER root

RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y \
      $(grep -v '^#' /tmp/Aptfile | grep -v '^$' | tr '\n' ' ') && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/* /tmp/Aptfile

USER runner
