# Node ne sert qu'à lancer l'installeur Playwright : il est monté pendant le RUN,
# sans être copié, et ne reste donc pas dans l'image finale.
FROM node:26.14.0-bookworm-slim@sha256:c54438ba7af5c051f986abcbd084d07111a0c442343f3c27941806a4dddcb57c AS node

FROM ghcr.io/captive-studio/ruby-ci:4.0.10@sha256:f88fb4dd9b91ecebb15661627ee3fe6c825c26d18dd453e7548d829e745a9bbe

COPY --chown=circleci:circleci \
  images/rails-ci/Gemfile \
  images/rails-ci/Gemfile.lock \
  /tmp/rails-ci-gems/

RUN cd /tmp/rails-ci-gems && \
    bundle config set frozen true && \
    bundle install && \
    brakeman --version && \
    rm -rf /tmp/rails-ci-gems

# Le paquet apt chromium d'Ubuntu n'est qu'une transition vers snap, inutilisable
# sans snapd : Chromium vient donc de Playwright.
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
# Le dossier Playwright est versionné (chromium-XXXX) : Ferrum lit ce chemin fixe.
ENV BROWSER_PATH=/usr/local/bin/chromium

USER root

# Cette version suit celle de node-ci-chromium : Renovate la repère
# grâce au commentaire ci-dessous (customManagers de preset.json).
# renovate: datasource=npm depName=playwright
ARG PLAYWRIGHT_VERSION=1.65.2
RUN --mount=type=bind,from=node,source=/usr/local,target=/opt/node \
    export PATH=/opt/node/bin:$PATH && \
    npx --yes playwright@${PLAYWRIGHT_VERSION} install --with-deps chromium && \
    ln -s "$(find ${PLAYWRIGHT_BROWSERS_PATH} -path '*/chromium-*/chrome-linux*/chrome' -type f | head -n 1)" ${BROWSER_PATH} && \
    ${BROWSER_PATH} --version && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/* /root/.npm /tmp/*

USER circleci
