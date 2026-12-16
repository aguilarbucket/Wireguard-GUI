# Seguridad

## Estado de la imagen publicada

`latest`, `beta` y `0.2.0-ls133-rc.20261216` apuntan al mismo índice OCI para Linux amd64. La versión usa LinuxServer WireGuard **ls133** y Alpine **3.24.4**. Para volver a la imagen del 9 de diciembre, use `0.2.0-security.20261209`.

Docker Scout registra 21 CVE en 109 paquetes inventariados, tanto antes como después de la actualización. Hay 0 críticas, 4 altas, 2 medias, 1 baja y 14 sin severidad asignada. Alpine 3.24 confirma los parches de las cuatro altas. Esta compilación incorpora dos correcciones de BusyBox y una de SQLite. Quedan en seguimiento 12 avisos de libcurl y 3 de Coreutils. [Auditoría del manifiesto publicado](docs/scout-audit/2026-12-16/INFORME.md).

Para instalaciones nuevas use `latest`. Para despliegues críticos fije un digest validado.

## Reporte responsable

No publique la interfaz HTTP directamente en Internet. Use HTTPS, restricción de red y una contraseña única. Los QR, archivos `.conf`, `state.db`, `wg0.conf` y backups contienen secretos.

Para reportar una vulnerabilidad, use [GitHub Security Advisories](https://github.com/aguilarbucket/Wireguard-GUI/security/advisories/new) o un canal privado del mantenedor. No abra un issue público con claves, configuraciones, endpoints ni logs completos. Incluya versión o digest, impacto, pasos mínimos de reproducción y una propuesta de mitigación cuando sea posible. Revoque inmediatamente cualquier cliente cuya clave haya sido expuesta.

## Modelo de privilegios

El despliegue soportado concede únicamente `NET_ADMIN`. Una solicitud de `privileged`, del socket Docker o de capabilities adicionales debe tratarse como un cambio de seguridad y justificarse por separado.
