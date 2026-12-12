# WireGuard GUI · Validación de la imagen publicada

**11 de diciembre de 2026 · America/Santiago**

**Recomendación:** mantener el digest publicado. El escaneo por digest y el contraste con Alpine no identificaron un parche urgente para la imagen. Programar el mantenimiento de `apk-tools` y `libapk` junto con la próxima reconstrucción justificada y seguir los tres avisos de Coreutils.

## Imagen verificada

| Dato | Valor |
|---|---|
| Repositorio fuente | [aguilarbucket/Wireguard-GUI](https://github.com/aguilarbucket/Wireguard-GUI) |
| Registro y etiquetas | `docker.io/alejandroromeroa/wireguard-gui`, `latest` y `0.2.0-security.20261209` |
| Índice OCI de ambas etiquetas | `sha256:dd168ef4770aead7ff882b784f193a15635243ff7bd0d7e551c72a24e6b3b2dc` |
| Manifiesto `linux/amd64` | `sha256:8b29b40fa061eb285941a63a6c35dc9c18981527d5b5825f9267bb8a58f746de` |
| Índice histórico `beta` | `sha256:25b0a19567e35cfac2e83ed98b5815b2f6cb2d3b75d46856150794fe42ff3845` |
| Base en la procedencia SLSA | `lscr.io/linuxserver/wireguard@sha256:30fcd4e2d5793935e3e3d913e3e874ecee27bc2bf01b2cb824a5cb01e02a1043` |
| Revisión del código en SLSA | [`83374648fba0d1922ee68443b680af7bb50919fe`](https://github.com/aguilarbucket/Wireguard-GUI/commit/83374648fba0d1922ee68443b680af7bb50919fe) |
| Atestación | `sha256:f9c8bcd718e65331e7dd26a3c1e7da1ff9b98db84a5ff61fe6bbbf5246fb4ee8`, con SBOM SPDX y procedencia SLSA v1 vinculados al manifiesto `amd64` |
| Sistema y herramientas | Alpine `3.24.4` con `v3.24/main` y `v3.24/community`, Docker `29.10.1`, Scout `1.28.0` |

## Resultado de Scout

| Escaneo bruto del mismo digest | Paquetes indexados | Críticas | Altas | Medias | Bajas | Total |
|---|---:|---:|---:|---:|---:|---:|
| 9 de diciembre | 109 | 0 | 4 | 2 | 1 | 7 |
| 11 de diciembre | 109 | 0 | 3 | 2 | 1 | 6 |

El escaneo de hoy se ejecutó por índice inmutable y plataforma, una vez completo y otra con filtro de críticas y altas. Scout resolvió el mismo manifiesto `amd64`. Los resultados son brutos y se obtuvieron sin aplicar el OpenVEX del proyecto. El hallazgo de SQLite dejó de aparecer en el escaneo de hoy sobre el mismo artefacto. [Auditoría del 9 de diciembre](https://github.com/aguilarbucket/Wireguard-GUI/blob/main/docs/scout-audit/2026-12-09/INFORME.md) · [OpenVEX existente](https://github.com/aguilarbucket/Wireguard-GUI/blob/main/docs/scout-audit/2026-12-09/wireguard-gui.vex.json)

## Contraste con Alpine

| CVE | Paquete instalado | Revisión fija en 3.24 | Umbral de Scout, coincidente con Edge | Estado, riesgo residual y próxima acción |
|---|---|---|---|---|
| `CVE-2026-107891` · Alta | `musl 1.2.6-r3` | `1.2.6-r3` (`main`) | `1.2.6-r6` | **Corregido en la rama.** El paquete instalado incluye el backport de Alpine. Mantener la evidencia por digest. |
| `CVE-2026-96512` · Alta | `sudo 1.9.17_p2-r2` | `1.9.17_p2-r2` (`community`) | `1.9.17_p2-r4` | **Corregido en la rama.** El paquete instalado incluye el backport de Alpine. Mantener la evidencia por digest. |
| `CVE-2026-140044` · Alta | `ssl_client 1.37.0-r32`, origen `busybox` | `1.37.0-r32` (`main`) | `1.38.0-r9` | **Corregido en la rama.** Está instalado `ssl_client` de la revisión corregida y el subpaquete `busybox-extras-openrc` está ausente. |
| `CVE-2016-2781` · Media | `coreutils 9.11-r0` | Sin revisión fija registrada | — | **Pendiente.** `chroot` está presente. Seguir el aviso de Alpine y conservar la evaluación para configuraciones personalizadas. |
| `CVE-2026-56391` · Media | `coreutils 9.11-r0` | Sin revisión fija registrada | — | **Pendiente.** `uniq` está presente. Seguir el aviso y validar compatibilidad si se evalúa retirar Coreutils. |
| `CVE-2026-56392` · Baja | `coreutils 9.11-r0` | Sin revisión fija registrada | — | **Pendiente.** `unexpand` está presente. Seguir el aviso y validar compatibilidad si se evalúa retirar Coreutils. |
| `CVE-2026-119586` · Histórica | `sqlite-libs 3.54.1-r0` | — | — | **No aplicable a este digest.** SQLite delimita el aviso al comando `.recover` de su CLI, ausente en el contenedor inspeccionado. |

Se verificaron versiones y ejecutables dentro de un contenedor desechable. La inspección estática no encontró referencias a los tres comandos de Coreutils en las rutas revisadas de la app y del arranque. Eso deja abierta su posible ejecución por Docker Mods, hooks o configuraciones particulares. [SecDB 3.24 main](https://secdb.alpinelinux.org/v3.24/main.json) · [SecDB 3.24 community](https://secdb.alpinelinux.org/v3.24/community.json) · [SecDB Edge main](https://secdb.alpinelinux.org/edge/main.json) · [SecDB Edge community](https://secdb.alpinelinux.org/edge/community.json) · [Coreutils: chroot](https://security.alpinelinux.org/vuln/CVE-2016-2781) · [Coreutils: uniq](https://security.alpinelinux.org/vuln/CVE-2026-56391) · [Coreutils: unexpand](https://security.alpinelinux.org/vuln/CVE-2026-56392) · [Avisos de SQLite](https://www.sqlite.org/cves.html)

## Actualizaciones y seguimiento

- **`apk-tools` y `libapk`.** La simulación contra los repositorios oficiales de Alpine 3.24 ofreció únicamente `3.0.11-r0` → `3.0.12-r0` para estos dos paquetes. La primera simulación avisó que había una actualización previa disponible. Una segunda simulación con `--no-self-upgrade` mostró los mismos dos cambios. La revisión trae mejoras de robustez y endurecimiento en el procesamiento de paquetes y HTTP. Scout no reportó CVE en ambos paquetes y SecDB no atribuye una corrección CVE a `3.0.12-r0` en esta rama. Prioridad propuesta: mantenimiento programado. [Comparación oficial de apk-tools](https://gitlab.alpinelinux.org/alpine/apk-tools/-/compare/v3.0.11...v3.0.12) · [SecDB 3.24 main](https://secdb.alpinelinux.org/v3.24/main.json)
- **Coreutils.** Volver a evaluar ante un parche en Alpine 3.24 o una necesidad de reducir los paquetes de la imagen. La candidata histórica sin Coreutils merece pruebas de Docker Mods y hooks de LinuxServer si se retoma. [Límites de la candidata anterior](https://github.com/aguilarbucket/Wireguard-GUI/blob/main/docs/scout-audit/2026-12-09/INFORME.md#pruebas-y-recomendaci%C3%B3n)
- **Publicación.** Mantener la imagen actual. Si aparece un hallazgo alto o crítico aplicable con un parche oficial, evaluar una candidata y su regresión antes de proponer la promoción.

## Evidencia

- [Escaneo bruto de Scout en SARIF](scout.sarif.json)
- [Inventario y simulaciones APK](apk.txt)

La validación cubrió el artefacto publicado y la disponibilidad de paquetes a la fecha. El contenedor de inspección arrancó con `/bin/sh` y un volumen temporal, por lo que esta sesión no aporta resultados nuevos de GUI, WireGuard ni regresión funcional.
