# Seguridad

## Estado de la imagen publicada

`latest` y `betaedge` apuntan a `sha256:a804d4c546be273fbca4280426b87aae1cd08bd431aaa7deb6d89685497ae5fb` en `linux/amd64` sobre Alpine Edge. Scout confirmó cero CVE en el digest publicado, incluidas cero coincidencias con las 22 CVE objetivo. [Versiones APK, pruebas y SARIF](docs/scout-audit/2026-12-18/edge/INFORME.md).

Alpine mantiene `CVE-2016-2781`, `CVE-2026-56391` y `CVE-2026-56392` como posiblemente aplicables a Coreutils `9.11-r3`. La revisión de una nueva candidata queda pendiente hasta que Alpine Edge publique correcciones oficiales. [Estado y fuentes por CVE](docs/scout-audit/2026-12-26/COREUTILS.md). La validación funcional se realizó con el Compose versionado en Docker Desktop. Queda pendiente la comprobación en Alpine-Fénix.

`beta` conserva el digest de reversión `sha256:d14cd83350735088d84f23160c4e26c1bf609ec6229b9c6d57fecbe647489f98` sobre Alpine 3.24. Para fijar una versión, use su digest en Compose.

## Reporte responsable

No publique la interfaz HTTP directamente en Internet. Use HTTPS, restricción de red y una contraseña única. Los QR, archivos `.conf`, `state.db`, `wg0.conf` y backups contienen secretos.

Para reportar una vulnerabilidad, use [GitHub Security Advisories](https://github.com/aguilarbucket/Wireguard-GUI/security/advisories/new) o un canal privado del mantenedor. No abra un issue público con claves, configuraciones, endpoints ni logs completos. Incluya versión o digest, impacto, pasos mínimos de reproducción y una propuesta de mitigación cuando sea posible. Revoque inmediatamente cualquier cliente cuya clave haya sido expuesta.

## Modelo de privilegios

El despliegue soportado concede únicamente `NET_ADMIN`. Una solicitud de `privileged`, del socket Docker o de capabilities adicionales debe tratarse como un cambio de seguridad y justificarse por separado.
