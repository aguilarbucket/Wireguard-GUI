# Revisión de WireGuard GUI del 9 de diciembre de 2026

Docker Scout 1.28.0 identificó **14 CVE** en el digest anterior para Linux amd64. La reconstrucción con los paquetes vigentes de Alpine v3.24 redujo el conteo a **7**. La variante que además retiró Coreutils lo redujo a **4**. Ninguna candidata introdujo CVE nuevos en Scout.

## Publicación y reversión

`latest` y `0.2.0-security.20261209` apuntan al índice OCI `sha256:dd168ef4770aead7ff882b784f193a15635243ff7bd0d7e551c72a24e6b3b2dc`. La promoción reutilizó el índice probado y su atestación. Scout leyó el SBOM remoto y confirmó los mismos siete hallazgos. La imagen descargada de Docker Hub volvió a superar las pruebas de GUI, API, túnel WireGuard y persistencia tras reinicio.

`beta` conserva el índice anterior `sha256:25b0a19567e35cfac2e83ed98b5815b2f6cb2d3b75d46856150794fe42ff3845` para reversión. La variante sin Coreutils permanece como prueba de compatibilidad local.

[Etiquetas en Docker Hub](https://hub.docker.com/r/alejandroromeroa/wireguard-gui/tags) · [Manifiesto publicado](release-manifest.txt) · [Scout del digest publicado](release.sarif.json) · [Regresión de la imagen publicada](release-regression.txt) · [OpenVEX del manifiesto amd64](wireguard-gui.vex.json).

## Imágenes comparadas

| Imagen | Índice OCI | CVE en Scout | Críticas / altas / medias / bajas |
| --- | --- | ---: | --- |
| `0.2.0+security.20261203` · `latest` antes de la promoción | `sha256:25b0a19567e35cfac2e83ed98b5815b2f6cb2d3b75d46856150794fe42ff3845` | 14 | 0 / 5 / 7 / 2 |
| `0.2.0-security.20261209` · `latest` actual | `sha256:dd168ef4770aead7ff882b784f193a15635243ff7bd0d7e551c72a24e6b3b2dc` | 7 | 0 / 4 / 2 / 1 |
| `wireguard-gui:0.2.0-security.20261209-coreutils-test` | `sha256:127d2ccdb7507581279613d769ed52854d1f9cda62006449b7f4528be26d03a8` | 4 | 0 / 4 / 0 / 0 |

Scout consultó el digest del registro y se volvió a ejecutar sobre los tres SBOM atestados de la etapa final. El análisis repetido de la referencia dio los mismos 14 CVE. Para cada candidata se verificó que el sujeto de la atestación coincidía con su manifiesto amd64. La comparación se hizo sin filtros de severidad ni exclusiones VEX.

La reconstrucción parte del commit `83374648fba0d1922ee68443b680af7bb50919fe`, con el Dockerfile, las dependencias y el código de ejecución idénticos a la revisión `d3280a0664c6c1b2e6e76a528a19fe0effcb4f92` declarada por la imagen pública. Las dos candidatas usan el mismo digest base de LinuxServer y Alpine 3.24.4. El Dockerfile de la variante añadió `coreutils` a la instrucción existente de `apk del`.

[Scout del registro](latest.sarif.json) · [Scout de la candidata](candidate-runtime.sarif.json) · [Scout de la variante](coreutils-test-runtime.sarif.json) · [Identidad y cambios de paquetes](sbom-evidence.json) · [Metadatos de la compilación](candidate-build.json).

## Mitigación por cambio

| Cambio verificado | Efecto |
| --- | --- |
| Python `3.14.10-r2` → `3.14.11-r0` | Elimina de Scout CVE-2026-16052, CVE-2026-107784, CVE-2026-115559, CVE-2026-115791, CVE-2026-116566, CVE-2026-119170 y CVE-2026-124249. |
| SQLite `3.53.4-r0` → `3.54.1-r0` | Alpine registra el parche para CVE-2026-119371 a CVE-2026-119379 y CVE-2026-119591. Scout no incluyó esos diez CVE en la referencia. El CVE de la CLI SQLite que sí muestra Scout corresponde a un componente ausente. |
| XZ `5.8.4-r0` → `5.8.5-r0` y libffi `3.8.2-r0` → `3.8.3-r0` | XZ incorpora correcciones adicionales de seguridad. Scout no atribuyó una reducción del conteo a estas dos actualizaciones. |
| Retirada de Coreutils y de cinco paquetes asociados | Elimina de Scout CVE-2016-2781, CVE-2026-56391 y CVE-2026-56392. El SBOM confirma la retirada de los binarios GNU que motivan las alertas. |

[Comparación de la candidata](compare-candidate.md) · [Comparación de la variante](compare-coreutils-test.md) · [Alpine SecDB v3.24](https://secdb.alpinelinux.org/v3.24/main.json) · [Avisos de SQLite](https://www.sqlite.org/cves.html) · [Avisos de XZ](https://tukaani.org/xz/) · [Seguimiento de Coreutils en Alpine](https://security.alpinelinux.org/vuln/CVE-2026-56391).

## Las cuatro alertas altas que persisten en Scout

| CVE | Paquete | Evaluación de ambas candidatas |
| --- | --- | --- |
| CVE-2026-107891 | musl `1.2.6-r3` | La revisión instalada contiene el backport de Alpine v3.24. |
| CVE-2026-96512 | sudo `1.9.17_p2-r2` | La revisión instalada contiene el backport de Alpine v3.24. |
| CVE-2026-140044 | ssl_client / BusyBox `1.37.0-r32` | Alpine registra el parche en la revisión instalada. El servicio `busybox-extras-openrc` del aviso está ausente. |
| CVE-2026-119586 | sqlite-libs `3.54.1-r0` | Corresponde al comando `.recover` de la CLI, que está ausente. La GUI usa la biblioteca por medio de Python. |

[Alpine SecDB main](https://secdb.alpinelinux.org/v3.24/main.json) · [Alpine SecDB community](https://secdb.alpinelinux.org/v3.24/community.json) · [Aviso de SQLite](https://www.sqlite.org/cves.html) · [OpenVEX del manifiesto publicado](wireguard-gui.vex.json).

## Pruebas y recomendación

Las tres imágenes superaron los flujos de GUI y API, validación de sesión y CSRF, creación de un peer, handshake de WireGuard con tráfico ICMP, cambios de estado del peer, reinicio, reconexión y borrado en Docker Desktop. En ambas candidatas, Python cargó SQLite 3.54.1 y OpenSSL 3.5.10. Las pruebas usaron redes, claves y volúmenes desechables. [Regresión de las tres imágenes](regression.txt) · [Versiones y comprobaciones de ejecución](runtime-versions.txt).

También se reemplazó la imagen de un servidor sintético con un peer preexistente, primero por la candidata y después por la variante, reutilizando el mismo volumen. Se conservaron la sesión, la identidad del servidor, el peer en el kernel y el contenido exacto de su perfil. [Prueba de actualización](upgrade-regression.txt).

La publicación usa la reconstrucción de Alpine, que conserva Coreutils. La variante sin Coreutils ofrece una mejora adicional comprobada para el flujo normal del proyecto. Su cobertura se limita a la configuración probada y deja por validar los Docker Mods y los hooks personalizados de LinuxServer.
