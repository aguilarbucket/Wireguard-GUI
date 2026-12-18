# syntax=docker/dockerfile:1

# Candidata local. El contexto wireguard-upstream apunta al commit de ls134.
FROM ghcr.io/linuxserver/baseimage-alpine@sha256:c46bfe56ebc4799f648c7e85360a39d50ec199de98ed611260c78580828439cf AS edge

RUN set -eu; \
    test "$(cat /etc/apk/repositories)" = "$(printf '%s\n' \
        'http://dl-cdn.alpinelinux.org/alpine/edge/main' \
        'http://dl-cdn.alpinelinux.org/alpine/edge/community')"; \
    test ! -d /etc/apk/repositories.d || test -z "$(ls -A /etc/apk/repositories.d)"; \
    printf '%s\n' \
        'https://dl-cdn.alpinelinux.org/alpine/edge/main' \
        'https://dl-cdn.alpinelinux.org/alpine/edge/community' > /etc/apk/repositories; \
    apk upgrade --no-cache

FROM edge AS python-builder

RUN apk add --no-cache python3 py3-pip py3-virtualenv \
    && python3 -m venv /opt/wireguard-gui/venv

COPY requirements.txt /opt/wireguard-gui/requirements.txt
RUN /opt/wireguard-gui/venv/bin/pip install --no-cache-dir -r /opt/wireguard-gui/requirements.txt \
    && /opt/wireguard-gui/venv/bin/pip uninstall --yes pip setuptools

FROM edge

ARG BUILD_DATE
ARG VERSION=0.2.0-edge-rc.20261218
LABEL org.opencontainers.image.title="WireGuard GUI" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.source="https://github.com/aguilarbucket/Wireguard-GUI" \
      org.opencontainers.image.licenses="GPL-3.0-only"

ENV USE_COREDNS=false

# Ajusta las dependencias de ls134 a Edge y conserva sus rutas de WireGuard.
# La GUI usa DNS externo y BusyBox proporciona netstat.
RUN apk add --no-cache alpine-release bc grep iproute2 iptables ip6tables iputils \
        kmod libcap-utils libqrencode-tools nftables openresolv python3 \
        'wireguard-tools=1.0.20260223-r1' \
        'curl>=8.24.0-r0' 'libcurl>=8.24.0-r0' \
        'busybox>=1.38.0-r13' 'busybox-binsh>=1.38.0-r13' 'ssl_client>=1.38.0-r13' \
        'shadow>=4.20.5-r0' 'sqlite-libs>=3.55.0-r0' \
        'musl>=1.2.6-r6' 'musl-utils>=1.2.6-r6' 'sudo>=1.9.17_p2-r4' \
    && printf '%s\n' wireguard >> /etc/modules \
    && rm -rf /etc/wireguard \
    && ln -s /config/wg_confs /etc/wireguard \
    && cp /usr/bin/wg-quick /usr/local/bin/wg-quick \
    && printf 'WireGuard GUI Edge: %s\nBuild-date: %s\n' "$VERSION" "$BUILD_DATE" > /build_version

COPY --from=wireguard-upstream /root/ /
COPY --from=python-builder /opt/wireguard-gui/venv /opt/wireguard-gui/venv
COPY wggui /opt/wireguard-gui/wggui
COPY docker/root /

RUN set -eu; \
    chmod +x /etc/s6-overlay/s6-rc.d/init-wggui/run /etc/s6-overlay/s6-rc.d/svc-wggui/run; \
    chmod 0440 /etc/sudoers.d/wggui; \
    test -x /init; \
    command -v netstat; \
    test "$(cat /etc/apk/repositories)" = "$(printf '%s\n' \
        'https://dl-cdn.alpinelinux.org/alpine/edge/main' \
        'https://dl-cdn.alpinelinux.org/alpine/edge/community')"; \
    for requirement in \
        'curl>=8.24.0-r0' 'libcurl>=8.24.0-r0' \
        'busybox>=1.38.0-r13' 'busybox-binsh>=1.38.0-r13' 'ssl_client>=1.38.0-r13' \
        'shadow>=4.20.5-r0' 'sqlite-libs>=3.55.0-r0' \
        'musl>=1.2.6-r6' 'musl-utils>=1.2.6-r6' 'sudo>=1.9.17_p2-r4'; do \
        apk info --exists "$requirement" || { echo "Falta la revisión APK requerida: $requirement" >&2; exit 1; }; \
    done

EXPOSE 51820/udp 51821/tcp
