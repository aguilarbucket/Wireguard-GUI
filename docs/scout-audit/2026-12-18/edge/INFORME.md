# WireGuard GUI sobre Alpine Edge · latest y betaedge

**Linux amd64 · `betaedge` publicado el 18 de diciembre de 2026 UTC · `latest` promovido el 19 de diciembre de 2026 UTC**

El preflight resolvió conjuntamente los seis mínimos, los subpaquetes de ejecución y las dependencias de WireGuard y Python. La candidata se construyó a partir de la base oficial LinuxServer Edge y usa exclusivamente los repositorios HTTPS de Alpine `edge/main` y `edge/community`.

## Preflight y construcción

| Paquete | Mínimo de campaña | Instalado |
| --- | --- | --- |
| `curl`, `libcurl` | `8.24.0-r0` | `8.24.0-r0` |
| `busybox`, `busybox-binsh`, `ssl_client` | `1.38.0-r13` | `1.38.0-r13` |
| `shadow` | `4.20.5-r0` | `4.20.5-r0` |
| `sqlite-libs` | `3.55.0-r0` | `3.55.0-r0` |
| `musl`, `musl-utils` | `1.2.6-r6` | `1.2.6-r7` |
| `sudo` | `1.9.17_p2-r4` | `1.9.17_p2-r4` |

Edge resolvió `wireguard-tools 1.0.20260223-r1`. La simulación inicial rechazó la revisión `r0` de la base estable. Se conservaron los scripts de servicio del commit `e0ab569dc9bba6ddf6388d987d5242806e710bf4` de LinuxServer WireGuard y las rutas de `wg-quick` y `/config/wg_confs` de ls134. El Dockerfile de la candidata comprueba las versiones APK después de copiar todos los archivos, y el paquete oficial `alpine-release` proporciona la identificación de la distribución para el inventario. [Preflight](preflight.txt) · [Dockerfile de la candidata](Dockerfile) · [Fuente de LinuxServer WireGuard](https://github.com/linuxserver/docker-wireguard/tree/e0ab569dc9bba6ddf6388d987d5242806e710bf4).

| Referencia | Identidad |
| --- | --- |
| Etiqueta local | `wireguard-gui:0.2.0-edge-rc.20261218` |
| Índice de la base LinuxServer Edge | `sha256:c46bfe56ebc4799f648c7e85360a39d50ec199de98ed611260c78580828439cf` |
| Índice OCI de la candidata | `sha256:a804d4c546be273fbca4280426b87aae1cd08bd431aaa7deb6d89685497ae5fb` |
| Manifiesto ejecutable linux/amd64 | `sha256:dfe8694831761717fb9fa5f062ab84241ba0f1aca08f27ee525f4d3b2191db10` |
| Manifiesto de atestación | `sha256:64817916192e820250c91390fbc070cdece3480ad3a2d20a398e53172562becc` |

El artefacto OCI, el SPDX extraído y los metadatos de BuildKit están en `.pytest_cache/edge-20261218/`. Se comprobó la suma de los objetos del índice y que el sujeto del SPDX coincide con el manifiesto ejecutado. El SPDX contiene los diez APK de la tabla.

Para repetir el build desde la raíz del repositorio, usa el mismo contexto upstream y el generador de SBOM fijado. Los índices Edge se actualizan y una reconstrucción posterior puede generar otro digest.

```sh
docker buildx build --platform linux/amd64 --pull --no-cache \
  --file docs/scout-audit/2026-12-18/edge/Dockerfile \
  --build-context 'wireguard-upstream=https://github.com/linuxserver/docker-wireguard.git#e0ab569dc9bba6ddf6388d987d5242806e710bf4' \
  --sbom 'generator=docker/buildkit-syft-scanner@sha256:873a7458c3c8ac8e32c7b796c10e1600b07b963d2aa000a72a2d97aaaa2d6315' \
  --provenance=mode=min --output type=oci,dest=candidate-edge.oci.tar \
  --load --tag wireguard-gui:0.2.0-edge-rc.20261218 .
```

## Docker Scout

| Indicador | `latest` anterior | Candidata Edge local |
| --- | ---: | ---: |
| Críticas | 0 | 0 |
| Altas | 6 | 0 |
| Medias | 3 | 0 |
| Bajas | 1 | 0 |
| Sin severidad | 15 | 0 |
| Coincidencias con las 22 CVE objetivo | 22 | 0 |
| Total | 25 | 0 |

Docker Scout 1.28.0 analizó el SPDX atestado y también la imagen cargada en Docker, donde indexó 126 paquetes. Reportó cero hallazgos en ambas entradas, sin filtros ni supresiones. `alpine-release` y los PURL identifican Alpine 3.25.0, mientras que las fuentes APK del artefacto son Edge. [SARIF del SBOM atestado](candidate.sarif.json) · [SARIF del escaneo local](candidate-local.sarif.json) · [SARIF de la publicación anterior](latest.sarif.json).

Alpine todavía marca `coreutils 9.11-r3` en Edge como posiblemente vulnerable para las tres CVE residuales de la referencia. Se conserva esa evaluación del proveedor aunque Scout no las liste en la candidata. [CVE-2016-2781](https://security.alpinelinux.org/vuln/CVE-2016-2781) · [CVE-2026-56391](https://security.alpinelinux.org/vuln/CVE-2026-56391) · [CVE-2026-56392](https://security.alpinelinux.org/vuln/CVE-2026-56392).

## Validación local y estado

Pasaron 20 pruebas de pytest y la regresión de GUI, API autenticada, QR, alta y baja de peers y protección CSRF. El túnel WireGuard completó un handshake real, tres pings y la reconexión del cliente después de reiniciar el contenedor con la identidad y el estado persistidos. El Compose del repositorio arrancó con `healthy`, el servicio de GUI activo bajo S6 y `wg0` escuchando en UDP 51820. Los mínimos APK también se verificaron en el contenedor en ejecución. Las pruebas usaron Docker Desktop y datos desechables. [Regresión](regression.txt) · [Validación de Compose](compose-runtime.txt) · [Inventario APK tras arranque](candidate-apk.txt).

La migración desde el digest publicado a la candidata Edge, sobre el mismo volumen de prueba, conservó la identidad del servidor, el peer activo en WireGuard y el perfil del cliente byte a byte. [Migración](migration.txt).

El tag [`alejandroromeroa/wireguard-gui:betaedge`](https://hub.docker.com/r/alejandroromeroa/wireguard-gui/tags?name=betaedge) apunta al índice OCI de la candidata local. Docker Hub devolvió el mismo manifiesto Linux amd64 y la misma atestación. Scout 1.28.0 recuperó la procedencia y el SBOM publicado, indexó 107 paquetes y reportó cero hallazgos. [Índice publicado](betaedge-index.json) · [SARIF de Docker Hub](betaedge-registry.sarif.json).

## Promoción a latest

`latest` se promovió a `sha256:a804d4c546be273fbca4280426b87aae1cd08bd431aaa7deb6d89685497ae5fb` el 2026-12-19 UTC con autorización para usar la validación de Docker Desktop. El registro devolvió el mismo índice, manifiesto Linux amd64 y atestación de `betaedge`. El escaneo posterior sobre el digest al que resuelve `latest` confirmó 0 CVE totales, 0 altas, 0 críticas y 0 coincidencias con las 22 objetivo. [Índice de latest](latest-promoted-index.json) · [SARIF posterior a la promoción](latest-promoted.sarif.json) · [Registro de digests](latest-promotion.json).

`beta` conserva el índice anterior `sha256:d14cd83350735088d84f23160c4e26c1bf609ec6229b9c6d57fecbe647489f98` y permite volver a Alpine 3.24 con `IMAGE_TAG=beta`. La validación específica en Alpine-Fénix queda pendiente.
