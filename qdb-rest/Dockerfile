# control/control.in depends on systemd 239 or later, because the unit's
# system call filter needs it. Releases with systemd 239 to 244 run the unit
# and skip, with a warning, the sandbox lines they do not know. Debian 12
# ships systemd 252, which knows every line.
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
