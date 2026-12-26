# Seguimiento de Coreutils en Alpine Edge

**26 de diciembre de 2026 UTC · Linux amd64**

El índice firmado de `edge/main` ofrece `coreutils 9.11-r3`, la misma revisión que instala el digest publicado de WireGuard GUI `latest`, `sha256:a804d4c546be273fbca4280426b87aae1cd08bd431aaa7deb6d89685497ae5fb`. En el contenedor, `apk info --who-owns` atribuye `chroot`, `uniq` y `unexpand` a ese APK. [Paquete oficial](https://pkgs.alpinelinux.org/package/edge/main/x86_64/coreutils).

| CVE | Componente | Corrección oficial en Alpine Edge |
| --- | --- | --- |
| [CVE-2016-2781](https://security.alpinelinux.org/vuln/CVE-2016-2781) | `chroot` | Sin revisión corregida confirmada |
| [CVE-2026-56391](https://security.alpinelinux.org/vuln/CVE-2026-56391) | `uniq` | Existe corrección en GNU; el APK de Alpine aún carece de ella |
| [CVE-2026-56392](https://security.alpinelinux.org/vuln/CVE-2026-56392) | `unexpand` | Existe corrección en GNU; el APK de Alpine aún carece de ella |

El Security Tracker conserva los tres avisos como posiblemente aplicables y SecDB Edge solo enumera correcciones de otras CVE para Coreutils. La receta del APK publicado usa el tarball GNU 9.11 y su lista de parches carece de las dos correcciones de GNU citadas por CERT Polska. [Tracker de Edge](https://security.alpinelinux.org/branch/edge-main) · [SecDB Edge](https://secdb.alpinelinux.org/edge/main.json) · [Receta de Alpine](https://gitlab.alpinelinux.org/alpine/aports/-/blob/82170bb6a1bb5cf91838889b7ccb86de857692f6/main/coreutils/APKBUILD) · [Aviso de CERT Polska](https://cert.pl/en/posts/2026/07/CVE-2026-56391/).

El [escaneo reciente de Scout](LS135.md) reportó cero hallazgos para el digest. Las tres CVE siguen en seguimiento por la evidencia de Alpine. `latest` conserva su digest y la revisión se completó sin construir ni publicar imágenes.
