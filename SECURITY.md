# Seguridad

## Estado de la imagen publicada

`latest` y `beta` apuntan a `sha256:25b0a19567e35cfac2e83ed98b5815b2f6cb2d3b75d46856150794fe42ff3845` en Linux amd64. Consulte el [informe de auditoría](docs/scout-audit/2026-12-03.md) y el [OpenVEX del digest](docs/scout-audit/wireguard-gui-2026-12-03.vex.json).

Para instalaciones nuevas use `latest`. Para despliegues críticos fije un digest validado.

## Reporte responsable

No publique la interfaz HTTP directamente en Internet. Use HTTPS, restricción de red y una contraseña única. Los QR, archivos `.conf`, `state.db`, `wg0.conf` y backups contienen secretos.

Para reportar una vulnerabilidad, use [GitHub Security Advisories](https://github.com/aguilarbucket/Wireguard-GUI/security/advisories/new) o un canal privado del mantenedor. No abra un issue público con claves, configuraciones, endpoints ni logs completos. Incluya versión o digest, impacto, pasos mínimos de reproducción y una propuesta de mitigación cuando sea posible. Revoque inmediatamente cualquier cliente cuya clave haya sido expuesta.

## Modelo de privilegios

El despliegue soportado concede únicamente `NET_ADMIN`. Una solicitud de `privileged`, del socket Docker o de capabilities adicionales debe tratarse como un cambio de seguridad y justificarse por separado.
