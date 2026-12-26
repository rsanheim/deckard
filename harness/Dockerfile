# Build context is the deckard repo root (see docker-compose.yml) so the
# harness app can use the gem via its path dependency.
# Stand-in until the official ruby:4.1.0 image publishes on Docker Hub.
FROM ghcr.io/flavorjones/ruby-test:4.1@sha256:50bd0f9f8ce7ae92527a20f32c15fe8c0d5c699dc5be97d0877bce1f5b641316

RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends build-essential libpq-dev libyaml-dev git postgresql-client && \
    rm -rf /var/lib/apt/lists/*

# Keep dependency installation cached when only Deckard or harness source changes.
COPY harness/Gemfile /deckard/harness/Gemfile
COPY deckard.gemspec README.md /deckard/
COPY exe/deckard /deckard/exe/deckard
COPY lib/deckard/version.rb /deckard/lib/deckard/version.rb

WORKDIR /deckard/harness
RUN bundle install

COPY . /deckard
