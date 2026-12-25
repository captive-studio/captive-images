FROM ruby:4.0.10-slim@sha256:a8dbaa17068941812c9eeee3cfccf8ee4e46ca862eb70edf12659bc261b49f57

COPY images/ruby/Aptfile /tmp/Aptfile

RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y \
      $(grep -v '^#' /tmp/Aptfile | grep -v '^$' | tr '\n' ' ') && \
    rm -rf /var/lib/apt/lists /var/cache/apt/archives /tmp/Aptfile
