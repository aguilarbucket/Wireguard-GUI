# WireGuard GUI · publicación del 16 de diciembre de 2026

`latest`, `beta` y `0.2.0-ls133-rc.20261216` apuntan al mismo índice OCI para Linux amd64. La versión usa LinuxServer WireGuard **ls133** y Alpine **3.24.4**. Para volver a la imagen del 9 de diciembre, use `0.2.0-security.20261209`.

| Artefacto | Referencia |
| --- | --- |
| Índice publicado | `sha256:d14cd83350735088d84f23160c4e26c1bf609ec6229b9c6d57fecbe647489f98` |
| Manifiesto linux/amd64 | `sha256:336e131fd22c18368340c6cc4cf94f65e43ac068e7f9c89c5c3284f32e480c20` |
| Base LinuxServer · 1.0.20260223-r0-ls133 | `sha256:cec2e8d6ea0502079f8f175e5bfe07f4d89511cd036a3536fe2a5e3d117df4cb` |
| Código compilado | `ac4e1e64f87e2821924361b5d3c6ec5b6c2ebfd5` |
| Índice de reversión · 0.2.0-security.20261209 | `sha256:dd168ef4770aead7ff882b784f193a15635243ff7bd0d7e551c72a24e6b3b2dc` |

La etiqueta oficial `lscr.io/linuxserver/wireguard:latest` coincidía con ls133 al verificarla. El Dockerfile fija ese índice y usa exclusivamente los repositorios HTTPS main y community de v3.24. [Release de LinuxServer](https://github.com/linuxserver/docker-wireguard/releases/tag/1.0.20260223-r0-ls133) · [Metadatos de compilación](build.json).

**Evaluación de CVE del 16 de diciembre.** Scout cuenta 21 alertas. Alpine 3.24 ya corrige seis. CVE-2026-111484 queda fuera del alcance de este digest: el curl de Alpine Linux usa OpenSSL sin Apple SecTrust, condición necesaria según el [aviso de curl](https://curl.se/docs/CVE-2026-111484.html). Quedan 14 alertas en seguimiento (11 de curl y 3 de Coreutils). Evidencia comunicada a Docker Scout: [musl](https://github.com/docker/scout-cli/issues/248#issuecomment-7571701529), [sudo y BusyBox](https://github.com/docker/scout-cli/issues/266#issuecomment-7571782566) y [SQLite](https://github.com/docker/scout-cli/issues/267#issuecomment-7571781166). Los tres issues siguen abiertos al verificar esta publicación.

## Cambios y riesgo residual

Scout 1.28.0 analizó los SBOM de ejecución sin exclusiones VEX. El análisis del índice publicado recuperó la procedencia y el SBOM atestados. Ambos inventarios contienen 109 paquetes y los mismos 21 identificadores en seis paquetes.

| Imagen | Críticas | Altas | Medias | Bajas | Sin severidad | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 9 de diciembre, reanalizada el 16 | 0 | 4 | 2 | 1 | 14 | 21 |
| ls133, local y publicada | 0 | 4 | 2 | 1 | 14 | 21 |

| CVE | Paquete y severidad Scout | Revisión final y evaluación en Alpine 3.24 |
| --- | --- | --- |
| CVE-2026-107891 | musl · alta | 1.2.6-r3, ya corregida en la versión anterior. |
| CVE-2026-96512 | sudo · alta | 1.9.17_p2-r2, ya corregida en community. |
| CVE-2026-140044 | BusyBox / ssl_client · alta | Corregida desde 1.37.0-r32. La publicación instala r34. |
| CVE-2026-119586 | sqlite-libs · alta | 3.54.1-r0 → r1, revisión corregida en v3.24. La aplicación utiliza la biblioteca de SQLite. |
| CVE-2026-38754 | BusyBox / ssl_client · sin severidad | 1.37.0-r32 → r34, incluye la corrección de r33. |
| CVE-2026-38753 | BusyBox / ssl_client · sin severidad | 1.37.0-r32 → r34, revisión corregida. |
| CVE-2026-56391, CVE-2016-2781 | Coreutils · medias | 9.11-r0, pendientes de corrección compatible. |
| CVE-2026-56392 | Coreutils · baja | 9.11-r0, pendiente. Se conserva Coreutils por compatibilidad con hooks y Docker Mods. |
| CVE-2026-111480, CVE-2026-111481, CVE-2026-111484, CVE-2026-111878, CVE-2026-111950, CVE-2026-111951, CVE-2026-111952, CVE-2026-111954, CVE-2026-124333, CVE-2026-124334, CVE-2026-125700, CVE-2026-125701 | libcurl · sin severidad | 8.23.0-r0, última disponible en v3.24 al verificar. Scout indica 8.24.0-r0. El init de LinuxServer usa curl para detectar el endpoint en configuración automática. |

Las cuatro altas y dos alertas sin severidad persisten en Scout pese a los backports documentados. El aumento de BusyBox y SQLite incorpora tres correcciones respecto del digest anterior. apk-tools y libapk también pasan de 3.0.11-r0 a 3.0.12-r0. Para las 14 alertas pendientes, volver a comprobar los índices x86_64 y reconstruir cuando v3.24 publique correcciones o WireGuard adopte otra base estable. Los datos de los proveedores pueden cambiar entre escaneos. [Alpine SecDB main](https://secdb.alpinelinux.org/v3.24/main.json) · [Alpine SecDB community](https://secdb.alpinelinux.org/v3.24/community.json) · [Inventario instalado](runtime.txt).

## Verificación y reversión

20 pruebas de pytest pasaron. La regresión en Docker Desktop con Edge cubrió login, CSRF, API, JavaScript, QR, alta y baja de clientes, handshake real, tres pings por el túnel y reconexión tras reinicio. La migración desde el digest anterior conservó la sesión, identidad de servidor, peer en kernel y perfil de cliente byte por byte en un volumen desechable. El alcance de red fue entre contenedores Linux amd64. [Regresión](regression.txt) · [Migración](migration.txt).

El índice OCI local incluía el SPDX generado con Syft 1.51.0. Se validó el sujeto de la atestación contra el manifiesto amd64 antes de promover el mismo índice. Para repetir el inventario publicado:

```sh
docker scout cves --platform linux/amd64 registry://alejandroromeroa/wireguard-gui@sha256:d14cd83350735088d84f23160c4e26c1bf609ec6229b9c6d57fecbe647489f98
```

[SARIF anterior](latest.sarif.json) · [SARIF local](candidate.sarif.json) · [SARIF de Docker Hub](release.sarif.json).

Para volver a la publicación anterior, configure `IMAGE_TAG=0.2.0-security.20261209` o fije el índice de reversión en Compose. Respalde el volumen de configuración antes de actualizar un despliegue.
