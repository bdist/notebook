# Copyright (c) BDist Development Team
# Distributed under the terms of the Modified BSD License.

# https://quay.io/repository/bdist/notebook?tab=tags
ARG REGISTRY=quay.io
ARG OWNER=bdist
ARG TAG=latest
ARG BASE_IMAGE=$REGISTRY/$OWNER/notebook:$TAG
FROM $BASE_IMAGE

LABEL maintainer="Flavio Martins <flavio.f.martins@tecnico.ulisboa.pt>"

# Fix: https://github.com/hadolint/hadolint/wiki/DL4006
# Fix: https://github.com/koalaman/shellcheck/wiki/SC3014
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV TAG="latest"

COPY --chown=${NB_UID}:${NB_GID} binder/README.ipynb "${HOME}"/README.ipynb

RUN jupyter labextension disable "@jupyterlab/apputils-extension:announcements"

# Install PostgreSQL
RUN mamba install --yes \
    postgresql && \
    mamba clean --all -f -y && \
    fix-permissions "${CONDA_DIR}" && \
    fix-permissions "/home/${NB_USER}"

# switch to notebook user
USER ${NB_UID}

# PostgreSQL environment
ENV PGHOST=localhost \
    PGPORT=5432 \
    PGUSER=postgres \
    PGDATABASE=postgres \
    PGDATA="${HOME}/data/pgsql"

# create and own the data directory
RUN mkdir -p "$PGDATA" \
    && chown -R "${NB_UID}:${NB_GID}" "$PGDATA"

# initialize the database with password authentication
RUN initdb \
    --username="$PGUSER" \
    --pwfile=<(printf "%s\n" "postgres") \
    --encoding=UTF8 \
    --locale=C \
    --auth-local=scram-sha-256 \
    --auth-host=scram-sha-256

# create an application role and database
RUN pg_ctl -D "$PGDATA" -l "$PGDATA/postgresql.log" -w start \
    && PGPASSWORD=postgres psql --username="$PGUSER" --dbname="$PGDATABASE" \
        --set ON_ERROR_STOP=1 \
        --command="CREATE USER db WITH PASSWORD 'db'" \
        --command="CREATE DATABASE db WITH OWNER db ENCODING 'UTF8'" \
    && pg_ctl -D "$PGDATA" -m fast -w stop

# apply custom PostgreSQL settings
COPY --chown=${NB_UID}:${NB_GID} binder/postgresql.conf "$PGDATA"/postgresql.conf

# create scripts for PostgreSQL
COPY --chown=${NB_UID}:${NB_GID} binder/start-postgresql.sh "${HOME}"/start-postgresql.sh
COPY --chown=${NB_UID}:${NB_GID} binder/stop-postgresql.sh "${HOME}"/stop-postgresql.sh
