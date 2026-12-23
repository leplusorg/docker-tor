FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

HEALTHCHECK CMD ["/usr/bin/curl", "-fsSL", "--socks5", "localhost:9050", "--socks5-hostname", "localhost:9050", "https://check.torproject.org/api/ip"]

# Create the tor user before installing the tor package so that its
# uid and gid stay stable across builds (they are the ones of the data
# directory that users bind mount or persist in volumes).
RUN addgroup -S -g 101 tor \
    && adduser -S -D -H -h /var/lib/tor -s /sbin/nologin -G tor -g tor -u 100 tor

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    bash=5.3.9-r2 \
    curl=8.24.0-r0 \
    gettext=1.0-r0 \
    git=2.56.1-r0 \
    tor=0.4.9.18-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

RUN chmod ugo+rwx /etc/tor

COPY torrc.template tor-wrapper.sh /etc/tor/

RUN chmod ugo+rx /etc/tor/tor-wrapper.sh

USER "tor"

WORKDIR "/var/lib/tor"

EXPOSE 9050

ENTRYPOINT ["/etc/tor/tor-wrapper.sh"]

CMD []
