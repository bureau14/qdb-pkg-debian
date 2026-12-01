# The package needs systemd 239 or later for the unit's system call filter.
# systemd ignores a sandbox line it does not know with a warning, and only
# 245 or later knows every line of the unit. Debian 12 ships systemd 252.
FROM jrei/systemd-debian:12

COPY qdb-rest*.deb .
RUN apt-get update \
    && apt-get install -y ./qdb-rest*.deb \
    && apt-get clean
RUN systemctl enable qdb_rest

# Every configuration key is also an environment variable, so the image
# sets its two keys in a drop-in and leaves the packaged file as it is.
RUN mkdir -p /etc/systemd/system/qdb_rest.service.d \
    && printf '%s\n' \
        '[Service]' \
        'Environment=QDB_REST_CLUSTER_URI=qdb://qdb-server:2836' \
        'Environment=QDB_REST_LISTEN_HTTP=:40080' \
        > /etc/systemd/system/qdb_rest.service.d/compose.conf
